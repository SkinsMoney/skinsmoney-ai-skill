---
name: integrating-skinsmoney
description: "Integrates CS2 skin deposits, withdrawals and payouts with the SkinsMoney REST API. Use for offline examples, sandbox purchases, api.skinsmoney.gg requests, IPN signatures, wallet reconciliation and reversals."
---

# Integrating SkinsMoney

Build partner integrations using plain HTTP and JSON in the application's own stack.
No particular coding agent, MCP server, SDK, or framework is required.

Read the relevant operation in the official documentation before implementing it:
- Documentation: https://doc.skinsmoney.gg/
- OpenAPI: https://doc.skinsmoney.gg/openapi/openapi.yaml

This guide covers the public partner API, not internal market bots or operator APIs.
Do not substitute internal endpoints or authentication for the public contract.

## Test offline first

For a withdrawal or payout, use the purchase flow. In [skinsmoney-examples](https://github.com/SkinsMoney/skinsmoney-examples), run `bash test.sh python` or replace `python` with `node`, `php` or `go`. The runner needs Python 3.10+ and the selected runtime. It uses loopback fixtures and a temporary SQLite IPN inbox. No account, API keys or website are needed.

Check the client output for delivery, invalid Trade URL, unavailable skin, decline and both reversal types. The collector must report 19 unique transitions and reject tampering. Keep fixture IDs and scenario selectors out of application code. Never run the scenario loop against production: deposit test mode does not simulate purchases.

## Test the purchase API without a live service

The [browser demo](https://skinsmoney.gg/en/demo) works without login. For HTTP tests, verify the account email and open [API sandbox](https://skinsmoney.gg/en/partner/sandbox). No website or service approval is needed. Store the seven-day token in `SKINSMONEY_SANDBOX_API_KEY` and the test IPN secret in `SKINSMONEY_SANDBOX_SECRET_KEY` on the server. Never print either value.

1. Use **only** `https://sandbox-api.skinsmoney.gg` with the sandbox bearer token. Never fall back to the live host or live credentials. Get the test service ID from `GET /v1/services` and check `GET /v1/wallet/balance` (initially 100 virtual USD).
2. Select a fixture from `GET /v1/services/{id}/buys/for-sale`. Send `POST /v1/services/{id}/buys` with its `itemId`, `maxPrice`, a fresh `custom` and exactly `https://steamcommunity.com/tradeoffer/new/?partner=0&token=EXAMPLE0` as `tradeUrl`. Never send real user data.
3. Set `X-Sandbox-Scenario` on the POST: `success` (default), `invalid-trade-url`, `unavailable`, `decline`, `seller-reversal`, `buyer-reversal` or `manual`. In manual mode, `POST /v1/sandbox/buys/{buyId}/{action}` with `accept` or `decline`. Only an accepted offer can take `seller-reversal` or `buyer-reversal`.
4. Check `GET /v1/services/{id}/buys/{buyId}`, the balance and `GET /v1/sandbox/ipns`. Verify each `data[].payload` with the test secret using the buy algorithm below. Declines and seller reversals restore the balance. Buyer reversals do not. Never apply sandbox events to a live ledger.

The private inbox holds the latest 100 events. Optional push delivery requires a dedicated test endpoint. Publish the test service UUID as a TXT record at `_skinsmoney-sandbox.<endpoint-host>` and `PUT /v1/sandbox/ipn` with `{"url":"https://test.example.com/ipn"}`. Use `{"url":null}` to disable it. HTTP status 0 means no HTTP response. Delivery stops after three attempts.

Limit: 120 requests per minute and 1,000 orders between resets. Ask before `POST /v1/sandbox/reset`: it clears all test purchases, notifications and callback settings for this account and restores 100 virtual USD.

## Connect a live service

1. Identify the flow: hosted deposit, whitelabel deposit, purchase, or reconciliation.
2. Load the account API token and service hash key from server secrets (`SKINSMONEY_API_KEY` and `SKINSMONEY_SECRET_KEY` in `.env`). Ask the human to configure missing values locally, never to paste them into chat.
   Then call `GET /v1/services` with the token instead of asking for the service UUID.
   It returns each service's `id` (pass it as `service_uuid`), whether deposits and buys
   are enabled, whether each IPN URL is set, and `nextSteps`: what still blocks the
   service, such as `SERVICE_PENDING_APPROVAL`, `DEPOSIT_IPN_URL_NOT_SET`,
   `BUY_IPN_URL_NOT_SET`, `buy_not_enabled` or `DEPOSIT_TEST_MODE_ON`. An empty list means
   the service is ready. Tell the human about each step only they can do in the panel.
   The service page in the panel has a "Copy prompt for agent" button; if the human
   pasted that prompt, it already contains the `service_uuid`.
3. Keep the API token and service hash key on the backend. They are different secrets.
   If the token has an IP allowlist, requests from other IPs get HTTP 403 with
   `code: "IP_NOT_ALLOWED"` and `data.requestIp`. `GET /v1/services` also returns
   `requestIp`; ask the human to add that IP to the whitelist.
4. Store the local order association before making a creation request. Save returned
   deposit/buy IDs before redirecting or presenting a trade offer.
5. Implement authenticated, idempotent notifications and status reconciliation before
   allowing real-money transactions. Use fixtures first; ask before making live trades.

Base URL: `https://api.skinsmoney.gg`

```http
Authorization: Bearer <API_TOKEN>
Accept: application/json
Content-Type: application/json
```

Send JSON for POST bodies and URL-encoded query parameters for GET requests.
Never place the token in a URL or frontend bundle. Redact tokens, hash keys, signed
query strings, and users' trade URLs from logs.

Successful responses use `{"success":true,"type":"response","data":...}`.
Paginated responses use `type: "pagination"`, a `data` array, and `pagination` with
`total`, `per_page`, `current_page`, `pages`, and `links.next_page`.
Errors use `success: false`, `type: "error"`, and `message`. Validation errors can
return HTTP 422 with field errors under `data`, not necessarily `errors`.
Check both the HTTP status and envelope. HTTP success does not mean a trade completed.

Every error response also has `feedback_url`. If an endpoint or the documentation does
not behave as described, ask before sending `POST /v1/feedback` with the API token and a JSON body:
`category` (`docs_unclear`, `unexpected_error`, `missing_feature` or `other`), `message`,
and optionally `endpoint`, `request_body`, `response_body` and `agent`. Remove trade URL
tokens and other secrets from the bodies first. SkinsMoney reads every report.

Keep SteamID64, asset IDs, and Steam offer IDs as strings. Do not pass them through
JavaScript `Number`. Use decimal arithmetic for money; responses can contain decimal
strings such as `"0.133"`. Do not assume two decimal places or cents for all amounts.

## Hosted deposits

A deposit means the user sends skins. Create a hosted checkout:

```http
POST /v1/services/{service_uuid}/deposits
```

```json
{
  "minValue": 2.37,
  "currencyCode": "USD",
  "custom": "deposit-order-42734",
  "redirectUrl": "https://merchant.example/deposit/return"
}
```

Required: `minValue`, `currencyCode`. Optional: `custom`, `redirectUrl`, `tradeUrl`,
`steamId`. Use real validated user data if supplying the latter two.
HTTP 201 returns `data.id` and `data.url`. Redirect to the returned URL.
The browser return is not proof of payment. Wait for a verified successful deposit.

Query a deposit:

```http
GET /v1/services/{service_uuid}/deposits/{deposit_uuid}?signature=<DIGEST>
```

The documented query signature is lowercase SHA-256 of
`deposit_uuid|service_uuid|SERVICE_HASH_KEY`. This is separate from the IPN signature.
Send the Bearer token as well. Follow the documented requirement even if a server
version does not enforce the query signature.

The resource uses snake_case fields such as `min_value`, `end_value`, `test_mode`,
and `service_id`. Only `status: "success"` establishes success. Treat `generated`,
`waiting`, and any unfamiliar non-success status as unpaid pending reconciliation.
Do not confuse `ipn_status` or Steam `trade_state` with the deposit payment status.
`minValue` is a minimum, not the actual settled value. Reconcile the authenticated
`tradedValue` and `currency` with the deposit and your crediting policy.

## Whitelabel deposits

1. Load inventory with `GET /v1/services/{service_uuid}/deposits/inventory`.
   Required query parameters: `tradeUrl`, `locale`, `currencyCode`, `appid`.
   Use `appid=730` for CS2 and locale `pl`, `en`, or `ua`.
2. Read `data.inventory`. Keep item IDs exactly as returned, including the `i` prefix.
   These are not buy-listing `itemId` values or bare Steam asset IDs.
3. Create the selected trade:

```http
POST /v1/services/{service_uuid}/deposits/whitelabel
```

```json
{
  "tradeUrl": "https://steamcommunity.com/tradeoffer/new/?partner=000&token=xxx",
  "locale": "en",
  "currencyCode": "USD",
  "appid": 730,
  "steamId": "76561199012591716",
  "items": ["i41425107258", "i41180483578"],
  "custom": "deposit-order-42735"
}
```

All shown fields except `custom` are required. IDs and trade URL above are illustrative;
obtain actual items from that user's current inventory.
HTTP 200 returns `data.depositId`, `data.offerId`, and `data.bot` details.
An offer being created is not a completed deposit. Handle the deposit IPN below.
For `INVALID_TRADE_URL`, check the URL and the user's public inventory settings.

## Purchases

A purchase sends a skin to the recipient using the partner's wallet funds.

```http
GET /v1/services/{service_uuid}/buys/for-sale
```

Optional query filters: `filter[name]`, `filter[max_price]`.
Read `data.items`, whose entries include `id`, `assetId`, `price`, and `name`.
Use `id`, not `assetId`, when buying by ID. Availability and price can change.
The full list is large, so send `Accept-Encoding: gzip`. Most HTTP clients do this by
default, but Node's `undici.request` and Windows PowerShell 5.1 do not.

```http
POST /v1/services/{service_uuid}/buys
```

```json
{
  "itemId": 1457,
  "maxPrice": 1.23,
  "tradeUrl": "https://steamcommunity.com/tradeoffer/new/?partner=000&token=xxx",
  "custom": "buy-order-42736"
}
```

Send exactly one of `itemId` or `itemName`, plus `maxPrice` in USD and `tradeUrl`.
For name-based buying, replace `itemId` with a market name such as
`"SCAR-20 | Grotto (Factory New)"` under `itemName`. Enforce the user's price ceiling.
Use a unique `custom` per service, no more than 36 characters.

HTTP 200 returns `data.buyId`, `data.steamOfferId`, and `data.buyPrice`.
Persist the buy ID and reconcile its status; creation alone is not delivery.
The public API does not document an idempotency header. After a timeout, look up the
original `custom` through bulk status before retrying. A duplicate-custom validation
error is not an idempotent replay response. Do not generate a new custom ID and buy again.

| Query | Parameters and result |
|---|---|
| `GET /v1/services/{service_uuid}/buys/{buy_uuid}` | `data` is one buy resource |
| `GET /v1/services/{service_uuid}/buys/status/many` | Repeat `id[]`; set `fieldType=buyId` or `fieldType=customId`; `data` is an array |
| `GET /v1/services/{service_uuid}/buys/history` | `page`, `limit` from 1 to 100, default 10; optional `filter[status]`, `filter[since]`, `filter[to]` |

History dates use `YYYY-MM-DD HH:MM:SS`. Encode query values, including brackets,
spaces, and trade URLs. Poll with bounded backoff. Missing bulk results do not prove
that an uncertain creation failed; reconcile before issuing another purchase.
Read resources use `id`, `item_id`, `steam_offer_id`, `deal_price`, and `custom_id`.
IPNs use different, camelCase field names.

### Buy statuses

| Value | Meaning |
|---|---|
| 0 | Initiated, keep waiting |
| 1 | Waiting for recipient acceptance |
| 2 | Success, but later reversal remains possible |
| 3 | Processing purchase, keep waiting |
| -1 | Expired |
| -2 | Cancelled |
| -3 | Internal error |
| -4 | Steam issues |
| -5 | Recipient not tradable |
| -6 | Recipient cancelled on Steam |
| -7 | Invalid recipient trade URL |
| -8 | Sender cancelled on Steam |
| -9 | Skin unavailable at the requested price |
| -10 | Skin unavailable |
| -11 | Too many failed recipient attempts |
| -12 | Recipient inventory private |
| -13 | Reverted by seller |
| -14 | Reverted by buyer |

Do not mark `0`, `1`, or `3` as delivered. Keep handling updates after `2`, particularly
`-13` and `-14`. Seller reversal can refund after success; buyer reversal must not be
assumed to refund. Reconcile wallet activity rather than inventing a refund endpoint
or crediting money merely because a status is negative.

## IPN verification and processing

The OpenAPI entries `/v1/notification/deposit` and `/v1/notification/buy-status`
describe inbound payloads, not API endpoints to call. SkinsMoney POSTs JSON to your
configured URLs. The signature is in the JSON body, not an HTTP header.

Both signatures use plain SHA-256, not HMAC and not a hash of the raw JSON body.
The service hash key is the final `|`-separated value.

### Deposit IPN

The flat payload's signed values are in this order:

```text
serviceId|minValue|tradedValue|steamId|transactionId|date|status|currency|ipnAttempt|isTest
```

Append `custom` if present, then `redirectUrl` if present, then the service hash key.
Do not add placeholders for absent optional fields. Exclude `signature` itself.
Require a valid signature even though the generated deposit schema omits it from
its `required` list. Never credit `isTest: 1` as real money.

For a valid notification durably accepted by your application, respond with HTTP 200
and the exact plain-text body `OK`. Do not return JSON `"OK"` or an HTML page.

### Buy IPN

The top-level signed fields are `requestId`, `action`, `date`, `attempt`, then the
recursively flattened values of `data` in received order. Expected action:
`buy_transaction:status_changed`.

The usual `data` order is:

```text
serviceId|buyId|custom|itemId|status|steamOfferId|dealPrice|createdAt|updatedAt
```

Include all additional received data fields when calculating the signature.
For seller reversal, `revertedAmount` can be present; server versions may also send
the compatibility field `reverted_amount`. Include both if received, but treat them
as aliases for one refund, not two refunds.

Preserve `null` as an empty string in the joined values. Preserve decimal strings
such as `"0.160"` exactly, including trailing zeros. Do not sort keys or reconstruct
only a known subset of fields. The final joined value is the service hash key.

For valid durably accepted notifications, return a successful 2xx response.
Using HTTP 200 with plain-text `OK` works for both IPN flows. The docs describe at
most 10 buy-IPN attempts with delays of 1 to 10 minutes; do not depend on exact timing.

### Language-independent algorithm

```text
decode JSON while preserving object insertion order and large identifiers
require a top-level signature string containing a 64-character hex digest
select the expected service's hash key from trusted local configuration
remove only the top-level signature field
visit all remaining scalar values in order, recursively for buy data
convert null to "", booleans using PHP string rules, other scalars to PHP-compatible text
append the service hash key
expected = lowercase_hex(SHA256(UTF8(join(values, "|"))))
compare expected to the received signature with a constant-time comparison
```

PHP string rules use `"1"` for true and `""` for false. Numeric JSON values need
PHP-compatible number-to-string conversion, not locale formatting or fixed decimals.
Test numeric edge cases against sender-generated fixtures before shipping a non-PHP
verifier. Preserve the decoded payload for verification before any business normalization.

Reject malformed, unsigned, or invalidly signed messages without changing balances.
Check the expected service, transaction association, action/status, currency and
amount policy after verification. The public contract specifies acknowledgements
for accepted messages, not a requirement to acknowledge forged ones.

Deduplicate business effects by transaction and state transition inside a database
transaction or equivalent atomic operation. Delivery IDs alone are insufficient:
buy retries can receive new `requestId` values, and attempt counters change signatures.
Do not deduplicate all events by buy ID alone either; that would suppress reversals.
Ignore stale transitions after reconciliation. Persist the event or durable work item
before acknowledging, then perform slow side effects asynchronously. Return a failure
if durable acceptance fails so delivery can be retried.

### Testing your IPN endpoint

Once the human has saved an IPN URL in the panel, check your handler without a real
transaction:

```http
POST /v1/services/{service_uuid}/test-ipn
{"type":"deposit"}
```

Use `"type":"buy"` for the buy IPN URL. SkinsMoney sends a correctly signed test IPN at
once and returns what your server answered: `delivered`, `httpStatus`, `responseBody`,
`error` (for example no URL saved, or the URL is not reachable) and `expected`.
`delivered` follows the real rules: HTTP 200 with the body `OK` for deposits, any 2xx
for buys. Fix the handler and repeat until `delivered` is `true`. A deposit test IPN
has `status: "test"` and `isTest: true`; a buy test IPN has `action: "test"`. Verify
the signature and acknowledge them, but never credit or deliver anything. Limit:
10 requests per minute.

## Wallet and currencies

- `GET /v1/currencies` returns currency codes, rates, symbols, and update timestamps.
  Query current supported currencies instead of hardcoding example exchange rates.
- `GET /v1/wallet/balance` returns `data.balance`.
- `GET /v1/wallet/history` uses `page` and `perPage`, default 15, range 1 to 30.
  Optional `filter[transaction_type]` accepts `deposit`, `buy`, `donate`, `custom`,
  `withdraw`, or `wallet_enrich_ext`. Amounts may be signed decimal strings.

Do not reuse buy history's `limit` parameter for wallet history.
Follow `pagination.links.next_page` until null when all results are needed. Only send
the Bearer token to the trusted API origin, even when following returned links.

## Documentation caveats

This guide was checked against the public OpenAPI and the SkinsMoney application
source on 2026-12-13. Source inspection clarifies behavior, but does not prove that
the inspected revision is deployed. Recheck the live docs when integrating.

- Buy creation lists both `itemId` and `itemName` as required in the generated schema;
  the field descriptions and request validation support alternatives. Send one.
- Some GET operations contain generated request bodies. Use their query parameters.
- Types such as `uuid`, `TradeURL`, and `char(2)` are documentation labels, not standard
  OpenAPI primitive types. Review generated clients instead of trusting them blindly.
- Some examples contradict their constraints, such as an inventory `appid` other than
  730. Follow constraints and operation descriptions, not random example values.
- Deposit read states and the deposit notification enum differ. Only explicit success
  should trigger crediting; retain unknown states for investigation.

Source checks covered `BuySkinRequest`, `BuyIpnService`, `ArrayHelper`,
`SendTransactionInstantPaymentNotification`, `ApiAuthMiddleware`, and the buy
`TransactionStatus` enum. Do not require access to the application repository to use
this skill. If a contract remains ambiguous, identify the uncertainty and request a
sanitized real payload or confirmation rather than inventing behavior.

## Integration checks

- [ ] Token and service hash key stay on the backend; the configured service is owned
      by the account and allows the requested flow.
- [ ] `GET /v1/services` returns the configured service with no `nextSteps` left for the
      flows the integration uses.
- [ ] Hosted deposits use returned URLs; whitelabel items retain their `i` prefix.
- [ ] Purchases send one item selector, preserve the USD price ceiling, and reconcile
      uncertain creation before any retry.
- [ ] Signature tests include an absent optional field, explicit null, decimal string
      `"0.160"`, tampered value, wrong key, and an added signed reversal field.
- [ ] A retry with a different request ID cannot duplicate a credit or delivery.
- [ ] Status `3` remains pending; `2` followed by `-13` or `-14` is handled.
- [ ] Test deposits never credit production funds; redirects never establish payment.
- [ ] IPN acknowledgements follow each flow's rules and happen after durable storage.
- [ ] `POST /v1/services/{service_uuid}/test-ipn` returns `delivered: true` for every
      IPN URL the integration uses.
- [ ] GET pagination, validation errors, unavailable skins, and price changes are covered.
