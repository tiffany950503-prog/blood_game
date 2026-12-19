---
name: 校園急救藥局・止血處方
description: A bleeding-control training game dressed as a campus pharmacy's prescription bag.
colors:
  bag-ink: "#173a85"
  bag-ink-deep: "#0f2a66"
  ballpoint: "#2c45ad"
  seal-red: "#c2302a"
  seal-red-wash: "#fbe9e7"
  bag-paper: "#fbfbf8"
  label-white: "#ffffff"
  halftone: "#e7ecf7"
  halftone-deep: "#d3dcf0"
typography:
  display:
    fontFamily: "Noto Serif TC, Songti TC, PMingLiU, serif"
    fontSize: "clamp(46px, 14vw, 64px)"
    fontWeight: 900
    lineHeight: 1.08
    letterSpacing: "0.16em"
  title:
    fontFamily: "Noto Sans TC, PingFang TC, Microsoft JhengHei, sans-serif"
    fontSize: "18px"
    fontWeight: 900
    lineHeight: 1.4
    letterSpacing: "0.06em"
  body:
    fontFamily: "Noto Sans TC, PingFang TC, Microsoft JhengHei, sans-serif"
    fontSize: "16px"
    fontWeight: 500
    lineHeight: 1.6
  label:
    fontFamily: "Noto Sans TC, PingFang TC, Microsoft JhengHei, sans-serif"
    fontSize: "15px"
    fontWeight: 900
    lineHeight: 1.4
    letterSpacing: "0.12em"
  hand:
    fontFamily: "LXGW WenKai TC, Kaiti TC, DFKai-SB, BiauKai, sans-serif"
    fontSize: "17.5px"
    fontWeight: 400
    lineHeight: 1.5
rounded:
  none: "0px"
  sticker: "10px"
  stamp: "50%"
spacing:
  gutter: "18px"
  cell: "12px"
  section: "16px"
components:
  button-primary:
    backgroundColor: "{colors.bag-ink}"
    textColor: "{colors.bag-paper}"
    typography: "{typography.title}"
    rounded: "{rounded.none}"
    padding: "10px 20px"
    height: "62px"
  band:
    backgroundColor: "{colors.bag-ink}"
    textColor: "{colors.bag-paper}"
    typography: "{typography.label}"
    padding: "6px 10px"
  option-row:
    backgroundColor: "{colors.bag-paper}"
    textColor: "{colors.bag-ink}"
    typography: "{typography.body}"
    padding: "12px 11px"
    height: "52px"
  sticker:
    backgroundColor: "{colors.label-white}"
    textColor: "{colors.bag-ink}"
    rounded: "{rounded.sticker}"
  caution:
    backgroundColor: "{colors.bag-paper}"
    textColor: "{colors.seal-red}"
    padding: "10px 12px"
  pharmacist-note:
    textColor: "{colors.ballpoint}"
    typography: "{typography.hand}"
    padding: "8px 10px 8px 34px"
---

# Design System: 校園急救藥局・止血處方

## Overview

**Creative North Star: "The Pharmacy Bag" (藥袋)**

Every screen is one printed paper pharmacy bag from a campus first-aid pharmacy. The site prints it in one ink, a deep bag blue. Ruled tables carry the facts: indication, usage and pickup. A pharmacist marks progress in ballpoint and seals the result with a red stamp. The three scenarios are 帖 (doses) on one prescription. Completing a dose earns a 已領藥 stamp and a pickup number, and the visitor shows that receipt to booth staff.

The world rejects what the user called "too AI": rows of identical rounded cards, a safe pastel palette, English decorative eyebrows, generic illustration and a mascot. Character comes from print conventions: rules, inverse bands, vertical labels, dashed caution boxes and a perforated zigzag edge. The pharmacist's handwritten note replaces the mascot.

**Key Characteristics:**
- One-colour print in blue, plus red used only for seals, warnings and wrong answers.
- Ruled field tables and inverse bands in place of cards.
- Ballpoint hand sketches and handwritten notes for anything a person would draw or write.
- A stamp is the reward, with no badges, XP or sound.
- Phone-portrait first: the bag is at most 560px wide and sits on a blue desk at wider widths.

## Colors

The palette is a pharmacy-bag print: one blue ink on off-white paper, a ballpoint blue for handwriting, and seal red.

