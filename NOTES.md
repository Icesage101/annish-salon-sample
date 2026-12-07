# Annish Unisex Salon and Spa: sample website notes

## Business (verified facts only)
- Annish Unisex Salon and Spa, premium unisex salon and spa, Wuse 2, Abuja, Nigeria
- Address: 26 Buchanan Crescent, off Aminu Kano Crescent, Wuse 2, Abuja
- Phone: 0803 384 5944
- Email: info@annishsalonspa.com.ng
- Instagram: @annishsalonspa
- Hours: open 24 hours, Monday to Sunday, 7 days a week (stated on the business's own site)
- Services verified on the business's own site: hair care and styling, braids, human hair wig installations, barbing, nails, makeup, facials, massages, spa treatments, bridal packages
- Google rating 4.8 from 244 reviews, shown on the business's own site page
- Booking gap the sample is built around: the live site says "Simply Call or WhatsApp Us to book your appointment" and offers no online booking at all. This sample adds the booking system the business is missing.
- Sources checked 2026-12-07: https://annishsalonspa.com.ng (live site, read in full)

## Archetype
F7 Typographic Poster (Brutalist Editorial), from ~/workspace/brainstorm/FORMAT-LIBRARY.md. Text is the design: billboard type, hairline rules, indexed list rows, square corners, hard black and warm white chapters, documentary photos, almost no decoration. No preloader, no ghost words, no rounded cards.

## References studied (2026-12-07)
1. Awwwards nominee "PREMIUM BARBER SHOP" (Dec 4, 2026), a cinematic dark barbershop site with a clipper intro and a TV wall gallery: https://www.awwwards.com/sites/premium-barber-shop . Took from it the idea of the service list as a wall you look at, not a menu you scroll past.
2. Hair III Studio case study, Sbace Dreamer: high contrast brutalist typography with a seamless booking flow for a hair salon: https://www.sbacedreamer.pro/case-study/hair-salon/ . Took from it the stark dark mode plus bold type pairing, and booking kept one tap from every service.
3. Builderall "Barbershop Website Design Directions", the Brutalist Barber direction: raw, heavy, graphic, grid based, black/red/cream, chunky type, outlined buttons: https://builderallgo.com/en/website-design-ideas/barbershop-design-directions-538d31 . Took from it the exposed grid, stacked panels and hard offset shadows.
- Note: godly.website now redirects to recent.design (the gallery rebranded as Recent). The Awwwards and case study references above were used instead. Jiro was not used; it is paid.

## One big idea
The appointment book as a poster wall. Every service is one indexed poster row with its own huge number (01 to 12), and booking is filling in one row of the wall: Row 13 is the appointment form itself.

## Palette
One palette, one accent, chosen to differ from recent samples (deep teal/sand/brass, charcoal/champagne, warm clay/cream/deep green, sage/ivory/plum, warm white/teal/coral, midnight green/brass, jade/ivory, black/warm white/signal orange, porcelain/deep plum):
- Warm paper #F5F0E6 (page background, light chapters)
- Ink black #141412 (text, dark chapters, hard rules)
- Ultramarine accent #2440FF (the one accent: numbers on hover, marquee band, buttons, reference codes)
- Muted warm grey #6E6A5E (secondary text)
- Square corners everywhere (radius 0), 2px hard rules, 6px hard offset shadows.

## Type pairing
- Display: Archivo Black, uppercase, billboard sizes (hero up to 176px). Chosen for the poster wall feel; it is the blunt grotesque the brutalist references use.
- Body and labels: Space Mono, for the index numbers, micro labels, prices and form text. The mono type makes the page read like a printed appointment book.

## Motion
Motion floor (runs on load, no scroll or hover needed):
- Continuous slow Ken Burns zoom on the hero photo (24s ease-in-out infinite alternate).
- Continuous scrolling marquee strip (26s linear infinite), content duplicated in JS for a seamless loop.
- Floating "OPEN NOW" badge (3.6s ease-in-out infinite).
Plus, at least three visible effects from the standard: card image zoom on hover (service row thumbs scale 1.08), button shine sweep plus 0.96 press, smooth FAQ opening (grid-template-rows animation), count-up numbers (24h, 7 days, 244 reviews, 4.8 rating), gentle parallax on the salon floor photo via GSAP ScrollTrigger.
- GSAP 3.12.5 + ScrollTrigger via jsdelivr CDN, used only for scroll reveals and the parallax. Initial animation states are set in JS only (gsap.fromTo), so content stays visible if the CDN fails. prefers-reduced-motion fully respected: CSS loops stop, GSAP is skipped, count-ups jump to final values, smooth scroll becomes instant.
- Finishing pass: better-ui and better-motion numerical rules applied as polish only: press scale 0.96 on every button over 150ms ease-out, enter 300ms ease-out with 12px translateY, exits 150ms, hover styles gated behind @media (hover: hover), 1px image outlines in oklch black/white 10 percent, square corners throughout.

## Booking flow
Shaped to the archetype: Row 13, "Your appointment", an indexed form in a bordered grid.
- Service picker (12 real services), service detail picker that updates per service (for example Haircut and styling offers Cut and style, Colour, Hair treatment, Styling only).
- Date picker (past dates blocked) and time picker (open 24 hours, so any time works).
- Name and phone (required), optional notes.
- Route: the salon's own site publishes a wa.me "Book Appointment" link and the phone number 0803 384 5944, so WhatsApp is the route, as the task directs. Submitting composes a WhatsApp message to wa.me/2348033845944 with the full booking and opens it, and shows the booking reference on screen in the confirmation panel.
- Booking reference format: ANN-YYMMDD-XXXX (for example ANN-261207-4821), four random digits, generated on submit.
- Email info@annishsalonspa.com.ng is shown in the About and Visit sections as a contact route, not as the booking route.
- "Book this" on any service row preselects that service in the form and scrolls to it.

## Honesty notes
- No prices invented anywhere. Every service row says "Confirm price on WhatsApp", and the FAQ explains why.
- No testimonials or reviews section: the business's site has a testimonial heading but publishes no actual client quotes, so none were invented. The Google rating (4.8, 244 reviews) is shown only because it appears on the business's own site page.
- No opening hours invented: "Open 24 hours, Monday to Sunday" is the business's own published wording.
- No staff names or stylist claims: no individual stylist is named anywhere, so the form offers no stylist picker by name.
- Photos are generic Unsplash salon, barber, makeup, nails and spa photos, all verified returning HTTP 200 on 2026-12-07, captioned as illustrative where they stand for the business itself.
- Service detail options in the booking form (for example "Box braids", "Gel manicure", "Bridal trial") are sub-types of the verified services, offered as choices for the client to pick, not claims about the business.
- Footer credit: "Sample website built by Villesage" as plain text, no link.
- No em dashes or en dashes anywhere in the copy.

## Sample v2 checklist
- Sticky nav with blur-free solid background and working mobile menu: yes.
- Service filter tabs that work (All, Hair, Barbing, Nails, Makeup, Spa): yes.
- Working FAQ accordion (one open at a time, aria-expanded): yes.
- Booking form that composes a message: yes, WhatsApp with reference.
- Floating contact button: yes, square WhatsApp button bottom right.
- Testimonials/reviews sections: omitted deliberately, none real exist.
- Scroll animations: yes, GSAP reveals.
- Mobile menu: yes.
- Meta and OG tags: yes, plus theme color and inline SVG favicon.
- Single self-contained index.html, only external requests are Google Fonts, Unsplash images and the GSAP CDN.
