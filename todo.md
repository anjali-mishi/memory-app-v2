# TODO - Development Roadmap

**Project:** Memory - Photo Diary App  
**Status:** MVP Development  
**Last Updated:** 2026-02-15

---

## 🎯 MVP Goal

Build a functional photo diary app that you personally use for X consecutive days. The app must allow:
1. Quick memory capture (text/audio/photo)
2. Kindle-style browsing with resume capability
3. Index navigation with titled memories
4. Emotional color coding (auto-detected)
5. Edit/delete/hide memories

---

## 📊 Progress Overview

```
[████░░░░░░░░░░░░░░░░] 20% Complete

✅ Completed: 4 tasks
🔄 In Progress: 0 tasks
⏳ Not Started: 16 tasks
```

---

## Phase 1: Project Setup & Foundation

### ✅ Completed
- [x] Product specification (product.md)
- [x] Technical decisions (decisions.md)
- [x] Architecture documentation (ARCHITECTURE.md)
- [x] README and TODO setup

### 🔄 In Progress
- [ ] None

### ⏳ To Do
- [ ] **Set up Android Studio project**
  - Create new Kotlin project with Jetpack Compose
  - Configure `build.gradle.kts` with dependencies
  - Set up `libs.versions.toml` for version catalog
  - Configure Hilt for dependency injection
  - Set up package structure as per ARCHITECTURE.md

- [ ] **Initialize Git repository**
  - Create `.gitignore` (exclude build files, local.properties)
  - Initial commit with project structure
  - Create remote repository (GitHub)

- [ ] **Configure Room Database**
  - Create `MemoryEntity` data class
  - Create `MemoryDao` interface with all CRUD operations
  - Create `MemoryDatabase` abstract class
  - Add database module in Hilt

---

## Phase 2: Core Data Layer (Week 1-2)

### Data Models & Storage
- [ ] **Create domain models**
  - `Memory` data class
  - `EmotionalTone` enum
  - Type converters for Room

- [ ] **Implement Repository**
  - `MemoryRepository` interface
  - `MemoryRepositoryImpl` with Room integration
  - Unit tests for repository (optional for MVP)

- [ ] **Build File Manager**
  - `FileManager.kt` utility class
  - Photo save/delete functions
  - Audio save/delete functions
  - Internal storage directory setup

### Use Cases
- [ ] **Create memory use cases**
  - `CreateMemoryUseCase` - save new memory
  - `GetMemoriesUseCase` - fetch all visible memories
  - `GetMemoryByIdUseCase` - fetch single memory
  - `UpdateMemoryUseCase` - edit existing memory
  - `DeleteMemoryUseCase` - delete memory + files
  - `HideMemoryUseCase` - hide/unhide memory
  - `GetLastViewedMemoryUseCase` - resume position
  - `DetectEmotionUseCase` - keyword matching logic

---

## Phase 3: UI Foundation & Theme (Week 2-3)

### Design System
- [ ] **Create DESIGN_SYSTEM.md** (deferred from decisions.md)
  - Define warm/cozy color palette with hex codes
  - Map emotional tones to colors (Happy=Gold, Sad=Blue, etc.)
  - Choose typography (handwriting-inspired fonts)
  - Define spacing system (4dp, 8dp, 16dp grid)
  - Document component styles

- [ ] **Implement Material3 theme**
  - `Color.kt` - color palette
  - `Type.kt` - typography scale
  - `Theme.kt` - Material3 theme setup
  - `Dimensions.kt` - spacing constants

### Navigation
- [ ] **Set up Navigation Compose**
  - `Screen.kt` - sealed class for routes
  - `NavGraph.kt` - navigation graph setup
  - Test navigation between screens

---

## Phase 4: Memory Creation (Week 3-4)

### Create Memory Screen
- [ ] **Build CreateMemoryScreen UI**
  - Text input field (multiline)
  - Voice-to-text button with speech recognition
  - Audio recording button with record/stop controls
  - Photo picker (camera + gallery)
  - Memory title input (auto-suggest from first line)
  - Save button

- [ ] **Implement CreateMemoryViewModel**
  - Handle text input state
  - Integrate Android SpeechRecognizer API
  - Integrate MediaRecorder for audio
  - Handle photo URI from picker
  - Call CreateMemoryUseCase on save
  - Navigate back on success

- [ ] **Handle runtime permissions**
  - Audio recording permission (RECORD_AUDIO)
  - Camera permission (CAMERA)
  - Storage permission if needed (READ_EXTERNAL_STORAGE)

