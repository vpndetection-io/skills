# [<img src="https://s3.vpndetection.io/vpndetection-public/brand/mark.svg" alt="VPNDetection" height="28"/>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=skills) VPNDetection Skills

[![license](https://img.shields.io/github/license/vpndetection-io/skills)](LICENSE)

Skills that teach Claude Code, Codex, Cursor and other agents to add [VPNDetection](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=skills) to an app: the right package, the right route, no key in code. They're plain text in the [Agent Skills](https://agentskills.io) format, so any agent that reads it can use them.

## Getting Started

```bash
npx skills add vpndetection-io/skills
```

The installer asks which agents to give them to. Then open your project and say what you want in your own words:

```text
Refuse sign-ups that come over a VPN or Tor. Ask me before you refuse anybody else.
```

The agent looks for the route that creates the account, installs our package for your framework and writes the check. In an Express app it comes to about this:

```js
import { vpndetection } from 'vpndetection-express';

app.set('trust proxy', 'loopback'); // the proxy in front of you, if any

const lookUpVisitor = vpndetection({ apiKey: process.env.VPNDETECTION_API_KEY });

function refuseVpn(req, res, next) {
    const result = req.vpndetection?.result; // missing when the lookup failed
    if (!result) {
        console.error('sign-up let through unchecked:', req.vpndetection?.error?.message);
    } else if (!result.isRelay && (result.isTor || result.isVpn)) {
        return res.status(403).json({ error: 'Please turn off your VPN or proxy to create an account.' });
    }
    next();
}

app.post('/signup', lookUpVisitor, refuseVpn, signup);
```

And it should show you what happens to four visitors before it calls itself done:

| Who signs up | Result |
| --- | --- |
| `185.220.101.1`, a Tor node | refused, with that sentence |
| `172.224.236.25`, somebody on iCloud Private Relay | gets an account |
| `130.237.28.40`, a university in Stockholm | gets an account |
| the Tor node again, with a wrong key in place of yours | gets an account, and the log says why |

The last one is there because a lookup can fail, and an outage of ours shouldn't close your sign-up form.

The agent will want a key. [Make a free one](https://app.vpndetection.io/auth/signup?utm_source=readme&utm_medium=referral&utm_campaign=skills), with no card, and put it in `.env` as `VPNDETECTION_API_KEY` yourself if you don't want it in the conversation.

## Two skills

- `block-vpn-signups`: does the above in Next.js, Express, Better Auth, Django, Laravel or Rails, with code of its own for each. On a paid plan it offers to refuse residential proxies and servers as well, and spares phone networks, where thousands of people share an address.
- `integrate-vpndetection`: takes any other framework, language or moment, a login or a payment for instance. It asks what a VPN, a proxy and Tor should mean on each route. If you don't answer, it refuses nobody and only records what it saw. It works from [a page we keep for agents](https://docs.vpndetection.io/get-started/agent-instructions?utm_source=readme&utm_medium=referral&utm_campaign=skills), so it doesn't depend on what the model remembers of us.

Your agent picks one by what you ask for. To be sure, name it: "use block-vpn-signups".

## What you still have to decide

**Whether to refuse at all.** The first skill does it because you asked. Someone on a hotel's Wi-Fi with a VPN on is turned away along with the person opening a tenth trial, so consider an email code in place of the refusal, which the honest visitor will type in. The skill has your agent offer you that. [What we'd do at a sign-up form](https://docs.vpndetection.io/guides/signup-screening?utm_source=readme&utm_medium=referral&utm_campaign=skills) has the reasons.

**What stands in front of your app.** An agent can't see your nginx or your CDN. With the wrong setting your app looks up its own proxy, finds nothing wrong with it and lets everyone in. Tell it what is there, and read [the lines that go wrong](https://docs.vpndetection.io/get-started/ai-agent?utm_source=readme&utm_medium=referral&utm_campaign=skills#five-lines-to-look-for-in-its-diff) in its diff before you merge.

## Update them

```bash
npx skills update
```

**If you installed `block-vpn-signups` before 1.1.3**, the code it wrote refuses everybody on iCloud Private Relay, and whole offices whose traffic leaves through a company gateway. The new version lets them through, but it can't change code that's already in your app. Update, then ask your agent to "bring the sign-up check in line with block-vpn-signups".

**If it set up a Next.js app before 1.1.6**, a VPN can sign up unchecked on any path that `matcher` in `proxy.ts` (`middleware.ts` on Next 15) doesn't name, `/de/signup` say: a visitor can send the lookup's answer along themselves. The new version runs on every page, and refuses a sign-up that no lookup was made for. **In Django and Rails**, look at `skip`, which went by paths that start with `/signup`. Update and ask your agent the same.

**If it set up a Django or Rails app before 1.1.7**, a sign-up on a path that `skip` leaves out gets in unchecked, with no more than a line in the log. The new version refuses it. Update and ask your agent the same.

**If it set up a Django or Rails app with 1.1.7**, the line it logs for a refused sign-up writes the request's path as it came, so a path with a line break in it could forge a second log line. Update and ask your agent the same.

`npx skills remove block-vpn-signups` takes one off again. Without npm, copy a folder from [`skills/`](skills) to where your agent looks for them, `.claude/skills` for Claude Code or `.agents/skills` for Codex.

## What leaves your machine

Nothing from the skills themselves, which run no code. Your agent's maker sees what your agent reads, as always. Once the check is in your app, it sends us the addresses it looks up, with your key, and [our privacy policy](https://vpndetection.io/privacy?utm_source=readme&utm_medium=referral&utm_campaign=skills) says what becomes of them. The `skills` installer is a tool of [skills.sh](https://skills.sh), and counts installs unless you set `DISABLE_TELEMETRY=1`.

These two write code. To have an assistant look up an address for you, connect [our MCP server](https://docs.vpndetection.io/integrations/mcp?utm_source=readme&utm_medium=referral&utm_campaign=skills). If something is wrong, write to support@vpndetection.io.

## Other Libraries

There are official VPNDetection client libraries available for many languages including PHP, Python, Go, Java, Ruby, and many popular frameworks such as Django, Rails, and Laravel. See our GitHub at https://github.com/vpndetection-io for more.

## About VPNDetection

VPN Detection API: Accurate anonymity detection identifying VPNs, residential proxies, hosting servers, Tor nodes, CDNs, relays and more.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.vpndetection.io/vpndetection-public/brand/logo-dark.svg"><img src="https://s3.vpndetection.io/vpndetection-public/brand/logo.svg" alt="VPNDetection" height="40"/></picture>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=skills)

## License

This project is licensed under the [MIT License](LICENSE).
