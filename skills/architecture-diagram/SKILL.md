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

**People are figures, not boxes.** A circle head, a rounded-rectangle body below it and the role written under them ("Gardener", "Plot admin").

**Frames group related boxes and say who builds or runs them:** "Services we run", "Data (we run)", "Clients (we build)", "Providers we rent". Title each frame in its top-left corner, and use only the frames the project needs. Every box sits in a frame. People have none. Outside providers may sit in one column or in a grid inside their frame, whichever keeps the arrows clean.

A bot check or gate that another company runs sits in the edge column, outside any "we run" frame, in its own frame titled "Providers we rent".

**One box per outside provider.** The label gives its name and what it does for the project. A provider with two jobs gets one box that names both, such as "photos and database backups", with one arrow per flow. If one job runs and the other is planned, the box is solid, the planned arrow is dashed, and the label marks that job as planned.

**Black lines on white, with no coloured fills.** The line style says whether something runs: solid is running, dashed is planned. Colour marks only two other things. Red marks a bypass. A muted teal outline, with a small tag, marks something new. A box's column or owner never changes its colour: the frames say who runs it.

**Legend.** Every diagram has these five entries, drawn the same way in every project:

| Entry text | Means |
|---|---|
| Running | Built, and the deploy config starts it or deployed code calls it |
| Planned: not running yet | Not built, or not proven to run |
| New | Added since the last approved diagram. It is still solid or dashed by whether it runs. A first diagram may have none, and keeps the entry |
| Bypass: skips our backend, or comes in from outside | A path that goes around our backend, such as a browser loading straight from a provider, or a call another company's system makes in to us, such as a webhook. People using the product through its front door are not a bypass |
| Frame: a titled group | The grey dashed frames |

**Fixed values.** Use these in every project.

| Used for | Stroke or text colour |
|---|---|
| Running and planned lines, box outlines, figures, box text, role names, arrow labels | `#1e1e1e` |
| New: box outline, arrow, the "new" tag, its legend text | `#0b7285` |
| Bypass: arrow, its label, its footnote, its legend text | `#c92a2a` |
| Frame outline | `#868e96` |
| Frame titles, other footnotes, the Frame legend text | `#495057` |

| Element | Style |
|---|---|
| Box, figure | Fill `#ffffff` so lines behind it do not show, fill style solid, width 2, rounded corners (`roundness` type 3) |
| Frame | Dashed, width 1, transparent fill, corner radius 24 |
| Arrow | Width 2, one arrowhead, straight or right-angled (`roundness` off). Solid, or dashed when planned |
| Figure | Head: ellipse 26 x 26. Gap 4. Body: rounded rectangle 32 x 44, radius 10. Role: 16 px, centred 6 below the body |
| "new" tag | The word `new`, 13 px, inside the box's top-right corner, 10 from the right and 6 from the top |
| Text | Virgil (`fontFamily: 1`). Title 28 px. Box labels, frame titles, legend and footnotes 16 px. Arrow labels 14 px |

All elements have roughness 1. A frame is dashed like a planned box, and differs by being grey, thinner and rounder, with a title and boxes inside.

The styles combine. A planned bypass is red and dashed. A new bypass stays red, with "new" in its label. A new arrow is teal and has no tag.

## 3. Layout rules

- No arrow crosses another. Move boxes or reroute until none does. A line jump or bridge is still a crossing.
- Every arrow has text that says what flows along it ("signup email", "nightly backup"). "Uses" and "calls" say nothing.
- Boxes in one group are the same size.
- No arrow runs through a box, and no label covers a box, a line (its own too) or a frame's edge or title.
- When a link cannot be drawn cleanly, leave the arrow out and add a footnote that states the link accurately: both ends, what flows, "planned" if it is, "bypass" if it is one, and why it is not drawn. Mark the box with `[1]`, `[2]`. Virgil draws superscript digits badly.

**Drawing method:**

- Set a grid first: one x for each column and one y for each row. The example uses boxes of 200 by 80, gaps of 220 between columns and 80 between rows. Under about 200 between columns, arrow labels touch the arrowheads. A frame has 32 of padding at the sides and bottom, and 44 above its first box for the title.
- Run arrows through empty grid cells and the gaps. Send a bypass around the outside, above or below every frame.
- Keep each box label to two short lines: the name, then what it does.
- Bind each arrow to both its ends and each box label to its box. For a person, bind to the figure's body.
- Make each arrow label a separate text element beside its line: above a horizontal run, to the right of a vertical one. Excalidraw puts a bound arrow label on top of the line. A separate label stays behind when its arrow moves, so move it too.
- Give boxes, bodies and arrows stable ids that the notes file can name, and name an arrow's label `<arrow id>-label`. If you generate the file with a script, use Excalidraw's `convertToExcalidrawElements` with `regenerateIds: false`, not hand-written JSON.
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

[example/architecture.png](example/architecture.png) and its source [example/architecture.excalidraw](example/architecture.excalidraw) meet this standard for a made-up product. [example/architecture-notes.md](example/architecture-notes.md) is its notes file. The product, its providers and the files its notes cite do not exist. Start from the example's source for its grid, figures, frames, legend and footnotes.

## Red flags

| Thought | Reality |
|---|---|
| "The owner says the README is accurate" | Check it against the deploy config. Documents often describe the plan |
| "It's on the old box list, so keep it solid" | Solid needs proof in the code or deploy config |
| "Another tool is quicker" | Excalidraw, so every project's diagram reads the same way |
| "Same provider, shown twice because it does two jobs" | One box, both jobs in its label, one arrow per flow |
| "Line crossings are expected, use line jumps" | Reroute, move a box, or use a footnote |
| "Solid and dashed are enough for a legend" | All five entries |
| "A colour for each kind of box reads better" | No coloured fills. Frames group, line styles show status, and only new and bypass have a colour |
| "The webhook arrives through our proxy, so it is a normal path" | It comes in from outside. It is a bypass, in red, drawn or footnoted |
| "The proof is in my head or in the spec" | It goes in the notes file, which stays in the repo |
| "The diagram is done once the PNG exists" | It also needs the rule in `CLAUDE.md` and the coders' brief |
| "Someone checked it against my spec" | The coordinator checks it against the code and looks at the PNG |
