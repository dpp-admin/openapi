# dpp-gs-openapi

Open OpenAPI 3.1 specification for the [dpp.gs](https://dpp.gs) Digital Product Passport REST API. MIT licensed.

This repo lets you:

- Generate a client SDK in any language (`openapi-generator`, `oapi-codegen`, etc.) without us having to publish one per language.
- Run mock servers locally for development without hitting our staging.
- Audit our public API surface — endpoints, parameters, response shapes — without reading source.

## Files

- `openapi.yaml` — full spec, OpenAPI 3.1.0.
- `examples/` — sample requests + responses for each endpoint.

## Quick start

### Generate a Python SDK

```bash
npm install -g @openapitools/openapi-generator-cli
openapi-generator-cli generate -i openapi.yaml -g python -o ./client-py
```

### Generate a TypeScript fetch client

```bash
openapi-generator-cli generate -i openapi.yaml -g typescript-fetch -o ./client-ts
```

### Run a local mock server

```bash
npx @stoplight/prism mock openapi.yaml
# → mock at http://127.0.0.1:4010, returns example responses
```

### View it in Swagger UI

```bash
docker run -p 8080:8080 -e SWAGGER_JSON=/spec/openapi.yaml \
  -v $(pwd):/spec swaggerapi/swagger-ui
# open http://localhost:8080
```

## What's covered

| Group | Endpoints |
|---|---|
| **Products** | POST/GET/PUT/DELETE `/api/v1/products[/:gtin]` |
| **Documents** | POST/DELETE `/api/v1/products/:gtin/documents` |
| **Serial batches** | `/api/v1/products/:gtin/serial-batches`, `/api/v1/serial-batches/:id/*` |
| **Battery units** | `/api/v1/products/:gtin/battery-units`, `/api/v1/battery-units/:uid/*` |
| **DoC** | `/api/v1/products/:gtin/declaration-of-conformity` |
| **EPR export** | `/api/v1/epr-export/batteries`, `/api/v1/epr-export/battery-units` |
| **Recycler read API** | `/api/v1/recycler/products[/:gtin]` (x-api-key auth) |
| **Auth** | `/api/v1/auth/register`, `/login`, `/verify-email`, `/forgot-password`, `/reset-password` |
| **QR / DataMatrix** | `/qr/:gtin`, `/api/v1/qr/batch`, `/api/v1/qr/serial` |
| **GS1 Digital Link resolver** | `/01/:gtin[/10/:batch][/21/:serial]` |
| **Public viewer JSON** | `/passport/:gtin/data` |

## Auth

Two patterns:

- **`x-api-key` header** — long-lived tenant API key (producer) or recycler/authority API key. Same key as you see in the Account tab of admin.dpp.gs / the recycler portal.
- **`Authorization: Bearer <jwt>`** — short-lived (7 days) session token from `/auth/login`, `/actors/login` or `/partners/login`. Used by the dashboard.

The spec documents both per endpoint.

## Versioning

We follow [OpenAPI 3.1](https://spec.openapis.org/oas/v3.1.0). Spec changes follow [semver](https://semver.org/):

- **Patch** (3.1.0 → 3.1.1) — new endpoints, new optional fields, doc fixes.
- **Minor** (3.1.0 → 3.2.0) — new auth schemes, request body restructuring.
- **Major** (3.x → 4.x) — breaking — extremely rare. We've never done one.

Old majors stay available at versioned paths under `/api/v0`, `/api/v1` etc.

## Schemas reused

Where this spec describes complex request/response bodies (products, materials, substances, battery), it `$ref`s the JSON Schemas published in [`@dpp-gs/schemas`](https://github.com/smartdrs/dpp-gs-schemas) — single source of truth.

## Contributing

Edit `openapi.yaml`, run `npx swagger-cli validate openapi.yaml`, open a PR. We ship a new version when the dpp.gs production API changes.

## License

MIT. Use commercially. Just keep the LICENSE.

---

*Maintained by Smart DRS Limited · contact@dpp.gs*
