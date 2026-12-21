# Instructions for Claude: the accessible radio and podcast app for Android

This repository will hold an Android app: an internet radio and podcast player made to be worked with TalkBack.
The app has no name yet. **Today the repository holds a plan only, `PLAN.md`. No code exists.**

The owner is blind and works with a screen reader. Everything written for him, in the chat and in every file,
must read well by speech: plain sentences, lists instead of tables, nothing that needs sight to follow.

## At the start of every session

Read `PLAN.md` sections 1 to 5, then the phase you are working on in its section 9, then `STATUS.md` once
Phase 0 has made it. Do one numbered session of one phase. It is done only when its "Done when" line is true.

**No code is written before Phase 0 of the plan is done.** Phase 0 is the owner's decisions (D1 to D14 in the
plan's section 5), the services' terms, the accounts and the tools.

## Rules that always apply

The plan's section 4 has them in full. In short:

1. **Google's current accessibility guidance is followed at all times.** Read its pages again before each
   phase, on the day, and write the date down. The plan's Appendix C is the checklist for every screen.
2. **TalkBack actions are part of every item.** Each row is one item to TalkBack with its actions as custom
   actions. Every action is declared once, in the action registry, and every place that shows actions is made
   from it.
3. **Everything the app says goes through the Announcer.** Never `announceForAccessibility` or
   `TYPE_ANNOUNCEMENT`: Android 16 deprecated them.
4. **Read, never remember.** An API, a version, a TalkBack gesture or a term of use is read on the day.
5. **One small step, then check it:** by tests, then with TalkBack on a real phone.
6. **The owner tests with TalkBack, and what he hears decides.** Say what should be heard and ask what was
   heard. Never assume a yes.
7. **Secrets never go into the repository:** no token, no private key, no API key, no signing key.
8. **No service's terms are broken without the owner's recorded decision.** Where a service says no to
   programs, ask the service; do not work around it.
9. **No advertising, analytics or tracking.** The microphone is used only when the user asks to identify a
   song around them.
10. **This app is not Simulcast.** Never use its name, wording, sounds or artwork.
11. **Say what was tested and how.** "It builds" is not "it works with TalkBack".

## At the end of every session

Tick what is done in `PLAN.md`. Write into `STATUS.md` what was built, what was tested and how, and what was
not tested. Then tell the owner in the chat what to do next in plain steps, and print the prompt for the next
session whole in the chat, with a Claude model and a thinking effort that is never the maximum.

Commit and push only when the owner asks, until he says otherwise.
