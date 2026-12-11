# Arkvon Tracking Script v2.2

Lightweight JavaScript snippet merchants embed on their websites to capture affiliate attribution and lead events.

## Setup

```html
<script data-arkvon="YOUR_CAMPAIGN_SLUG" src="https://cdn.jsdelivr.net/gh/Arkvon/arkvon-script@latest/index.js" async></script>
```

If your own code calls `arkvon('signup', …)` (React and other single-page apps, see below), also add this line **before** the script tag:

```html
<script>window.arkvon=window.arkvon||function(c,d){(window.arkvon.queue=window.arkvon.queue||[]).push({command:c,data:d})};</script>
```

The script loads `async`, so your code can run before it arrives. Until then `arkvon` doesn't exist: a call to it throws a `ReferenceError` in your handler, and a call behind a `typeof` check is skipped, so the signup is lost. The line makes `arkvon` a function from the start that queues each call, and the script sends the queue once it has started (see Command Queue).

Enable debug logging during development (add **before** the script tag):

```html
<script>window.ARKVON_DEBUG = true;</script>
```

## How It Works

1. Script loads, reads campaign slug from `data-arkvon` attribute.
2. Determines root cookie domain for cross-subdomain support.
3. If a "Test your setup" is open in this browser (`?arkvon_test=<id>`, or its cookie), reports this page to Arkvon and stores the test referral (see Test Your Setup).
4. Checks URL for `?ref=AFFILIATE_CODE&click_id=CLICK_SLUG&trk=TOKEN` (set by the click redirect).
5. Stores attribution (`arkvon_referral` + `arkvon_data` cookies, 30 days). A stored referral is only replaced by an affiliate link click whose `trk` the backend confirms (see Cross-Domain Tracking). `arkvon_data` includes `clickId`, `trk` (cross-domain token), `landingPage`, `referrerUrl`.
6. On subsequent page loads, loads attribution from cookies if URL params are absent.
7. Sets up auto form tracking for forms opted in via `data-arkvon-track-form`, `[data-arkvon-submit]`, or the legacy `#submit-btn` ID.
8. Sends any signups queued before it was ready (by the pre-load line, or while it was starting up), then replaces the queueing function with the live one.
9. Adds the referral to Stripe Pricing Tables, Buy Buttons and buy.stripe.com Payment Links, and to Dodo Payments payment links, on the page, now and as they're added (see Stripe No-Code Checkouts and Dodo Payments Payment Links).
10. Dispatches `arkvonReady` and `arkvonScriptLoaded` events.

## Referral Parameters Detected

`ref` (primary), `arkvon`, `aff`, then `via` and `atp`, in that order.

`via` (Rewardful, Affonso) and `atp` (Affonso) are there for programs the Arkvon team moved from those tools: the affiliates keep their codes, so the links they shared before the move (`?via=sam`) still store `sam`. Tolt's default is already `ref`. Like a bare `?ref=`, these links don't go through Arkvon's click redirect, so they record no click and carry no `trk`: they count only when nothing is stored yet, and a sale is credited to the code. Only the query string is read, not `#via=`.

The `click_id` and `trk` (signed cross-domain tracking token) parameters are also captured and stored alongside the referral code.

## Cookies

| Cookie | Purpose | Duration | Format |
|--------|---------|----------|--------|
| `arkvon_referral` | Affiliate referral code | 30 days | Plain string |
| `arkvon_data` | `{ clickId, trk, landingPage, referrerUrl, createdAt }` | 30 days | JSON |
| `arkvon_test` | The open test's id, while "Test your setup" runs in this browser | Until the test ends (30 min) | Plain string |

A test referral is stored in `arkvon_referral` / `arkvon_data` like a real one, but only until its test ends.

> **Safari and iPhone.** Safari (every browser on iPhone) keeps a cookie written by a page's script for 7 days from when it was last written, whatever its expiry. The script writes the stored referral again on every visit, never past 30 days from the click (`createdAt`), so a visitor who comes back within a week stays credited for the whole window. A one-time visitor who pays more than 7 days later reaches checkout with no referral; Arkvon then credits the payment from their tracked signup with the same email, so tracking signups matters (see Tracking Events).

Cookie options: `path=/`, `samesite=lax`, `secure` on HTTPS, and `domain` set to the widest domain the browser accepts, so the referral is shared across subdomains (`www.merchant.com` and `app.merchant.com`).

