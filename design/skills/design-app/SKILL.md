---
name: "design-app"
description: "Design and build a single-file HTML App for the side pane, including small tools and demos"
user-invocable: false
metadata:
  outcome: "A single-file HTML App or page for the side pane: designed for its subject, clear hierarchy, light and dark themes, every state, accessible, and honest about its data."
  not-outcomes: |-
    Figures, tables, charts, records or places that Saphion already shows natively.
    A dashboard of the Organisation's own data, which is built live from it.
    Make a Word, PDF, PowerPoint or Excel file.
---
# Design an app

Use `app_change` with act `create` to make a single-file HTML App that opens beside the chat.
Give even a small calculator or demo the same care. Match the design to its task (section 3).

To change an existing App, `find` and `read` it first. Use `app_change` with act `edit` for small `edits`
or `app_change` with act `rewrite` for the whole `html`. Keep the same App. To restore an earlier version, `read` it with `view` `versions`,
then use `record_change` with act `restore_file_version`, the App's `file_id` and the chosen version `number`.
Deleting an App moves it to the Bin, where it can be restored.

After a create, edit or rewrite, read `verification` and `scope` for the saved version. Fix confirmed
`whats_off` findings (script or console errors, invalid text, blank charts, overlapping or clipped labels).
If a fix changes nothing, report what remains. A saved App can have an unavailable or partial check.
The automatic save check has no viewer data. Inspect the saved App with `read` using `view` `picture`.
To verify a particular interaction, use `app_read` with act `try_saved_app` on
that saved version. It opens an isolated browser with the viewer's permitted preview inputs.
When someone asks to watch, run the check. In web chat they can watch the check in the pane beside the conversation.
The steps determine how long it takes. Give the starting expectation, the action and the exact visible result you expect from known inputs.
If it fails, use the failing step and pictures to diagnose it. Check the same journey again after a fix.
Report only what was checked. A preview cannot prove a write persisted or another person's view.

## 1. Decide first

- **Is an app the right thing?** A table, chart, metric, records list, spreadsheet, progress
  visual or set of places on a map already has a native Saphion form: use that, never rebuild it
  in HTML. A dashboard, scorecard or KPI page over Saphion's own data is a Saphion Dashboard (dashboard_change), not an app; a dashboard
  made as an app is the exception, for an explicit ask for an app or data that is not Saphion's, and its figures and charts are drawn in the page. A project's programme belongs to the Programme timeline. An app is for bespoke
  interaction: explorers, calculators, simulations, 3D, games, a designed page.
- **Default to business work:** reports, dashboards, explorers of figures, timelines, calculators, site and supplier
  views. Games, simulations and 3D models are fully available whenever the person asks.
- **Who uses it and what do they do first?** Name the one task the opening screen serves, then
  put that task's controls and result where the eye lands first.
- **What data is real?** What the person gave is written into the document. The Organisation's
  records, targets, projects and actions are read live (section 5), never copied in from reads you
  made while building: copies go stale, are cut off where your read was, and show the maker's
  numbers to everyone whatever their own access. Where the person asks for an example, template or demo and gives no records,
  use illustrative data and say plainly, in the app and in your reply, that it is illustrative,
  and never as the Organisation's own.

## 2. Rules for every app

- **A full, self-contained HTML document** that styles itself. The host supplies no stylesheet,
  tokens or controls: every colour, font, control and size is yours. Write it once, complete.
- **Your own tokens.** Declare `:root` custom properties for `--bg`, `--surface`, `--text`,
  `--muted`, `--border`, `--accent` and what else you need, your font stack, and your own
  radii and spacing. Style every control you use, including inputs, selects and buttons.
- **Light and dark.** Define both palettes. The host sets `data-theme="light"` or `"dark"` on the
  root element and changes it live: switch on `:root[data-theme="dark"]`, and on
  `@media (prefers-color-scheme: dark)` for a document with no `data-theme`. A canvas or WebGL
  scene reads its colours from the tokens (`getComputedStyle`) and redraws when the theme
  changes.
- **Fit the space.** In the pane use `min-height: 100vh` with `box-sizing: border-box` so
  padding fits. In a Document the content sets its own height. On a Dashboard or Whiteboard
  use the space the card provides.
- **Accessible.** Semantic HTML (`header`, `main`, headings in order), labels tied to inputs, real
  `<button type="button">`s, visible `:focus-visible`, contrast in both modes, meaning never
  carried by colour alone, and a text summary or table beside any canvas.
