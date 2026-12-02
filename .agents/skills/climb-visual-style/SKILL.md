---
name: climb-visual-style
description: The ClimbUK, ClimbGroup and Climb27 visual identity for anything made to be seen - web sections, emails, social graphics, video, slides, wallpapers, call backgrounds, print, merch, signage and stage screens. Load it whenever you design, generate, lay out, recolour or review a visual asset for these brands, in code or in a design app, and pair it with climb-voice for any words on the asset.
license: Proprietary
metadata:
  owner: ClimbGroup marketing
  tokens: tokens/brand.tokens.json
  sources: the ClimbUK brand book, the Climb27 homepage and affiliate page, the decision that every asset ships with sources the team can edit in free tools (October 2026), the decision to keep team-only material in an internal folder that is never published (October 2026), the review of the posts for an organiser ClimbUK partners with (October 2026), the reviews of the Climb27 flyers (October 2026), the review of the Climb26 sales brochures (October 2026), the two reviews of the Climb27 sales brochures (October 2026), the two reviews of the partners web pages (October 2026) and the rebuild of the partner and exhibitor web pages from the Climb27 packs (October 2026)
  version: "1.14"
---

# ClimbUK visual style

**A festival poster with a clear next step.** Full festival: fun, punchy, exciting. Real crowds under stage light, huge uppercase type with one word in orange and one in italic, stickers slapped on, logos and names drifting past, and Climb Orange that glows. Never a corporate conference look. The reference point for ambition is Slush (the atmosphere, never the formats or the artwork); the reference for feel is the Climb27 homepage and the affiliate page (climb-uk.com; original motif vectors in `reference/motifs/`).

All values come from `tokens/brand.tokens.json` (CSS in `tokens.css`, SCSS in `_tokens.scss`). Never type a hex value that is not in that file. `#EC752A` is retired: if you find it, replace it with `#E8712A`.

## The five rules

1. **Dark first.** Default ground is Dark Brown `#1E0F05` or Charcoal `#242322`. Light grounds (White, Light Grey) are for reading-heavy pieces: documents, long emails, forms.
2. **Orange leads, it does not flood.** One orange button or call to action per section, slide, post or screen. Around it, orange markers are welcome: an orange word, the short orange rule, a sticker, a glow. Full orange grounds are for the big moments: the partner pitch, the final call to action.
3. **Type does the shouting.** Montserrat Bold or Black, uppercase for display lines, tight leading (0.98 to 1.1), slightly negative tracking. One word in Climb Orange and one in italic per headline ("THE FESTIVAL FOR BUSINESS *GROWTH*.", with FESTIVAL in orange); every headline opens positive (climb-voice, Headlines and titles). A short orange rule or a tracked eyebrow sits above. Open Sans for everything you read. Never more than two sizes of display type on one view.
4. **Real people, real light.** Photography of actual attendees, speakers and stage moments, with consent: laughing faces, orange lanyards, branded backdrops, crowds, close conversations. Full colour under a Dark Brown fade where text sits; dense photo walls rather than one lonely picture. No stock handshakes, no empty rooms, no generic skylines, and nothing that can be misread out of context (a hug that looks like a struggle). Pick photos that show a fair mix of people (women and men, ages, backgrounds), never a frame filled by one group. A cover is one photo or a three-photo header (one big, two stacked beside it). When a web page has a matching pack (the partner pack for partnership pages, the exhibitor pack for exhibitor pages), use the photos the pack chose for each part, in the same part, and set its headlines with the pack's orange and italic words.
5. **Contrast is not optional.** Pick a preset (below) and use its pairs. White on Climb Orange only at 19px bold or larger (or the print equivalent: 14pt bold). Check anything new against the tokens build.

**Use each image once per page or composition.** Every photo and decorative illustration must be unique across the whole piece, including separate sections, collages and the closing call to action. A different crop, colour treatment, filename or URL of the same source image still counts as a repeat. Choose a different image or remove the extra placement. Check the whole desktop and mobile layouts; mutually exclusive responsive renditions of the same placement count as one use.

## Grounds and pairs (the five presets)

