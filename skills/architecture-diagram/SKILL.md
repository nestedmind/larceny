---
name: architecture-diagram
description: Use when drawing, redrawing, tidying or reviewing a project's architecture diagram (system, infrastructure or service diagram, Excalidraw, a boxes-and-arrows picture for a README, demo or investor), or when a pull request adds, changes or removes a service, an outside provider or a setting a service needs.
---

# Architecture diagram

One standard for every project. The diagram shows what the code and the deploy config prove, in one visual language, so a reader can trust each box without reading the code.

The owner is the human who approves the work. The coordinator plans and checks it. The designer draws it. If your team uses other names, the roles are the same.

## Who does what

| Step | Who |
|---|---|
| 1. Gather the facts and write the notes file | Whoever the coordinator assigns |
| 2. Draw and export | The designer. If the team has no designer, the coordinator draws |
| 3. Check every element against the code, then open the PNG and look at it | The coordinator, also when the coordinator drew it |
| 4. Approve the PNG before the merge | The owner |

The coordinator's check covers the rendered PNG. Reading the `.excalidraw` source or a spec does not show a crossing or an overlapping label. Showing the owner a draft early is fine, but say that it is unchecked. It does not replace the approval in step 4.

## 1. Facts before drawing

Trace every box and every arrow to the code and the deploy config before you draw it. A README, an old diagram, a box list, a key in an example env file and what someone remembers are leads to check, and prove nothing alone. This holds when the owner says a document is accurate and there is little time.

Write `docs/architecture-notes.md` with one row for each box and arrow:

| Element | Status | Proof |
|---|---|---|
| API | running | the deploy workflow starts the `api` service |
| API to email provider | running | `EMAIL_API_KEY` is set for `api`, and `api` calls the provider's client library |
| Reminder worker | planned | the code is a stub and the deploy workflow does not start it |

- Proof is something a reader can open: a deploy workflow, an env var that the deployed service gets, a client library that its code calls. Name the file.
- Draw anything not built as planned, with dashed lines. Never draw it solid.
- If the repo cannot show whether something runs (a job installed on a machine that does not last, a service set up outside the repo), ask the owner. Until you have proof, draw it as planned and say why in its row. If the owner confirms it, the row says so, with the date.
- Look for outside calls the documents leave out, such as a bot check or an error tracker.
- Each footnote gets a row too.

## 2. One visual language

Draw in Excalidraw with its hand-drawn style, whatever tool an earlier diagram used.

**Columns, left to right:**

| Column | Holds |
|---|---|
| People | Everyone who uses the product |
| Edge | Proxy, gates and bot checks |
| Services we run | Our web apps, APIs and workers |
| Data | The databases, caches and queues we run |
| Outside providers | What other companies run |

A bot check or gate that an outside provider runs sits in the edge column.

**One box per outside provider.** The label gives its name and what it does for the project. A provider with two jobs gets one box that names both, such as "photos and database backups", with one arrow per flow. If one job runs and the other is planned, the box is solid, the planned arrow is dashed, and the label marks that job as planned.

**Legend.** Every diagram has a legend with these four entries, and the same entry looks the same in every project:

| Entry | Means |
|---|---|
| Running | Built, and the deploy config starts it or deployed code calls it |
| Planned | Not built, or not proven to run |
| New | Built, and added since the last approved diagram. A first diagram may have none, and keeps the entry |
| Bypass | A path that skips a layer the reader would expect it to pass, such as a browser that loads from a provider without passing the edge |

**Fixed colours.** Use these values in every project. A box's colour follows who it is and who runs it, never its column: a bot check another company runs is an outside provider, in the edge column. The legend also keys these box colours.

| Box | Fill | Stroke | Line |
|---|---|---|---|
| Person | `#fff4e6` | `#e8590c` | solid |
| Running, ours (edge, services and data) | `#e7f5ff` | `#1971c2` | solid |
| Outside provider | `#f3f0ff` | `#6741d9` | solid |
| New, replaces the colour of its kind | `#ebfbee` | `#2f9e44` | solid |
| Planned, replaces the colour of its kind | `#ffffff` | `#868e96` | dashed |

| Arrow | Stroke | Line |
|---|---|---|
| Running | `#1e1e1e` | solid |
| New | `#2f9e44` | solid |
| Planned | `#868e96` | dashed |
| Bypass | `#e03131` | dotted |

A bypass keeps the bypass style when it is new. A planned bypass is drawn as planned, with "bypass" in its label.

Every box has stroke width 2, roughness 1, a solid fill style and rounded corners. Text is `#1e1e1e` in the Virgil font (`fontFamily: 1`).

