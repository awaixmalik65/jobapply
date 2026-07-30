# Profile Builder — Design Spec

Date: 2026-07-30

## Purpose

A multi-step "Profile Builder" wizard where candidates fill in their full profile (Personal Info, Education, Experience, NOC, Licenses, Training/Certificates, MO/PG/Registrar/Clinical Fellow Details) before applying to jobs. This spec covers the first increment: the step shell/navigation + the Personal Info step. Remaining steps are stubbed as "coming soon" placeholders and will be designed in follow-up specs.

## Scope of this increment

- New standalone file: `profile-builder.html`
- Reuses branding/design system already established in `apply.html` / `index.html` (Plus Jakarta Sans, `--brand` blue palette, card/shadow/radius conventions, nav bar).
- Wires the existing "Profile Builder" nav link (currently `href="#"` in `apply.html`/`index.html`) to `profile-builder.html`.
- No backend, no persistence (in-memory only — matches `apply.html`'s current demo-only approach). Refreshing the page resets all data.
- Only "Personal Info" step has real fields. Other 6 steps are visible in the stepper (clickable once "reached") but show a placeholder card ("This step is coming soon").

## Architecture

Single HTML file, same pattern as `apply.html`: inline `<style>`, inline `<script>`, no build step, no framework. Step state (current step index, per-step form values, uploaded file objects/data-URLs for previews) held in plain JS objects in memory.

## Components

### 1. Nav bar
Identical to `apply.html`'s `<nav>` — logo, nav links (Profile Builder marked active), login/signup buttons.

### 2. Stepper banner
A rounded card below the nav, containing 7 horizontally connected steps (adapted from the reference design, recolored to brand blue instead of green):

- Each step: numbered circle (①–⑦), title, short subtext, status label (`COMPLETED` / `CURRENT` / `UPCOMING`).
- A horizontal connecting line between circles; the segment behind completed steps fills solid blue, current step circle is blue-filled with a ring, upcoming steps are grey/muted.
- Completed and current steps are clickable (jump to that step). Upcoming steps are visually disabled (not yet clickable) until reached via Continue.
- Responsive: on narrow screens the stepper scrolls horizontally or wraps to a condensed vertical list (implementation detail decided during coding, doesn't change behavior).

Steps, in order:
1. Personal Info
2. Education
3. Experience
4. NOC
5. Licenses
6. Training/Certificates
7. MO/PG/Registrar/Clinical Fellow Details

### 3. Form card
Single `.section`-style card below the stepper holding the active step's content, with a `Back` / `Continue` button row at the bottom (`Back` hidden on step 1, `Continue` becomes `Finish`-style label on step 7 — exact copy decided during coding).

### 4. Personal Info step fields

Bilingual labels (`English / اردو`) with Urdu rendered in **Noto Nastaliq Urdu** (loaded via Google Fonts alongside the existing Plus Jakarta Sans). Each field has a leading icon from **Material Symbols Outlined**, using the exact icon names supplied:

| Field | Icon | Type | Required |
|---|---|---|---|
| Profile Picture | `add_a_photo` | file upload (image, max 300KB) + saved-image preview link | Yes |
| First Name | `badge` | text | Yes |
| Last Name | `person` | text | Yes |
| Gender | `wc` | select (Male/Female/Other) | No |
| Father's Name | `family_history` | text | Yes |
| Husband Name | `person_heart` | text | No |
| DOB | `calendar_today` | date | Yes |
| Marital Status | `loyalty` | select (Single/Married/...) | No |
| CNIC | `id_card` | text (formatted) | Yes |
| CNIC Issue Date | `calendar_month` | date | Yes |
| CNIC Expiry | `event_busy` | date | Yes |
| ID Card (Front) | — | file upload (image, max 300KB) + saved-image preview | Yes |
| ID Card (Back) | — | file upload (image, max 300KB) + saved-image preview | Yes |
| Religion | `auto_stories` | select | No |
| Residing Country | `public` | select | Yes |
| City | `location_city` | text | No |
| Email | `mail` | email | Yes |
| Cell Phone | — | tel | Yes |
| Emergency Number | — | tel | No |
| Disability | `accessible` | select (Yes/No) | No |
| Disability Details | `medical_information` | textarea, shown/enabled only when Disability = Yes | No |
| Temporary Address | `home_pin` | textarea | Yes |
| Permanent Address | `house` | textarea | No |
| Objectives/Summary | `summarize` | textarea | No |

Layout: 2-column responsive grid (`.frow2`-style) for short fields; full-width rows for file uploads and textareas. File upload controls follow `apply.html`'s `.drop` dropzone pattern, adding a "Max file size allowed: 300 KB" note and (once a file is chosen) a "👁 View Saved Image" link that opens a lightbox/modal preview of the selected image.

Required fields marked with a red `*`, consistent with `apply.html`'s `.req` class.

### Validation

Client-side only, matching `apply.html`'s "disable submit + explain why" pattern (`refreshSubmit`-style): `Continue` button on step 1 is disabled until all required Personal Info fields are filled, with a short inline reason message.

## Error handling

- File upload: reject files over 300KB with inline error text under the dropzone (no alert popups), matching modern form UX. Non-image files rejected for Profile Picture / ID Card fields.
- No network calls in this increment — nothing to fail server-side yet.

## Testing

Manual browser verification only (no test framework in this static-site project): open `profile-builder.html`, confirm stepper renders and step 1 (Personal Info) validation gates Continue correctly, confirm nav links from `apply.html`/`index.html` correctly route here.
