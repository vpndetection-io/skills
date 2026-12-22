---
name: block-vpn-signups
description: Adds a VPNDetection check to an app's sign-up, so accounts from VPNs, Tor nodes and privacy relays (and residential proxies and datacenters, with a paid key) are refused, using the official library for Next.js, Express, Better Auth, Django, Laravel or Rails. Use when someone wants to block VPN or proxy sign-ups, stop fake or duplicate accounts, or add an IP check to a registration form.
---

# Block VPN and proxy sign-ups

Check the address only where an account is created, never on every page, and let the sign-up through when the lookup fails: an outage of ours should not stop anyone registering.

1. Find the handler that creates the account (a form action, a `POST` route, an auth library's sign-up endpoint) and the framework, then add the matching block below. Read the key from `VPNDETECTION_API_KEY`. A free key, with no card, answers `is_vpn`, `is_tor` and `is_relay` on its organization's quota. Without a key the check still runs, but the VPN flag comes back on only some lookups, so suggest the free key. Past the quota the API refuses the lookup, and the library counts it as failed and lets the sign-up through until the quota resets, and the middleware logs it at error level.
2. Work out where the client's address comes from before trusting it. Behind a proxy or CDN the socket peer is the proxy, so set the framework's trusted-proxy option, or read the header the edge overwrites (`CF-Connecting-IP` on Cloudflare). Never take the left-most `X-Forwarded-For` an edge of yours doesn't overwrite: the caller wrote it.
3. With a paid key, offer to add residential proxies and datacenters (`is_resproxy` and `is_hosting`, `isResproxy` and `isHosting` in JavaScript and PHP). Neither a free key nor a lookup without a key answers them, so on the free plan they never match.
4. Tell the user what now happens to a refused sign-up, and that the default refuses with a `403`, which they may prefer to replace with a message on the form or a flag for review.

## Next.js

`npm install vpndetection-next`, then run the proxy on the sign-up page alone (`proxy.ts` on Next 16, `middleware.ts` exporting `middleware` on 15), and refuse in the server action:

```ts
// proxy.ts
import { createProxy, xffIpSelector } from 'vpndetection-next';

export const proxy = createProxy({
    apiKey: process.env.VPNDETECTION_API_KEY,
    // The right-most X-Forwarded-For entry, the address the one proxy in front of you saw (Vercel, or nginx with
    // $proxy_add_x_forwarded_for). The left-most is whatever the caller sent. On Cloudflare:
    // headerIpSelector('CF-Connecting-IP').
    ipSelector: xffIpSelector({ depth: 1 }),
    // The form posts to the page, so a page view costs no lookup.
    skip: (request) => request.method !== 'POST',
});
export const config = { matcher: ['/signup'] };
```

```ts
// in the sign-up server action
import { headers } from 'next/headers';
import { readLookup } from 'vpndetection-next';

const lookup = readLookup(await headers());
if (lookup?.error) console.warn('vpndetection unavailable:', lookup.error);
// `result` is the answer as the API serves it, in snake_case.
if (lookup?.isVpn || lookup?.result?.is_tor || lookup?.result?.is_relay) {
    return { error: 'Please turn off your VPN or proxy to create an account.' };
}
```

## Express

`npm install vpndetection-express`, and put it on the sign-up route alone:

```js
import { vpndetection } from 'vpndetection-express';

app.set('trust proxy', 'loopback'); // the proxy in front of you, if any
app.post('/signup', vpndetection({
    apiKey: process.env.VPNDETECTION_API_KEY,
    blockCondition: [{ isVpn: true }, { isTor: true }, { isRelay: true }],
}), signup);
```

## Better Auth

`npm install vpndetection-better-auth`, and add its plugin, which checks each sign-up:

```ts
import { betterAuth } from 'better-auth';
import { vpndetection } from 'vpndetection-better-auth';

export const auth = betterAuth({
    advanced: {
        // The one header your own edge writes: x-real-ip from an nginx you run, cf-connecting-ip on Cloudflare.
        ipAddress: { ipAddressHeaders: ['x-real-ip'] },
    },
    plugins: [
        vpndetection({
            apiKey: process.env.VPNDETECTION_API_KEY,
            blockCondition: [{ isVpn: true }, { isTor: true }, { isRelay: true }],
            message: 'Please turn off your VPN or proxy to create an account.',
        }),
    ],
});
```

Name only a header the edge overwrites, never one a caller could send past it. With no `ipAddressHeaders`, Better Auth reads `X-Forwarded-For`, and the plugin checks its right-most entry. A lookup waits at most 2.5 seconds, isn't retried, and a failed one is logged through Better Auth's logger.

## Django

`pip install vpndetection-django`, add `"vpndetection_django.VPNDetectionMiddleware"` to `MIDDLEWARE`, skip every path but the sign-up's, and decorate the sign-up view:

```python
# settings.py
VPNDETECTION = {
    "api_key": os.environ.get("VPNDETECTION_API_KEY"),
    "skip": lambda request: not request.path.startswith("/signup"),
}
```

```python
from vpndetection_django import block_if


@block_if([{"is_vpn": True}, {"is_tor": True}, {"is_relay": True}])
def signup(request): ...
```

## Laravel

`composer require vpndetection/laravel`, `php artisan vendor:publish --tag=vpndetection-config`, set `VPNDETECTION_API_KEY` in `.env`, and in `config/vpndetection.php`:

```php
'block_condition' => [['isVpn' => true], ['isTor' => true], ['isRelay' => true]],
```

Then put the middleware on the registration route alone, not in `bootstrap/app.php`, where it would apply the condition to every page:

```php
Route::post('register', [RegisteredUserController::class, 'store'])
    ->middleware(\VPNDetection\Laravel\VPNDetectionMiddleware::class);
```

## Rails

`bundle add vpndetection-rails`, configure it with no `block_condition` and a `skip` for every path but the sign-up's, and refuse in the registrations controller:

```ruby
# config/application.rb
config.vpndetection = {
  api_key: ENV["VPNDETECTION_API_KEY"],
  # Rails routes //signup to the same action, so squeeze the slashes before comparing.
  skip: ->(request) { !request.path.squeeze("/").start_with?("/signup") },
}
```

```ruby
# config/initializers/forwarded_headers.rb
# Rack 3 reads Forwarded before X-Forwarded-For, and a proxy that writes only X-Forwarded-For (nginx) passes a
# caller's own Forwarded through. Drop this if your proxy writes Forwarded.
Rack::Request.forwarded_priority = [:x_forwarded]
```

```ruby
before_action :refuse_vpn, only: :create

def refuse_vpn
  lookup = VPNDetection::Rails.lookup(request)
  Rails.logger.warn("vpndetection unavailable: #{lookup.error}") if lookup&.error
  result = lookup&.result
  return unless result&.vpn? || result&.tor? || result&.relay?

  render json: { error: "Please turn off your VPN or proxy to create an account." }, status: :forbidden
end
```

## What it doesn't do

It judges the address, not the person: a VPN user may be honest, and a fraudster on a home connection passes. It doesn't stop disposable email addresses or bots that sign up from clean addresses.
