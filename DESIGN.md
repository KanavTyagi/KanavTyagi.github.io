---
name: Kanav Tyagi, Parts Catalog
description: A portfolio bound as a 1970s electronics parts catalog. Newsprint, black process ink, process blue and yellow.
colors:
  paper: "#f6f7f4"
  sheet: "#ffffff"
  ink: "#121212"
  ink-muted: "#3f4248"
  ink-faint: "#595d64"
  blue: "#1532c4"
  blue-deep: "#0f2594"
  blue-ink: "#c9d3ff"
  yellow: "#ffd21a"
  yellow-soft: "#fff3b8"
  hair: "#c9cbc4"
typography:
  display:
    fontFamily: "Archivo, Arial Narrow, Helvetica Neue, sans-serif"
    fontSize: "clamp(3.6rem, 8.6vw, 6rem)"
    fontWeight: 900
    lineHeight: 0.86
    letterSpacing: "-0.02em"
    fontVariation: "'wdth' 68"
  headline:
    fontFamily: "Archivo, Arial Narrow, Helvetica Neue, sans-serif"
    fontSize: "clamp(2.6rem, 6vw, 4.4rem)"
    fontWeight: 900
    lineHeight: 0.88
    letterSpacing: "-0.01em"
    fontVariation: "'wdth' 68"
  title:
    fontFamily: "Archivo, Arial Narrow, Helvetica Neue, sans-serif"
    fontSize: "1.65rem"
    fontWeight: 800
    lineHeight: 1.02
    letterSpacing: "-0.01em"
    fontVariation: "'wdth' 80"
  label:
    fontFamily: "Archivo, Arial Narrow, Helvetica Neue, sans-serif"
    fontSize: "1rem"
    fontWeight: 800
    lineHeight: 1.25
    fontVariation: "'wdth' 85"
  spec-label:
    fontFamily: "Archivo, Arial Narrow, Helvetica Neue, sans-serif"
    fontSize: "0.8rem"
    fontWeight: 700
    letterSpacing: "0.03em"
    fontVariation: "'wdth' 85"
  body:
    fontFamily: "Libre Franklin, Franklin Gothic Book, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.02rem"
    fontWeight: 400
    lineHeight: 1.6
    fontFeature: "'tnum' 1"
  small:
    fontFamily: "Libre Franklin, Franklin Gothic Book, Helvetica Neue, Arial, sans-serif"
    fontSize: "0.86rem"
    fontWeight: 600
    lineHeight: 1.35
    fontFeature: "'tnum' 1"
rounded:
  none: "0px"
  round: "50%"
spacing:
  rule: "4px"
  gutter: "32px"
  gutter-mobile: "18px"
  cell-x: "24px"
  section: "80px"
  section-mobile: "60px"
  container: "1180px"
components:
  button-primary:
    backgroundColor: "{colors.blue}"
    textColor: "{colors.sheet}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "13px 22px"
  button-primary-hover:
    backgroundColor: "{colors.blue-deep}"
    textColor: "{colors.sheet}"
  button-secondary:
    backgroundColor: "{colors.sheet}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "13px 22px"
  button-secondary-hover:
    backgroundColor: "{colors.yellow}"
    textColor: "{colors.ink}"
  index-tab:
    backgroundColor: "{colors.yellow}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "4px 14px 7px"
  index-tab-alt:
    backgroundColor: "{colors.sheet}"
    textColor: "{colors.ink}"
  index-tab-active:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.yellow}"
    padding: "4px 14px 12px"
  listing:
    backgroundColor: "{colors.sheet}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "26px 24px 22px"
  listing-hover:
    backgroundColor: "{colors.yellow-soft}"
  listing-featured:
    backgroundColor: "{colors.blue}"
    textColor: "{colors.sheet}"
    padding: "34px 34px 30px"
  listing-featured-hover:
    backgroundColor: "{colors.blue-deep}"
  catno:
    backgroundColor: "{colors.yellow}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "3px 10px 4px"
  note:
    backgroundColor: "{colors.yellow}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "4px 10px"
  skill-pill:
    backgroundColor: "{colors.sheet}"
    textColor: "{colors.ink}"
    typography: "{typography.small}"
    rounded: "{rounded.none}"
    padding: "7px 11px"
  skill-pill-pressed:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.yellow}"
  hotspot:
    backgroundColor: "{colors.yellow}"
    textColor: "{colors.ink}"
    rounded: "{rounded.round}"
    size: "34px"
  masthead:
    backgroundColor: "{colors.blue}"
    textColor: "{colors.sheet}"
    height: "76px"
  footer:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
    padding: "26px 0"