| Preset | Ground | Text | Headings | Links | Orange you may use | Primary button |
| --- | --- | --- | --- | --- | --- | --- |
| 1 White | #FFFFFF | Body Slate #4D5B7C | Charcoal #242322 | #A94B12, underlined | Small: #C55308. Large: #E8712A | #E8712A, white 19px bold label |
| 2 Light Grey | #E9E9E9 | Body Slate #4D5B7C | Charcoal #242322 | #843A0E, underlined | Small: #B04902. Large: #D5641E | as preset 1 |
| 3 Dark Brown (default) | #1E0F05 | White | White | Orange Tint #F2AE86 | #E8712A at any size | as preset 1 |
| 4 Climb Orange | #E8712A | White, large only | White | White, underlined | none | White fill, #C55308 label |
| 5 Charcoal | #242322 | Light Grey #E9E9E9 | White | Orange Tint #F2AE86 | #E8712A at any size | as preset 1 |

Never: Light Grey or Body Slate text on any orange; Dark Brown labels on orange buttons (harder to read; use the white 19px bold label); orange on orange; Climb Orange headings on Light Grey; a lighter hover state.

## Accessibility themes and sizes

The baseline is WCAG 2.2 AA, with AAA wherever it is small and easy. Every colour and size has an AAA variant in the tokens, so a piece can switch without new values:

- **Themes:** Dark, Light, AAA-Dark and AAA-Light (`theme.*` in the tokens). On the web set `data-climb-theme="aaa-dark"` (or `dark`, `light`, `aaa-light`) on any element; the short `--climb-*` names re-point to that theme.
- **Sizes:** `data-climb-size="aaa"` switches body and small type, eyebrows, line length and touch targets to their AAA values.
- **Touch targets:** 44px (`layout.target-min`) by default. 24px (`layout.target-compact`) is the WCAG 2.2 AA minimum, kept as a variant for dense rows such as signature icons; use it only where 44px will not fit.
- A live demo of the switches: `accessibility/aaa-demo.html`.

## Graphic language

The motifs all come from the Investor Ladder (a business climbing rung by rung to its next investor) and from the stage, never from sport climbing or mountains. Use one motif family per piece, in Climb Orange or as a tone of the ground (for example white at 8 to 16 percent opacity on Dark Brown). Motifs are decoration: never put meaning only in a motif, and keep text off busy pattern areas.

- **The Ascent.** Rising steps and stacked chevrons: the rungs of the Investor Ladder, read as upward progress. Use as dividers, corner marks, progress bars, frame edges.
- **Contours.** Flowing contour rings spreading out from one point, like growth moving out from a business at the centre. Never drawn as a map or a mountain. Use as large, quiet background fields on dark grounds, on merch and on wall graphics.
- **Stage Light.** Soft beams and glows of Climb Orange and Orange Tint cutting across a dark ground. Use for Main Stage Moments, screens, video and hero images.
- **Connections.** Dots joined by fine lines, people finding each other. Use for Find Your People, networking, partner and audience pieces.
- **Highlight bar.** A solid Climb Orange bar behind or under one word of a headline: the poster and slide version of the orange word.

## Illustrations and icons

The house set is in `illustrations/` (one clean 200x200 SVG per object, with a title and description), drawn by `generators/illustrations.py`. The style: smooth, confident strokes like a tablet pen, round caps and joins, with a soft low-opacity fill shape behind each object for depth. Never crude or wobbly lines. Line and fills use `currentColor` (Climb Orange by default through `--doodle-ink`); cut lines use `--doodle-ground` (Dark Brown by default), so one file works on every preset. Draw a new object in the same generator rather than by hand, so it matches. Square icons sit centred, with no registered mark.

## Festival devices

These carry the energy. Use two or three per piece, not all of them at once.

- **The orange word and the italic word** in a display line.
- **The short orange rule** (4rem by 6px, rounded) above a statement, and tracked uppercase eyebrows.
- **Stickers:** small tags tilted -3 to -4 degrees, Climb Orange with Dark Brown text (or Dark Brown with White), pinned to a card corner or a photo. A sticker on a diagonal cut sits with the cut running through its middle, and a date sticker is big enough to read first.
- **Ticket cards:** a dark glass card with stub notches cut into both sides and a dashed tear line, holding the offer and the one button.
- **Photo cards and walls:** photos with the title on top and the line at the bottom under a Dark Brown fade; a mosaic of squares with one big tile.
- **Lineups and marquees:** names set like a festival poster (biggest first, separated by orange slashes or dots) and logo rows drifting in alternate directions.
- **Past-event logo walls:** one wall for every year under one heading ("In the room at ClimbUK"), never a section per year. A partner logo made for a dark ground is recoloured to charcoal on a light wall.
- **Cut edges and glow:** a diagonal top edge from one section into the next; an orange stage-light glow in a dark corner; orange glows (not grey shadows) under orange buttons.
- **Photo fades:** a full-width photo faded to Dark Brown on the words' side (or Climb Orange on an orange section), the photo showing through on the other, ending solid so it runs into the next section. Recipes in `guidelines/photography.md`.
- **Ticket progression:** outlined offer cards with one picked out in orange, a release ladder (closed grey, open orange with "left at this price", next as dashed outlines rising with the price) and sold-out states that stay visible. Rules in `guidelines/ui.md`, "Ticket pages".
- **Outline numerals:** giant numbers in Montserrat ExtraBold (800) with no fill and a Climb Orange stroke of about 1% of the size (4px at 380px, never under 2px), letter spacing -0.04em. For section numbers 01 to 10 (decorative, `aria-hidden`, with the real heading in text beside them) and the odd big stat. One size per view, numbers only. Rules in `guidelines/ui.md`, "Outline numerals"; web classes `climb-outline-num`, `climb-outline-num-sm`, `climb-numbered`, `climb-outline-marquee`.
- **Pin cards:** white cards with the icon in a large Climb Orange disc (white ring, orange glow) over the top edge, centred title and two lines of text, and a Climb Orange edge along the foot. For lists of what is included and options to add.
- **Pull links:** a small uppercase line at the foot of a section with a down arrow, handing the reader on.

