# Debugging: reproduce, fix, prove

**Obvious cause?** Reproduce it, fix it, run the same repro again. Done. Add a regression test if the repo has tests
near that code.

**Cause unclear, or the first fix didn't work?** Go through these in order:

1. **Reproduce it yourself** where it was reported (browser, CLI, API, device). If it won't, match the conditions
   (data, viewport, role, timing) or add logging. Ask the user only for what you can't reach. On production, read only.
2. **Rule causes out.** Run the check that eliminates the most of them, and read real values at runtime instead of
   guessing from the source. If it used to work, try `git log -S '<symbol>'` or `git bisect`.
3. **Name the first place it goes wrong,** with evidence, before writing the fix.
4. **Write the failing test first** if one is cheap, and check it fails for the right reason. Otherwise a script or
   browser check is the repro.
5. **Fix it there,** with the smallest change. A guard (`?.`, `try/catch`, a default) is a fix only when the state it
   handles is legitimate.
6. **Run the same repro again,** plus the tests around it.

Take out debug logging and any change made for a theory that turned out wrong. If two fixes failed on the same theory,
test the theory before a third. Report the cause (`file:line`) and the repro before and after.