> **How the domain is chosen.** On each page load the script writes a short-lived test cookie on `merchant.com`, then on each longer domain down to the full host, and uses the first one the browser keeps. Browsers refuse public suffixes (`.com`, `.co.uk`, `.com.ng`) and shared hosts (`.vercel.app`, `.myshopify.com`, `.github.io`), so on `shop.vercel.app` the cookies stay on `shop.vercel.app` and other sites on `vercel.app` can't read them. Localhost, `*.local` and IP addresses get host-only cookies (no `Domain` attribute).

## API Endpoint

| Endpoint | Trigger | Transport |
|----------|---------|-----------|
| `POST /track/signup` | `arkvon('signup', { email })` or auto form submit | `fetch` with `mode: "no-cors"`, `URLSearchParams` body |
| `GET /track/verify-trk` | A new affiliate link while a referral is stored | `fetch` GET, CORS `*` |
| `GET /track/test` | Every page load while a test is open | `fetch` GET, CORS `*` |

### Signup Payload

| Field | Source |
|-------|--------|
| `email` | From form or manual call |
| `firstName` | Optional, from form or manual call |
| `lastName` | Optional, from form or manual call |
| `referralCode` | `arkvon_referral` cookie |
| `campaignSlug` | `data-arkvon` attribute |
| `clickId` | `arkvon_data.clickId` cookie |
| `trk` | `arkvon_data.trk` cookie (signed cross-domain token) |

### Why `no-cors`?

The script runs on third-party merchant websites. JSON + custom headers trigger CORS preflight which the Arkvon API would need to whitelist per merchant domain. Using `URLSearchParams` with `mode: "no-cors"` avoids preflight entirely — the request fires reliably from any origin.

The tradeoff: the response is opaque (script can't read the server's reply). This is acceptable for fire-and-forget analytics.

## Tracking Events

```javascript
// Track signup (only active command currently). With the pre-load line from
// Setup this works at any time: before the script is ready it's queued.
arkvon('signup', {
  email: 'user@example.com',
  firstName: 'John',
  lastName: 'Doe'
});

// Shorthand: only exists once the script is ready (after `arkvonReady`).
arkvon.signup('user@example.com', { firstName: 'John' });
```

Don't wait for `arkvonReady` or `arkvonScriptLoaded` when someone signs up: each fires once, when the script starts, so a listener added after that never runs and the signup is lost. Use the pre-load line instead.

### Compatibility commands (no-op, won't break existing integrations)

```javascript
arkvon('custom', { event_name: 'video_watched' });
arkvon('conversion', { value: 99.99 });
arkvon.track('button_click', { button_name: 'cta' });
arkvon.conversion(49.99, 'subscription');
```

These return `{ recorded: false, reason: "unsupported_command" }` and log a debug message. They exist so merchants with older integration code won't get runtime errors.

## Auto Form Tracking

A form is automatically tracked on submit if it matches **any** of the following opt-ins:

| Opt-in | Where to put it | Recommended for |
|--------|------------------|------------------|
| `data-arkvon-track-form` attribute | The `<form>` element | New integrations, React/Next.js, anywhere you control the form markup |
| `data-arkvon-submit` attribute | Any descendant element (typically the submit button) | Component libraries (shadcn/ui, MUI, etc.) where you don't want to touch the `<form>` element |
| `id="submit-btn"` | The submit button | Legacy / existing integrations — kept working forever |

```html
<!-- Option 1: data-arkvon-track-form on the form -->
<form data-arkvon-track-form>
  <input type="email" name="email" />
  <button type="submit">Sign Up</button>
</form>

<!-- Option 2: data-arkvon-submit on the button -->
<form>
  <input type="email" name="email" />
  <button type="submit" data-arkvon-submit>Sign Up</button>
</form>

<!-- Option 3: legacy #submit-btn ID -->
<form>
  <input type="email" name="email" />
  <button type="submit" id="submit-btn">Sign Up</button>
</form>
```

Email is found by checking `name` attributes: `email`, `user_email`, `customer_email`, `signup_email`, or fallback `input[type="email"]`.

The script starts listening for submits when it has loaded, so a tracked form submitted before then isn't seen; the pre-load line doesn't change that. It only matters for a form submitted in the first moments after the page opens.

### React / SPA forms — call `arkvon('signup', …)` explicitly

The auto-tracker listens for native browser `submit` events. Most React form libraries (React Hook Form, Formik, plain `onSubmit` handlers that call `e.preventDefault()`) **suppress that event** as soon as validation passes — the auto-tracker never sees it.

