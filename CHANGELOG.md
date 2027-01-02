# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 1.1.8 - 2027-01-02

### Fixes

- block-vpn-signups: in Django and Rails, the log line for a refused sign-up escapes the request's path, so a line break in a path can't forge a log line ([`70a52cf`](https://github.com/vpndetection-io/skills/commit/70a52cf370fb01dac667a639ab3006db2eff31ef))

## 1.1.7 - 2027-01-01

### Fixes

- block-vpn-signups: in Django and Rails, refuse a sign-up that no lookup was made for, on a path that `skip` leaves out. It used to get in. If your app posts a sign-up to another path, such as `/signups`, name it in `skip` ([`7c6929c`](https://github.com/vpndetection-io/skills/commit/7c6929cd3850a17640ad62b72508ac75b019e717), [`a126d02`](https://github.com/vpndetection-io/skills/commit/a126d02d201e10a369655b5a7e450e851ab291ce))
- block-vpn-signups: in Django and Rails, `/signup-newsletter` and `/blog/signup/preview` cost no lookup ([`7c6929c`](https://github.com/vpndetection-io/skills/commit/7c6929cd3850a17640ad62b72508ac75b019e717))
- block-vpn-signups: on Next.js, say how to keep the paths of a proxy the app already has ([`7c6929c`](https://github.com/vpndetection-io/skills/commit/7c6929cd3850a17640ad62b72508ac75b019e717))

## 1.1.6 - 2026-12-31

### Fixes

- block-vpn-signups: on Next.js, check a sign-up on every page and refuse one that no lookup was made for. On a page that `matcher` didn't name, a visitor on a VPN could write the answer themselves. If you added the check with an earlier version, run the skill again ([`8d4d9f2`](https://github.com/vpndetection-io/skills/commit/8d4d9f2f0efadff6758b075b56d51ab89cfb39b4))
- block-vpn-signups: on Next.js, say how to add the check to a proxy the app already has, and to a form that posts to a Route Handler ([`8d4d9f2`](https://github.com/vpndetection-io/skills/commit/8d4d9f2f0efadff6758b075b56d51ab89cfb39b4))
- block-vpn-signups: in Django and Rails, check a sign-up under other paths, such as `/en/signup` and `/accounts/signup`. Those were let through with no lookup ([`8d4d9f2`](https://github.com/vpndetection-io/skills/commit/8d4d9f2f0efadff6758b075b56d51ab89cfb39b4))
- block-vpn-signups: a Rails app on Rack 2 starts again ([`8d4d9f2`](https://github.com/vpndetection-io/skills/commit/8d4d9f2f0efadff6758b075b56d51ab89cfb39b4))
- block-vpn-signups: say what to trust behind a load balancer in Express, and which other Better Auth sign-ups make accounts ([`8d4d9f2`](https://github.com/vpndetection-io/skills/commit/8d4d9f2f0efadff6758b075b56d51ab89cfb39b4))

## 1.1.5 - 2026-12-30

### Fixes

- block-vpn-signups: list every page that has the sign-up form in the Next.js `matcher`. On one it left out, a visitor could write the answer themselves ([`3344529`](https://github.com/vpndetection-io/skills/commit/334452928e269b27d20131b1202ee4eb5d1f94e8))
- README: say what to check in a Next.js app that the skill set up before this release ([`0934c4b`](https://github.com/vpndetection-io/skills/commit/0934c4b6f9fff56fd4161a62b21928ca853bba73))

## 1.1.4 - 2026-12-23

### Fixes

- integrate-vpndetection: read the packages' pages where they are now ([`1e84665`](https://github.com/vpndetection-io/skills/commit/1e846650066a5e32fc22512c648d307e44b4e5f6))

## 1.1.3 - 2026-12-23

### Fixes

- integrate-vpndetection: ask before refusing anybody, and let relays through ([`1c1c485`](https://github.com/vpndetection-io/skills/commit/1c1c4854b7a711947c79accd171b62c41ba153f3))
- block-vpn-signups: let privacy relays through ([`e32c68c`](https://github.com/vpndetection-io/skills/commit/e32c68c9554d78454f2dbb4dabd65d3569afd215))

## 1.1.2 - 2026-12-22

### Fixes

- Say "Tor node" where the skills said "Tor exit" ([`b52b31e`](https://github.com/vpndetection-io/skills/commit/b52b31ee71132079ab3ceb2990732e22c7a05bc2))

## 1.1.1 - 2026-12-20

### Fixes

- block-vpn-signups: close three ways a sign-up got past the check ([`7c62b5c`](https://github.com/vpndetection-io/skills/commit/7c62b5c5c6757f7c318ad825e795596f61f3db32))

## 1.1.0 - 2026-12-07

### Features

- Add integrate-vpndetection ([`fba9aa0`](https://github.com/vpndetection-io/skills/commit/fba9aa0e0a8e504f7bebb25c9b5638a55f629035))

## 1.0.2 - 2026-12-04

### Fixes

- block-vpn-signups: a free key's quota, and the VPN flag without one ([`562851e`](https://github.com/vpndetection-io/skills/commit/562851eb6741172809c87795dbcf1a379c353f2e))

## 1.0.1 - 2026-12-02

### Fixes

- block-vpn-signups: past the day's allowance, the sign-up goes through ([`38dd92a`](https://github.com/vpndetection-io/skills/commit/38dd92a27fa474b7e5a727a0475bacd6e8eb3c37))
- block-vpn-signups: a free key's first lookups each day answer proxies and hosting ([`8019c58`](https://github.com/vpndetection-io/skills/commit/8019c58692b9c6ac872781c62335eadba513734c))
- block-vpn-signups: without a key, is_vpn comes up to a daily allowance ([`70c488e`](https://github.com/vpndetection-io/skills/commit/70c488efb7625313148fc3d174762aaeb05d69e0))

## 1.0.0 - 2026-11-23

### Features

- Add block-vpn-signups ([`88340a7`](https://github.com/vpndetection-io/skills/commit/88340a769793faef615cf147d4218cec8415c840))