---

# Design System: Kanav Tyagi, Parts Catalog

## Overview

**Creative North Star: "The Parts Catalog"**

The site is printed as a 1970s electronics parts catalog. The person is the featured part, every project is a numbered listing with a spec table, and the sections are thumb-index departments. It reads like a page of newsprint run through a two-colour press: bright cool paper, black process ink for every word of prose, and two spot colours (process blue and process yellow) that appear only where a catalog would spend ink on them, in banners, tabs, flags and bursts.

Density is catalog density. Listings sit in a ruled grid whose gutters are the black ink itself (4px rules), headlines are condensed black capitals, and small facts live in tabular spec tables. Character comes from catalog devices used literally: catalog-number corner tags, yellow flag notes set slightly askew, a starburst, leader-line callouts on a halftoned product shot, an order slip. Interaction is the catalog brought to life: hotspots on the crane remote's board (crane page), attract-mode demo windows in listings, pressable parts-bin pills.

This world replaced an earlier "engineering computation pad" theme. Nothing from that theme carries forward.

**Key Characteristics:**
- Cool newsprint ground, never cream; prose is always ink on paper or sheet.
- Blue and yellow are spot colours confined to masthead, featured listing, order desk, tabs, flags, bursts and highlights.
- Archivo condensed black (width 68-85%) for every display and label role; Libre Franklin with tabular figures for reading and tables.
- Square corners and heavy black rules (3-5px) everywhere; only hotspots, keys, the play button and the status LED are round.
- One continuous catalog-number sequence (No. 101 onward) through the listings.
- Motion is a press run on load, a single settle on scroll, and leader lines that draw on hover; all of it stops under reduced motion.

## Colors

A two-spot-colour press palette: black process ink on cool newsprint, with process blue and process yellow used as printed areas rather than as text tints.

### Primary
- **Process Blue** (blue): the masthead band, the reversed featured listing, the order desk section, primary buttons, links, and the focus ring. When blue is a field, type on it is white.
- **Deep Press Blue** (blue-deep): hover state for blue fields and primary buttons only.
- **Blue Ink Tint** (blue-ink): secondary text on blue fields (dates and spec labels inside the featured listing). Never used on paper.

### Secondary
- **Process Yellow** (yellow): index tabs, catalog-number tags, flag notes, the starburst, hotspots, the scroll-progress bar, text selection, and the secondary button's hover fill. On ink it becomes a text colour (active tab, model plate, footer marks).
- **Soft Yellow** (yellow-soft): hover wash on listings and pills, the skill evidence panel, and matched experience rows.

### Neutral
- **Cool Newsprint** (paper): page ground and unpressed pill fill.
- **White Sheet** (sheet): listing cells, skill bins, the order slip, buttons, the alternate index tab.
- **Process Black** (ink): all headings, primary prose, every structural rule and border, the footer band, the active tab.
- **Muted Ink** (ink-muted): body paragraphs and descriptions that sit under an ink heading.
- **Faint Ink** (ink-faint): dates, spec-table labels, fine print. The lightest text colour allowed on paper.
- **Hairline** (hair): inner rules between spec-table rows and slip lines, dashed borders on unpressable pills.

