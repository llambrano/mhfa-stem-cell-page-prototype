# Stem Cell & Regenerative Therapy page — prototype

Prototype redesign of `moricheshospitalforanimals.com/services/stem-cell-therapy/` for The Moriches Hospital for Animals (Center Moriches, NY), built for organic search and conversion. For review and approval before it's built in WordPress.

Open `index.html` in a browser. It's a single self-contained file (fonts load from Google Fonts).

## What's in the page
- Local, search-led headline and question-style headings; 10-question FAQ; towns served
- Booking and call CTAs throughout, a 30-second mobility self-check, step-by-step care path, estimate / insurance / CareCredit section (no prices on the page, per Dr. Lynch)
- Animated explainer video placeholder (~90 s, no on-camera doctor)
- Referring-vet band
- JSON-LD: `VeterinaryCare`, `FAQPage`, `BreadcrumbList` (add `VideoObject` once the video exists)

## SEO notes for the live build
- **Remove `noindex` from the live page.** The current WordPress page has `<meta name="robots" content="noindex">`, so Google doesn't list it. (This prototype file keeps `noindex` on purpose, because it is a review copy.)
- Keep the existing URL; self-referencing canonical.
- Title: `Stem Cell Therapy for Dogs & Cats | Center Moriches, Long Island`
- Meta description: `Veterinarian-led stem cell and regenerative therapy for dogs and cats with arthritis in Center Moriches, NY. Exam and X-rays first, same-day in-clinic care. Book a consult.`
- Internal links from the home page, services, laser therapy and pain management pages.

## Compliance changes vs. the current page
- Vendor brand name and vendor link removed; vendor "99% improvement" study removed
- "Compassionate use" disease list removed
- No "regenerates cartilage", "rebuilds" or "cures" language; results-vary and candidacy-first framing
- States that no animal cell therapy is FDA-approved yet (wording to be confirmed by Dr. Lynch / counsel)

## To confirm before launch
Opening hours, Google rating, booking link, whether PRP stays, explainer video, hero photo approval (AI-generated in Higgsfield), Google review count and listing link.
