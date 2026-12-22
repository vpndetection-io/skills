# [<img src="https://s3.vpndetection.io/vpndetection-public/brand/mark.svg" alt="VPNDetection" height="28"/>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=skills) VPNDetection Skills

[![license](https://img.shields.io/github/license/vpndetection-io/skills)](LICENSE)

The official [VPNDetection](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=skills) skills for coding agents: Claude Code, Codex, Cursor, Gemini CLI and the rest that read [Agent Skills](https://agentskills.io).

## Getting Started

```console
npx skills add vpndetection-io/skills
```

The [skills](https://skills.sh) CLI asks which agents to install them into, and copies each skill into that agent's skills folder. The skills are plain Markdown and run nothing themselves.

## What's in it

- `integrate-vpndetection`: adds VPNDetection to any app end to end, following our instructions for coding agents: the official middleware or SDK for its stack, the key read from the environment, the check where sign-ups, logins or payments happen, and a test with a Tor node.
- `block-vpn-signups`: adds a sign-up check to a Next.js, Express, Better Auth, Django, Laravel or Rails app, refusing accounts from VPNs, Tor nodes and privacy relays (and residential proxies and datacenters, with a paid key) through our official libraries. It fails open, so an outage of ours never stops a sign-up.

## What it sends

Nothing, until your agent writes code that calls the VPNDetection API, and your app then sends that API the addresses it checks, with the key you give it. Our privacy policy is at [vpndetection.io/privacy](https://vpndetection.io/privacy?utm_source=readme&utm_medium=referral&utm_campaign=skills), and questions go to support@vpndetection.io.

## Other Libraries

There are official VPNDetection client libraries available for many languages including PHP, Python, Go, Java, and Ruby. See our GitHub at https://github.com/vpndetection-io for more.

## About VPNDetection

VPN Detection API: Accurate anonymity detection identifying VPNs, residential proxies, hosting servers, Tor nodes, CDNs, relays and more.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.vpndetection.io/vpndetection-public/brand/logo-dark.svg"><img src="https://s3.vpndetection.io/vpndetection-public/brand/logo.svg" alt="VPNDetection" height="40"/></picture>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=skills)

## License

This project is licensed under the [MIT License](LICENSE).