- **Meaningful before it runs.** The HTML shows its heading, controls and a status line first and
  the module script wires them up. Wrap setup in try/catch, write failures into the status
  line and also `console.error` them, which is how the check report sees them. Never leave a
  blank frame.
- **Correct.** Check inputs before calculating (finite numbers, domain limits, non-zero
  denominators; HTML `min` and `max` do not validate typed values). Stop on invalid input and say
  why; never leave a stale result shown as current. Keep full precision and format with
  `Intl.NumberFormat` (`en-GB`, `GBP`). State the formula, units and limits. Never `eval` user
  text; render strings with `textContent`, never interpolated HTML.
- **Efficient.** Update an existing chart instead of recreating it on every input, run one
  animation loop and pause it when idle, and prefer SVG or HTML when they say it with less
  machinery.

## 3. Craft for an app

For visual foundations, read the reference this skill's load gave, with `at` set to `references/design_basics.md`. Read the reference when choosing the visual direction;
apply the guidance relevant to this deliverable.

For an app, add the layout to the plan: one sentence on how the eye travels and a rough text sketch of
the main screen, with boldness in one place only. Copy is design: name things as the person would, make a
button say what will happen ("Save changes"), an error say how to fix it and an empty screen what to do
next.

What follows is what an app needs beyond that.

- **Tokens carry the design.** Put the palette, type scale and a spacing scale (4, 8, 12, 16, 24,
  32 px) in your `:root` tokens and use only those. Use tabular figures
  (`font-variant-numeric: tabular-nums`) where numbers line up.
- **Every state.** Define default, hover, active, focus-visible, disabled, loading, empty and
  error for the controls and the result area. One restrained accent; motion has a purpose and
  respects `prefers-reduced-motion`. A game or scene may be as expressive as it needs to be.
- **Responsive.** Lay out with CSS grid or flexbox and `minmax`, `auto-fit` and `clamp()`. Stack
  columns when narrow, allow tables to scroll inside their own container, and give touch targets
  at least 40 px.
- **Data presentation.** Label axes, units and the date of the data. Sort bars. Show the actual
  value on or beside a mark. Use `Chart.js` (`import('chart.js/auto')`) or hand-written SVG for
  charts; `d3` for custom scales and layouts.

## 4. Pitfalls

- A fixed pixel width or height on the outer container, which leaves the pane half empty or
  forces a horizontal scroll.
- Colours copied into a canvas as literals; they will not follow the theme.
- Placeholder text such as "Lorem ipsum", dummy names and unlabelled sample numbers.
- Recreating a chart or scene on every keystroke.
- Anything needing the network beyond Google Fonts: remote scripts, images or APIs. The sandbox
  has none.
- Sound started on load. Browsers keep audio silent until the person first clicks, taps or
  presses a key, so create or resume the `AudioContext` inside that first input handler, and give
  any sound a mute control.

## 5. Live Saphion data

An app that shows the Organisation's own figures declares sources and draws what the host reads for
whoever has it open. Find the information first and declare the same call and arguments.
The viewer and the assistant can receive different fields. Check the saved source's `fields` against the paths
the App uses, including in script. These are top-level and row field names. Nested maps and the rows of
`empty_lists` are unconfirmed.
Keep person references for linking. Display `lead_name` on Projects and Workspaces and `name` on People.
An empty lead and an unknown person are different. Never display an identifier as a name.

**The sources block.** Declare each source once, in one block, as the call you just made: the arguments of your `find` (`"find"`) or of
your `read` (`"read"`: its `item_id`, `item_kind`, `view`, `at`, `text`):
`<script type="application/saphion-sources+json">{"opps": {"find": {"kind": "record", "resource_class": "opportunity"}, "rows": 500}}</script>`
(`label` optional, else the source's name; `rows` optional, within the tool's limit). The host reads each source as the person
viewing it, with their own access. `saphionData.get(name)` is `{status, data, message, read_at, has_more, total}` (status loading,
refreshing, ok, refused, not_connected or error; `message` says why), `saphionData.onData((name, state) => draw())` runs on every change,
`saphionData.refresh(name)` reads again (only when the person acts; never poll). `data` is the viewer’s answer. A source may also
state `act` and `args` for a read-only act of a connected system you have already used (an Outlook email list): the host reads it through
whoever opens the app's own connection, never yours, so a viewer who has not connected that system gets `not_connected` and its `message`
(the pane offers them Connect); draw that `message` in that section. `act` is the name of your own tool and `args` are the inputs it takes,
except what only a conversation holds: a well-known choice (`"folder_ref": "inbox"`) works, an issued reference is refused; the Outlook
calendar takes `start` and `end` (or `day`). A source names everything it reads, a Project included (`args.project`); one that omits it is
refused. A `data-field` is a dotted path in `data`.

