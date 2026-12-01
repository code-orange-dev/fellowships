# Developer Track

> Pick a project. Get a mentor. Ship PRs for 6 months. $512/month.

---

## Who This Is For

You've done the learning. You've completed a Bitcoin dev cohort - Code Orange, Chaincode, Summer of Bitcoin, or your own deep self-study. You can read a codebase, write tests, and open a PR. What you need now is sustained focus, guidance from someone who's been doing this, and enough financial runway to actually spend your time on open source instead of freelance gigs.

That's what this is.

---

## What Your Week Looks Like

There's no classroom. You're an open-source contributor working on a real project, with structure around you to keep you moving.

**Monday:** Plan the week - which issues to tackle, which PRs need attention.

**Tuesday-Thursday:** Write code. Read code. Push code. The bulk of your time is heads-down contribution to your project.

**Friday:** Review day. Read and comment on at least one PR from another contributor. Code review is half the job in Bitcoin FOSS - it's how you build reputation and understand the codebase.

**Saturday (optional):** Drop into the Code Orange weekly session in Bali, or join remotely. Present what you're working on. Get feedback from peers.

**Once a month:** 30-60 minute call with your mentor. Discuss architecture, review strategy, debug together, talk through what's blocking you.

---

## The 6-Month Arc

### Month 1 - Get Set Up

Your dev environment works. Tests pass. You've introduced yourself to the project community. You've read enough recent PRs to understand the codebase conventions. You've submitted your first PR - it can be small. The point is to break the ice and learn the contribution workflow.

Deliverable: Refined 6-month work plan with your mentor.

### Months 2-3 - Find Your Groove

You're shipping regularly now. At least 2 PRs per month, with at least one tackling real functionality (not just docs or typos). You're reviewing others' code. You're showing up in project discussions. Your mentor knows you're serious.

Deliverable: Mid-term review at end of Month 3 - honest assessment of progress and course correction if needed.

### Months 4-5 - Go Deep

Take on something substantial. A feature. A significant refactor. A complex bug. This is where you prove you can handle the hard stuff, not just the edges. Collaborate with other project contributors. Start becoming a peer, not just a newcomer.

### Month 6 - Land It

Wrap up outstanding PRs. Document your work so the next person can pick up where you left off. Present to the Code Orange community. Most importantly: submit at least one grant application (OpenSats, HRF, Spiral) so you can keep going after the fellowship ends.

---

## Where You'll Contribute

Our focus is **privacy and wallet infrastructure** - that's where Code Orange has built the deepest curriculum and where the ecosystem needs the most help. But we support any Bitcoin FOSS contribution.

**Privacy (our sweet spot):**
- [rust-silentpayments](https://github.com/cygnet3/rust-silentpayments) - BIP352 library in Rust
- [payjoin-rust](https://github.com/payjoin/rust-payjoin) - Payjoin Dev Kit (BIP77/78)
- [OpenSwap](https://github.com/citadel-foss/openswap) (formerly Coinswap) - CoinSwap protocol implementation
- [Kyoto](https://github.com/rustaceanrob/kyoto) - Compact block filter light client

**Wallets and infrastructure:**
- [BDK](https://github.com/bitcoindevkit/bdk) - Bitcoin Development Kit
- [Floresta](https://github.com/Davidson-Souza/Floresta) - Utreexo full node
- [BTCPay Server](https://github.com/btcpayserver/btcpayserver) - Merchant payments

**Protocol:**
- [Bitcoin Core](https://github.com/bitcoin/bitcoin) - The reference implementation
- [rust-bitcoin](https://github.com/rust-bitcoin/rust-bitcoin) - Core Bitcoin primitives
- [LDK](https://github.com/lightningdevkit/rust-lightning) - Lightning Development Kit

**Nostr:** [rust-nostr](https://github.com/rust-nostr/nostr), [NDK](https://github.com/nostr-dev-kit/ndk), [nostr-tools](https://github.com/nbd-wtf/nostr-tools), [NIPs](https://github.com/nostr-protocol/nips)

**Something else?** If it's Bitcoin or Nostr, it's open source, and you have a maintainer willing to vouch for your work plan - we'll consider it.

---

## Mentorship

Every developer fellow gets a mentor: someone who actively contributes to the project you're working on (or one closely related). They commit to a monthly call and timely PR reviews for the full 6 months.

We find mentors through our network of Bitcoin FOSS contributors, past guest speakers, and the broader community. If you already have a relationship with a project maintainer, include that in your application - it strengthens your case significantly.

---

## What We Expect From You

- **Weekly standup** every Monday and a **monthly work report** by the 5th of each month, both on your [fellow dashboard](https://codeorange.dev/fellowships/me) (see [template](../templates/monthly-report.md)). PRs merged, PRs raised, PRs reviewed, what's next.
- **Monthly mentor call**. Show up prepared.
- **Bi-weekly cohort sync**. Share progress with the other fellows.
- **Community participation**. Attend Code Orange sessions when possible. Help newer learners.
- **Professionalism**. You represent yourself and Code Orange in public project discussions. Be thoughtful. Be kind. Ship good code.

If you consistently miss reports or go silent, we'll talk about it. If it doesn't improve, the fellowship ends.

---

## What Success Looks Like

After 6 months, a strong developer fellow has:

- 6+ PRs merged to their target project
- A track record visible on GitHub that any grant committee can evaluate
- Relationships with project maintainers who know their work
- At least one grant application submitted for independent funding
- The skills and reputation to continue as an independent contributor

Some fellows will get grants and go full-time on FOSS. Some will join Bitcoin companies. Some will continue part-time while working other jobs. All of them will be real contributors with real proof of work.

---

## How to Apply

1. **Start contributing.** Before you apply, open at least one PR (even small) to the project you want to work on. We want to see that you can navigate a real codebase, not just talk about it.

2. **Write your proposal.** Use the [developer proposal template](../templates/developer-proposal.md). Include a 6-month work plan with monthly milestones and a maintainer endorsement.

3. **Apply on the website:** take the readiness check and send the form at [codeorange.dev/fellowships/apply](https://codeorange.dev/fellowships/apply).

We review on a rolling basis. Expect a response within 2 weeks.

---

## Everything else you need

| Document | What it is |
|---|---|
| **[Guidelines & expectations](./GUIDELINES.md)** | The bar, the rhythm, pay, accountability and what's public, on one page |
| **[One-pager](./ONE-PAGER.md)** ([PDF](./developer-fellowship-one-pager.pdf)) | The whole deal on one page - criteria, expectations, deliverables |
| **[Detailed spec](./README-DETAIL.md)** | Month-by-month arc, what "good" looks like at month 6, renewal paths |
| **[Project menu](./project-menu.md)** | Suggested codebases, difficulty-rated, with an honest note on Bitcoin Core |
| **[Application](./application.md)** | The short form |
| **[Proposal template](../templates/developer-proposal.md)** | The longer 6-month work plan |
| **[Monthly report template](./monthly-report-template.md)** | Due the 5th |
| **[Evaluation rubric](../shared/evaluation-rubric.md)** | Exactly how you are assessed at month 3 and month 6 |
| **[Payment and reporting](../shared/payment-and-reporting.md)** | Stipends, rails, short months, pausing |
| **[FAQ](../shared/faq.md)** | The questions people actually ask |
| **[Operating system](../OPERATING_SYSTEM.md)** | How the program itself is run |

---

*[Code Orange Dev School](https://codeorange.dev) | Singapore | CC0 1.0 Universal*
