# sed — context

Why this repo exists and what it is allowed to become. Read this before writing
code here.

## The idea

In-buffer AI editing. A range goes in, a range comes out, and the result lands
where the selection was. No chat window, no sidebar, no session, no
conversation to scroll.

The name is the spec: Unix `sed` is a stream editor, and this is the same
contract with a model in place of a regex. If a feature does not fit "range in,
range out", it probably belongs somewhere else.

## Where it came from

Inspired by [99](https://github.com/ThePrimeagen/99) by ThePrimeagen, after
two months of using it. 99 has no LICENSE file, so **no code is copied from
it** — not verbatim, not as a translation. Reimplementing an approach from
understanding is fine; pasting is not. If 99 ever gets a license, revisit.

What 99 got right and this keeps:

- Typing the prompt where the code is, with no context switch to a chat
- Parallel requests — several edits in flight at once, each independent

What this does differently:

- 99's planning layer is a single string. `extensions/work/worker.lua` stores
  one description in `tmp/99-work-item` and pastes it into a fixed checklist
  prompt. There are no phases, no state, no breakdown. Upstream's own TODO
  lists worktrees as "the future" and Vibe Work as "unplanned", so the hole is
  intentional, not missing.
- Rather than fill that hole, `sed` does not have one. Planning belongs to
  something with tools and a session.

## Division of labour

Already settled, do not blur it:

- **`claudecode.nvim`** (installed, `<leader>a*`) — planning, exploration,
  multi-file work, anything needing a session or tool use. It has diff
  accept/deny gates.
- **`sed`** — transforms on a range you can see. Nothing else.

If a plan file is wanted as shared context later, the interchange format is a
file in the repo (`PLAN.md`), not a dependency between plugins.

## Real use case

Python Playwright E2E automation (`Work/playwright-automation`, ~250 files).
The edits this must be good at:

- Fill in locators for a form from the surrounding page object
- Turn a test into a `@pytest.mark.parametrize`
- Collapse repeated asserts into one helper call
- Rewrite a block to match the conventions of the file around it

Anything spanning a page object *plus* a test *plus* `tests/data/*.json` is not
a `sed` job.

## Shape

1. Visual selection defines the range
2. Prompt is captured, selection and nearby context attached
3. `vim.system({"claude", "-p", ...})`, async, several allowed at once
4. Target region held by an **extmark**, never line numbers — the buffer moves
   while a request is out
5. Output has code fences stripped, then replaces the extmark region
6. Non-zero exit notifies and leaves the buffer untouched

## Known trap, inherited

99 pastes the model's output over the selection with nobody reviewing it. Any
Claude Code plugin, hook or skill that adds prose or commentary corrupts the
buffer. The 99 config works around this with
`~/.config/99/claude-settings.json`, disabling ponytail, graphify, agent-skills
and claude-mem for that provider only.

`sed` must handle this at the source: pass its own `--settings` fence, and
treat anything that is not code as an error rather than content.

## Not in scope until missed

Status window and in-flight throbber, provider/model pickers, telescope or fzf
integration, search→quickfix, work items, LSP context gathering, treesitter
enclosing-function queries, persistent state, diff review UI.

Each of these is a real feature in 99 and a reason it is ~9,800 lines. The
in-buffer transform itself is about 80.

## Hard problems worth studying in 99 (read, do not copy)

- `lua/99/ops/marks.lua`, `lua/99/state/tracking.lua` — keeping a target region
  valid across an async request
- `lua/99/editor/lsp.lua` — pulling symbol definitions in as context, which is
  most of why its output lands
- `queries/*/99-fn-call.scm` — treesitter to find the enclosing function
  instead of trusting the selection

## Dev loop

Local, no push-to-test. In `dotfiles/configs/nvim/.config/nvim/lua/tsoien/plugins/`:

```lua
{ dir = "~/Development/Personal/sed", dev = true, config = function()
    require("sed").setup({ model = "claude-sonnet-5-5" })
    vim.keymap.set("v", "<leader>ss", function() require("sed").transform() end,
      { desc = "sed transform selection" })
  end },
```

Then `:Lazy reload sed` after an edit. No commit, no push.

## License

MIT (already in the repo). Credit 99 in the README as inspiration; claim
nothing on its author's behalf and keep `99` out of the name and branding.
