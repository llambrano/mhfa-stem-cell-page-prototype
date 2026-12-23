# Stem Cell & Regenerative Therapy page — prototype

Prototype redesign of `moricheshospitalforanimals.com/services/stem-cell-therapy/` for The Moriches Hospital for Animals (Center Moriches, NY), built for organic search and conversion. For review and approval before it's built in WordPress.

Open `index.html` in a browser. It's a single self-contained file (fonts load from Google Fonts).

## What's in the page
- Local, search-led headline and question-style headings; 10-question FAQ; towns served
- Booking and call CTAs throughout, a 30-second mobility self-check, step-by-step care path, estimate / insurance / CareCredit section (no prices on the page, per Dr. Lynch)
- Animated explainer video (1:14, no on-camera doctor), YouTube `b5RDPRlrFF4`. A cover picture loads first; the YouTube player loads on click. **The video must be Public or Unlisted to play here, and Public at launch so Google can index it.**
- Referring-vet band
- JSON-LD: `VeterinaryCare`, `FAQPage`, `BreadcrumbList`, `VideoObject` (check `uploadDate` against the date the video goes public)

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
- States that the stem cell treatment the hospital offers is not FDA-approved (Dr. Lynch / counsel to confirm this is correct for the system in use)

## To confirm before launch
Booking link, whether PRP stays, hero photo approval (AI-generated in Higgsfield). Rating (4.8, 148 reviews), hours and map come from the Google listing as of Dec 23, 2026. The hours are the regular weekly hours, not the Christmas week ones; confirm them with the hospital.

## Booking page (`book.html`)
Mobility consultation request form, linked from every "Book" button. Deliberately free of "stem cell" / "PRP" wording. It is not cleared for Google Ads: it mentions regenerative care and links back to the stem cell page, and Google restricts ads for cell therapies, PRP and similar regenerative medicine.

**Sublogic hookup:** the form's `action` is a placeholder (`#SUBLOGIC_FORM_ENDPOINT`). In production either embed the Sublogic form in this layout, or post these field names to Sublogic: `first_name`, `last_name`, `phone`, `email`, `town_zip`, `current_client`, `pet_name`, `species`, `breed`, `pet_age`, `pet_weight`, `signs` (multi), `duration`, `referring_vet`, `notes`, `days` (multi), `time`, `contact_method`, `consent`. Suggested follow-up: tag leads "mobility-consult", alert the front desk, and send an SMS/email confirmation. Keep the consent checkbox for texting (A2P/TCPA).

To confirm: "within one business day" call-back promise.