**Long sales pages stay short to read.** A page that sells to many audiences (partnerships, exhibiting) gives each audience a photo card that leads to a short page of its own (why it suits them, three quotes from people like them, the three options we recommend first, one next step), puts a row of jump links under the hero, and groups related option sets (branding, app, screens, zones) in one section of tabs rather than a section each. A quotes section always shows three. Scroll entrances slide but never start invisible, so a full-page screenshot never shows blank cards. Neighbouring sections never share a ground unless one carries on the other, and every title, card titles included, is display type: uppercase, bold, with one word in orange and one in italic. Rules in `guidelines/ui.md`, "Layout", and `guidelines/motion.md`.

Motion, elevation and UI states are in `guidelines/` (`motion.md`, `ui.md`); print colours (Pantone, CMYK, RAL) in `print.md`. On the web, all of these are ready-made as live components in `components/hub/` and as website blocks in the website module.

## Where things are in the brand pack

| Need | Folder |
| --- | --- |
| Colours, type, spacing, motion values | `tokens/` |
| Logo masters (SVG, PNG, contact sheets) | `logos/<Brand>/`, each with a README saying which variant suits which ground |
| Illustrations and background shapes | `illustrations/`, `illustrations/shapes/` |
| Social and signature icons, signature buttons | `icons/social/` |
| Event photography (consented) | `photos/` |
| Fonts (OFL) | `fonts/ttf/` and `fonts/otf/` for apps and font uploads, `fonts/*.woff2` for web pages only |
| Live, theme-switchable components | `components/hub/` |
| Asset generators (call backgrounds, wallpapers, social, email, print kits) | `generators/` |
| Previews and contact sheets | `previews/` |
| One-page key rules and the guidelines book per brand (PDF) | `pdf/one-page/`, `pdf/guidelines/` |
| Office and video templates, with install guides | `templates/office/`, `templates/video/` (motion clips in the release download) |
| Tools and skills for AI assistants | `ai/` (`kit.json`, `tools/brand_rules.py`) |
| Media kit downloads and interactive brand pages | `media-kit/`, `web/` |
| Team-only material (research, testimonial maps, sales notes): never committed or published, only on the team's computers and the team's brand centre library | `internal/` |

See `references/elements.md` for how each motif is built and scaled.

## Logo use

