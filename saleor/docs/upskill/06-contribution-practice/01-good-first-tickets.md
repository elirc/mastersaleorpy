# Good First Tickets

## Ticket 1: Add Beginner Docstring To `traced_atomic_transaction`
**Difficulty:** Easy
**Estimated time:** 30-45 minutes
**Skills practiced:** Django transactions, concise docs
**Story:** As a new contributor, I want shared transaction helpers to be easier to understand.
**Why this is a good contribution:** Low blast radius, teaches a core consistency pattern.
**Acceptance criteria:**
- [ ] docstring explains atomicity and tracing in plain language
**Read these anchors first:**
- [saleor/core/tracing.py](../../../saleor/core/tracing.py#L10-L16) - helper being documented
**Files likely touched:** `saleor/core/tracing.py`
**Implementation plan:** read usages, update docstring, run targeted lint if available.
**What could go wrong:** wording that overpromises commit semantics.
**Suggested checks:** search for helper usages.
**Review questions:** does the wording stay technically accurate?

## Ticket 2: Improve `CheckoutCreateInput` Field Comments For Newcomers
**Difficulty:** Easy
**Estimated time:** 45 minutes
**Skills practiced:** GraphQL contract reading
**Story:** As a GraphQL consumer, I want clearer descriptions for confusing address-save flags.
**Why this is a good contribution:** Contract clarity without behavior change.
**Read these anchors first:** [saleor/graphql/checkout/mutations/checkout_create.py](../../../saleor/graphql/checkout/mutations/checkout_create.py#L145-L205)

## Ticket 3: Add Verification Notes To One Existing Test File Comment Block
**Difficulty:** Easy
**Estimated time:** 30 minutes
**Skills practiced:** tests, readability
**Read these anchors first:** [saleor/graphql/checkout/tests/mutations/test_checkout_create.py](../../../saleor/graphql/checkout/tests/mutations/test_checkout_create.py#L72-L184)

## Ticket 4: Add One More Query-Cost Note To GraphQL Contributor Docs
**Difficulty:** Easy
**Estimated time:** 45 minutes
**Skills practiced:** GraphQL performance awareness
**Read these anchors first:** [saleor/graphql/AGENTS.md](../../../saleor/graphql/AGENTS.md), [saleor/graphql/views.py](../../../saleor/graphql/views.py#L429-L451)

## Ticket 5: Add Small Comment Explaining Lock Order In Checkout Utils
**Difficulty:** Easy
**Estimated time:** 20 minutes
**Skills practiced:** concurrency reading
**Read these anchors first:** [saleor/checkout/utils.py](../../../saleor/checkout/utils.py#L200-L216)

## Ticket 6: Add One More Focused Test For JWT Token-Key Revocation
**Difficulty:** Medium
**Estimated time:** 1.5-2 hours
**Skills practiced:** auth tests
**Story:** As a maintainer, I want token invalidation coverage that is hard to regress.
**Read these anchors first:** [saleor/core/auth_backend.py](../../../saleor/core/auth_backend.py#L140-L153)
**Files likely touched:** auth tests under `saleor/graphql/account/tests/` or core auth tests
**Status 2026-10-06:** coverage already exists in `saleor/core/tests/test_auth_backend_default_header.py`, `saleor/core/tests/test_auth_backend_saleor_header.py`, and `saleor/graphql/account/tests/mutations/authentication/test_tokens_deactivate_all.py`. Read them first and add only a case they miss.

## Ticket 7: Add Negative Test For Private Checkout Metadata Permission
**Difficulty:** Medium
**Estimated time:** 1.5 hours
**Skills practiced:** permission assertions
**Read these anchors first:** [saleor/graphql/checkout/mutations/checkout_create.py](../../../saleor/graphql/checkout/mutations/checkout_create.py#L353-L367)

## Ticket 8: Add Focused Test For App Install Invalid Manifest URL
**Difficulty:** Medium
**Estimated time:** 1.5 hours
**Skills practiced:** mutation validation tests
**Read these anchors first:** [saleor/graphql/app/mutations/app_install.py](../../../saleor/graphql/app/mutations/app_install.py#L63-L76)
**Status 2026-10-06:** `test_install_app_mutation_with_invalid_manifest_url_returns_error` already exists at [test_app_install.py](../../../saleor/graphql/app/tests/mutations/test_app_install.py#L196). Reframe the ticket: read `clean_manifest_url` in `saleor/app/manifest_validations.py` (it wraps `_clean_app_url`) and add a URL edge case the existing test does not cover.

## Ticket 9: Document One DataLoader With A Better Class Docstring
**Difficulty:** Easy
**Estimated time:** 45 minutes
**Skills practiced:** N+1 understanding
**Read these anchors first:** [saleor/graphql/product/dataloaders/products.py](../../../saleor/graphql/product/dataloaders/products.py#L99-L138)

## Ticket 10: Add Test For Checkout Error Message Exactness
**Difficulty:** Medium
**Estimated time:** 1-2 hours
**Skills practiced:** assertion quality
**Read these anchors first:** [saleor/graphql/checkout/tests/mutations/test_checkout_create.py](../../../saleor/graphql/checkout/tests/mutations/test_checkout_create.py#L162-L184)

## Ticket 11: Add Comment Near Search Dirty Flag Explaining Eventual Consistency
**Difficulty:** Easy
**Estimated time:** 20 minutes
**Skills practiced:** async data consistency
**Read these anchors first:** [saleor/product/models.py](../../../saleor/product/models.py#L182-L185)

## Ticket 12: Add Small Test For Refresh Cookie Security Flags
**Difficulty:** Medium
**Estimated time:** 1.5 hours
**Skills practiced:** HTTP/auth testing
**Read these anchors first:** [saleor/core/middleware.py](../../../saleor/core/middleware.py#L31-L38)
**Status 2026-10-06:** `saleor/core/tests/test_middleware.py` already covers `samesite` in both `DEBUG` modes (`test_jwt_refresh_token_middleware_samesite_debug_mode` / `..._samesite_none`), but no assertion on `httponly` or `secure` was found there; that is the real gap.

## Ticket 13: Add One More Checkout Trace Comment In Docs Or Tests
**Difficulty:** Easy
**Estimated time:** 30 minutes
**Skills practiced:** onboarding empathy
**Read these anchors first:** [saleor/graphql/checkout/mutations/checkout_create.py](../../../saleor/graphql/checkout/mutations/checkout_create.py#L468-L520)

## Ticket 14: Add Targeted Test For GraphQL Batch Limit Error
**Difficulty:** Medium
**Estimated time:** 2 hours
**Skills practiced:** request-layer testing
**Read these anchors first:** [saleor/graphql/views.py](../../../saleor/graphql/views.py#L197-L209)
**Status 2026-10-06:** `GRAPHQL_BATCH_MAX_COUNT` defaults to `1` ([settings.py](../../../saleor/settings.py#L881)), and `test_rejects_based_on_number_batch_queries` already exists at [test_view.py](../../../saleor/graphql/core/tests/test_view.py#L73). Treat this as a read-and-extend ticket, not a greenfield test.

## Ticket 15: Add One More Comment On App Installation Failure States
**Difficulty:** Easy
**Estimated time:** 30 minutes
**Skills practiced:** async operations literacy
**Read these anchors first:** [saleor/app/tasks.py](../../../saleor/app/tasks.py#L37-L63)