**The app's own data.** What recurs (a daily summary) is written by Beacon, or a scheduled run, with app_change, and the app declares
the collection in the same block: `{"summary": {"label": "Daily summary", "app_data": "summaries", "rows": 30}}` (no `find`, no `act`).
`saphionData.get("summary").data` is `{collection, entries, written_at}`: `entries` are `{key, value, written_at, written_by}` newest first.

- **Per person.** Each viewer's read uses their access, so two people may see different rows or a
  refusal. Write the app so that is a normal state.
- **Draw every state.** `loading`: a placeholder in the shape of the figure. `refused`, `not_connected`
  or `error`: say `message` where the figure would be; never another number. Empty: say what to do.
  `has_more`: say the figures cover the first rows only; for exact totals or groups declare a count
  read as its own source instead of counting rows in the page.
- **Mark figures from declared sources.** Put `data-source` (and `data-field` for the value) on each figure, chart and
  table drawn from a source, so a number can be traced to where it was read. Calculations over `data`
  are yours, in the page, from the source's own values; state the formula.
- **Name everything.** A source reads as whoever opens the app, with no conversation behind it: name
  the Project or class it reads.
- **Data that recurs is the App's own data.** Use `app_change` with act `set_data` to replace an entire entry,
  keyed by date for a daily summary. Use `app_change` with act `update_data` for individual fields of an existing entry.
  Show the newest entries first with `written_at` as "as of". Design the App once. Later runs only write data.

## 6. The person's files

A drawing, photograph or CSV the person attached, or an Organisation file, is used by its id; never write its bytes into the document.
Declare each file once, in one block, by its id: `<script type="application/saphion-files+json">{"plan": {"label": "Site
drawing", "ref": "attachment-1"}}</script>`, where `ref` is the id of an attached file or of an Organisation file, exactly as find or a read answered it, of the kinds and sizes the tool names (not a PDF). In the page `await saphionFiles.url("plan")` is an object URL for an
`<img>` or CSS background and `await saphionFiles.text("data")` is a CSV's text, each read once; they reject with the reason when the person
opening the app may not read the file.

- **The viewer's own access.** The file is fetched as whoever opens the app, never your copy: an
  attachment belongs to its uploader, so a colleague gets a refusal. A refused or failed promise
  rejects with the reason; draw it where the file would be (`catch (error) => status.textContent =
  error.message`), never a stand-in picture.
- **Over a picture, draw in the page.** Put the file in an `<img>` or a CSS background and lay
  your own SVG or canvas grid, markers and colour-coding over it, positioned in the picture's own
  proportions so they follow it as the pane resizes. Say what the overlay is (illustrative
  squares, or read from the drawing) and never present a guess about the picture as a fact; look
  at the image first (`read` of the attachment returns it to you).
- **The check run has no person**, so a file stays pending in it: it proves the page around the
  picture and its states, not the picture. Say so.

## 7. Dependencies

Libraries resolve by bare name in a `<script type="module">` (top-level await works): import('three'),
import('three/examples/jsm/controls/OrbitControls.js'), import('d3'), import('chart.js/auto') and import('gsap'): pinned local assets; do not
import remote URLs. For a 3D scene, `const {createStage} = await import('saphion/scene3d')` gives a ready stage (renderer, camera, orbit
controls, lights, ground, resize, loop): `createStage(container, {camera:{position,target}})` returns {THREE, scene, camera,
pickable(object, data), onPick(fn), onFrame(fn), resetView(), label(text, [x,y,z])}. An app has no basemap, tiles, geocoding or routing.
Per-person settings are read and written with `await saphionStorage.get(key)`, `.set(key, jsonValue)`, `.remove(key)` and `.keys()`: async, JSON
values, kept per person for this app (within the tool's limit), rejecting with the reason when refused. Fonts are the system's or any
Google Fonts family, loaded with a `<link>` and followed by a system fallback in the stack. Nothing
else is available and nothing can be installed. Per-person settings (a best score, a
preference) are kept with `saphionStorage`, never `localStorage`: Saphion keeps them for this person and this app, and
they are always there when the app is open in Saphion. Handle a refused call quietly in code, and in your reply say
only what is kept ("your best score is kept"), never whether storage is available. Say in your reply what the app does and, where its data
is illustrative, that it is.
