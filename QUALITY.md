# Quality Scorecard: Printful MCP Server

Generated 2026-12-14 00:26 IST by mcp-harness against a local mock API built from the vendor's OpenAPI spec (no vendor keys used).

**Readiness: 100.0/100**  |  Tests: **98/98 passed**  |  Tools: **21** ({'read': 14, 'write': 5, 'destructive': 2})  |  Annotation coverage: **100.0%**

| Metric | Value |
|---|---|
| Spec | API Documentation | Printful 1.0 (openapi-3.0.0, 56 operations, sha256 `7dd1a46a39ac…`) |
| Avg tool definition size (est. tokens) | 228.0 |
| Largest tool definition (est. tokens) | 604 |
| All tool definitions (bytes) | 20873 |

## Score components
| Component | Points |
|---|---|
| tests_pass_rate (40) | 40.0 |
| annotation_coverage (15) | 15.0 |
| schema_compactness (15) | 15.0 |
| description_quality (10) | 10.0 |
| tool_count_in_10_25 (5) | 5 |
| packaging (15) | 15.0 |

## Tests by category
| Category | Passed | Failed |
|---|---|---|
| packaging | 14 | 0 |
| safety | 4 | 0 |
| schema | 23 | 0 |
| invoke | 42 | 0 |
| reliability | 8 | 0 |
| validation | 2 | 0 |
| auth | 2 | 0 |
| transport | 3 | 0 |