### Validation & Error Handling
- [ ] **Input validation**
  - Ensure at least one content type (text/audio/photo)
  - Show error if nothing is entered
  - Handle large file sizes gracefully

---

## Phase 5: Memory Viewing (Week 4-5)

### Home Screen (Kindle-Style)
- [ ] **Build HomeScreen UI**
  - VerticalPager for swiping through memories
  - Resume at last viewed memory on launch
  - Bottom timeline slider component
  - Floating "+" button (navigate to create)
  - Floating "Index" button (top right)

- [ ] **Build MemoryCard component**
  - Display date/time stamp
  - Show emotional color indicator (border or background)
  - Render text content (if present)
  - Show photo (if present) with Coil
  - Embed audio player (if present) - Spotify style
  - Long-press menu: Edit / Delete / Hide

- [ ] **Build TimelineSlider component**
  - Horizontal slider at bottom
  - Show current position (e.g., "15 / 234")
  - Draggable to jump between memories
  - Smooth animation on jump

- [ ] **Implement HomeViewModel**
  - Load all memories from repository (Flow)
  - Track current memory index
  - Handle jump to specific index
  - Update last viewed timestamp

### Audio Player Component (Spotify-Style)
- [ ] **Build AudioPlayer component**
  - Fixed at bottom of screen
  - Play/pause button
  - Scrubber (seek bar)
  - Current time / total duration display
  - Integrate Android MediaPlayer API
  - Handle playback state (playing, paused, stopped)

---

## Phase 6: Memory Detail & Editing (Week 5-6)

### Memory Detail Screen
- [ ] **Build MemoryDetailScreen UI**
  - Full-screen view of single memory
  - Edit button (navigate to edit mode)
  - Delete button (with confirmation dialog)
  - Hide/unhide toggle
  - Back button

- [ ] **Implement MemoryDetailViewModel**
  - Load memory by ID
  - Handle edit navigation
  - Handle delete with file cleanup
  - Handle hide/unhide toggle

### Edit Memory Flow
- [ ] **Reuse CreateMemoryScreen for editing**
  - Pre-populate fields with existing data
  - Allow changing text/title
  - Allow adding/removing photo
  - Allow re-recording audio
  - Update timestamp on save

---

## Phase 7: Index Navigation (Week 6-7)

### Index Screen
- [ ] **Build IndexScreen UI**
  - List of dates (grouped by date)
  - Each date shows memory titles below it
  - Hierarchical structure (collapsible?)
  - Tap date → jump to first memory of that day
  - Tap memory title → jump to that specific memory
  - Back button to return to home

- [ ] **Implement IndexViewModel**
  - Group memories by date
  - Generate memory titles (from first line or user-defined)
  - Handle navigation with memory ID

### Memory Title Auto-Generation
- [ ] **Implement title logic**
  - If user provides title, use it
  - Else, use first 30 characters of text content
  - If no text, use "Memory from [date]"
  - Allow editing title later

---

## Phase 8: Emotion Detection & Color Coding (Week 7)

### Emotion Detection
- [ ] **Refine DetectEmotionUseCase**
  - Test keyword matching with real diary entries
  - Adjust keywords if needed
  - Handle mixed emotions (prioritize strongest signal)

### Visual Color Coding
- [ ] **Apply colors to UI**
  - MemoryCard border or background tint based on emotion
  - Subtle, not overwhelming
  - Test with different emotions for visual balance
  - Ensure text readability on colored backgrounds

---

## Phase 9: Polish & Refinement (Week 8)

### UI/UX Polish
- [ ] **Micro-interactions**
  - Smooth transitions between screens
  - Fade-in animations for memory cards
  - Haptic feedback on save/delete
  - Ripple effects on buttons

- [ ] **Empty states**
  - First-time user: "Create your first memory" prompt
  - No memories: Simple, inviting message

- [ ] **Loading states**
  - Show loading indicator when fetching memories
  - Skeleton screens for better perceived performance

### Error Handling
- [ ] **User-facing error messages**
  - Storage full → "Not enough space to save"
  - Permission denied → "Microphone access needed"
  - File not found → "Memory file missing"
  - Generic errors → "Something went wrong, try again"

### Accessibility
- [ ] **Basic accessibility**
  - Content descriptions for all buttons/images
  - Semantic labeling for screen readers
  - Sufficient color contrast

---

## Phase 10: Testing & Dogfooding (Week 8-9)

### Personal Testing
- [ ] **Use the app daily for X days** (define X: 7? 14? 30?)
  - Capture real memories (text, photo, audio mix)
  - Browse old memories regularly
  - Note friction points, bugs, confusing UX

