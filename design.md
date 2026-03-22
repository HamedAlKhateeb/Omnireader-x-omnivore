# OmniReader x Omnivore - Mobile App Design

## Brand Identity
- **App Name:** OmniReader x Omnivore
- **Primary Color:** #0a7ea4 (Omnivore Blue)
- **Accent Color:** #4caf50 (Success Green)
- **Background:** #ffffff (Light) / #151718 (Dark)
- **Typography:** Inter (sans-serif), with RTL support for Arabic

---

## Screen List

### 1. **Library Screen** (Home Tab)
- **Purpose:** Display all saved articles, bookmarks, and reading lists
- **Content:**
  - Search bar with filters (unread, bookmarked, by tag)
  - Article cards showing:
    - Article title
    - Domain/source
    - Reading time estimate
    - Number of notes/highlights
    - Thumbnail image (if available)
  - Floating action button (FAB) to add new article via URL or import
- **Functionality:**
  - Swipe to bookmark/archive
  - Tap to open article in reader
  - Long-press to see options (delete, share, move to list)

### 2. **Reader Screen** (Article View)
- **Purpose:** Distraction-free reading with highlighting and note-taking
- **Content:**
  - Article title and metadata (author, date, reading time)
  - Article text with adjustable font size and line spacing
  - Toolbar with:
    - Font size controls
    - Line spacing controls
    - Theme toggle (light/dark/sepia)
    - Share button
    - Back button
- **Functionality:**
  - **Text Selection & Highlighting:**
    - Select text → highlight options appear
    - Choose highlight color (yellow, green, blue, red, pink)
    - Add note to highlight (separate note modal)
  - **Notes System:**
    - Each highlight can have a separate note
    - Notes appear in a sidebar or collapsible section
    - Edit/delete notes
    - Notes sync to Supabase

### 3. **Notes Screen** (Highlights & Annotations)
- **Purpose:** View all notes and highlights for the current article
- **Content:**
  - List of highlights with associated notes
  - Each item shows:
    - Highlighted text (excerpt)
    - Note text (if any)
    - Timestamp
    - Color indicator
  - Edit/delete buttons for each note
- **Functionality:**
  - Tap to jump to highlight location in article
  - Swipe to delete
  - Export notes as text/PDF

### 4. **Settings Screen**
- **Purpose:** App configuration and user preferences
- **Content:**
  - **Reading Preferences:**
    - Default font size
    - Default line spacing
    - Default theme (light/dark/sepia)
    - Font family selection
  - **Sync Settings:**
    - Supabase connection status
    - Last sync time
    - Manual sync button
    - Auto-sync toggle
  - **Account:**
    - Sign in / Sign out
    - User email display
  - **Data:**
    - Export all data
    - Import from file
    - Clear local cache
  - **About:**
    - App version
    - Privacy policy link
    - Terms of service link

### 5. **Authentication Screen** (Sign In / Sign Up)
- **Purpose:** User account creation and login
- **Content:**
  - Email input field
  - Password input field
  - Sign in button
  - Create account button
  - Forgot password link
- **Functionality:**
  - OAuth (Google, Apple) if available
  - Email/password authentication via Supabase
  - Session persistence

---

## Primary User Flows

### Flow 1: Add & Read Article
1. User taps FAB on Library screen
2. User enters article URL or pastes content
3. App fetches and parses article content
4. Article is saved locally and to Supabase
5. User taps article to open Reader
6. Reader displays article in distraction-free mode
7. User can adjust font, theme, and reading settings

### Flow 2: Highlight & Take Notes
1. User selects text in Reader
2. Highlight menu appears with color options
3. User chooses highlight color
4. User can optionally add a note (modal opens)
5. Note is saved with the highlight
6. Highlight and note sync to Supabase
7. User can view all notes in Notes screen

### Flow 3: Sync with Omnivore Cloud
1. User signs in with Supabase credentials
2. App syncs local articles to Supabase
3. App syncs Supabase articles to local storage
4. Highlights and notes are merged (conflict resolution if needed)
5. Auto-sync runs every 5 minutes (configurable)
6. User can manually trigger sync from Settings

### Flow 4: Manage Articles
1. User swipes article card left/right to bookmark or archive
2. User long-presses to see more options
3. Options include: delete, share, move to list, add to reading list
4. Changes sync to Supabase

---

## Key Features

### Reading Experience
- **Distraction-Free Mode:** Hide status bar, navigation, and other UI elements
- **Adjustable Typography:** Font size, line spacing, font family
- **Multiple Themes:** Light, Dark, Sepia (for comfortable reading)
- **RTL Support:** Automatic detection and proper layout for Arabic text
- **Keep Screen Awake:** Screen stays on while reading (optional)

### Highlighting & Notes
- **Color-Coded Highlights:** 5 colors to choose from
- **Separate Notes Per Highlight:** Each highlight can have its own note
- **Note Editing:** Edit or delete notes anytime
- **Note Export:** Export all notes as text or PDF

### Cloud Sync
- **Supabase Integration:** All data synced to cloud
- **Offline Support:** Read articles offline, sync when online
- **Conflict Resolution:** Smart merging of local and cloud data
- **Auto-Sync:** Background sync every 5 minutes
- **Manual Sync:** User can trigger sync manually

### Organization
- **Reading Lists:** Create custom reading lists
- **Tags:** Tag articles for organization
- **Search:** Full-text search across articles and notes
- **Filters:** Filter by unread, bookmarked, by tag, by date

---

## Color Palette

| Color | Usage |
|-------|-------|
| #0a7ea4 | Primary buttons, links, active states |
| #4caf50 | Success states, highlights, confirmations |
| #f59e0b | Warnings, important notes |
| #ef4444 | Errors, delete actions |
| #ffffff | Light mode background |
| #151718 | Dark mode background |
| #f5f5f5 | Light mode surface (cards) |
| #1e2022 | Dark mode surface (cards) |
| #687076 | Muted text, secondary info |

---

## Highlight Colors (for notes)
- **Yellow:** #fbbf24 (default, general notes)
- **Green:** #4ade80 (important, key points)
- **Blue:** #60a5fa (questions, clarifications)
- **Red:** #f87171 (disagreement, critique)
- **Pink:** #f472b6 (personal reflection, ideas)

---

## Technical Considerations

### State Management
- React Context + useReducer for global state
- AsyncStorage for local persistence
- Supabase for cloud sync

### Data Models
- **Article:** { id, url, title, content, author, date, image, readingTime, createdAt, updatedAt }
- **Highlight:** { id, articleId, startOffset, endOffset, text, color, createdAt, updatedAt }
- **Note:** { id, highlightId, content, createdAt, updatedAt }
- **User:** { id, email, createdAt, updatedAt }

### Performance
- Lazy load article content
- Paginate article list (20 per page)
- Cache images locally
- Debounce sync operations

### Security
- Store auth tokens in secure storage (Expo SecureStore)
- Validate all user inputs
- Use HTTPS for all API calls
- Implement rate limiting on backend

---

## Accessibility
- High contrast text
- Large touch targets (minimum 44x44 points)
- Support for system text size preferences
- Screen reader support (VoiceOver on iOS, TalkBack on Android)
- Keyboard navigation

---

## Future Enhancements
- Voice reading (text-to-speech)
- Collaborative notes (share notes with others)
- AI-powered summaries
- Integration with other reading apps (Pocket, Instapaper)
- Offline article download
- Social sharing with notes
