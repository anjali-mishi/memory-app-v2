# Memory

A warm, cozy photo diary app for Android that helps you capture and preserve both visible moments (photos) and invisible moments (thoughts/feelings) with emotional context.

## 🎯 Project Vision

Memory solves a simple problem: you have thousands of photos, but memories fade. This app captures the **story behind the photo** at the moment it matters, so when you return weeks or years later, you remember not just what you saw, but what you *felt*.

**Target Users:** Late Millennials to Early Gen Z who capture every moment but struggle to maintain emotional connection to their past.

---

## ✨ Key Features (MVP)

- **Flexible Memory Capture**: Text, voice-to-text, audio recording, or photos - use any combination
- **Invisible Moments**: Capture thoughts and feelings even without photos
- **Kindle-Style Reading**: Pick up where you left off, swipe through memories naturally
- **Emotional Color Coding**: Auto-detected moods add visual warmth (happy = gold, calm = green, etc.)
- **Spotify-Style Audio**: Photos/notes at top, elegant player at bottom
- **Index Navigation**: Jump to any date with titled memory list
- **Private & Local**: Everything stays on your device, no cloud, no sharing

---

## 🛠️ Tech Stack

- **Language**: Kotlin
- **UI**: Jetpack Compose (Material3)
- **Architecture**: MVVM + Clean Architecture
- **Database**: Room (SQLite)
- **Dependency Injection**: Hilt
- **Image Loading**: Coil
- **Audio**: Android MediaPlayer
- **Min SDK**: API 24 (Android 7.0)
- **Target SDK**: API 34 (Android 14)

---

## 📋 Prerequisites

- **Android Studio**: Hedgehog (2023.1.1) or later
- **JDK**: 17 or higher
- **Gradle**: 8.0+ (managed via wrapper)
- **Android Device/Emulator**: API 24+

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/memory-app.git
cd memory-app
```

### 2. Open in Android Studio

- Launch Android Studio
- Select "Open an Existing Project"
- Navigate to the cloned directory
- Wait for Gradle sync to complete

### 3. Run the App

- Connect an Android device (USB debugging enabled) or start an emulator
- Click the "Run" button (▶️) or press `Shift + F10`
- Select your target device
- App will install and launch automatically

---

## 📁 Project Structure

```
app/
├── src/
│   ├── main/
│   │   ├── java/com/anjaligupta/memoryapp/
│   │   │   ├── di/              # Hilt dependency injection modules
│   │   │   ├── data/            # Data layer
│   │   │   │   ├── local/       # Room database, DAOs, entities
│   │   │   │   ├── repository/  # Repository implementations
│   │   │   │   └── model/       # Data models
│   │   │   ├── domain/          # Business logic (use cases)
│   │   │   ├── ui/              # Compose UI layer
│   │   │   │   ├── screens/     # Screen composables
│   │   │   │   ├── components/  # Reusable UI components
│   │   │   │   ├── theme/       # Material3 theming
│   │   │   │   └── navigation/  # Navigation graph
│   │   │   └── MainActivity.kt  # Single activity host
│   │   └── res/
│   │       ├── values/          # Strings, colors, themes
│   │       └── drawable/        # Icons and assets
│   └── test/                    # Unit tests (future)
├── build.gradle.kts             # App-level build config
└── libs.versions.toml           # Centralized dependency versions
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for detailed architecture documentation.

---

## 🗂️ Documentation

- **[product.md](product.md)** - Complete product specification and user research
- **[decisions.md](decisions.md)** - Technical decisions and architecture choices
- **[ARCHITECTURE.md](ARCHITECTURE.md)** - Detailed technical architecture
- **[TODO.md](TODO.md)** - Development roadmap and task tracking
- **[DESIGN_SYSTEM.md](DESIGN_SYSTEM.md)** - UI/UX guidelines (to be created)

---

## 🎨 Design Philosophy

**Warm/Cozy Scrapbook Aesthetic**
- Soft, muted pastels with emotional color coding
- Generous whitespace, not cluttered
- Handwriting-inspired but legible fonts
- Minimal, delightful micro-interactions
- Feels like talking to a trusted friend

---

## 🔒 Privacy & Security

- **100% Local Storage**: All data stored on device only
- **No Cloud, No Tracking**: Zero external data transmission
- **Device Lock Integration**: App inaccessible when device is locked
- **No Social Features**: Fully private by design

---

## 📝 Development Workflow

### Current Phase: MVP Development

1. Set up project structure and dependencies
2. Implement core data layer (Room + repositories)
3. Build memory capture UI
4. Implement Kindle-style navigation
5. Add audio recording and playback
6. Implement emotional tone detection
7. Build index navigation
8. Polish and personal testing

See [TODO.md](TODO.md) for detailed task breakdown.

---

## 🚧 MVP Constraints

**In Scope:**
- ✅ Text/audio/photo capture
- ✅ Chronological diary view with slider navigation
- ✅ Auto emotion detection (keyword matching)
- ✅ Index with memory titles
- ✅ Edit/delete memories
- ✅ Hide memories feature

**Out of Scope (V2):**
- ❌ Search functionality
- ❌ Pattern insights ("You were happiest when...")
- ❌ Memory resurfacing notifications
- ❌ Export/backup features
- ❌ Social sharing
- ❌ Video support
- ❌ Cloud sync

---

## 🎯 Success Criteria

**MVP is successful when:**
- Developer (you) uses it daily for X consecutive days
- Capture flow takes <30 seconds
- Browsing old memories feels emotionally meaningful
- Interface feels delightful and inviting
- No friction prevents regular use

---

## 🤝 Contributing

This is currently a solo learning project focused on exploring AI-assisted app design with Claude Code/Antigravity.

Future contributions may be welcomed after MVP completion.

---

## 📄 License

[To be determined]

---

## 🙏 Acknowledgments

- Built as a learning exercise in modern Android development
- Inspired by user research on photo diary pain points for Millennials/Gen Z
- Designed with Claude AI assistance

---

## 📧 Contact

Anjali Gupta - [Your contact info]

Project Link: [https://github.com/yourusername/memory-app](https://github.com/yourusername/memory-app)
