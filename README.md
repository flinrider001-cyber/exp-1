# Post Composer — Experiment 1

Multi-platform post composer with platform-specific validation, draft management, Strategy Pattern validation, and mock API integration.

## Features

- **Assignment 1**: Platform dropdown (Twitter, LinkedIn, Instagram), dynamic character limits, real-time validation, error messages
- **Assignment 2**: Save/edit/delete drafts with `localStorage` persistence
- **Assignment 3**: Validation refactored using Strategy Pattern (`src/validation/platformStrategies.js`)
- **Assignment 4**: Mock API with loading states, retry logic (3 attempts), and toast notifications

## Run

```bash
npm install
npm run dev
```

Open the URL shown in the terminal (typically `http://localhost:5173`).

## Project Structure

```
src/
├── api/mockDraftApi.js       # Mock API + retry helper
├── components/               # PostComposer, DraftList
├── constants/platforms.js    # Platform config (limits, labels)
├── hooks/                    # usePostComposer, useDrafts
├── utils/draftStorage.js     # localStorage CRUD
└── validation/
    └── platformStrategies.js # Strategy Pattern validators
```

## Adding a New Platform

1. Add entry in `src/constants/platforms.js`
2. Add validation strategy in `src/validation/platformStrategies.js`
