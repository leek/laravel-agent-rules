# Controllers

**Purpose:** translate HTTP requests into responses. Thin glue.

## Naming

- **MUST** be `{SingularModel}Controller` (e.g. `UserController`).

## Rules

- **MUST** keep methods thin: validate (via FormRequest) → call Action/Support → return Response.
- **MUST NOT** validate inline (`$request->validate([...])` / `Validator::make(...)`) on routes users hit — input validation lives in a FormRequest. Exception: throwaway internal/debug endpoints may use inline validation; promote to a FormRequest as soon as the route is real product surface.
- **AVOID** building queries inline. Multi-clause `where()`/`join()`/aggregate chains belong in a model scope or query object (see `app/Models/CLAUDE.md`); the controller calls the scope/Action and returns the result.
- **MUST** mass-assign only an allowlisted, trusted attribute set — never raw request input. Prefer `$request->safe()->only([...])`, `safe()->except([...])`, or a Form Request `toDto()` (see `app/Http/Requests/CLAUDE.md`). Bare `$request->validated()` is allowed only when the Form Request rules are already the complete write-allowlist and contain no client-controlled ownership, tenancy, or privilege fields. **MUST NOT** set attributes one-by-one from raw request input.
- **MUST** shape API JSON through an API Resource (or an equivalent explicit contract) — **MUST NOT** return Eloquent models via `response()->json($model)` / `return $model` (see `app/Http/Resources/CLAUDE.md`).
- **PREFER** creating child records through the already-bound relationship (`$team->members()->create(...)`) instead of assigning the foreign key manually.
- **MUST** eager-load (`with(...)`) every relation the response/view will touch — the controller owns N+1 prevention (see `app/Models/CLAUDE.md`).
- **PREFER** scoping ownership before lookup (`whereBelongsTo($request->user())->findOrFail($id)`) when non-owned records should be indistinguishable from missing records. `findOrFail()` then `abort(403)` leaks that the record exists.
- **SHOULD** be a resource controller for CRUD endpoints.
- **SHOULD** be an invokable controller (`__invoke`) for one-off single-action endpoints.
- **PREFER** a new resource controller over an extra method when the operation is CRUD on another concept: favoriting a post is `store` / `destroy` on `FavoritePostController`, not `PostController@favorite`.
- **AVOID** extracting an Action for trivial CRUD that is just validate → create/update/delete → redirect/return. Extract when the operation has branching, side effects, reuse across entry points, or enough logic to test independently.
- **MUST** namespace by audience when there are multiple variants:

```
app/Http/Controllers/UserController.php           // web
app/Http/Controllers/Api/UserController.php       // public API
app/Http/Controllers/Admin/UserController.php     // admin web
app/Http/Controllers/Api/Admin/UserController.php // admin API
```

- **MUST** nest the **domain** axis *inside* the audience/version axis when both apply — audience/version is matched to the route group, so it stays the outer segment:

```
app/Http/Controllers/Billing/InvoiceController.php        // web, Billing domain
app/Http/Controllers/Api/V1/Billing/InvoiceController.php // API v1, Billing domain
```

See domain sub-namespacing (when to introduce domain folders) in `app/CLAUDE.md`.

## Create

```bash
php artisan make:controller UserController --resource
```

## Controller-level middleware — `HasMiddleware`

When middleware needs to apply to specific controller actions, **MUST** implement the `HasMiddleware` interface and return middleware definitions from a static `middleware()` method. Do NOT use the legacy `$this->middleware(...)` constructor call.

```php
use Illuminate\Routing\Controllers\HasMiddleware;
use Illuminate\Routing\Controllers\Middleware;

final class PostController extends Controller implements HasMiddleware
{
    public static function middleware(): array
    {
        return [
            'auth',
            new Middleware('subscribed', only: ['create', 'store']),
            new Middleware('throttle:uploads', only: ['store', 'update']),
        ];
    }
}
```

Laravel 13 also offers the `#[Middleware(...)]` and `#[Authorize(...)]` attributes (`Illuminate\Routing\Attributes\Controllers`). Either form is fine there; use one consistently. `#[Authorize]` counts as the one HTTP check in **Security** in `app/CLAUDE.md`. Not available in Laravel 12.

## Example

Trivial CRUD needs no Action (see the AVOID rule above):

```php
public function store(StoreUserRequest $request): JsonResponse
{
    $user = User::query()->create(
        $request->safe()->only(['name', 'email', 'password'])
    );

    return (new UserResource($user))
        ->response()
        ->setStatusCode(201);
}
```

This password write requires the User model's `'password' => 'hashed'` cast (as in the Laravel skeleton). If the model does not provide it, hash explicitly with `Hash::make()` at the write boundary. Validation and `safe()` do not hash passwords; ensure every password-writing path uses the chosen mechanism.

With an Action (non-trivial operation):

```php
public function store(StoreOrderRequest $request, CreateOrderAction $createOrder): JsonResponse
{
    $order = $createOrder->handle($request->toDto());

    return (new OrderResource($order))
        ->response()
        ->setStatusCode(201);
}
```

For successful API mutations with no response body, **PREFER** `response()->noContent()` over `response()->json(null, 204)`:

```php
public function destroy(User $user): Response
{
    Gate::authorize('delete', $user);
    $user->delete();

    return response()->noContent();
}
```

Import `Illuminate\Support\Facades\Gate`. The modern skeleton's base controller has no `authorize()` method; `$this->authorize()` requires explicitly adding `Illuminate\Foundation\Auth\Access\AuthorizesRequests` to the controller.

## Webhooks and replayed events

Providers redeliver. **MUST** make each delivery take effect once: insert a receipt keyed on the provider's event id (unique index) in the same transaction as the effect, and answer a replay with the same 2xx.

```php
DB::transaction(function () use ($event): void {
    $receipt = WebhookReceipt::query()->createOrFirst([
        'provider' => 'stripe',
        'event_id' => $event->id,
    ]);

    if (! $receipt->wasRecentlyCreated) {
        return;   // replay: already handled
    }

    HandleInvoicePaidJob::dispatch($event->id)->afterCommit();
});
```

- Where the provider sends no event id, key the receipt on what identifies the occurrence (the record, its stage, the provider's own timestamp), never on the resulting state alone: a replay of "approved" arrives when the row is already approved.
- Work a later event has closed stays closed on replay. Record which occurrence each follow-up answers, and check it before reopening.