- Use the master files only, never a re-drawn or re-coloured copy. Variants: full colour, full colour for Light Grey grounds, reversed (dark grounds, the default), mono dark, mono white, and a tagline lockup with "The Festival for Business Growth" (no dates or places baked in).
- Wordmark colours: Climb Orange `#E8712A` and Charcoal `#242322` on light grounds; Climb Orange and White on dark grounds. On Light Grey use the grey-ground variant (Orange Large on Grey `#D5641E`).
- Square icons: the li monogram for favicons, app icons and anything under 64px; the stacked icon ("Climb / UK", "Climb / Group", "Climb / 27") for social avatars and larger squares.
- Transparent first: logos, icons, favicons and app tiles default to a transparent background; each also comes on solid White, Dark Brown and Climb Orange (`-on-white`, `-on-ground`, `-on-orange`). On orange the mark is one-colour white.
- Clear space: the height of the large "C" in Climb on every side, around the whole logo (registered mark included). Minimum width: 120px on screen, 30mm in print; below that, use the square icon.
- Never stretch, rotate, outline, add effects, or set the logo on a busy part of a photo. On photos, sit it on the darkened area or use the filter.
- **Partner of someone else's event:** when ClimbUK promotes an event it partners with, use the organiser's own graphics and imagery exactly as supplied. ClimbUK adds only its logo, a "Proud partner" line or a "Proud partner of" footer with both logos (the co-branding lockup). No ClimbUK headline, photo, recolour, sticker or festival device on their artwork, and never a white frame or border around it: keep it full bleed and full size.
  - **Logo in the artwork only when it sits cleanly.** Put the ClimbUK logo inside their artwork only where there is calm, open space for it with its clear space. Never lay a card or logo over their words, faces, tickets or call to action.
  - **Otherwise, a white banner along the bottom.** When the logo cannot sit cleanly in the artwork, add a white banner under it: the artwork stays full width above, then "Proud partner of" in small tracked Charcoal capitals, then the lockup (organiser on the left, a Light Grey rule, ClimbUK on the right). Their square 1080x1080 graphic with a 270px banner makes a 1080x1350 (4:5) post that works on LinkedIn, Facebook, Instagram and X; export a JPG as well as the PNG for Instagram. Build from their square graphic, never their portrait one, which would end up taller than 4:5.
- ClimbUK is the brand on the poster. ClimbGroup appears as the organisation (footers, legal, corporate decks). An edition mark (Climb27) leads on event pieces, with ClimbUK as the endorsement.

## Making an asset

1. Find the surface in `references/surfaces.md`: size, safe zone, format, and which preset and motif suit it.
2. Start from a brand template, never a blank canvas: Word, Excel and PowerPoint files from `templates/office/<Brand>/`, video titles, lower thirds, LUT and loops from `templates/video/<Brand>/`, and design-app swatches from `tokens/tokens.css`.
3. Lay out: ground or photo, one display line (with its orange word and italic word), one or two festival devices or one motif, the logo in its corner, one call to action if the surface has one.
4. Write any words with the climb-voice skill and run its checker. Before the venue announcement, no venue or city on anything.
5. Check: contrast pairs, safe zone, logo clear space, file name and format from the surface table.

Sales brochures (exhibitor, partner, sponsor) follow the Climb26 exhibitor brochure, the one the team liked: 16:9 pages, photo-led, orange label boxes for the big lines, stand renders with a round size badge, prices in a solid box, and real quotes from people who came. Partnerships are shown as options to build from (a level, things to own, extras to add), never as fixed tiers with long text pages. The only figures are channel reach (newsletter readers, monthly website and social views) and attendee follow-through, written as floors ("40k+"), from the source data. The current set is in `pdf/brochures/`. What every partnership includes, the Headline Partner extras and the NatWest multi-year partnership are listed in `guidelines/press-and-partners.md`, "What a partnership includes".

In a sales document, vary the grounds: Dark Brown on two pages at most, and never two pages in a row on the same ground (white, Light Grey, orange, Charcoal, Dark Brown). Print at least 20 real testimonials in each document, every one different; never repeat a quote inside one document. Two quotes from the same person or organisation never sit on the same page or on neighbouring pages. Give the exhibitor brochure a page on simplicity: order on the website, and the stand is built and ready on the day, so exhibitors just bring their laptop and products. Show exhibitors in action on every page that has photos, and use a real photo of each stand type. The closing page centres its QR code in its own white card, beside the headline and the button. Never put reading text on an orange page: body copy, lists and quotes go on White, Light Grey, Charcoal or Dark Brown, and orange pages carry only big white lines. On a dark page, cards are one step lighter than the page. In a row of stand cards every card has a description and the prices share one line. Lists are at least 24px on a 1920px page. The starter pod uses a plain render; custom pod photos belong with the expo stand. Consultants go in the pods, not the marketplace, and social enterprises get a marketplace option. The closing page carries one logo (Climb27, never beside ClimbUK) and centres its contact lines, with the web address as www.climb-uk.com/partnerships. Photos match the page (stage pages use stage, awards and crowd photos), and each stand or organisation appears at most once on a page. Leave at least `space-7` (48px on a 1920px page) between a paragraph and the list or cards under it, and around every quote box. Never leave an empty block on a page: when a column ends early, extend the photo wall, enlarge a photo or add a quote. Conversation photos keep both people in frame, and photos of signs and branding keep every logo in frame: match the tile to the photo, never zoom a sign until its logos are cut. Icon cards are centred, with two lines of text at most and the icon as a pin: a large Climb Orange disc with a white ring sitting over the card's top edge. Photo cards carry no icons. Quotes go together on one page and photos get a full page of their own. The closing page is the poster: Climb Orange over a crowd or stage photo under the orange fade, a huge white headline, a round Dark Brown button and one white card holding the QR code and contact lines. Show each partner option with a real photo from the latest edition (Climb26 now), never an older one.

