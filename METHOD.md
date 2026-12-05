# Method (version 0.1)

## What counts as a case

An AI venture, public AI project, AI-relevant data asset or compute project that operates in, is built in, or uses data from Africa, and for which public sources exist.

## The four layers

| Layer | Question | Values |
|---|---|---|
| Data | Where does the training and operating data come from, and who controls it? | Local, Local (open), Mixed, Foreign, Not disclosed, Not applicable |
| Model | Who owns the model weights? Is the model built on a foreign base model or reached through a foreign API? | Local, Local (open), Mixed (local adaptation of a foreign base), Foreign, Not disclosed, Not applicable |
| Compute | Where do training and inference run, and who owns that infrastructure? | Local, Mixed, Foreign, Not disclosed, Not applicable |
| Company | Where is the entity incorporated, and who ultimately controls it? | Local, Community, Foreign |

## Categories

- **Owned here**: company local and model owned locally.
- **Local team, foreign core**: company local, but the model or cloud it depends on is foreign.
- **Built here, owned abroad**: the product or asset is built with African talent or data, but the controlling entity is abroad.
- **Commons**: community-owned, open resources.
- **Infrastructure**: compute and data-centre projects.

## Evidence grades

- **A**: confirmed against a primary or official source (company release, model card, peer-reviewed paper, government release) or several independent reports.
- **B**: press reporting from a single outlet, or a company claim not yet independently confirmed.

"Not disclosed" is recorded rather than guessed. Gaps in disclosure are themselves a finding.

## Updates

Each row carries an `as_of` date. Corrections keep the case ID and are recorded in the commit history.
