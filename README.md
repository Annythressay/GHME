# GHME Homepage — Static Front-end Prototype

Production-oriented static prototype for **GHME — Global Health & Medical Education**. The implementation uses semantic HTML5, modular CSS and dependency-free JavaScript, with content boundaries designed for later migration to a WordPress custom theme.

## Run locally

No build step or package installation is required.

```powershell
python -m http.server 4173 --bind 127.0.0.1
```

Open `http://127.0.0.1:4173/`.

## Deploy to Vercel

This is a build-free static project. Keep `GHME` as the Vercel project Root Directory, select **Other** as the Framework Preset, and leave Build Command and Output Directory empty. `index.html` is already at the deployment root.

No `vercel.json` is required because the current homepage has no custom redirects, rewrites, headers, functions or build output.

Using Vercel CLI from this directory:

```powershell
vercel --prod
```

`.vercelignore` excludes internal documentation and the unused JPEG source files from CLI uploads. `.gitignore` prevents those JPEG originals from being added to a future Git-based deployment; the optimized WebP files remain deployable.

## Project architecture

```text
GHME/
├── index.html
├── assets/
│   ├── icons/
│   ├── images/
│   └── logos/
├── css/
│   ├── variables.css
│   ├── base.css
│   ├── components.css
│   ├── sections.css
│   └── responsive.css
├── js/
│   └── main.js
└── README.md
```

`index.html` contains the semantic content structure and the required 12-section homepage flow. It deliberately includes CMS and verification comments beside temporary or unverified content.

### CSS responsibilities

- `variables.css`: brand colors, spacing, typography, radii, container and transition tokens.
- `base.css`: reset, global typography, layout primitives, focus behavior and reduced-motion support.
- `components.css`: reusable eyebrow, section heading, button, text-link and image-frame patterns.
- `sections.css`: section-specific editorial compositions and desktop presentation.
- `responsive.css`: tablet/mobile re-composition at 1199px, 900px, 767px and 420px.

The sections intentionally do not share one generic card pattern. Services use large editorial pillars; audiences use numbered rows; learning uses a journey; case studies use featured/supporting hierarchy; impact is typography-led; insights use a publishing layout.

## JavaScript interactions

- Transparent header changes to a white, elevated state after 72px of scrolling.
- Accessible mobile navigation updates `aria-expanded`, closes on link selection and Escape, restores focus, and locks background scrolling.
- Header state is synchronized after resize and hash navigation.
- Footer year updates automatically.

No external JavaScript library is used.

## Temporary content and required client assets

The current photos are **temporary Pexels demo images for prototype art direction only**. They are not represented as GHME evidence. Replace them with:

1. Hero CPR or first-aid training image with strong human interaction.
2. Emergency/first-aid practical training images.
3. GHME Doctor Talk or corporate workshop photography.
4. Basic Pre-Hospital Emergency Care program image.
5. Learner practice and simulation photography.
6. Expert instruction photography.
7. Four verified expert portraits.
8. Verified VPBank, Sedbergh Vietnam and Schneider Electric case-study images.
9. Verified editorial images for each Insight.
10. Official GHME logo variants for light and dark backgrounds.
11. Verified organization logos with permission to display them.

The browser uses local WebP versions. Original downloaded JPEG files are retained only as temporary source assets and are not referenced by the page.

### Temporary image sources

- Aleson Padilha, Pexels: <https://www.pexels.com/photo/cpr-training-on-mannequin-with-instructor-34104785/>
- Tahir Xəlfəquliyev, Pexels: <https://www.pexels.com/photo/women-practicing-cpr-on-mannequins-in-workshop-33317473/>
- Raven Domingo, Pexels: <https://www.pexels.com/photo/hands-of-person-doing-cpr-on-training-dummy-11655091/>
- Guilhemro, Pexels: <https://www.pexels.com/photo/medical-training-session-in-brazilian-classroom-36380795/>
- Airam Dato-on, Pexels: <https://www.pexels.com/photo/man-giving-a-presentation-to-a-group-of-people-15189552/>
- Matheus Bertelli, Pexels: <https://www.pexels.com/photo/people-during-digital-presentation-18999535/>
- Sahil Singh, Pexels: <https://www.pexels.com/photo/nursing-students-in-clinical-training-with-mannequin-35645507/>

## QUESTION FOR CLIENT

The following items require confirmation before production:

- Official logo files and brand font policy.
- Production domain, canonical URL and Open Graph image.
- Final contact email, phone, office address and social links.
- Permission and final logo assets for the six organization names shown in the trust strip.
- Official roles for the four named experts and permission to publish names, credentials and portraits.
- Verified impact statistics for People Trained, Training Sessions, Organizations and Medical Experts.
- Verified case-study summaries, dates, locations, images, outcomes and publication permissions.
- Program detail URLs, archive URLs and final CTA destinations.
- Article excerpts, publication dates, authors and final Insight URLs.
- Privacy Policy and Terms content/URLs.
- Whether `Onsite / Online` and `Customizable` are confirmed delivery details for the featured program.

