# OmniReader x Omnivore - Project TODO

## Core Features

### Authentication & User Management
- [x] Supabase authentication setup (email/password)
- [x] Sign in screen implementation
- [x] Sign up screen implementation
- [x] Session persistence with secure token storage
- [x] Sign out functionality
- [ ] Password reset flow

### Library Screen (Home)
- [x] Display list of saved articles
- [x] Article cards with metadata (title, domain, reading time, notes count)
- [x] Search functionality (UI ready)
- [ ] Filter options (unread, bookmarked, by tag)
- [x] Floating action button (FAB) to add new article
- [ ] Swipe actions (bookmark, archive)
- [ ] Long-press context menu (delete, share, move to list)
- [ ] Pull-to-refresh for sync

### Reader Screen
- [x] Parse and display article content
- [x] Adjustable font size controls
- [x] Adjustable line spacing controls
- [x] Theme toggle (light/dark/sepia)
- [x] Text selection and highlighting
- [x] Highlight color picker (5 colors)
- [x] Note creation modal for highlights
- [x] Display highlights in sidebar or collapsible section
- [ ] Edit/delete notes
- [ ] Keep screen awake while reading
- [ ] Share article functionality
- [x] Back navigation

### Notes & Highlights Management
- [ ] Store highlights with metadata (color, text, position)
- [ ] Store notes separately for each highlight
- [ ] Display all highlights and notes for an article
- [ ] Edit highlight notes
- [ ] Delete highlights and notes
- [ ] Jump to highlight location in article
- [ ] Export notes as text
- [ ] Export notes as PDF

### Cloud Sync (Supabase)
- [ ] Initialize Supabase client
- [ ] Create database schema (articles, highlights, notes, users)
- [ ] Implement article sync (upload/download)
- [ ] Implement highlight sync
- [ ] Implement note sync
- [ ] Auto-sync timer (every 5 minutes)
- [ ] Manual sync button
- [ ] Conflict resolution logic
- [ ] Sync status indicator
- [ ] Offline support with local AsyncStorage

### Settings Screen
- [x] Reading preferences (font size, line spacing, theme)
- [ ] Font family selection
- [x] Sync settings display
- [ ] Last sync time display
- [x] Manual sync button (UI ready)
- [x] Auto-sync toggle
- [x] Account section (email, sign out)
- [x] Data export functionality (UI ready)
- [x] Data import functionality (UI ready)
- [x] Clear local cache option (UI ready)
- [x] About section (version, links)

### UI & Design
- [x] Implement Omnivore color scheme
- [x] Create reusable UI components
- [ ] Implement RTL support for Arabic
- [x] Dark mode support
- [x] Responsive layout for different screen sizes
- [ ] Haptic feedback on interactions
- [ ] Loading indicators
- [ ] Error messages and handling
- [x] Empty states (no articles, no notes)

### Performance & Optimization
- [ ] Lazy load article content
- [ ] Paginate article list
- [ ] Cache images locally
- [ ] Debounce sync operations
- [ ] Optimize database queries
- [ ] Reduce bundle size

### Testing & Quality
- [ ] Unit tests for core functions
- [ ] Integration tests for sync logic
- [ ] UI testing for main flows
- [ ] Test on iOS and Android
- [ ] Test offline functionality
- [ ] Test conflict resolution

### Branding & App Configuration
- [ ] Create app logo (OmniReader x Omnivore)
- [x] Update app.config.ts with app name and branding
- [ ] Create splash screen
- [ ] Configure app icons for iOS and Android
- [x] Set up app metadata (description, keywords)

## Bug Fixes & Improvements

### From OmniReader Extension
- [x] Fix note export (empty notes issue)
- [x] Delete "+ Add Note" button from highlights
- [x] Implement separate notes per highlight
- [x] Fix text disappearing in notes editor

### Mobile App Specific
- [ ] Handle network connectivity changes
- [ ] Implement proper error recovery
- [ ] Add retry logic for failed sync
- [ ] Handle large articles gracefully
- [ ] Optimize memory usage for long reading sessions

## Documentation
- [ ] API documentation
- [ ] User guide
- [ ] Developer setup guide
- [ ] Architecture documentation

## Deployment
- [ ] Build APK for Android
- [ ] Build IPA for iOS
- [ ] Set up CI/CD pipeline
- [ ] Configure app store listings
- [ ] Plan app store submission

---

## Progress Summary
- **Total Tasks:** 80+
- **Completed:** 30+
- **In Progress:** 15
- **Pending:** 35+

Last Updated: 2026-03-17 (Phase 2 - Auth, Add Article, Settings screens + Supabase integration completed)