# Who Owns African AI? The African AI Ownership Ledger

African data, languages and talent increasingly feed AI systems whose compute, model weights and intellectual property often sit elsewhere. This repository is an open, sourced record of **where the data, the model, the compute and the company behind African AI actually sit**.

**Live dashboard:** `index.html` (served with GitHub Pages)
**Data:** [`data/ledger.csv`](data/ledger.csv) and [`data/ledger.json`](data/ledger.json)
**Method:** [`METHOD.md`](METHOD.md)
**Data dictionary and metadata:** [`DATA_DICTIONARY.md`](DATA_DICTIONARY.md)
**Privacy:** [`PRIVACY.md`](PRIVACY.md) | **Contributing:** [`CONTRIBUTING.md`](CONTRIBUTING.md) | **Code of conduct:** [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md)

## Version 0.1 (4 December 2026): first findings from 17 cases

- 5 of 15 products or assets were built on the continent but are owned or controlled abroad, for example through a foreign holding company or an acquisition.
- 4 of 15 local teams own their product but rest on a foreign base model, API or cloud.
- None of the 15 discloses training or inference compute located on the continent; 10 do not disclose compute at all.
- Infrastructure is moving: an African-operated GPU cloud is now running in South Africa, while a foreign-owned data-centre project in Kenya has stalled.

(The other 2 of the 17 cases are compute infrastructure projects.)

## The ownership check

Each case is scored on four layers: **Data**, **Model**, **Compute** and **Company**, each as Local, Mixed, Foreign or Not disclosed. Each case also gets one of five categories: Owned here; Local team, foreign core; Built here, owned abroad; Commons; Infrastructure. See [`METHOD.md`](METHOD.md).

## Contributing and corrections

Every entry cites public sources and carries an evidence grade (A: primary or official source; B: press reporting or company claim). To add a case or correct one, open an issue or a pull request with sources. Entries are corrected, never silently deleted, and companies are invited to correct their own entries.

## Author

Destiny Innosuccess Ogwuche, engineer, investor and author of the forthcoming *Towards Deep Tech in Africa: Building the Ground We Stand On*, whose register of verified cases seeds this ledger. The author's own company, Ambitful AI, is included and self-disclosed (AOL-017).

## Licences

Data and text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code: MIT (see `LICENSE`).
