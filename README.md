# vincent0125

I build a phone-operating AI assistant for small shops: it reads the screen through Android accessibility and taps and types on the owner's behalf.

Most of my work is on making that safe to hand to a shop owner:

- treating everything the agent reads (customer chats, notifications, web pages, text in photos) as data, never as instructions;
- keeping actions with real-world consequences (paying, deleting, mass messaging) off by default;
- checking the screen again before sending, and reporting honestly when a result could not be confirmed.

Public notes and synthetic test cases: [mobile-agent-safety](https://github.com/vincent0125/mobile-agent-safety)

Upstream contribution to the open-source engine: [do not tap through the on-screen keyboard](https://github.com/wangzan101/Mika/pull/1529) (merged 2026-12-22).
