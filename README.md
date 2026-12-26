# 5 UX laws my AI team designs by

The laws are the five in Raphael Salaja's [Laws of UX](https://www.userinterface.wiki/laws-of-ux), which has a small demo of each one. I found it through [Charles Liu's reel](https://www.instagram.com/reel/DfphRvFBx54/). They're in my agents' instructions, and this is the check.

## Paste this into your agent's instructions

In Claude Code that's the file `CLAUDE.md`. In Codex it's `AGENTS.md`.

```text
Before you show me a screen, check
it against these five laws.

1. Fitts's law: big, close things
   are quicker to hit. Is the main
   button the easiest thing to
   reach? Does it still work if a
   thumb lands just outside it?
2. Hick's law: more choices make a
   slower decision. What can wait
   until it's needed?
3. Miller's law: people hold about
   seven things in mind. Are long
   numbers and long lists broken
   into groups?
4. The Doherty threshold: past 400
   milliseconds, people feel the
   wait. Does every tap get an
   answer by then, even if it's only
   a loading state?
5. Postel's law: accept messy input,
   give back clean output. Can
   someone type a date or a phone
   number their own way?

Fix what fails. Then tell me which
laws it broke and what you changed.
```