- [ ] **Iteration based on usage**
  - Fix critical bugs
  - Smooth out rough edges
  - Adjust emotion detection if inaccurate
  - Tweak color palette if not cozy enough

### Manual Testing Checklist
- [ ] Create memory with text only
- [ ] Create memory with photo only
- [ ] Create memory with audio only
- [ ] Create memory with text + photo
- [ ] Create memory with text + audio + photo
- [ ] Edit existing memory (change text, add photo)
- [ ] Delete memory (verify files are deleted)
- [ ] Hide memory (verify it disappears from feed)
- [ ] Unhide memory (verify it reappears)
- [ ] Navigate via timeline slider
- [ ] Navigate via index
- [ ] Resume at last viewed memory
- [ ] Audio playback (play, pause, seek)
- [ ] Permissions: deny and re-grant
- [ ] Edge cases: very long text, large photos, 30-min audio

---

## Phase 11: MVP Release (Week 10)

### Final Cleanup
- [ ] Remove debug logs
- [ ] Optimize ProGuard rules for release build
- [ ] Generate signed APK
- [ ] Test release build on physical device

### Documentation
- [ ] Update README with screenshots (optional)
- [ ] Document known limitations
- [ ] Write release notes

---

## 🐛 Known Issues / Bugs

*Track bugs as you discover them during development*

- [ ] None yet

---

## 💡 Ideas Parking Lot (V2 Features)

*Great ideas that are out of scope for MVP but worth noting*

### Search & Discovery
- [ ] Full-text search across all memories
- [ ] Filter by emotion tag
- [ ] Date range picker
- [ ] Search by keywords in titles

### Intelligence & Insights
- [ ] Pattern recognition: "You were happiest when..."
- [ ] Visual mood timeline (graph over months)
- [ ] Auto-tagging: people, places, activities (ML-based)
- [ ] "Shuffle memories" - random browsing mode

### Memory Resurfacing
- [ ] "On this day" notifications (opt-in)
- [ ] "Random memory" daily notification
- [ ] Smart resurfacing based on current mood

### Sharing & Export
- [ ] Export single memory as PDF/image
- [ ] Backup to Google Drive (encrypted)
- [ ] Restore from backup
- [ ] Share memory with friends (controlled sharing)

### Media Enhancements
- [ ] Multi-photo per memory (gallery)
- [ ] Video recording support
- [ ] Voice note transcription (speech-to-text for audio)
- [ ] Photo editing (crop, filters)

### Personalization
- [ ] Custom themes (beyond warm/cozy)
- [ ] Font selection
- [ ] Accent color picker
- [ ] Dark mode

### Advanced Features
- [ ] Tags/categories (manual or auto)
- [ ] Location tagging (if user opts in)
- [ ] Weather data integration
- [ ] Collaborative journals (share with partner/family)
- [ ] Streaks & gamification (use with caution)

---

## 📝 Notes & Learnings

*Capture insights during development*

### Design Decisions During Build
- TBD as you build

### Technical Challenges
- TBD as you encounter them

### User Experience Insights
- TBD from dogfooding

---

## 🎯 Success Metrics (Revisit Weekly)

**Week 1-2:** Foundation complete, can save and retrieve memories  
**Week 3-4:** Can create memories with all input types  
**Week 5-6:** Can browse and edit memories smoothly  
**Week 7-8:** Full MVP feature set working  
**Week 8-9:** Daily usage feels natural, no major friction  
**Week 10:** MVP shipped, personal usage sustained for X days

---

## ⏰ Time Tracking (Optional)

*If you want to track hours spent*

| Phase | Estimated Hours | Actual Hours | Notes |
|-------|----------------|--------------|-------|
| Phase 1: Setup | 4h | - | - |
| Phase 2: Data Layer | 8h | - | - |
| Phase 3: UI Foundation | 6h | - | - |
| Phase 4: Create Memory | 10h | - | - |
| Phase 5: View Memories | 12h | - | - |
| Phase 6: Detail & Edit | 8h | - | - |
| Phase 7: Index Navigation | 6h | - | - |
| Phase 8: Emotion & Color | 4h | - | - |
| Phase 9: Polish | 8h | - | - |
| Phase 10: Testing | 10h | - | - |
| **Total** | **~76h** | - | ~10 days @ 8h/day |

---

**Remember:** This is an MVP. Prioritize core functionality over perfection. Ship it, use it, iterate.

🚀 **Next Action:** Set up Android Studio project and configure Hilt.