## All tests
| Result | Category | Test |
|---|---|---|
| PASS | packaging | pyproject.toml present |
| PASS | packaging | Dockerfile present |
| PASS | packaging | server.json present |
| PASS | packaging | .env.example present |
| PASS | packaging | README.md present |
| PASS | packaging | LICENSE present |
| PASS | packaging | mcpgen.lock.json present |
| PASS | packaging | server.json registry metadata valid |
| PASS | packaging | README has Claude Desktop snippet |
| PASS | packaging | README has Cursor snippet |
| PASS | packaging | README has Windsurf snippet |
| PASS | packaging | README has Docker snippet |
| PASS | packaging | Dockerfile runs non-root HTTP transport w/ healthcheck |
| PASS | packaging | .env.example lists all credential vars |
| PASS | safety | default mode exposes only read-only tools |
| PASS | safety | every default-mode tool has readOnlyHint=true |
| PASS | safety | ENABLE_WRITES exposes writes but not destructive |
| PASS | schema | all manifest tools listed in full mode |
| PASS | schema | tool names unique |
| PASS | schema | printful_get_stores: name/schema/annotations/description |
| PASS | schema | printful_list_catalog_products: name/schema/annotations/description |
| PASS | schema | printful_get_catalog_product: name/schema/annotations/description |
| PASS | schema | printful_get_catalog_variant: name/schema/annotations/description |
| PASS | schema | printful_list_catalog_categories: name/schema/annotations/description |
| PASS | schema | printful_list_sync_products: name/schema/annotations/description |
| PASS | schema | printful_get_sync_product: name/schema/annotations/description |
| PASS | schema | printful_list_warehouse_products: name/schema/annotations/description |
| PASS | schema | printful_get_statistics: name/schema/annotations/description |
| PASS | schema | printful_list_orders: name/schema/annotations/description |
| PASS | schema | printful_get_order: name/schema/annotations/description |
| PASS | schema | printful_estimate_order_costs: name/schema/annotations/description |
| PASS | schema | printful_calculate_shipping_rates: name/schema/annotations/description |
| PASS | schema | printful_get_file: name/schema/annotations/description |
| PASS | schema | printful_add_file: name/schema/annotations/description |
| PASS | schema | printful_create_order: name/schema/annotations/description |
| PASS | schema | printful_confirm_order: name/schema/annotations/description |
| PASS | schema | printful_create_sync_product: name/schema/annotations/description |
| PASS | schema | printful_update_sync_variant: name/schema/annotations/description |
| PASS | schema | printful_cancel_order: name/schema/annotations/description |
| PASS | schema | printful_delete_sync_product: name/schema/annotations/description |
| PASS | invoke | printful_get_stores (required args) -> GET /stores |
| PASS | invoke | printful_get_stores (full args) -> GET /stores |
| PASS | invoke | printful_list_catalog_products (required args) -> GET /products |
| PASS | invoke | printful_list_catalog_products (full args) -> GET /products |
| PASS | invoke | printful_get_catalog_product (required args) -> GET /products/{id} |
| PASS | invoke | printful_get_catalog_product (full args) -> GET /products/{id} |
| PASS | invoke | printful_get_catalog_variant (required args) -> GET /products/variant/{id} |
| PASS | invoke | printful_get_catalog_variant (full args) -> GET /products/variant/{id} |
| PASS | invoke | printful_list_catalog_categories (required args) -> GET /categories |
| PASS | invoke | printful_list_catalog_categories (full args) -> GET /categories |
| PASS | invoke | printful_list_sync_products (required args) -> GET /store/products |
| PASS | invoke | printful_list_sync_products (full args) -> GET /store/products |
| PASS | invoke | printful_get_sync_product (required args) -> GET /store/products/{id} |
| PASS | invoke | printful_get_sync_product (full args) -> GET /store/products/{id} |
| PASS | invoke | printful_list_warehouse_products (required args) -> GET /warehouse/products |
| PASS | invoke | printful_list_warehouse_products (full args) -> GET /warehouse/products |
| PASS | invoke | printful_get_statistics (required args) -> GET /reports/statistics |
| PASS | invoke | printful_get_statistics (full args) -> GET /reports/statistics |
| PASS | invoke | printful_list_orders (required args) -> GET /orders |
| PASS | invoke | printful_list_orders (full args) -> GET /orders |
| PASS | invoke | printful_get_order (required args) -> GET /orders/{id} |
| PASS | invoke | printful_get_order (full args) -> GET /orders/{id} |
| PASS | invoke | printful_estimate_order_costs (required args) -> POST /orders/estimate-costs |
| PASS | invoke | printful_estimate_order_costs (full args) -> POST /orders/estimate-costs |
| PASS | invoke | printful_calculate_shipping_rates (required args) -> POST /shipping/rates |
| PASS | invoke | printful_calculate_shipping_rates (full args) -> POST /shipping/rates |
| PASS | invoke | printful_get_file (required args) -> GET /files/{id} |
| PASS | invoke | printful_get_file (full args) -> GET /files/{id} |
| PASS | invoke | printful_add_file (required args) -> POST /files |
| PASS | invoke | printful_add_file (full args) -> POST /files |
| PASS | invoke | printful_create_order (required args) -> POST /orders |
| PASS | invoke | printful_create_order (full args) -> POST /orders |
| PASS | invoke | printful_confirm_order (required args) -> POST /orders/{id}/confirm |
| PASS | invoke | printful_confirm_order (full args) -> POST /orders/{id}/confirm |
| PASS | invoke | printful_create_sync_product (required args) -> POST /store/products |
| PASS | invoke | printful_create_sync_product (full args) -> POST /store/products |
| PASS | invoke | printful_update_sync_variant (required args) -> PUT /store/variants/{id} |
| PASS | invoke | printful_update_sync_variant (full args) -> PUT /store/variants/{id} |
| PASS | invoke | printful_cancel_order (required args) -> DELETE /orders/{id} |
| PASS | invoke | printful_cancel_order (full args) -> DELETE /orders/{id} |
| PASS | invoke | printful_delete_sync_product (required args) -> DELETE /store/products/{id} |
| PASS | invoke | printful_delete_sync_product (full args) -> DELETE /store/products/{id} |
| PASS | reliability | 429 then success: retried with Retry-After, succeeds |
| PASS | reliability | 503 x2 then success: exponential backoff recovers |
| PASS | reliability | persistent 500: structured upstream_error, retryable, bounded retries |
| PASS | reliability | persistent 429: structured rate_limited error with hint |
| PASS | reliability | 404: structured not_found error, no retry |
| PASS | reliability | non-idempotent write (printful_add_file) NOT retried on 5xx (no duplicate side effects) |
| PASS | reliability | non-idempotent write retried on 429 (request was rejected) |
| PASS | reliability | slow upstream: request timeout -> structured timeout error |
| PASS | validation | missing required args rejected locally (no upstream call) |
| PASS | validation | unknown args rejected (additionalProperties=false) |
| PASS | auth | bad credentials -> auth_error naming env vars, not retried |
| PASS | auth | missing credentials -> auth_missing before any upstream call |
| PASS | safety | write tool call refused in read-only mode (no upstream call) |
| PASS | transport | HTTP /healthz responds |
| PASS | transport | HTTP /mcp without bearer token -> 401 |
| PASS | transport | Streamable HTTP: initialize + tools/list + tools/call |
