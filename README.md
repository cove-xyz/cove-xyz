# Sean Cover

I build finance and treasury systems for crypto companies, and small, sharp tools for myself. Most of my work runs money: multi-chain wallets, payments, reconciliations and closes, with AI agents doing the routine parts and code doing the arithmetic.

## Case studies

The code for these is private (employer-owned or a live product); each repo explains the problem, the architecture and the engineering decisions.

| | |
|---|---|
| [Gas Autopilot](https://github.com/cove-xyz/gas-autopilot-case-study) | Monitors and refills gas for ~700 wallet balances across ~27 chains. Shadow run, equivalence-gated cutover, fail-closed interlocks. |
| [Treasury Command Center](https://github.com/cove-xyz/treasury-command-center-case-study) | One daily cash position across bank, cards, exchanges, wallets and the ERP that ties out to the cent, and fails loudly instead of guessing. |
| [AI Finance Operations Team](https://github.com/cove-xyz/finance-agent-ops-case-study) | A hosted controller running finance flows with Claude, a tamper-evident audit log, and a lead-and-workers agent design for the close. |
| [Atomic Payroll](https://github.com/cove-xyz/atomic-payroll-case-study) | One onchain transaction sells just enough ETH to cover a USDC payroll and pays everyone, or nobody. Ships a register and journal entry. |
| [Ember](https://github.com/cove-xyz/ember-case-study) | Dictate a letter; it arrives on paper. A live product with payments, print-and-mail and replies from people with no account. |
| [Chief-of-staff MCP gateway](https://github.com/cove-xyz/mcp-chief-of-staff-case-study) | One MCP server giving any AI client mail, calendar and files across Google, Microsoft 365 and Proton accounts. |

## Open source

| | |
|---|---|
| [screenshot-renamer](https://github.com/cove-xyz/screenshot-renamer) | Renames macOS screenshots by content, fully on-device (Vision + Apple Foundation Models). |
| [PomoNotes](https://github.com/cove-xyz/PomoNotes) | Menu bar focus timer with a notes log per session and a weekly review. |
| [menubar-fold](https://github.com/cove-xyz/menubar-fold) | Hides rarely used menu bar icons on macOS 27, public API only. |
| [humanizer](https://github.com/cove-xyz/humanizer) | Claude skill that writes and edits without AI-writing tells, with fixture tests. |
| [voiceprep](https://github.com/cove-xyz/voiceprep) | Finds the best reference speech in hours of audio and benchmarks a zero-shot voice clone. |
| [kindle-morning-edition](https://github.com/cove-xyz/kindle-morning-edition) | A calm morning dashboard for a jailbroken Kindle: FastAPI server plus KOReader plugin. |
| [battery-log](https://github.com/cove-xyz/battery-log) | Finds what is draining a MacBook battery, one CSV row every 10 minutes. |

Stack I reach for: TypeScript and Python, Postgres, viem, Next.js, Swift for Mac tools, Claude for anything that reads.
