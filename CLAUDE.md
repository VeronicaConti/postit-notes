# CLAUDE.md - AI Assistant Guide for PostIt Notes

## Project Overview

This is a **PostIt Notes** application - a sticky notes management system built with React, TypeScript, and Vite. Users can create, edit, organize, and manage notes with features like categorization, color coding, tagging, and importance marking. Data persists in browser localStorage (no backend).

## Tech Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| React | 19.2.0 | UI framework |
| TypeScript | 5.9.3 | Type safety |
| Vite | 7.2.4 | Build tool & dev server |
| React Router DOM | 7.9.6 | Client-side routing |
| Tailwind CSS | 4.1.17 | Utility-first styling |
| ESLint | 9.39.1 | Code linting |

## Project Structure

```
postit-notes/
├── src/
│   ├── components/          # Reusable UI components
│   │   ├── NoteCard.tsx     # Note preview card for dashboard
│   │   └── NoteEditor.tsx   # Full note editing form
│   ├── pages/               # Route page components
│   │   ├── DashboardPage.tsx    # Main note list view
│   │   └── NoteDetailPage.tsx   # Individual note editor
│   ├── types/
│   │   └── note.ts          # TypeScript type definitions
│   ├── lib/
│   │   └── notesStore.ts    # localStorage persistence layer
│   ├── assets/              # Static assets
│   ├── App.tsx              # Root component with routing
│   ├── main.tsx             # React entry point
│   ├── App.css              # App-specific styles
│   └── index.css            # Global styles
├── public/                  # Static public files
├── index.html               # HTML entry point
├── vite.config.ts           # Vite configuration
├── tsconfig.json            # TypeScript config (root)
├── tsconfig.app.json        # TypeScript config (app)
├── eslint.config.js         # ESLint configuration
└── package.json             # Dependencies and scripts
```

## Development Commands

```bash
# Start development server (hot reload)
npm run dev

# Build for production (TypeScript check + Vite build)
npm run build

# Run ESLint
npm run lint

# Preview production build
npm run preview
```

## Key Architecture Patterns

### Routing Structure

| Route | Component | Description |
|-------|-----------|-------------|
| `/` | Redirect | Redirects to `/dashboard` |
| `/dashboard` | `DashboardPage` | Lists all notes with search/filter |
| `/notes/:id` | `NoteDetailPage` | Edit individual note |

### Data Model

The `Note` interface in `src/types/note.ts`:

```typescript
interface Note {
  id: string;                    // Timestamp-based unique ID
  title: string;
  content: string;
  color: "yellow" | "pink" | "blue" | "green" | "purple";
  tags: string[];
  category: "general" | "work" | "study" | "ideas" | "personal";
  important: boolean;
  done: boolean;
  createdAt: string;            // ISO timestamp
  updatedAt: string;            // ISO timestamp
}
```

### Data Persistence

All data is stored in browser localStorage under the key `"postit-notes"`. The persistence layer is in `src/lib/notesStore.ts`:

- `loadNotes()` - Retrieves notes array from localStorage
- `saveNotes(notes)` - Persists notes array to localStorage
- `createNoteTemplate()` - Creates new note with default values

**Important:** There is no backend API. All data is client-side only.

## Code Conventions

### TypeScript

- Strict mode enabled (`strict: true` in tsconfig)
- Unused locals and parameters are flagged as errors
- Use explicit types for function parameters and return values
- Import types from `@/types/note.ts`

### React Patterns

- Functional components with hooks
- Use `useState` for local component state
- Use `useEffect` for side effects (localStorage sync)
- Use `useParams` and `useNavigate` from React Router for routing

### Styling

- Primary styling in `src/index.css` with custom CSS classes
- Note card colors are defined as CSS classes (`.note-card.yellow`, etc.)
- Color palette:
  - Yellow: `#fff9c4`
  - Pink: `#f8bbd0`
  - Blue: `#bbdefb`
  - Green: `#c8e6c9`
  - Purple: `#e1bee7`

### Component Guidelines

1. **Pages** (`src/pages/`) - Full page components mapped to routes
2. **Components** (`src/components/`) - Reusable UI components
3. **Libs** (`src/lib/`) - Utility functions and data management

## Common Development Tasks

### Adding a New Note Property

1. Update the `Note` interface in `src/types/note.ts`
2. Update `createNoteTemplate()` in `src/lib/notesStore.ts` with default value
3. Add UI controls in `src/components/NoteEditor.tsx`
4. Update display in `src/components/NoteCard.tsx` if needed

### Adding a New Route

1. Create page component in `src/pages/`
2. Add route in `src/App.tsx` inside the `<Routes>` component

### Adding a New Component

1. Create component file in `src/components/`
2. Export as default or named export
3. Import and use in pages or other components

## Testing

**Note:** No test framework is currently configured. When adding tests:
- Consider Vitest (Vite-native) or Jest
- Add test files with `.test.ts` or `.spec.ts` suffix
- Update package.json with test script

## Build and Deployment

```bash
# Production build outputs to /dist
npm run build

# Preview the production build locally
npm run preview
```

The build process:
1. TypeScript compilation (`tsc -b`)
2. Vite production bundle

## Important Notes for AI Assistants

1. **No Backend:** This is a client-side only app. Don't add API calls.
2. **localStorage Limits:** Be aware of browser storage limits (~5-10MB)
3. **Type Safety:** Always maintain TypeScript types when modifying data structures
4. **ESLint:** Run `npm run lint` before committing to catch issues
5. **Spanish Comments:** Original commits are in Spanish - maintain consistency if requested
6. **ES Modules:** Project uses ES modules (`"type": "module"` in package.json)

## File Locations Quick Reference

| Need to... | Look in... |
|------------|------------|
| Modify note data structure | `src/types/note.ts` |
| Change data persistence | `src/lib/notesStore.ts` |
| Edit note card appearance | `src/components/NoteCard.tsx` |
| Edit note form | `src/components/NoteEditor.tsx` |
| Change routing | `src/App.tsx` |
| Modify global styles | `src/index.css` |
| Add dependencies | `package.json` |
| Configure TypeScript | `tsconfig.app.json` |
| Configure ESLint | `eslint.config.js` |