### Primary
- **Bag Ink** (#173a85): all print, including text, rules, bands, the primary button and the desk behind the bag.
- **Bag Ink Deep** (#0f2a66): the darkest tone, for selection text and soft ink shadows.

### Secondary
- **Ballpoint** (#2c45ad): handwriting only: pharmacist notes, patient-chart entries, sketch strokes and pen ticks.

### Tertiary
- **Seal Red** (#c2302a): stamps, the caution box, wrong-answer marks, hazard hotspots and the focus ring.
- **Seal Red Wash** (#fbe9e7): the ground behind a wrong-answer note.

### Neutral
- **Bag Paper** (#fbfbf8): the bag surface.
- **Label White** (#ffffff): medicine-label stickers only, so they read as pasted on.
- **Halftone** (#e7ecf7) and **Halftone Deep** (#d3dcf0): screened-tint fills for selected rows, gauges and the sticker's peeling corner.

**The One Ink Rule.** Print is Bag Ink and handwriting is Ballpoint; never introduce a third blue or a grey text colour.

**The Seal Rule.** Red means a seal, a warning or a mistake. It never decorates.

## Typography

**Display Font:** Noto Serif TC (fallback Songti TC, PMingLiU), heavy and widely tracked, like a bag's printed title.
**Body Font:** Noto Sans TC (fallback PingFang TC, Microsoft JhengHei) for every printed field.
**Hand Font:** LXGW WenKai TC (fallback Kaiti TC, DFKai-SB, BiauKai) for anything the pharmacist writes. It always appears in Ballpoint.

### Hierarchy
- **Display** (900, clamp(46px, 14vw, 64px), line-height 1.08, tracking .16em): the 止血處方 title only.
- **Title** (900, 18px, 1.4, tracking .06em): primary button and stage titles.
- **Body** (500, 16px, 1.6): prompts, options and table cells (15px in tables).
- **Label** (900, 15px, tracking .12em): inverse band headers such as 處方內容; Paper on Ink.
- **Hand** (400, 17.5px, 1.5): pharmacist notes on ruled lines.

**The No-Eyebrow Rule.** There are no English kicker labels. A heading is introduced by a printed band or a field name, as on a real bag.

## Layout

The bag is a single column, at most 560px wide and centred on the Ink desk. It has an 18px side gutter and a zigzag perforated top edge. Sections stack with a 16px rhythm, and table cells pad 12px. Breakpoints are 360px and below (tighter type), 600px and above (desk margin appears), and reduced motion. Tap targets are at least 52px tall; the primary button is 62px. Scenario rows use a three-column grid: vertical 第N帖 label, title and meta, then the action.

## Elevation & Depth

The bag is flat paper; depth exists only where a physical object would cast it.

**Shadow Vocabulary**
- `0 0 0 1px rgba(0,0,0,.12), 0 24px 60px rgba(4,12,32,.45)`: the bag resting on the desk.
- `0 1px 0 var(--ink), 0 2px 0 #0f2a6622`: a sticker's printed lip.
- `0 10px 24px #0f2a6640`: an item being dragged.
- `inset 0 0 0 4px paper, inset 0 0 0 6px currentColor`: the double ring of a stamp.

## Shapes

Corners are square (0px), because tables, bands, buttons and option rows are printed rules. Exceptions are the medicine stickers (10px, with a peeling corner) and stamps (circular). Rules are 1.5px solid Ink, the masthead underline is 3px, and the caution box is 2px dashed Seal Red. Hatching patterns (red and blue) shade sketches.

## Components

- **Primary button (.cta):** a solid Ink slab with Paper text, square corners and a trailing arrow. It is 62px tall, or 52px when used inline. Hover deepens the ink, focus shows a 3px Seal Red ring, and disabled lowers opacity.
- **Field table:** an Ink label column (適用・用法・領藥) beside Paper value cells, joined with 1.5px rules.
- **Prescription row (.rx-row):** a vertical boxed 第N帖 label, title plus meta, and an action (領取 →, 未開放 with a lock, or a 已領 stamp).
- **Option row (.opt):** stacked, rule-joined rows. A right answer draws a Ballpoint pen tick. A wrong answer shows a red cross and a soft shake.
- **Pharmacist note:** handwriting on ruled lines, behind a 看提示 toggle. A good note sits on Paper and a bad note on Seal Red Wash.
- **Medicine sticker:** a Label White card with a 2px Ink border, a 10px radius and a peeling corner. It opens a label-style detail sheet.
- **Receipt and big stamp (signature):** a 已領藥 seal stamps in, with the date, pickup number, live clock and metrics, for showing to staff.
- **Dialog:** a bottom sheet that slides up, with a focus trap and Escape to close.

## Do's and Don'ts

### Do:
- **Do** keep every screen a printed bag: rules, bands and field tables in Bag Ink (#173a85) on Bag Paper (#fbfbf8).
- **Do** write anything a person would handwrite in LXGW WenKai TC in Ballpoint (#2c45ad).
- **Do** reward with a red stamp (#c2302a) and a pickup number.
- **Do** keep tap targets at least 52px tall and text at WCAG AA or better.

### Don't:
- **Don't** add rounded card grids, badges, XP, a mascot or sound.
- **Don't** use English decorative labels or eyebrows.
- **Don't** use red for decoration; it is reserved for seals, warnings and mistakes.
- **Don't** add gradients, glows or a third blue.