## Claims intentionally omitted

The prototype does not state or imply:

- accreditation, certification or official recognition;
- international footprint or number of countries;
- participant, session or organization totals;
- satisfaction rates, testimonials or training outcomes;
- expert experience duration, specialties, achievements or hospital affiliations;
- exact case-study dates, locations, participant counts or measured results.

## Responsive strategy

- Desktop: 12-column editorial proportions, a full-viewport hero and asymmetric content anchors.
- Tablet: simplified navigation density, stacked editorial pillars, two-column experts, rebalanced cases and footer.
- Mobile: image-first featured program, vertical learning timeline, one-column expert portraits below 420px, retained featured/supporting case hierarchy and a dedicated full-screen menu.
- Container padding scales from 64px to 32px to approximately 22px.
- Audited at 1440×1000, 1024×900 and 390×844 with no horizontal overflow.

## Accessibility implementation

- Semantic `header`, `nav`, `main`, `section`, `article` and `footer` landmarks.
- One `h1`, logical heading progression and section labels.
- Skip link and visible keyboard focus.
- Descriptive image alternative text; non-image expert placeholders use accessible labels.
- Mobile menu has button semantics, `aria-controls`, `aria-expanded`, Escape support and focus restoration.
- Color system and overlay choices target WCAG 2.1 AA contrast.
- `prefers-reduced-motion` support.
- No empty links, duplicate IDs or missing internal anchor targets in the current prototype.

## SEO and performance

- Required page title and meta description are present.
- Open Graph title, description and type are present.
- Canonical and Open Graph image remain TODO until a production domain and verified image exist.
- Semantic archives and structured-data output belong in the WordPress phase; no unverified schema is emitted.
- The hero WebP is preloaded and receives high fetch priority.
- Below-fold images use native lazy loading and async decoding.
- Runtime images use WebP; current WebP payload is under 1 MB total.
- No webfont request, framework, animation library or third-party runtime script.

## WordPress migration strategy

Suggested content model:

- `program` custom post type for training programs.
- `expert` custom post type for training experts.
- `case-study` custom post type for verified projects.
- WordPress Posts for Insights, with Emergency Response, First Aid, Workplace Health, Health Education and Community Health taxonomies.
- An `organization` content model or managed ACF repeater for partner/client logos, URLs, display order and publication status.
- A Site Options page for contact details, global CTA labels/URLs, social links, footer links and verified impact statistics.

Suggested template mapping:

```text
header.php
footer.php
front-page.php
template-parts/components/button.php
template-parts/components/section-heading.php
template-parts/cards/expert.php
template-parts/cards/case-study.php
template-parts/cards/insight.php
blocks/hero/
blocks/logo-strip/
blocks/service-pillars/
blocks/audiences/
blocks/featured-program/
blocks/learning-journey/
blocks/why-ghme/
blocks/impact/
blocks/final-cta/
```

Dynamic queries should be server-rendered with explicit selection/order controls on the homepage. WordPress output must use appropriate escaping (`esc_html`, `esc_url`, `wp_kses_post`, attribute escaping), and any future form must add nonce validation, capability checks where relevant, server-side validation, CSRF/spam protection and secure mail handling.

## Verification completed

- Desktop, tablet and mobile browser renders reviewed.
- One `h1`, exactly 12 main sections and all expected landmarks confirmed.
- Internal anchors, IDs, image alt attributes and horizontal overflow checked.
- Mobile menu click and Escape paths tested.
- Sticky header transparent/scrolled states tested.
- JavaScript syntax check passed.
- Browser console returned no warnings or errors.
- Local images loaded successfully after native lazy-loading activation.
- No credential-like strings found in source.

## Anti-AI visual audit

- No pill-badge system, bento grid, decorative gradients/blobs, fake metrics, testimonial or generic SaaS blocks.
- Most section headings are left aligned; trust is the only intentionally centered content pause.
- Cards are not reused as the dominant page grammar.
- Red is limited to CTA and small emphasis signals.
- Border radius and shadows are restrained; section hierarchy relies on scale, spacing, imagery and alignment.
- Section rhythm clearly alternates immersive, quiet, informative, structured, dramatic, educational, credibility, human, real-world, impact, publishing and conversion modes.
- Expert, impact and case-study unknowns remain visibly honest placeholders instead of fabricated proof.

## Current limitations

- This is a homepage prototype; archive/detail pages and a working training-request workflow are outside Phase 1.
- CTA email links currently use `contact@example.com` and must be replaced before publication.
- Stock imagery and textual logo placeholders must not ship as final GHME evidence.
- Final legal documents, production analytics, consent management and WordPress security hardening are pending the production implementation.
