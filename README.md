# FinePrint

**Read the contract before you sign it.**

Paste any contract — job offer, apartment lease, SaaS terms, NDA, freelancer agreement, gym membership, car loan — and FinePrint flags the clauses that can hurt you, in plain English, with severity and concrete next steps.

## Why this exists

Nobody reads contracts. By the time you discover the arbitration clause or the auto-renewal trap, you've already signed. Real voices:

> *"The renewal clause was buried in fine print and unclear. We also did not have a clear idea of exactly when the deadline was..."* — [r/legaladvice](https://www.reddit.com/r/legaladvice/comments/1l2jb6i/) on a lease that auto-renewed

> *"So I signed a non compete like a fucking idiot."* — [r/legaladvice](https://www.reddit.com/r/legaladvice/comments/1ejkiub/)

> *"I only have a little anecdata but it seems like offer letters have gotten more and more tilted in favor of the employer. Things like binding arbitration..."* — [r/ExperiencedDevs](https://www.reddit.com/r/ExperiencedDevs/comments/x47b1y/)

> *"He took the lower-paying job because they didn't have an arbitration clause in the contract."* — [r/antiwork](https://www.reddit.com/r/antiwork/comments/uuf3w9/)

> *"Be honest. When you're sent a freelance agreement, SaaS contract, partnership agreement, or NDA, do you actually read the whole thing?"* — [r/Entrepreneurs](https://www.reddit.com/r/Entrepreneurs/comments/1u40cgn/)

## What it does

Paste contract text → tap Scan → get a severity-ranked list of flagged clauses.

### 14 red-flag categories detected

| Category | Severity | What it catches |
|---|---|---|
| Forced arbitration / class-action waiver | 🔴 Critical | AAA rules, jury waivers, class-action waivers |
| Non-compete | 🔴 Critical | Geographic + time restraints, FTC ban context |
| Liability shift / indemnity | 🔴 Critical | One-sided indemnity, liability caps, consequential-damage exclusions |
| Automatic renewal | 🟡 Warning | Auto-renew, notice windows, non-renewal requirements |
| Non-solicitation | 🟡 Warning | Customer + employee poaching bans |
| Broad IP assignment | 🟡 Warning | Work-for-hire, "whether or not during work hours" traps |
| Governing law / forum selection | 🟡 Warning | Out-of-state courts, exclusive jurisdiction |
| Hidden / automatic fee increases | 🟡 Warning | CPI-linked bumps, "reasonable collection costs" |
| Termination for convenience | 🟡 Warning | One-sided walk-away rights |
| Unilateral modification right | 🟡 Warning | "Continued use = acceptance" traps |
| Deposit / forfeiture | 🟡 Warning | Non-refundable deposits, liquidated damages |
| Indefinite term / at-will | 🔵 Info | Terminable on notice, no minimum term |
| Confidentiality / NDA | 🔵 Info | Survival periods, scope of "confidential" |
| Data usage / privacy grant | 🔵 Info | Perpetual, irrevocable, sublicensable licenses |

Each finding includes:
- A **plain-English explanation** of what the clause actually does
- The **matched quote** from your contract (with context)
- A **what-to-do list** with concrete next steps (opt-out windows, carve-outs to demand, jurisdictions where the clause is unenforceable)

## How it works

FinePrint is **rule-based, not AI**. It runs ~80 regex patterns against the pasted text. This is intentional:

- **No false confidence.** An LLM might tell you a clause is "probably fine" because it sounds reasonable. FinePrint only flags what its rules match — and tells you exactly which pattern triggered.
- **No data leaves your browser.** A contract pasted into an AI chat is contract text on someone else's server. FinePrint runs entirely client-side.
- **Auditable.** Every rule is in the source. If FinePrint flags something you disagree with, you can read the rule and judge for yourself.

The trade-off: FinePrint will miss novel clause types and can't reason about context. It's a **first-pass screen**, not a lawyer.

## Run it

Open `index.html` in any modern browser. No build step. Tap "Try a sample NDA" to see it scan a nasty 10-clause employment + NDA hybrid (it catches 10 flags including 3 critical: arbitration, non-compete, and one-sided indemnity).

```bash
python3 -m http.server 8000
```

## Tech

Single self-contained HTML file. Vanilla JS. ~80 regex patterns. No external API calls, no AI, no backend. Google Fonts (Inter + JetBrains Mono).

## Disclaimer

**This is not legal advice.** FinePrint is a rule-based pattern scanner that highlights clauses worth questioning. It cannot replace a lawyer for anything high-stakes. Always verify flagged issues with a licensed attorney in your jurisdiction before signing.

## Roadmap

- PDF / .docx upload + text extraction
- Jurisdiction-aware severity (the FTC non-compete ban only applies in the US; UK caps differ; EU directives vary)
- "Negotiation script" — generates suggested redlines for each flagged clause

## License

MIT — see [LICENSE](LICENSE).