These rules hold on every platform. When the asset is built for a particular platform, also load that platform's own skill if the pack has one (for an Odoo website: `climb-odoo-pages`), and only then.

## Editable sources

Everything the brand makes can be edited by the team with free tools. Every file in the pack (each PDF, slide deck, spreadsheet, document, image and logo) has a copy file beside it, and every piece of artwork also has a layered SVG. The finished PDFs, PNGs and Office files still ship as they are: the editable sources sit next to them so the team can change a piece in an editor and rebuild it.

- **Words**: the copy file, `<name>.copy.md`, with the climb-voice skill's section markers (that skill's `references/copy-files.md`). The build reads it. One copy file covers every file with the same words (a PDF and its SVGs, a logo on each ground); its `output:` line lists them. An image with no words gets an `@alt` section with its alt text.
- **Vector artwork** (flyers, posters, social graphics, banners, icons, call backgrounds): always a layered SVG master beside the PDF or PNG.
  - **Group by what belongs together on the page**, not by kind of element. On the back of a flyer each reason row is its own group holding its icon, title and text (`reasons > reason-1 > icon, title, text`), each photo in a strip is its own group, and the band at the foot holds its ground, button, link and QR code. Never one group of all the text and one of all the images.
  - **Levels**: the top level is the side or the main area (`photo`, `text`, `band`, `background`); these become layers in Inkscape. Inside them, one group per row, card or block, then one per part.
  - **Names**: each group's `id` and `inkscape:label` follow the copy file's section names (`front.headline`, `back.reason`), and each text element has `data-copy="<section name>"`.
  - Keep text as live text in Montserrat and Open Sans (installed from `fonts/`), never converted to outlines.
  - Link photos from `photos/` rather than embedding them. The photo sits full size inside a clip the size of its frame, so moving it changes the crop, and any fade is an editable gradient above it.
  - It opens in Inkscape and Affinity, both free, and in Illustrator, Figma and Penpot.
  - A print build gets this from `tools/svg/`: tag each element with `data-layer="back/reasons/reason-1/title"` (and `data-copy`) in the page, and the renderer writes the SVG next to the PDF.
- **Print**: the press-ready PDF is the printer's file, built from the sources above, not the file to edit.
- A native file for one app (`.af`, `.ai`, `.psd`, `.fig`) is saved by a person in that app when they want one; the open source stays the master.

## Before you finish

- Check image uniqueness across the whole piece, including photos and decorative illustrations. Compare the source images, not only their filenames.
- Every colour is a token. No `#EC752A`.
- The asset has its editable sources beside it: its copy file and, for artwork, a layered SVG grouped by row and block, with groups named by the copy file's sections. The finished PDF or PNG ships too.
- One orange call to action per view, with orange markers around it, and it still feels like a festival, not a conference.
- Put buttons in their own block (a `p` or `.climb-ctas` row) with at least 24px (`space-5`) above any list or paragraph. Never place a button straight against a list. In a row of cards (offers, stands, plans), every button sits on one shared line: the card is a flex column, its last block gets `margin-top: auto`, and the highlighted card is never raised at rest.
- In a PDF or print file there are no CSS shadows, glows or filters: they print as boxes. Use flat edges and rings instead.
- Text meets its contrast pair at the size it will be seen (screens and signage: check at viewing distance). Hand-held print (flyers, leaflets, programmes) uses 12pt or larger for every line, with bleed of 5% of the shorter trim edge (at least 3mm): see `guidelines/print.md`. Logos sit on a calm ground (a fade or solid), never over hands or faces; move the photo down to make room rather than shrinking the logo.
- On a ticket page the next step (a ticket or call button) is never more than two scrolls away, and release or sold-out states are written in words, not colour alone.
- The file is named `<brand>_<surface>_<variant>_<size>.<ext>`, for example `climb27_zoom-bg_stage-light_1920x1080.png`.
- Anything you show as a preview exists in the brand pack (and the shared brand hub) as a real file, not only as a screenshot. Hub components are live HTML and CSS, so the theme and size switches work on them.
- Any brand preference or decision a person gave you while you worked is now in this skill, its guideline and, where it can be checked, the copy checker (see "The pack learns as it goes" in the brand pack's AGENTS.md). Do not leave it only in a chat or a memory.