## 3. Layout rules

- No arrow crosses another. Move boxes or reroute until none does. A line jump or bridge is still a crossing.
- Every arrow has text that says what flows along it ("signup email", "nightly backup"). "Uses" and "calls" say nothing.
- Boxes in one group are the same size.
- No arrow runs through a box, and no label covers a box or another line.
- When a link cannot be drawn cleanly, leave the arrow out and add a footnote that states the link accurately: both ends, what flows, "planned" if it is, and why it is not drawn. Mark the box with `[1]`, `[2]`. Virgil draws superscript digits badly.

**Drawing method:**

- Set a grid first: one x for each column and one y for each row. The example uses boxes of 200 by 80, gaps of 220 between columns and 80 between rows. Under about 200 between columns, arrow labels touch the arrowheads.
- Run arrows through empty grid cells and the gaps. Send a bypass around the outside.
- Keep each box label to two short lines: the name, then what it does.
- Bind each arrow to both its boxes and each label to its element, and give boxes and arrows stable ids that the notes file can name. If you generate the file with a script, use Excalidraw's `convertToExcalidrawElements` with `regenerateIds: false`, not hand-written JSON.
- Set the file's `source` field to `https://excalidraw.com`, so no local server address is saved.
- With a script over the saved file, you can check box sizes, bindings, labels, crossings and dashed lines. Still open the PNG.

## 4. Output

Both files go under `docs/`, and both are committed:

- `docs/architecture.excalidraw`, the source.
- `docs/architecture.png`, exported from that source.

Export every time with the same settings: scale 2, padding 32, white background, light mode. The pixel size is then fixed by the drawing. Record it in the notes file with the export command or steps, and check it after each export. It changes only when the canvas grows or shrinks.

- **By script, repeatable:** call `exportToBlob` from `@excalidraw/excalidraw` in a headless browser. Pass the settings, and set the scale with `getDimensions: (w, h) => ({ width: w * 2, height: h * 2, scale: 2 })`. Version 0.17.6 ignores `appState.exportScale`, so without `getDimensions` the PNG comes out at scale 1. Pin the version, and keep the script in the project.
- **By hand at excalidraw.com:** Export image, background on, dark mode off, scale 2x, PNG. The app pads differently, so the pixel size differs from a script's. Use one method for a project.

Change the source and export again. Never edit the PNG.

## 5. Merge gate

Before the merge:

1. The coordinator checks every box, arrow, footnote and line style against the notes file, and opens each row's proof in the code.
2. The coordinator opens the rendered PNG and checks it against the layout rules.
3. The owner approves that PNG. If the PNG changes afterwards, ask again.

A reviewer's approval of the pull request does not replace the owner's approval of the PNG.

## 6. Keeping it true

In the same pull request as the first diagram, add this rule to the project's `CLAUDE.md`:

```markdown
## Architecture diagram

A pull request that adds, changes or removes a service, an outside provider or a
setting a service needs also updates the diagram in the same pull request:
`docs/architecture.excalidraw`, `docs/architecture.png` and
`docs/architecture-notes.md`. Follow the `architecture-diagram` skill.
```

Add the same rule to the coders' brief, which is whatever each coder gets with a ticket. In a project with `.larceny/config.md`, add it under `rules:`, because the coordinator copies those rules into each dispatch prompt. The rule needs both places: the brief reaches the coder, and `CLAUDE.md` reaches every other session.

## 7. Worked example

[example/architecture.png](example/architecture.png) and its source [example/architecture.excalidraw](example/architecture.excalidraw) meet this standard for a made-up product. [example/architecture-notes.md](example/architecture-notes.md) is its notes file. The product, its providers and the files its notes cite do not exist. Start from the example's source for its grid, legend and footnotes.

## Red flags

| Thought | Reality |
|---|---|
| "The owner says the README is accurate" | Check it against the deploy config. Documents often describe the plan |
| "It's on the old box list, so keep it solid" | Solid needs proof in the code or deploy config |
| "Another tool is quicker" | Excalidraw, so every project's diagram reads the same way |
| "Same provider, shown twice because it does two jobs" | One box, both jobs in its label, one arrow per flow |
| "Line crossings are expected, use line jumps" | Reroute, move a box, or use a footnote |
| "Solid and dashed are enough for a legend" | All four entries, and the key for the box colours |
| "The proof is in my head or in the spec" | It goes in the notes file, which stays in the repo |
| "The diagram is done once the PNG exists" | It also needs the rule in `CLAUDE.md` and the coders' brief |
| "Someone checked it against my spec" | The coordinator checks it against the code and looks at the PNG |
