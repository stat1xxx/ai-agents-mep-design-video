# Prompts

## Full prompt (Claude)

```
Make a 34-second 1920×1080, 30 fps video that shows six AI agents designing all MEP
systems of an 8-storey office building. Professional, detailed, readable, like a real
engineering drawing set and BIM model. No intro title card. Light, clean look
(white paper, light grey background), no neon.

SCENE 1 (0–10 s) — live 2D drawing
- White CAD sheet of one floor plate (72 × 48 m, structural grid every 9 × 8 m).
- Architecture in grey: curtain wall, columns, grid lines with bubbles 1–9 / A–G,
  dimension strings (29'-6", 26'-3"), central core with stairs, elevators, restrooms,
  MECH/ELEC/DATA rooms, perimeter offices with door swings, conference rooms, pantries,
  open-office desk clusters, room labels.
- Five agents draw their systems in parallel, each growing outward from the core,
  using real drafting symbols and readable tags:
  HVAC (blue): double-line supply ducts with sizes (30×20 SA, 16×12), dashed teal
  return ducts, VAV boxes tagged VAV-1-01…, diffusers with X, flex connections.
  Plumbing (green): cold water, dashed orange hot water, dashed dark-green sanitary,
  risers CW-1 / SAN-1, WCs and sinks, pipe size labels (2½" CW, 4" SAN).
  Electrical (amber): hatched cable tray, 2×4 light fixtures, curved dashed circuit
  homeruns labeled 1A-1…, panels LP-1A / PP-1A.
  Fire protection (red): 4" FM mains, branch lines, sprinkler heads every 3 m.
  Low-voltage (purple): LV trays, data outlets (triangles), cameras, IDF-1.
- Each agent has a colored cursor with its name ("HVAC agent"…) at its drawing tip.
- Camera starts zoomed on the core and slowly pans/zooms out across the plan.
- Top-left dark chip: "6 AI DESIGN AGENTS · {live count} ELEMENTS DRAWN".

SCENE 2 (10–13.5 s) — coordination
- Zoom out to the full sheet: border, title block (AI DESIGN STUDIO, project
  8-STOREY OFFICE BUILDING, legend of all line types, north arrow, scale 1/8"=1'-0",
  sheet MC-101), plan title "LEVEL 1 — COMPOSITE MEP COORDINATION PLAN".
- Coordinator agent drops red revision clouds tagged C-01…C-20 on real duct/pipe
  crossings, then each turns green with a check. Chip counts open issues down to 0.

SCENE 3 (13.5–17.4 s) — 2D → 3D
- Seamless crossfade from the 2D sheet to a matching top-down 3D view of the same
  sheet on the ground; camera tilts to an oblique view while ducts, pipes, trays,
  columns and beams extrude up out of the drawing. Chip: "2D → 3D".

SCENE 4 (17.4–23 s) — above the ceiling
- Eye-level fly-through inside the floor, looking slightly up: shaded blue ducts,
  teal returns, green/orange pipes, red sprinkler mains with drops to heads, amber
  trays, white light panels, hanger rods, columns, beams, deck above.
  Chip: "ABOVE THE CEILING".

SCENE 5 (23–34 s) — whole building + end card
- Cut to exterior: floors 2–8 drop in one by one onto floor 1, then roof with rooftop
  units; transparent glass curtain wall with mullions, light slabs, MEP visible on
  every floor; slow orbit. Chip: "8 FLOORS · 240 × 160 FT PLATE".
- From 28.4 s a white card slides in bottom-right: "Designed by 6 AI agents
  in 4.5 hours" + stats rows (objects modeled, pipe routed, ductwork, sprinkler heads,
  light fixtures, clashes found → 0). Fade to white at the end.

MUSIC: original generated electronic track, 110 BPM, A minor (Am–F–C–G). Soft pad and
an opening arpeggio during drawing, half-time kick from ~4 s, noise riser into 13.8 s,
drop with full beat and bass at the 2D→3D moment, accents at 17.4 s, 23 s and 28.4 s,
quiet blips on clash markers, fade out at the end. Loudness −14 LUFS.

Deliver one MP4 with all metadata stripped.
```

## Short prompt (Sora / Veo / Kling)

```
Photorealistic BIM animation, 16:9. A white engineering blueprint of an office floor
plan is drawn live by five colored AI cursors: blue ducts, green pipes, red sprinkler
lines, amber cable trays, purple data lines, with readable CAD labels and symbols.
Red revision clouds appear on clashes and turn green. The drawing tilts into 3D and
the systems extrude into shaded ducts and pipes. Smooth drone fly-through under the
ceiling among ducts, pipes, sprinklers and light panels. Then eight floors stack into
a glass office tower with visible MEP systems on every floor, slow orbit, clean light
grey background, professional architectural visualization style.
```

Video generators cannot render small readable drawing text or hold an exact 34-second
timeline, so the full prompt (or this repo) is the way to get this level of detail.