For SPAs and any form where you call `preventDefault()`, fire the signup event yourself after your own submit handler resolves successfully:

```jsx
const onSubmit = async (values) => {
  const res = await fetch("/api/signup", { method: "POST", body: JSON.stringify(values) });
  if (!res.ok) return;

  // Fire-and-forget — the script handles cookies, retries, no-cors transport.
  // With the pre-load line (Setup), window.arkvon is a function from the start,
  // so a signup before the script has loaded is queued, not skipped.
  if (typeof window !== "undefined" && typeof window.arkvon === "function") {
    window.arkvon("signup", {
      email: values.email,
      firstName: values.firstName,
      lastName: values.lastName,
    });
  }
};
```

With the pre-load line from Setup, calling `arkvon('signup', …)` before the script has loaded is safe: the call is queued and sent once the script starts. Without it, the check above skips the call and the signup is lost.

## Stripe No-Code Checkouts

Stripe Pricing Tables, Buy Buttons and Payment Links can't carry metadata. Stripe copies their `client-reference-id` (a Payment Link's `client_reference_id` parameter) onto the Checkout Session, where Arkvon reads it. When a referral is stored, the script adds it for the merchant:

- `<stripe-pricing-table>` and `<stripe-buy-button>`: sets `client-reference-id`. An element Stripe has already rendered is replaced by a copy carrying the attribute, so it renders again with it.
- Links to `buy.stripe.com`: adds `client_reference_id` to the URL, on load, for links added later (a `MutationObserver`), and on click.
- Never replaces a value the merchant set (it can be their own user id).
- Skips codes Stripe would silently drop (anything but letters, digits, `-` and `_`).

Payment Links on a merchant's own domain aren't recognised: add `client_reference_id` to those yourself.

## Dodo Payments Payment Links

Dodo copies a payment link's `metadata_<key>` query parameters onto the payment and its subscription, where Arkvon reads `affiliateCode` and `arkvon_trk` (the same keys as Stripe metadata). When a referral is stored, the script adds both to links on the page:

- Links to `checkout.dodopayments.com/buy/…`, and `test.checkout.dodopayments.com/buy/…` in test mode: adds `metadata_affiliateCode` and, when one is stored, `metadata_arkvon_trk`. On load, for links added later (a `MutationObserver`), and on click.
- Checkout session URLs (`/session/…`) are left alone: the merchant's server sets their metadata (see Cross-Domain Tracking).
- Never replaces a `metadata_affiliateCode` the merchant set.
- Renewals need nothing: Arkvon credits them to whoever was credited for the subscription's first payment.

A visitor can edit the link's `metadata_affiliateCode`; the signed `metadata_arkvon_trk` decides who is credited, as with Stripe metadata.

## Test Your Setup

"Test your setup" on Arkvon → Integrations opens the merchant's site with `?arkvon_test=<id>` (a one-time id, valid 30 minutes). While it runs in that browser:

1. The script keeps the id in the `arkvon_test` cookie (reading it back is the cookie check), and on every page calls `GET /track/test?id&slug&page&cookie`: its `data-arkvon` value, the page's origin and path (no query), and whether the cookie saved.
2. For an open test with this campaign's slug, Arkvon answers with a test referral (`arkvon_test_…` and a `trk` signed for it that expires with the test). The script stores it in place of any stored referral, until the test ends, so the merchant's own checkout and signup code send it like a real one.
3. A wrong slug gets no referral; the script warns in the console with the expected ID.
4. Arkvon then looks for the test referral on the merchant's Stripe account and in signups.

Test referrals never earn: Arkvon ignores them for clicks, leads and sales. Only an open test's unguessable id hands one out, and `verify-trk` refuses test tokens, so a link can't use one to replace a real affiliate's referral.

## Utility Helpers

```javascript
arkvonUtils.isReferralUser()    // boolean
arkvonUtils.getReferralData()   // { referralCode, clickId, landingPage, ... } | null
arkvonUtils.clearTracking()     // deletes cookies (referral, data, test) + window globals
```

## Global Variables

| Variable | Type | Description |
|----------|------|-------------|
| `window.arkvon` | Function | Main command function. Until the script is ready, a function that queues `arkvon('signup', …)` calls (the pre-load line's, or the script's own while it starts) |
| `window.arkvon.signup` | Function | Signup shorthand, once the script is ready |
| `window.arkvon.track` | Function | Custom event (no-op) |
| `window.arkvon.conversion` | Function | Conversion (no-op) |
| `window.arkvon_referral` | String/null | Current referral code |
| `window.arkvon_data` | Object/null | Attribution data |
| `window.arkvonUtils` | Object | Utility helpers |

