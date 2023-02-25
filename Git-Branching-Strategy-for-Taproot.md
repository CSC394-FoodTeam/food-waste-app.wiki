### Our Git flow branching model:
* `main🔒` branch - aka production branch, this should always remain stable, clean, and available for deployment
* `staging🔒` branch - aka testing branch, this is used to collect new features and bug fixes from `feature` to be reviewed and approved
* `release` branch - self-explanatory, this is used to prepare for a new production release based off changes in `staging`, it'll be merged into `main`
* `feature` branch - aka `dev` branch, this is based off `staging` and used to develop new features or fix bugs to be merged back into `staging`
* `hotfix` branch - only used for emergencies, is based off `main` or the latest `release` and used to quickly fix a critical issue/bug in production to be merged back into `main`

### Sample flow:
1. `staging` >> `feature/faq-page` (basing)
2. `staging` << `feature/faq-page` (merging)
3. `staging` >> `release/v1.0.0-beta` (basing)
4. `main` << `release/v1.0.0-beta` (merging) *
5. `release/v1.0.0-beta` >> `hotfix-1.0.0-beta.1` (basing)
6. `main` << `hotfix-1.0.0-beta.1` (merging) *
7. `staging` << `main` (merging)

_*Should be 'tagged' for release_

**TL;DR:** `main` << `release/v1.0.0-beta` << `staging` << `feature/faq-page`