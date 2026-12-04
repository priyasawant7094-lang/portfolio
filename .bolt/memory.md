# Project memory

## Product intent & audience

- Portfolio-style site showcasing data/analytics dashboard projects (Sales Dashboard, Hospital ER Visits Dashboard, Netflix Tableau Dashboard).
- Projects link out to GitHub repos (`github.com/priyasawant7094-lang/...`); links shown both on project cards (below description) and inside project detail views/modals.
- Audience: prospective employers/clients viewing the owner's (priyasawant7094-lang) project portfolio.

## Brand personality & voice

- Professional data-portfolio tone; concise project descriptions paired with actionable repo links.

## Visual design & UX direction

- Card-based project grid; each card has title, description, and a GitHub action/link below it.
- Detail view (modal) reuses the same repository field, so card links and modal links stay in sync from one data source.
- Existing pattern: per-project `repository` field drives all link rendering — prefer extending project data over hardcoding links.

## Decisions, constraints & rationale

- Repo links were wired to the three dashboard projects (hospital, sales, Netflix) in both card and detail modal locations.
- Known data quirk: hospital repo URL was saved with a double period (`hospital-er-visits-dashboard..git`) exactly as provided; flagged to user as a possible typo awaiting correction.

## Open questions & assumptions

- Is the hospital repo URL typo (`..git`) intentional or should it be corrected?
- Do other portfolio projects need repo links added in the same pattern?