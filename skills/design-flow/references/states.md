# States: what happens after the click

A page checked only at rest, with perfect data, hides most of its bugs: the double-charged form, the blank panel, the
focus that vanishes after a delete. This file says which states to **show** (step 3), **build** (step 6) and
**trigger** (step 8). hallmark's `interaction-and-states.md` and `craft.md` own how each state looks. A repo's own
components win over both.

Scope it to the brief: a static landing page has only its form and menu; skip data regions it doesn't have.

## While designing (step 3)

For an app screen or flow, each direction shows its key screen filled, plus **empty** and **error** at phone and
desktop size (a state switcher in the mock-up is enough). A direction that only works with eight tidy rows isn't a direction yet.

## While building (step 6)

- **Data region:** loading, empty, error with a retry, filled. A refresh keeps the old content on screen. On error, hide
  what has no data (table header, totals) instead of leaving blank cells. "None yet", "no match" and "all done" are
  three different messages; "no match" comes with a button that clears the search or filter.
- **Table people work in:** sort buttons inside the `<th>` with `aria-sort`, the default sort shown, numbers sorted as
  numbers. Shift-click selects a range, select-all covers only the rows in view and shows the mixed state, and a bulk
  action never touches selected rows a filter has hidden. After it runs, focus moves to something that still exists.
  On phones the columns people act on (name, amount, status) stay in view: stack each row, don't scroll sideways.
- **Action that calls the server:** ignore repeat clicks and Enter while it runs, keep the button's width and focus
  (`aria-disabled` + `aria-busy`; the native `disabled` drops focus), then show the result. On failure keep what the
  user typed, say what happened and how to fix it. An optimistic change rolls back.
- **Removing something:** undo if it can be undone. Otherwise the confirmation names the thing and what goes with it,
  and its button repeats the verb. Afterwards focus moves to the next row, or to the empty state's action.
- **Copy:** buttons say verb + thing ("Send invite", not "Submit" or "OK"). Never "Are you sure?", "Invalid input", "No data",
  a raw `error.message` or "file(s)". One thing keeps one name on every screen ("sign in" or "log in", not both).

## Trigger every state (step 8)

List the page's data regions and server actions, then make each one happen in the browser. Reading the code doesn't count.
Mock the responses in the browser, never against live data. `route` alone can't delay a response, so use
`playwright-cli run-code`. Put all the states in one script that returns a list of results; one command per state
is slower and costs more. The core of it:

```bash
playwright-cli run-code "async page => {
  let sent = 0;
  await page.route('**/api/items', async r => {
    if (r.request().method() !== 'POST') return r.continue();
    sent++; await new Promise(ok => setTimeout(ok, 1500));
    await r.fulfill({ status: 500, body: '{}' });          // 200 + body for success or empty
  });
  await page.getByLabel('Name').fill('Test');
  const b = page.getByRole('button', { name: 'Add item' });
  await b.click(); await b.click({ force: true }); await page.keyboard.press('Enter');
  await page.waitForTimeout(2000);
  return { sent, focus: await page.evaluate(() => document.activeElement.tagName) };
}"
```

With `agent-browser`, `network route --abort` gives a failure and `--body` an empty result; for a slow one, use a local mock server.

| Trigger | Pass when |
|---|---|
| Slow load (about 3 s) | A loading state shows, and nothing jumps when the data lands |
| Load returns 500 | A plain message and a working retry |
| Load returns nothing | Says what goes here, with the action that adds the first one |
| Slow action, clicked twice, then Enter | Exactly one request; the button doesn't change width |
| Action returns 500 | A message near the cause, the input is kept, the user can try again |
| Long name, email or number, at 320 px | Wraps or truncates; no sideways scroll; each row still shows its key values |
| Keyboard only: Tab, Enter, Space, Escape | Everything is reachable with a visible ring; after a dialog closes or a row goes, focus isn't on `<body>` |

Fix what fails and trigger it again. Report one line per state: pass, fixed, or not checked and why.

## Optional specialists

For deeper behaviour in one area. Install only when the brief needs it: `npx skills add batuhankarasakal/Skills --skill <name> -g -y`

| Skill | Only when the screen has |
|---|---|
| `table-behaviors` | a spreadsheet-like grid: resizable or pinned columns, editing in cells, arrow-key movement. Sorting, search and bulk select are covered above |
| `data-formatting` | money, dates or counts in several locales (Bangla included) |
| `date-craft` | date ranges, typed dates or time zones |
| `focus-flow` | a keyboard-heavy app: shortcuts, arrow-key lists |
| `interaction-states` | an existing codebase to scan for dead controls (use its checker) |

hallmark wins a conflict (no en or em dashes in copy, its cursors and spinner timing). Prefer the repo's components to the
runtime files these skills copy in. Their checkers give hints and miss text inside JSX expressions, so a clean run
doesn't replace the triggers above.