## Events Dispatched

| Event | When | Notes |
|-------|------|-------|
| `arkvonReady` | Init complete | `CustomEvent` with `{ detail: { campaignSlug } }` |
| `arkvonScriptLoaded` | Init complete | Legacy compat, plain `Event` |

## Command Queue

`arkvon('signup', …)` calls made before the script is ready are queued and sent, in order, once it has started:

- **Before the script file has loaded:** queued only with the pre-load line from Setup. Without it, `arkvon` doesn't exist yet: a direct call throws a `ReferenceError`, and a call behind a `typeof` check is skipped. Either way the signup is lost.
- **While the script is starting up** (for example while it checks a new link's `trk` with the backend): queued by the script itself.
- **After `arkvonReady`:** sent straight away.

Only the `arkvon('signup', …)` form is queued: `arkvon.signup(…)`, `arkvon.track(…)` and `arkvon.conversion(…)` exist only once the script is ready.

```javascript
// Pre-load line in place, script not loaded yet: queued, sent once it starts.
arkvon('signup', { email: 'early@example.com' });

// After the script is ready: sent straight away.
arkvon('signup', { email: 'later@example.com' });
```

## Cross-Domain Tracking

When a visitor clicks an affiliate link, the backend generates a signed `trk` token (HMAC-SHA256, 30-day expiry) and appends it to the redirect URL. The script reads and stores this token in cookies.

**Why it matters:** Cookies are domain-scoped. If the visitor lands on `merchant.com` but pays on `checkout.partner.com`, the `arkvon_referral` cookie is inaccessible. The `trk` token is a self-contained, tamper-proof proof of attribution that works across any domain.

**For payment attribution**, send `window.arkvon_referral` and `window.arkvon_data?.trk` to your server with the checkout request:

```javascript
await fetch('/api/checkout', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    priceId,
    referral: window.arkvon_referral || null,
    trk: window.arkvon_data?.trk || null,
  }),
});
```

On the server, put them in the metadata of what you create in Stripe (or of a Dodo Payments checkout session), as `affiliateCode` and `arkvon_trk`:

```javascript
// Only set keys that have a value.
const metadata = {};
if (referral) metadata.affiliateCode = referral;
if (trk) metadata.arkvon_trk = trk;

// Stripe Checkout, one-off or subscription.
await stripe.checkout.sessions.create({ mode: 'subscription', line_items, metadata /* , ... */ });

// A subscription created directly (Payment Element, Elements, your own billing page).
// Set it when you create the subscription: Stripe copies it onto the first invoice then.
await stripe.subscriptions.create({ customer, items, metadata /* , ... */ });

// A one-off PaymentIntent.
await stripe.paymentIntents.create({ amount, currency, metadata /* , ... */ });
```

Renewals are credited to whoever was credited for the subscription's first payment, so invoices and renewals need no metadata. The backend checks the `trk` token and credits the right affiliate, even without cookies.

**How the sale's affiliate is decided:**
- **`arkvon_trk` is valid:** its affiliate is credited, even if `affiliateCode` says otherwise. The plain code comes from a cookie or URL anyone can edit; the token is signed by Arkvon.
- **`arkvon_trk` isn't signed by Arkvon:** nobody is credited, since it was forged or edited.
- **`arkvon_trk` has expired:** `affiliateCode` is credited only if it names the same affiliate.
- **No `arkvon_trk`:** `affiliateCode` is used. For Checkout, then `client_reference_id`, then a custom field `affiliate_code`.

**What the script stores:** once a referral is stored, only a confirmed affiliate link click replaces it. That means a `trk` the backend (`GET /track/verify-trk?trk=&slug=`) confirms Arkvon signed, for that affiliate and this campaign or another campaign of the same merchant (`sameMerchant`): one tag serves all of a merchant's campaigns. A bare `?ref=` (or a made-up `&trk=`) only counts when nothing is stored yet.

## Security

- No sensitive data tracked (no payment info, no passwords)
- Cookies: `SameSite=Lax`, `Secure` on HTTPS, domain-scoped
- No `eval()` or dynamic code execution
- Debug logging gated behind `window.ARKVON_DEBUG`
- `no-cors` transport avoids exposing server responses to client
- `trk` token: HMAC-SHA256-signed server-side, timing-safe verification, 30-day expiry
