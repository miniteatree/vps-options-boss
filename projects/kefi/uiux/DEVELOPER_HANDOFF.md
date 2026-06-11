# KEFI Website Developer Handoff Spec

## Project Type
Corporate showcase website for credibility-building and enquiry generation.

## Approved Sitemap
- Home
- About Us
- Services
- Portfolio
- Contact

## Primary User Goal
Understand what KEFI does, validate professionalism/capability, then make contact.

## Primary Business Goal
Turn referred or first-time visitors into enquiries.

## UX Flow
Home → About Us → Services → Portfolio → Contact

---

## Visual Direction
- Tone: professional, modern, trustworthy, clean
- Primary color: logo blue
- Accent color: logo orange
- Support palette: white, light gray, dark gray
- Style: restrained corporate, not flashy, not overly techy

## Design System Intent
### Color roles
- Primary Blue: headers, main buttons, active links, key highlights
- Accent Orange: CTA emphasis, badges, hover accents, small highlights
- Neutrals: page balance, readable surfaces, footer, borders, backgrounds

### Typography roles
- H1: bold, clear, spacious
- H2/H3: crisp and structured
- Body: readable sans-serif, scan-friendly spacing
- Labels/meta: compact, optionally uppercase

### Surface style
- Soft cards or bordered blocks
- Moderate radius
- Minimal shadows
- Clear section spacing

---

## Page-by-Page Implementation Notes

## 1. Home
### Objective
Make KEFI feel credible, technical, and ready for project discussion by positioning the company as a specialist partner for themed environments, fabrication, and controlled project delivery.

### Required sections
1. Hero
2. Where KEFI Fits / key sectors
3. Core capabilities and service scope
4. Selected portfolio highlights
5. Final contact section

### Hero requirements
- Strong headline with specialist-partner positioning
- Supporting intro that explains what KEFI does and the type of project support offered
- Two CTAs
- Main visual with technical / delivery-oriented feel
- Quick capability highlights visible near the hero

### CTA behavior
- Primary: Discuss Your Project / Get in Touch
- Secondary: View Services or Portfolio

### Important notes
- Hero must answer what KEFI does, who it helps, and why it is credible
- Homepage should not feel generic, flashy, or agency-like
- Sector fit should appear early so visitors can self-qualify quickly
- Service content should read as project scope and controlled delivery capability
- Portfolio proof must support credibility, not feel like filler
- Final contact block should surface both email and WhatsApp clearly

---

## 2. About Us
### Objective
Build trust through company positioning, values, and working approach.

### Required sections
1. Page intro
2. Company overview
3. Mission / value statement
4. Core values or operating principles
5. Why clients work with KEFI
6. Team / capability block
7. CTA to Services or Contact

### Important notes
- Avoid empty brand language
- Prioritize business-relevant trust signals

---

## 3. Services
### Objective
Explain service offerings clearly and help users quickly assess fit.

### Required sections
1. Page intro
2. Service listing / cards
3. Per-service summary and outcomes
4. How KEFI works / process
5. Optional FAQ or enquiry clarifications
6. CTA to Portfolio or Contact

### Important notes
- Keep service presentation consistent
- Focus on client outcomes, not internal jargon

---

## 4. Portfolio
### Objective
Provide proof of capability and execution quality.

### Required sections
1. Page intro
2. Featured projects grid/list
3. Project detail pattern
4. Capability summary
5. CTA to Contact

### Project card fields
- Project title
- Short context
- Scope/services involved
- Outcome/value delivered
- Thumbnail/image

### Project detail pattern
- Client / industry
- Challenge
- Solution / approach
- Result / outcome

### Important notes
- If confidentiality limits detail, use professional anonymized summaries
- Relevance matters more than quantity

---

## 5. Contact
### Objective
Make contact easy, reassuring, and low-friction.

### Required sections
1. Page intro
2. Contact form
3. Direct contact info
4. Enquiry expectations
5. Optional map/location block

### Form fields
- Name
- Company
- Email
- Phone (optional)
- Service / enquiry type
- Message

### Important notes
- Keep form short
- Show likely next step or response expectation

---

## Reusable Components
- Header / navbar
- Hero section
- Section intro block
- Service cards
- Trust / value cards
- Process steps
- Portfolio cards
- CTA banner
- Contact info block
- Contact form
- Footer

## Responsive Rules
### Mobile
- Stack sections vertically
- Keep CTA visible without long scrolling gaps
- Use concise cards and readable text blocks
- Maintain generous tap targets

### Tablet
- Shift to 2-column where useful
- Avoid over-dense grids

### Desktop
- Use balanced whitespace
- Keep strong visual hierarchy
- Pair text/proof blocks strategically

---

## Content Model Recommendations
### Markdown-friendly content
- About page copy
- Services overview text
- Contact intro
- Portfolio detail narratives

### Structured data / TS objects
- Navigation
- Contact info
- Service cards
- Trust points
- Process steps
- Portfolio metadata
- CTA labels

---

## UX Constraints / Watchouts
- Do not let homepage hero become vague
- Do not bury proof too deep
- Do not overuse orange as a large surface color
- Do not make About page too abstract
- Do not make contact form too long

---

## Suggested Build Priority
1. Global layout + navbar + footer
2. Home page sections
3. About page
4. Services page
5. Portfolio listing + detail
6. Contact page
7. Final CTA consistency pass
8. Content swap from placeholders to real client data

---

## Final Implementation Goal
A fast, clean, professional Astro website that helps visitors trust KEFI quickly and makes contact feel like the obvious next step.
