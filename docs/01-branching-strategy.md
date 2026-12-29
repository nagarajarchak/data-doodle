# Branching Strategy

*This document highlight git branching strategy used in this project.*

### Naming Conventions

- `main` - strictly production-ready code only
- `develop` - dev features that are completely ready and tested - *stricly in a ready-to-release state*
- `docs/*` - feature branch for documentation update
- `feature/*` - any new feature under development
- `bugfix/*` - bug fixes for existing features
- `chore/*` - utility changes like creating service folders, repo structure, cosmetic modifications and adding boilerplate code

### Merging Flow

- `docs/`, `feature/`, `bugfix/` > merges into `develop` as and when complete
- `develop` > merges into `main` when ready for prod deployment 
