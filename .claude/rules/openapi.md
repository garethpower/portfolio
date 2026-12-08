---
paths:
  - "openapi/**/*.yaml"
---

# OpenAPI spec

`openapi/openapi-sample.yaml` describes a fictional product (Tagomi Commerce). The `redocusaurus` plugin renders it at `/api/tagomi-commerce/`.

- Keep it valid OpenAPI 3.1. It's deliberately feature-rich, so don't simplify or remove features such as callbacks, webhooks, `oneOf`/`discriminator` or vendor extensions.
- Keep the header comment's feature list in step with the spec.
- After changes, run `npm run build` to check that the Redoc page still renders.
