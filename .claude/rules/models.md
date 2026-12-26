---
paths:
  - "models/**"
  - "routes/**"
---

# Request and response models

- `PlayerRequestModel` (no `id`) is the body for both POST and PUT;
  `PlayerResponseModel` (with `id: UUID`) is returned by GET and POST.
- One request model intentionally covers POST and PUT. Per-operation checks
  belong in the route, not in a second model:
  - POST: `squad_number` already exists → 409 Conflict.
  - PUT: body `squad_number` differs from the path parameter → 400 Bad
    Request (a semantic error, not a validation failure; Pydantic validation
    errors stay 422). The path parameter is the authoritative identity.
- Never reintroduce the removed `PlayerModel`: a single flat model conflated
  ORM, request, and response concerns.
- JSON is camelCase through `alias_generator=to_camel` on `MainModel`;
  Python attributes stay snake_case.
- Splitting or merging the request/response models is an "ask before
  changing" design decision: discuss the rationale first.