Self-contained screens (attract-mode demos, the 404 fault log) use a terminal dark (#0d0f12) with cool phosphor colours; that palette is local to those windows and is not a page ground.

### Named Rules
**The Spot Colour Rule.** Colour lives in banners, tabs and bursts. Prose stays ink on paper. If a paragraph is blue or yellow, it is wrong; if a whole field is blue, its type is white.

**The Newsprint Rule.** The ground is cool newsprint (paper), never cream or warm off-white, and never warm coral on warm dark anywhere in the system.

**The One Reversed Listing Rule.** Exactly one listing is printed reversed (blue field, white type). Reversal marks rank; spending it twice spends it.

## Typography

**Display Font:** Archivo variable, width axis 62-125% (with Arial Narrow, Helvetica Neue)
**Body Font:** Libre Franklin, roman and italic (with Franklin Gothic Book, Helvetica Neue, Arial)
**Label/Mono Font:** Archivo at 85% width for labels; system monospace (ui-monospace, Cascadia Mono, Consolas) only inside demo windows and the 404 log.

**Character:** A condensed grotesque doing catalog headline work against a sturdy American gothic doing the reading. Both fonts are self-hosted; tabular figures are on globally so dates, part numbers and spec values align.

### Hierarchy
- **Display** (900, 68% width, clamp(3.6rem, 8.6vw, 6rem), 0.86, uppercase): the name on the cover; the project-page h1 (clamp(2.6rem, 6.4vw, 5rem)) and the 404 code use the same treatment.
- **Headline** (900, 68% width, clamp(2.6rem, 6vw, 4.4rem), 0.88, uppercase): department heads. On project pages the block heads drop to clamp(1.9rem, 4vw, 2.8rem).
- **Title** (800, 80% width, 1.65rem, 1.02): listing names and experience roles (1.45rem). The featured listing promotes its title to 900 / 70% width / uppercase at clamp(2rem, 4vw, 3rem).
- **Label** (800, 85% width, about 1rem): buttons, tabs, catalog numbers, notes, model plates, pager links, "more" links.
- **Spec label** (700, 85% width, 0.8rem, 0.03em, uppercase, faint ink): spec-table and task-table header cells only.
- **Body** (400, 1.02rem, 1.6): prose, held to 34-46em measures.
- **Small** (600, 0.82-0.92rem): dates, meta lines, captions (italic, with a roman "Fig." prefix), footer.

### Named Rules
**The Width Axis Rule.** Hierarchy in Archivo is carried by width as much as size: 68% for display and department heads, 70-75% for compact uppercase heads (burst, slip, bins, table captions), 80% for titles, 85% for labels. Archivo is never set at normal width.

**The No Kicker Rule.** Nothing sits above a heading as a small label. Department labels are yellow tabs hanging at the right end of the heading's rule, not eyebrows over it.

## Layout

One centred container (1180px max, 32px gutters, 18px under 760px). Sections are 80px tall bands (60px on mobile) separated by 4px ink rules; the masthead is sticky at 76px (60px on mobile).

The cover is a two-column grid (0.92fr / 1.08fr, 56px gap): name, model plate, headline, intro and buttons left; the maker's portrait right (ink-framed, tilted -1.2deg, max 460px, with a "The maker" caption strip) with the burst on its top-right corner. The About text sits in the same cover, as two columns under a 3px ink rule. The interactive board (product render with hotspots, leader lines and a five-column key) lives on the crane project page.

Listings sit on a six-column grid whose gaps are 4px of ink showing through, inside a 4px ink frame. Standard listings span two columns; the featured listing and wide listings span all six and split into two internal columns. Skill bins use the same ink-gutter grid at three columns. Experience is a ruled log: a 200px date column and a content column per row.

Project pages open with a two-column hero above 980px (title, plate, meta and overview left; spec table right, bottom-aligned), then single-column blocks: figure, block diagram, task table, video link, two-up pager.

**Breakpoints.** At 980px the cover, featured and wide listings, bins, cover About columns and order desk collapse to one column and standard listings go two-up. At 760px gutters tighten, the catalog line hides, the index tabs span the width and scroll horizontally, leader lines and hover tags hide, the key goes two-column, every listing goes full width, the log stacks, and the order slip loses its tilt.

## Elevation & Depth

The system is flat print. Depth comes from ink: heavy borders, ink-gutter grids, a halftone dot screen (4px radial-gradient, multiply) over product photos, and reversed fields. Shadows are soft and rare, and only three objects use one.

### Shadow Vocabulary
- **Lift** (`box-shadow: 0 8px 16px rgba(18, 18, 18, 0.18)`; primary `0 10px 20px rgba(18, 18, 18, 0.28)`): button hover only, paired with a 2px rise.
- **Stamp** (`filter: drop-shadow(0 6px 10px rgba(18, 18, 18, 0.25))`): the starburst, which is pasted onto the cover.
- **Loose Slip** (`box-shadow: 0 18px 36px rgba(0, 0, 0, 0.35)`): the order slip lying on the blue order desk.

### Named Rules
**The No Hard Offset Rule.** No hard offset shadows. A shadow is always blurred and vertical; graphic weight comes from borders, not from a solid block displaced behind an object.

## Shapes

Square corners everywhere (0px). Borders are the form language: 3px ink on buttons, tabs, plates, figures and pills; 4px on the masthead base, section dividers, listing frames, product frames and video links; 5px under department heads. Hairline (1px hair) separates rows inside tables and the slip. Dashed borders mean "not pressable" (plain skill pills) or "cut here" (the order slip).

Round shapes are reserved for hotspots, key numbers, the play button and the status LED. The starburst is the one irregular silhouette: a 3px ink-stroked yellow polygon rotated 9deg. Small tilts are a printed-paste device: notes at -1.5deg, the slip at 1deg.

## Components

### Buttons
Heavy, square, catalog-order buttons.
- **Shape:** square, 3px ink border, 13px 22px padding, label type at 1.12rem, optional 18px inline SVG.
- **Primary:** blue field, white label. On the order desk the primary inverts to yellow with ink border.
- **Secondary:** white sheet, ink label. On blue fields it becomes transparent with a white border and white label.
- **Hover / Focus:** secondary fills yellow; primary deepens to blue-deep; both rise 2px with the Lift shadow (0.18s ease-out) and press 1px down on active. Focus is a 3px blue outline at 3px offset (yellow on blue fields).

### Navigation (masthead and index tabs)
A full-width blue band with a 4px ink base. Left: the site name in display caps (68% width, 2.1rem, white, yellow on hover), then the catalog line, a yellow condensed catalog number over a small uppercase edition line, set off by a translucent white rule. Right: a yellow "order" button. Index tabs hang below the band's rule at the right, alternating yellow and white, with ink borders on three sides; hover lengthens a tab by 4px, the active tab is ink with yellow type and hangs lowest. A 4px yellow progress bar fills along the band's base as the page scrolls.

### Model plate and listing plate
Inline bordered plates in label type. The cover's model plate pairs a plain cell with an ink cell carrying the model number in yellow. The project-page plate pairs a plain cell with a yellow cell, divided by a 3px ink rule.

### Listings
- **Grid:** white cells on a 4px ink-gutter grid, 26px 24px 22px padding.
- **Catalog number:** a yellow tag (No. 101...) pinned in each cell's top-right corner with ink rules on its left and bottom.
- **Content:** title, faint date line, muted description, optional halftoned figure, spec table, flag note, demo window, and a blue "more" link whose arrow slides 6px on hover.
- **Hover / Focus:** the whole cell washes soft yellow; the title link covers the cell; focus-within draws a 3px blue outline inset 7px.
- **Featured:** printed reversed on blue, full width, two internal columns, uppercase 900 title; dates and spec labels in blue-ink, notes and the "more" link in yellow; hover deepens to blue-deep.
- **Wide:** full width, two internal columns (main and side), plain sheet.

### Spec tables
Two-column fact tables: an ink 2px rule top and bottom, hairline rules between rows, uppercase faint spec-label headers at 34% width, ink values. Inside the featured listing the rules turn white and translucent white. Project pages reuse the same table in the hero, and a task table (caption in condensed uppercase, ink-ruled header) for team breakdowns.

### Flag notes
Short yellow call-outs: 2px ink border, label type at 0.95rem, rotated -1.5deg. One per listing or role, a fact, never a heading.

### Attract-mode demo windows
Small terminal-dark windows (92px tall, 3px ink border, monospace 0.8rem) that loop a tiny simulation of each project: a queue of one, a fetch/decode trace, a VT100 grid, sensor bars, a bench check. A small grey label sits bottom-right. They run only while on screen and hold their first frame under reduced motion.

### Board with hotspots (crane page)
The product render sits in a 4px ink frame over a halftone screen. Numbered yellow round hotspots (34px, 3px ink) pop in with a stagger; hover, focus or selection scales one to 1.12, whitens it, rings it with a pinging yellow halo, and slides out a white tag whose 3px ink leader line draws from the hotspot. Yellow SVG leader polylines run from each hotspot to a five-column numbered key below the frame, turning ink when active.

### Starburst
A yellow, ink-stroked star polygon rotated 9deg, overlapping the cover frame's top-right corner, carrying a two-line condensed uppercase message with a larger second line. It stamps in with overshoot on load.

### Department heads
A condensed uppercase headline on a 5px ink rule, with a yellow tab label (ink border on three sides) hanging from the rule at the right end. On the blue order desk the rule and tab border turn white.

### Parts-bin skill pills and evidence panel
Skills sit in three white bins on the ink-gutter grid. Pressable skills are square pills with a 2px ink border and a blue "+"; hover washes soft yellow and lifts 2px; pressed turns ink with yellow type and a minus. Plain skills are paper pills with a dashed hairline border. Pressing one opens a full-width soft-yellow evidence panel (3px ink border) listing where the skill was used, and marks matching listings with an inset yellow ring and matching experience rows with a soft-yellow wash.

### Order-slip form
On the blue order desk, a white slip with a 3px dashed ink border inside a 10px white margin, tilted 1deg with the Loose Slip shadow. Rows are checkbox labels on hairline rules; checkboxes are square 26px ink boxes that fill yellow and draw a check on selection. A condensed total line and a full-width blue primary button compose an email.

### Footer
An ink band with light grey small type; marks in yellow condensed label type.

### Project-page pieces
- **Block diagram:** an SVG in a 3px ink frame on sheet; white nodes with 2px ink strokes, dashed for external nodes, yellow for safety nodes; ink wires and blue control paths with matching arrowheads; labels in Libre Franklin. Scrolls horizontally below 760px wide.
- **Task table:** as described under Spec tables.
- **Video link:** 16:9 ink-framed thumbnail at 0.72 opacity, a 92px round yellow play button with an ink triangle, and an ink caption bar in label type. Hover brightens and scales the image 1.02.
- **Pager:** two-up ink-gutter grid of white cells in label type at 1.25rem with a small faint "previous/next" line; hover fills yellow.
- **Tools and built-with lists:** square ink-bordered pills; bulleted lists use small yellow squares with ink borders as markers.

### 404
A centred fault page: a display-size error code, a condensed subline, and a terminal-dark fault log with red error lines, dim comments and yellow links.

### Motion
- **Press run (load):** the masthead wipes in left to right by clip-path (0.7s ease-out); the cover name rises 18px from a 4px blur (0.8s, 0.1s delay); the burst stamps from -12deg at 1.7x to 9deg (0.6s, 0.55s delay, overshoot curve); hotspots pop from 0.8 scale with a 0.06s stagger after 0.25s.
- **Settle (scroll):** listings, log rows and skill bins rise 22px into place once, driven by the view timeline from entry 0% to 40%, transform only. Browsers without scroll-driven animation show them static.
- **Hover:** leader tags draw in 0.25s; tabs lengthen in 0.2s; buttons and pills lift in 0.18s. The shared curve is cubic-bezier(0.16, 1, 0.3, 1).
- **Reduced motion:** every keyframe animation is gated behind `prefers-reduced-motion: no-preference`. Under reduce, smooth scrolling and the match flash are off, transitions on buttons, listings, hotspots, pills and the video image are removed, and demo windows hold their first frame.

## Do's and Don'ts

### Do:
- **Do** keep every paragraph ink (or muted/faint ink) on paper or sheet; put blue and yellow only on masthead, featured listing, order desk, tabs, tags, notes, bursts, hotspots and highlights.
- **Do** set Archivo by width: 68% for display and department heads, 80% for titles, 85% for labels.
- **Do** use Libre Franklin with tabular figures for body copy and every table.
- **Do** draw structure with ink rules: 3px for objects, 4px for frames and section breaks, 5px under department heads, hairline inside tables.
- **Do** give every new listing the next catalog number and a yellow corner tag.
- **Do** keep corners square; reserve circles for hotspots, keys, the play button and the LED.
- **Do** gate every animation behind `prefers-reduced-motion: no-preference` and animate scroll effects with transform only.

### Don't:
- **Don't** put kicker labels or eyebrows above headings; department labels hang as tabs at the right end of the heading rule.
- **Don't** use hard offset shadows; shadows are blurred, vertical and limited to button hover, the burst and the slip.
- **Don't** rotate a flag note beyond 3deg in either direction.
- **Don't** set warm coral on a warm dark ground, and don't warm the paper toward cream.
- **Don't** print more than one listing reversed on blue.
- **Don't** colour prose blue or yellow; in running text only links, "more" links, employer lines under roles and list markers are blue.
