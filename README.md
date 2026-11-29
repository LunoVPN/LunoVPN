<div align="center">

<img src="assets/hero-banner.svg" width="100%" alt="LunoVPN: the VPN that never asks who you are. No email, no logs, open source." />

<br />

<a href="https://www.lunovpn.com"><img src="https://img.shields.io/badge/Website-lunovpn.com-f97316?style=for-the-badge&labelColor=1a1a1a" alt="Website" /></a>
<a href="https://x.com/lunovpn"><img src="https://img.shields.io/badge/X-@lunovpn-f97316?style=for-the-badge&logo=x&logoColor=white&labelColor=1a1a1a" alt="X" /></a>
<a href="https://instagram.com/meet.lunovpn"><img src="https://img.shields.io/badge/Instagram-@meet.lunovpn-f97316?style=for-the-badge&logo=instagram&logoColor=white&labelColor=1a1a1a" alt="Instagram" /></a>
<a href="https://www.linkedin.com/company/lunovpn/"><img src="https://img.shields.io/badge/LinkedIn-LunoVPN-f97316?style=for-the-badge&labelColor=1a1a1a" alt="LinkedIn" /></a>
<a href="https://www.lunovpn.com/transparency/"><img src="https://img.shields.io/badge/No--logs_audit-131_controls-4ade80?style=for-the-badge&labelColor=1a1a1a" alt="Independent no-logs audit: 131 controls" /></a>
<a href="https://www.lunovpn.com/bug-bounty/"><img src="https://img.shields.io/badge/Bug_bounty-up_to_$300-f97316?style=for-the-badge&labelColor=1a1a1a" alt="Bug bounty: up to $300" /></a>

</div>

---

## Who We Are

LunoVPN is a privacy-first VPN built so there is nothing to hand over. You sign up without an email, name or phone number: your account is a random 16-digit number. Our servers run from RAM and keep no logs. The code is public, so you can check the claims instead of trusting them.

- **No identity.** No signup form, no email. You can pay in Monero, so not even the payment carries your name.
- **No logs, RAM-only.** Servers boot from memory and write nothing to disk. We do not record browsing history, DNS queries, session timestamps or IP addresses.
- **Hard to block.** LunoGuard, our WireGuard-based tunnel, adds obfuscation that makes VPN traffic hard to fingerprint.
- **Open source.** Our apps, kernel module and DNS configuration are all published.

---

## Independent No-Logs Audit

Our no-logs policy was assessed by **CyberNexis Ltd** (United Kingdom), an independent firm. They tested **131 controls** across production VPN servers, backend services and the Android, iOS, Windows, macOS and Linux apps.

> *"Based on the evidence reviewed, LunoVPN's no-logs implementation is considered **CONSISTENT** with its stated privacy commitments, with minor improvement areas identified."*

| Area | Controls | Finding |
|:--|:--:|:--|
| Server infrastructure | 41 | No user activity, traffic content or destinations are written to storage |
| Governance | 20 | A logging policy, access controls with MFA, and change management are in place |
| Authentication | 20 | Pseudonymous IDs; no link between a user and a VPN server or session |
| Client applications | 15 | Issues found in local data handling were fixed during the audit and then re-validated |
| Monitoring | 14 | Monitoring collects system metrics only: CPU, memory, disk and availability |
| Billing | 12 | Payment data cannot be correlated with VPN usage |
| Data leakage and side channels | 6 | Swap is disabled, temporary directories live in memory and core dumps are off |
| Regions and plans | 3 | The same configuration runs in every region and on every plan |

The audit covered 3 March to 10 April 2026 and the report is dated 14 April 2026. It also confirmed that DNS resolvers keep no record of queries or of user-attributable IP addresses.

**[See the audit on our Transparency page](https://www.lunovpn.com/transparency/)** · [Warrant canary](https://www.lunovpn.com/warrant-canary/)

---

## Open Source

| Repository | Stars | What it is |
|:--|:--:|:--|
| [**lunovpn&#8209;linux&#8209;kernel**](https://github.com/LunoVPN/lunovpn-linux-kernel) | ![stars](https://img.shields.io/github/stars/LunoVPN/lunovpn-linux-kernel?style=flat-square&color=f97316&label=) | **LunoGuard**: our hardened, WireGuard-based VPN kernel module |
| [**DNS**](https://github.com/LunoVPN/DNS) | ![stars](https://img.shields.io/github/stars/LunoVPN/DNS?style=flat-square&color=f97316&label=) | Unbound config: recursive DNSSEC resolver, tunnel-only, no query logs |

More of our open-source work is listed at [lunovpn.com/open-source](https://www.lunovpn.com/open-source/).

---

## How It Fits Together

<div align="center">
<img src="assets/stack.svg" width="100%" alt="Your device sends all traffic and DNS through an obfuscated LunoGuard tunnel to a RAM-only LunoVPN server; Unbound resolves DNS there with no query logs; traffic then leaves to the internet, which sees the server and not you" />
</div>

---

## Security & Bug Bounty

We run a **paid bug bounty** for our apps, VPN infrastructure and backend. Rewards range from **$25 to $300**, depending on impact.

- **Safe harbour.** Follow the rules and we will not take legal action or ask you to stay silent.
- **Researcher retest.** No report is closed until the researcher who found it has had the chance to test the fix.
- **Published.** Every closed report is published 90 days later.
- **Anonymous payouts.** You can be paid in Monero without telling us who you are.

Report issues privately to **security@lunovpn.com**, not in a public issue. Scope, rules and rewards: **[lunovpn.com/bug-bounty](https://www.lunovpn.com/bug-bounty/)**

---

<div align="center">
<sub>LunoVPN · The VPN that never asks who you are · <a href="https://www.lunovpn.com">lunovpn.com</a></sub>
</div>
