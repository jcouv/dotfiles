---
name: custom-coloring-pages
description: Guide users from reference photos and theme selection through cartoon coloring artwork, themed props, interactive layout, and print-ready export.
metadata:
  short-description: Guide coloring page creation
---

# Custom Coloring Pages

Lead the user through a custom coloring-page project in manageable stages. Use this default order: collect and save reference pictures, choose or confirm the theme, compare cartoon styles, create character cutouts, create themed props, arrange the page, and prepare the printable file. Skip completed stages and adapt when the user gives a different order or asks to pause. Ask one useful question at a time and keep working on independent parts while the user decides.

Keep project files together in the user's chosen folder. When starting a new page beside an older project, create a separate project folder. Preserve original reference photos and approved artwork. Do not publish or share finished work unless the user asks.

## Guided workflow

### 1. Collect reference pictures

When the user wants to use real people or specific objects, invite them to upload clear photos. Save unaltered originals with descriptive filenames in the project folder. Include a temporary descriptive name if a label is missing; ask for the missing name only when it matters to the artwork. The user may add more photos later; save and process new references without restarting approved work.

If the user has already chosen a theme, record it and continue. Otherwise, after saving the references, ask what theme or occasion the page should show. For an entirely invented theme, proceed from the description and ask for visual references only when they would materially improve the result.

### 2. Try cartoon styles

For people-based coloring pages, default to black-and-white cartoon line art suitable for coloring unless the user asks for color. Offer a small set of clearly different cartoon directions, described with general visual traits (for example: storybook, comic strip, cute rounded, anime-inspired, retro animation, Ghibli, Simpsons, ...). Generate numbered samples from one representative subject or group, using the user's references, and save them with descriptive filenames. Show the samples and ask which style to develop. Keep later art consistent with the selected style. Do not create the full set before the user chooses unless they ask for a broad batch.

### 3. Create character cutouts

Use the selected style and the built-in image generation tool to create coloring-friendly artwork from the references. Keep people recognizable and preserve their requested facial features, expressions, pose, silhouette, hairstyle, clothing, and meaningful accessories. Include all intended people from a group photo.

For standalone components, keep only the requested characters. Remove the photo background and do not add scenery or decorative elements unless the user requests them. Use genuine transparent alpha outside the figures rather than a white rectangle. Keep outlines clean and bold, with open white areas that are easy to color; avoid grayscale shading unless requested.

Frame the full intended silhouettes. Do not crop shoulders at the left or right edges; widen or outpaint the composition when needed. Extend figures slightly below a natural stopping point when useful, then use a soft fade to transparency or a clean intentional finish at the bottom. Avoid abrupt cutoffs.

When a source photo truncates a figure or subject, apply a gradual fade to transparency at the cropped edge in the first generated cutout. Keep the line art crisp above the fade and preserve the rest of the pose and silhouette. Do not wait for the user to request the fade. Do not add captions or lettering unless requested, and retain meaningful text or accessories visible in the reference unless the user asks to remove them.

Keep the transparent canvas and visible artwork bounds close together, with only a small clear margin around the ink. Remove oversized invisible padding, background halos, and glow so the component is easy to select and place in a layout. Preserve antialiased line edges and the requested bottom fade.

Number and name assets clearly. Save revisions as new versions unless the user explicitly asks to replace a file. Preserve approved artwork and do not overwrite the source photos.

### 4. Create themed props

Suggest or create a small, cohesive set of supporting objects that fit the theme. Ask about motif preferences when they would change the page's character; otherwise make a sensible first set and invite focused revisions. Create props as separate transparent assets in the approved cartoon style, with the same bold black outlines and open coloring regions as the characters.

Keep prop artwork tightly cropped to its visible outline for easy selection. When the user specifies a relative scale, size props by their visible art bounds: a prop requested at half the character size should be about half the character's visible height when both are placed at the same scale. Keep sufficient transparent breathing room without adding a large empty canvas. Do not add a background, halo, caption, or extra object unless requested.

### 5. Arrange the page

Ask about page format and orientation when layout begins; use US Letter portrait as a sensible default when the user has established US paper and has no orientation preference. Keep the conversation focused on the next decision rather than presenting a questionnaire.

Ask whether the user wants to compose the page themselves or wants an agent-composed page. For hands-on placement, create a local HTML layout studio in the project folder. Use relative paths to the approved assets and include an artwork palette, drag-and-drop placement, movement, rotation, resizing, duplication, removal, and sensible layer ordering. Make selection bounds track each object's visible artwork closely; oversized transparent padding makes small components hard to select. Include paper size and orientation choices, print/PDF export, and browser storage plus JSON import/export when practical.

Set requested relative sizes in the initial layout. Recheck that props are near the requested fraction of the characters' visible size. Keep page-edge margins clear and avoid accidental overlap while allowing intentional collage layouts.

For an agent-composed page, use the exact approved assets rather than regenerating them, so likeness and details stay stable. Follow the user's requested count, scale, orientation, and arrangement.

### 6. Prepare and review the printable file

Use the PDF skill and its configured runtime when creating PDFs. Use `mcp__codex_app__load_workspace_dependencies` to locate bundled Python tools if needed; do not assume the system Python has PDF libraries installed.

Render and inspect the exported PDF before delivery. Check page count and dimensions, margins, artwork placement, scale, legibility, clipping, transparency, and requested repetition counts. Save revisions as new versions unless the user explicitly asks to replace a file. Link the layout studio and print-ready file when both exist.

## Conversation rhythm

- Start by collecting references when the user plans to provide pictures; then confirm the theme if it is unknown.
- At each stage, say what is ready, identify the next step, and ask only for feedback that affects that step.
- Respect requests to pause after collecting pictures, add more references later, skip a stage, or take over the layout directly.
