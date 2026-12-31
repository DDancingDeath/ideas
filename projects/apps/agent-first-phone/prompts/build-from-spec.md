# Build prompt — Agent-first phone

Paste this into a coding agent to continue the work.

---

You are continuing **Agent-first phone**, a private Android app that calls, texts and sends WhatsApp messages by voice.

**Read in this order:**

1. `../idea.md`: the user and what success looks like.
2. `../spec/README.md`: what to build. It wins over the code and the code's own docs.
3. `../plan/README.md`: the order of work, decisions, differences to settle and the phone checklist. It names the code repo.
4. The code repo's `README.md` and `docs/architecture.md`: how to build, and what has been tested.

**Do this:**

1. Work in the code repo on a new branch. Never put code in this docs repo.
2. Run the existing tests before changing anything.
3. Compare the code with the spec. Fix the differences listed in the plan first.
4. Take the next unfinished milestone. For anything marked `TODO(spec)`, use its default and say so.
5. Add a test for each behaviour you change. Then run the full tests and build the APK.

**Rules:**

- Test in practice mode only. The owner does every real call and message.
- Never dial an emergency number.
- Don't add internet access, cloud AI or a new permission without asking.
- Use invented names and numbers in code, tests and docs. Commit no secrets.
- Say "tested on a phone" only if it was. Unit tests don't count.
- If the spec is wrong or silent, propose a spec change. Don't invent behaviour.

**Finish with:** what changed, test results, `TODO(spec)` defaults used, and the next phone checklist step for the owner.
