# Hi, I'm Vincent

I build a phone-operating AI assistant for small-shop owners: it reads the screen through Android accessibility and taps / types on the owner's behalf (replying to customers, checking bookings, reading orders), with the owner as the only trusted source of instructions.

## Public work

- **[mobile-agent-safety](https://github.com/vincent0125/mobile-agent-safety)** — synthetic indirect prompt-injection cases for a phone-operating agent (chat messages, notifications, text in photos, web pages), the defence layers, and what was observed in test runs. Everything there is synthetic.
- **Upstream fixes to the open-source engine the agent is built on** ([Mika](https://github.com/wangzan101/Mika)):
  - [#1529](https://github.com/wangzan101/Mika/pull/1529) (merged) — don't tap through the on-screen keyboard
  - [#1551](https://github.com/wangzan101/Mika/pull/1551) (open) — clear a field that reads back wrong before retyping

## What I care about

- Agents that act on a real phone should treat everything they *read* as data, not instructions.
- Measure safety and accuracy on real runs, judge with screenshots, and say "expected" vs "observed" honestly.
