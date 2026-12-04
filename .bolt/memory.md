# Project memory

## Product intent & audience

- Portfolio/resume site for the owner (priyasawant7094-lang) showcasing data/analytics dashboard projects (Sales Dashboard, Hospital ER Visits Dashboard, Netflix Tableau Dashboard) plus a credentials/certificates section.
- Projects link out to GitHub repos (`github.com/priyasawant7094-lang/...`); links appear on project cards and inside project detail modals.
- Audience: prospective employers/clients evaluating the owner's data skills and credentials.

## Brand personality & voice

- Professional data-portfolio tone; concise descriptions paired with actionable links.

## Visual design & UX direction

- Card-based project grid; each card has title, description, and a GitHub action/link below it; detail modal reuses the same repository field from a single data source.
- Certificates section: issuer and category dropdown filters that can be combined, a clear-filters action, a match/result count, per-credential category labels, and an empty-results message. Each certificate opens/links directly.
- Established patterns to prefer: derive filter options from existing data lists; extend project/certificate data objects (e.g. `repository`, category fields) rather than hardcoding values in components.

## Decisions, constraints & rationale

- Repo links wired to the three dashboard projects in both card and modal locations.
- Certificate categories were added at the data level (list lacked a category field) so filtering works by issuer, category, or both; filters leave the rest of the resume layout untouched.
- Known data quirk: hospital repo URL saved with a double period (`hospital-er-visits-dashboard..git`) exactly as provided; flagged to user as possible typo.

## Open questions & assumptions

- Is the hospital repo URL typo (`..git`) intentional or should it be corrected?
- Do other portfolio projects need repo links added in the same pattern?
- Are the assigned certificate categories accurate per the owner's intent, or should they be adjusted?