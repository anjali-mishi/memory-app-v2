# AI Development Prompt Guide - Memory App
## Step-by-Step Prompts for Building Android App with Claude Code/Antigravity

**Purpose:** This document contains exact prompts to use in sequence, one task at a time, to avoid hallucination and maintain code quality.

**How to Use:**
1. Copy prompt exactly as written
2. Wait for AI to complete task
3. Review output before moving to next prompt
4. Check off each step as you complete it
5. Update this doc if you deviate from plan

---

## 📋 Pre-Development Setup

### Setup 1: Context Loading
```
Read and understand these files in order:
1. product.md
2. decisions.md
3. ARCHITECTURE.md
4. TODO.md

After reading, confirm:
- What problem are we solving?
- Who is the target user?
- What is the MVP scope?
- What tech stack are we using?

Do not generate any code yet. Just confirm understanding.
```

**Expected Response:** AI summarizes the project
**Action:** Verify AI understood correctly, correct any misunderstandings

---

### Setup 2: Verify Environment
```
Guide me through verifying my development environment has:
1. Android Studio (version Hedgehog or later)
2. JDK 17 or higher
3. Android SDK with API 24-34
4. Git installed and configured

Provide step-by-step verification commands for each.
Do not proceed to next step until I confirm all are ready.
```

**Expected Response:** Checklist with verification commands
**Action:** Run each command, confirm to AI

---

### Setup 3: Create Git Repository
```
Guide me through:
1. Creating a new Git repository for this project
2. Creating appropriate .gitignore file for Android/Kotlin projects
3. Making initial commit with just .gitignore

Provide exact git commands one at a time.
Wait for my confirmation after each command before giving the next.
```

**Expected Response:** One git command at a time
**Action:** Execute each, confirm success

---

## 🏗️ Phase 1: Project Setup & Configuration

### P1.1: Create Android Project
```
Guide me through creating a new Android Studio project with these specifications:
- Project name: Memory
- Package name: com.anjaligupta.memoryapp
- Language: Kotlin
- Minimum SDK: API 24
- Build configuration: Jetpack Compose
- No initial activity (we'll create custom)

Provide step-by-step instructions in Android Studio UI.
Stop after project is created successfully.
```

**Expected Response:** Step-by-step UI instructions
**Action:** Follow instructions, confirm project created

---

### P1.2: Setup Version Catalog
```
Create a libs.versions.toml file for centralized dependency management.

Include these libraries with latest stable versions as of Feb 2025:
- Kotlin
- Compose (BOM + ui, material3, tooling)
- Room (runtime, compiler, ktx)
- Hilt (android, compiler)
- Coil (compose)
- Navigation Compose
- Lifecycle (viewmodel-compose, runtime-compose)
- Coroutines
- Accompanist Permissions

Provide the complete libs.versions.toml file content.
Do not modify build.gradle files yet.
```

**Expected Response:** Complete libs.versions.toml file
**Action:** Create file in gradle/ folder, paste content

---

### P1.3: Configure Root build.gradle.kts
```
Update the root-level build.gradle.kts to:
1. Add Hilt gradle plugin
2. Configure Kotlin version from version catalog

Show me only the changes needed, not the entire file.
Wait for my confirmation before proceeding to app-level build file.
```

**Expected Response:** Specific lines to add/change
**Action:** Make changes, sync Gradle, confirm success

---

### P1.4: Configure App build.gradle.kts
```
Update app/build.gradle.kts to:
1. Apply Hilt plugin
2. Configure Compose
3. Add all dependencies from version catalog
4. Set compileSdk, minSdk, targetSdk as per decisions.md
5. Configure buildFeatures for Compose

Show me the complete app/build.gradle.kts file.
After I confirm, I'll sync Gradle and report any errors.
```

**Expected Response:** Complete build.gradle.kts content
**Action:** Replace file content, sync Gradle, report errors (if any)

---

### P1.5: Create Package Structure
```
Guide me through creating this package structure in 
src/main/java/com/anjaligupta/memoryapp/:

- di/
- data/local/database/
- data/local/dao/
- data/local/entity/
- data/repository/
- data/model/
- domain/repository/
- domain/usecase/
- ui/screens/home/
- ui/screens/create/
- ui/screens/detail/
- ui/screens/index/
- ui/components/
- ui/navigation/
- ui/theme/
- util/

Confirm the structure matches ARCHITECTURE.md.
Do not create any files yet.
```

**Expected Response:** Confirmation of package structure
**Action:** Create all folders in Android Studio

---

### P1.6: Git Checkpoint 1
```
Guide me through:
1. Adding all new files to Git staging
2. Committing with message: "Initial project setup with dependencies"
3. Verifying commit was successful

Provide git commands one at a time.
```

**Expected Response:** Git commands sequentially
**Action:** Execute, confirm each step

---

## 🗄️ Phase 2: Data Layer - Models & Database

### P2.1: Create EmotionalTone Enum
```
Create data/model/EmotionalTone.kt enum class with these values:
- HAPPY
- SAD
- ANXIOUS
- CALM
- EXCITED
- NEUTRAL

Each should have a color property (hex string) as defined in our design system:
- HAPPY: "#FFD700"
- SAD: "#4A90E2"
- ANXIOUS: "#9B59B6"
- CALM: "#2A9D8F"
- EXCITED: "#F4A261"
- NEUTRAL: "#D4C5B9"

Provide complete file content. I will create the file and confirm.
```

**Expected Response:** Complete EmotionalTone.kt file
**Action:** Create file, paste, verify compiles

---

### P2.2: Create Memory Domain Model
```
Create data/model/Memory.kt data class with these fields:
- id: String
- timestamp: Long
- title: String
- textContent: String?
- audioFilePath: String?
- photoFilePath: String?
- emotionalTone: EmotionalTone?
- isHidden: Boolean (default false)
- lastViewedAt: Long?
- createdAt: Long
- updatedAt: Long

Add proper imports.
Provide complete file content.
```

**Expected Response:** Complete Memory.kt file
**Action:** Create file, paste, verify compiles

---

### P2.3: Create Room Entity
```
Create data/local/entity/MemoryEntity.kt as Room entity.

Requirements:
- Table name: "memories"
- All fields from Memory model
- Proper Room annotations (@Entity, @PrimaryKey, @ColumnInfo)
- Type converter for EmotionalTone (enum to string)

Provide complete file with all necessary imports.
```

**Expected Response:** Complete MemoryEntity.kt file
**Action:** Create file, paste, verify compiles

---

### P2.4: Create Type Converters
```
Create data/local/database/Converters.kt for Room type conversions.

Include converters for:
- EmotionalTone to String and back
- Long? (nullable) handling

Use @TypeConverter annotation.
Provide complete file.
```

**Expected Response:** Complete Converters.kt file
**Action:** Create file, paste, verify compiles

---

### P2.5: Create DAO
```
Create data/local/dao/MemoryDao.kt interface with these methods:

1. getAllMemoriesFlow(): Flow<List<MemoryEntity>> 
   - Exclude hidden memories
   - Order by timestamp DESC

2. getMemoryById(id: String): MemoryEntity?
   - Suspend function

3. insert(memory: MemoryEntity)
   - Suspend, replace on conflict

4. update(memory: MemoryEntity)
   - Suspend function

5. delete(memory: MemoryEntity)
   - Suspend function

6. getLastViewedMemory(): MemoryEntity?
   - Exclude hidden
   - Order by lastViewedAt DESC
   - Limit 1
   - Suspend function

7. getUniqueDates(): Flow<List<String>>
   - Return distinct dates (YYYY-MM-DD format)
   - Exclude hidden
   - Order DESC

Include all Room annotations and proper queries.
Provide complete file.
```

**Expected Response:** Complete MemoryDao.kt file
**Action:** Create file, paste, verify compiles

---

### P2.6: Create Room Database
```
Create data/local/database/MemoryDatabase.kt abstract class.

Requirements:
- Extend RoomDatabase
- Version 1
- Include MemoryEntity in entities
- Include Converters as TypeConverters
- Abstract function: memoryDao(): MemoryDao

Provide complete file with all annotations.
```

**Expected Response:** Complete MemoryDatabase.kt file
**Action:** Create file, paste, verify compiles

---

### P2.7: Create Mapper Extension
```
Create data/model/MemoryMapper.kt with extension functions:

1. MemoryEntity.toDomain(): Memory
2. Memory.toEntity(): MemoryEntity

These convert between entity and domain model.
Handle all fields including nullables.

Provide complete file.
```

**Expected Response:** Complete MemoryMapper.kt file
**Action:** Create file, paste, verify compiles

---

### P2.8: Compile Check & Git Checkpoint
```
Before proceeding:
1. Rebuild project (Build > Rebuild Project)
2. Report any compilation errors
3. If no errors, guide me through git commit:
   - Message: "Add data models, Room entity, DAO, and database"
```

**Expected Response:** Build verification + git commands
**Action:** Build, fix errors if any, commit

---

## 🔌 Phase 3: Dependency Injection Setup

### P3.1: Create Application Class
```
Create MemoryApplication.kt in root package (com.anjaligupta.memoryapp).

Requirements:
- Extend Application
- Add @HiltAndroidApp annotation
- No additional logic needed

Provide complete file.
After I create it, I'll also need to update AndroidManifest.xml.
```

**Expected Response:** Complete MemoryApplication.kt file
**Action:** Create file, paste, wait for manifest instructions

---

### P3.2: Update AndroidManifest.xml
```
Show me exactly what to add to AndroidManifest.xml to register MemoryApplication.

Provide only the android:name attribute change, not entire file.
```

**Expected Response:** Specific manifest change
**Action:** Update manifest, verify builds

---

### P3.3: Create Database Module
```
Create di/DatabaseModule.kt for Hilt.

Requirements:
- @Module and @InstallIn(SingletonComponent::class)
- Provide MemoryDatabase instance (singleton)
  - Use Room.databaseBuilder
  - Database name: "memory_database"
- Provide MemoryDao from database

Include all necessary imports and annotations.
Provide complete file.
```

**Expected Response:** Complete DatabaseModule.kt file
**Action:** Create file, paste, verify compiles

---

### P3.4: Compile & Git Checkpoint
```
1. Rebuild project
2. Report compilation status
3. If successful, git commit:
   - Message: "Add Hilt setup and database module"
```

**Expected Response:** Build verification + git commands
**Action:** Build, commit

---

## 📦 Phase 4: Repository Layer

### P4.1: Create Repository Interface
```
Create domain/repository/MemoryRepository.kt interface.

Methods:
- getAllMemories(): Flow<List<Memory>>
- getMemoryById(id: String): Memory?
- insertMemory(memory: Memory)
- updateMemory(memory: Memory)
- deleteMemory(memory: Memory)
- getLastViewedMemory(): Memory?
- getUniqueDates(): Flow<List<String>>

All methods should be suspend except Flow returns.
Provide complete file.
```

**Expected Response:** Complete MemoryRepository.kt interface
**Action:** Create file, paste, verify compiles

---

### P4.2: Create Repository Implementation
```
Create data/repository/MemoryRepositoryImpl.kt.

Requirements:
- Implement MemoryRepository interface
- Inject MemoryDao via constructor
- Use mapper functions (toEntity/toDomain)
- Wrap in try-catch for database operations
- Use Dispatchers.IO for suspend functions

Provide complete file with proper error handling.
```

**Expected Response:** Complete MemoryRepositoryImpl.kt file
**Action:** Create file, paste, verify compiles

---

### P4.3: Create Repository Module
```
Create di/RepositoryModule.kt for Hilt.

Requirements:
- @Module and @InstallIn(SingletonComponent::class)
- Use @Binds to bind MemoryRepositoryImpl to MemoryRepository interface

Provide complete file.
```

**Expected Response:** Complete RepositoryModule.kt file
**Action:** Create file, paste, verify compiles

---

### P4.4: Git Checkpoint
```
Rebuild and commit:
- Message: "Add repository layer with implementation"
```

**Expected Response:** Git commands
**Action:** Build, commit

---

## 🎯 Phase 5: Use Cases / Business Logic

### P5.1: Create DetectEmotionUseCase
```
Create domain/usecase/DetectEmotionUseCase.kt.

Requirements:
- Inject via constructor (no dependencies for MVP)
- operator fun invoke(text: String): EmotionalTone
- Simple keyword matching as defined in ARCHITECTURE.md
- Return NEUTRAL if no keywords match

Include the keyword map for all emotions:
- HAPPY: "happy", "joy", "excited", "love", "amazing", "great", "wonderful", "smile", "laugh", "fun"
- SAD: "sad", "cry", "miss", "lost", "hurt", "pain", "upset", "disappointed", "lonely"
- ANXIOUS: "anxious", "worry", "stress", "nervous", "scared", "afraid", "panic", "overwhelmed", "tense"
- CALM: "calm", "peace", "relax", "quiet", "serene", "tranquil", "content", "comfortable"
- EXCITED: "excited", "thrilled", "can't wait", "pumped", "energized", "eager", "hyped"

Provide complete file.
```

**Expected Response:** Complete DetectEmotionUseCase.kt file
**Action:** Create file, paste, verify compiles

---

### P5.2: Create FileManager Utility
```
Create util/FileManager.kt class.

Requirements:
- Inject @ApplicationContext via Hilt
- Create photos/ and audio/ directories in context.filesDir
- Methods:
  1. suspend fun savePhoto(uri: Uri): String (returns absolute path)
  2. suspend fun saveAudio(uri: Uri): String (returns absolute path)
  3. suspend fun deleteFile(path: String): Boolean
- Use Dispatchers.IO
- Handle file copy with proper error handling

Provide complete file.
```

**Expected Response:** Complete FileManager.kt file
**Action:** Create file, paste, verify compiles

---

### P5.3: Create FileManager Module
```
Create di/FileManagerModule.kt to provide FileManager as singleton.

Requirements:
- @Module and @InstallIn(SingletonComponent::class)
- @Provides @Singleton for FileManager

Provide complete file.
```

**Expected Response:** Complete FileManagerModule.kt file
**Action:** Create file, paste, verify compiles

---

### P5.4: Create CreateMemoryUseCase
```
Create domain/usecase/CreateMemoryUseCase.kt.

Requirements:
- Inject MemoryRepository, DetectEmotionUseCase, FileManager
- suspend operator fun invoke(
    title: String,
    textContent: String?,
    photoUri: Uri?,
    audioUri: Uri?
  ): Result<Memory>
- Generate UUID for id
- Use current timestamp
- Detect emotion from textContent
- Save photo/audio files if provided
- Insert to repository
- Return Result.success or Result.failure

Provide complete file with proper error handling.
```

**Expected Response:** Complete CreateMemoryUseCase.kt file
**Action:** Create file, paste, verify compiles

---

### P5.5: Create Remaining Use Cases (Batch)
```
Create these use cases in domain/usecase/:

1. GetMemoriesUseCase.kt
   - Inject MemoryRepository
   - operator fun invoke(): Flow<List<Memory>>
   - Return repository.getAllMemories()

2. GetMemoryByIdUseCase.kt
   - Inject MemoryRepository
   - suspend operator fun invoke(id: String): Memory?
   - Return repository.getMemoryById(id)

3. UpdateMemoryUseCase.kt
   - Inject MemoryRepository, DetectEmotionUseCase
   - suspend operator fun invoke(memory: Memory): Result<Unit>
   - Re-detect emotion if textContent changed
   - Update timestamp
   - Call repository.updateMemory

4. DeleteMemoryUseCase.kt
   - Inject MemoryRepository, FileManager
   - suspend operator fun invoke(memory: Memory): Result<Unit>
   - Delete associated files (photo, audio)
   - Delete from repository

5. HideMemoryUseCase.kt
   - Inject MemoryRepository
   - suspend operator fun invoke(memoryId: String, hide: Boolean): Result<Unit>
   - Get memory, update isHidden, save

6. GetLastViewedMemoryUseCase.kt
   - Inject MemoryRepository
   - suspend operator fun invoke(): Memory?
   - Return repository.getLastViewedMemory()

Provide each file separately. I'll confirm after each one before you provide the next.
Start with GetMemoriesUseCase.kt.
```

**Expected Response:** GetMemoriesUseCase.kt first
**Action:** Create file, paste, confirm, request next

---

### P5.6: Git Checkpoint
```
After all use cases are created:
1. Rebuild project
2. Fix any errors
3. Commit: "Add use cases and file management"
```

**Expected Response:** Build verification + git commands
**Action:** Build, commit

---

## 🎨 Phase 6: UI Theme & Design System

### P6.1: Create Color Palette
```
Create ui/theme/Color.kt with:

1. Emotional tone colors (from EmotionalTone enum)
2. Material3 color scheme for light theme:
   - Primary: Warm orange (#F4A261)
   - Secondary: Calm teal (#2A9D8F)
   - Tertiary: Soft beige (#E9C46A)
   - Surface: Off-white (#FAF9F6)
   - Background: Cream (#FFFAF0)
   - Error: Soft red (#E76F51)

3. Additional semantic colors:
   - TextPrimary: Dark gray (#2C3E50)
   - TextSecondary: Medium gray (#7F8C8D)

Use Color class from Compose.
Provide complete file.
```

**Expected Response:** Complete Color.kt file
**Action:** Create file, paste, verify compiles

---

### P6.2: Create Typography
```
Create ui/theme/Type.kt with Material3 typography.

Font style: Use default system font for MVP (can customize later)

Define typography scale:
- displayLarge: 32sp, FontWeight.Bold
- headlineLarge: 24sp, FontWeight.Bold
- titleLarge: 20sp, FontWeight.SemiBold
- bodyLarge: 16sp, FontWeight.Normal
- bodyMedium: 14sp, FontWeight.Normal
- labelMedium: 12sp, FontWeight.Medium

Provide complete file.
```

**Expected Response:** Complete Type.kt file
**Action:** Create file, paste, verify compiles

---

### P6.3: Create Dimensions
```
Create ui/theme/Dimensions.kt object with spacing system.

Define:
- SpaceExtraSmall: 4.dp
- SpaceSmall: 8.dp
- SpaceMedium: 16.dp
- SpaceLarge: 24.dp
- SpaceExtraLarge: 32.dp

- CornerRadiusSmall: 8.dp
- CornerRadiusMedium: 16.dp
- CornerRadiusLarge: 24.dp

- ElevationSmall: 2.dp
- ElevationMedium: 4.dp
- ElevationLarge: 8.dp

Provide complete file.
```

**Expected Response:** Complete Dimensions.kt file
**Action:** Create file, paste, verify compiles

---

### P6.4: Create Theme
```
Create ui/theme/Theme.kt with Material3 theme setup.

Requirements:
- Use colors from Color.kt
- Use typography from Type.kt
- Support light theme only for MVP
- MemoryTheme composable that wraps MaterialTheme
- Apply to entire app

Provide complete file.
```

**Expected Response:** Complete Theme.kt file
**Action:** Create file, paste, verify compiles

---

### P6.5: Git Checkpoint
```
Commit: "Add Material3 theme with warm/cozy design system"
```

**Expected Response:** Git commands
**Action:** Commit

---

## 🧭 Phase 7: Navigation Setup

### P7.1: Create Screen Routes
```
Create ui/navigation/Screen.kt sealed class.

Define routes:
- Home (base route)
- CreateMemory
- MemoryDetail (with memoryId argument)
- Index

For MemoryDetail, include createRoute(memoryId: String) helper function.

Provide complete file.
```

**Expected Response:** Complete Screen.kt file
**Action:** Create file, paste, verify compiles

---

### P7.2: Create NavGraph
```
Create ui/navigation/NavGraph.kt composable function.

Requirements:
- Accept NavHostController parameter
- Use NavHost with startDestination = Home
- Define composable destinations for:
  1. Home screen (placeholder for now)
  2. CreateMemory screen (placeholder)
  3. MemoryDetail screen (with memoryId argument)
  4. Index screen (placeholder)

For placeholders, just use Box with Text showing screen name.

Provide complete file.
```

**Expected Response:** Complete NavGraph.kt file
**Action:** Create file, paste, verify compiles

---

### P7.3: Create MainActivity
```
Update MainActivity.kt to:
1. Extend ComponentActivity
2. Add @AndroidEntryPoint annotation (Hilt)
3. In onCreate, use setContent with MemoryTheme
4. Create NavController with rememberNavController()
5. Call NavGraph composable

Provide complete file.
```

**Expected Response:** Complete MainActivity.kt file
**Action:** Replace existing, verify compiles

---

### P7.4: Update AndroidManifest for MainActivity
```
Show me what to add/change in AndroidManifest.xml for MainActivity:
- Set as launcher activity
- Screen orientation: portrait only
- Any other necessary attributes

Provide only the <activity> tag content.
```

**Expected Response:** Activity tag content
**Action:** Update manifest

---

### P7.5: Test Basic Navigation
```
Guide me through:
1. Running the app on emulator/device
2. Verifying MemoryTheme is applied (should see warm colors)
3. Checking that Home placeholder screen shows

Report any runtime errors if they occur.
```

**Expected Response:** Testing instructions
**Action:** Run app, verify, report status

---

### P7.6: Git Checkpoint
```
Commit: "Add navigation setup and MainActivity"
```

**Expected Response:** Git commands
**Action:** Commit

---

## ✍️ Phase 8: Create Memory Screen (First Real Feature)

### P8.1: Create CreateMemoryViewModel (Skeleton)
```
Create ui/screens/create/CreateMemoryViewModel.kt.

Requirements:
- Extend ViewModel
- Add @HiltViewModel annotation
- Inject CreateMemoryUseCase
- Define UI state data class:
  data class CreateMemoryUiState(
    val title: String = "",
    val textContent: String = "",
    val photoUri: Uri? = null,
    val audioUri: Uri? = null,
    val isLoading: Boolean = false,
    val error: String? = null,
    val isSaved: Boolean = false
  )

- Expose uiState as StateFlow
- Add update methods:
  - fun updateTitle(title: String)
  - fun updateText(text: String)
  - fun updatePhoto(uri: Uri)
  - fun updateAudio(uri: Uri)
  - fun saveMemory()

Do NOT implement saveMemory logic yet. Just skeleton.
Provide complete file.
```

**Expected Response:** Complete CreateMemoryViewModel.kt skeleton
**Action:** Create file, paste, verify compiles

---

### P8.2: Implement SaveMemory Logic
```
Now implement the saveMemory() function in CreateMemoryViewModel.

Requirements:
- Validate at least one content type exists (text OR photo OR audio)
- If validation fails, set error state
- If valid, set loading = true
- Call CreateMemoryUseCase
- Handle Result (success/failure)
- On success: set isSaved = true
- On failure: set error message
- Clear loading state

Provide the complete saveMemory() function only.
I'll paste it into the ViewModel.
```

**Expected Response:** saveMemory() function implementation
**Action:** Add to ViewModel, verify compiles

---

### P8.3: Create Simple CreateMemoryScreen UI
```
Create ui/screens/create/CreateMemoryScreen.kt.

For MVP, create a simple form with:
1. Title TextField
2. Text content TextField (multiline)
3. "Add Photo" button (placeholder - just shows Text for now)
4. "Add Audio" button (placeholder - just shows Text for now)
5. "Save" button
6. Show loading indicator when saving
7. Show error message if present
8. Navigate back on success

Use hiltViewModel() to get CreateMemoryViewModel.
Use Scaffold with TopAppBar.

Provide complete file.
Do NOT implement photo/audio pickers yet - just placeholders.
```

**Expected Response:** Complete CreateMemoryScreen.kt file
**Action:** Create file, paste, verify compiles

---

### P8.4: Update NavGraph with Real Screen
```
Update ui/navigation/NavGraph.kt:
- Replace CreateMemory placeholder with CreateMemoryScreen
- Pass navController to screen

Show me only the changes needed, not entire file.
```

**Expected Response:** Specific changes to NavGraph
**Action:** Update NavGraph, verify compiles

---

### P8.5: Test Create Memory Flow
```
Guide me through testing:
1. Run app
2. Navigate to CreateMemory screen (add FAB on Home screen if needed)
3. Fill in title and text
4. Click Save
5. Verify it saves to database (no errors)
6. Check if navigates back

For now, we'll manually verify database later.
Report any issues.
```

**Expected Response:** Testing instructions
**Action:** Test, report results

---

### P8.6: Git Checkpoint
```
Commit: "Add CreateMemory screen with basic text input"
```

**Expected Response:** Git commands
**Action:** Commit

---

## 📸 Phase 9: Add Photo Picker to Create Screen

### P9.1: Add Photo Picker Permissions
```
Update AndroidManifest.xml to add:
1. READ_MEDIA_IMAGES permission (API 33+)
2. READ_EXTERNAL_STORAGE permission (API 32 and below)
3. CAMERA permission

Show me exactly what to add to manifest.
```

**Expected Response:** Permission tags
**Action:** Add to manifest

---

### P9.2: Create PermissionHelper Utility
```
Create util/PermissionHelper.kt with:

1. Function to check if storage permission is granted
2. Function to request storage permission
3. Function to check if camera permission is granted
4. Function to request camera permission

Use modern permission APIs (ActivityResultContracts).
Provide complete file.
```

**Expected Response:** Complete PermissionHelper.kt file
**Action:** Create file, paste, verify compiles

---

### P9.3: Update CreateMemoryScreen with Photo Picker
```
Update ui/screens/create/CreateMemoryScreen.kt to:

1. Add photo picker launcher (registerForActivityResult)
2. Add camera launcher (registerForActivityResult)
3. Request permissions before showing picker
4. Update "Add Photo" button to show picker/camera options
5. Display selected photo (if any) using Coil AsyncImage
6. Add remove photo button

Show me only the changes/additions needed.
I'll integrate them into existing file.
```

**Expected Response:** Code snippets to add
**Action:** Update screen, verify compiles

---

### P9.4: Test Photo Selection
```
Guide me through testing:
1. Click "Add Photo" button
2. Verify permission request appears
3. Grant permission
4. Select photo from gallery
5. Verify photo displays in UI
6. Verify ViewModel state updates (check in debugger or logs)

Report any issues.
```

**Expected Response:** Testing steps
**Action:** Test, report results

---

### P9.5: Git Checkpoint
```
Commit: "Add photo picker and display to CreateMemory screen"
```

**Expected Response:** Git commands
**Action:** Commit

---

## 🎙️ Phase 10: Add Audio Recording to Create Screen

### P10.1: Add Audio Permission
```
Verify AndroidManifest.xml has RECORD_AUDIO permission.
If not, show me what to add.
```

**Expected Response:** Permission check/addition
**Action:** Verify or add

---

### P10.2: Create AudioRecorder Utility
```
Create util/AudioRecorder.kt class.

Requirements:
- Use MediaRecorder API
- Methods:
  1. fun startRecording(outputFilePath: String)
  2. fun stopRecording(): String? (returns file path)
  3. fun cancelRecording()
- Handle proper resource cleanup
- Set audio source: MIC
- Output format: MPEG_4
- Audio encoder: AAC

Provide complete file with error handling.
```

**Expected Response:** Complete AudioRecorder.kt file
**Action:** Create file, paste, verify compiles

---

### P10.3: Update CreateMemoryViewModel for Audio
```
Update CreateMemoryViewModel to:

1. Add recording state to UiState:
   - isRecording: Boolean
   - recordingDuration: Int (seconds)

2. Add methods:
   - fun startRecording()
   - fun stopRecording()
   - fun cancelRecording()

3. Inject AudioRecorder (via Hilt - create module if needed)
4. Handle temp file creation for recording

Show me the additions needed.
```

**Expected Response:** Code to add to ViewModel
**Action:** Update ViewModel, create AudioRecorder module if needed

---

### P10.4: Update CreateMemoryScreen with Recording UI
```
Update CreateMemoryScreen.kt to:

1. Replace "Add Audio" placeholder with:
   - Record button (when not recording)
   - Stop button (when recording)
   - Recording timer display
   - Audio playback preview (simple play button with MediaPlayer)

2. Request RECORD_AUDIO permission before recording

3. Show audio file name if recorded

Show me the UI changes needed.
```

**Expected Response:** UI code additions
**Action:** Update screen, verify compiles

---

### P10.5: Test Audio Recording
```
Guide me through testing:
1. Click Record button
2. Verify permission request
3. Grant permission
4. Record for 5 seconds
5. Stop recording
6. Verify audio file is saved (check logs)
7. Try playing back (if implemented)

Report any issues.
```

**Expected Response:** Testing steps
**Action:** Test, report results

---

### P10.6: Git Checkpoint
```
Commit: "Add audio recording capability to CreateMemory screen"
```

**Expected Response:** Git commands
**Action:** Commit

---

## 🏠 Phase 11: Build Home Screen (Memory Viewer)

### P11.1: Create HomeViewModel
```
Create ui/screens/home/HomeViewModel.kt.

Requirements:
- @HiltViewModel
- Inject GetMemoriesUseCase, GetLastViewedMemoryUseCase
- UI State:
  data class HomeUiState(
    val memories: List<Memory> = emptyList(),
    val currentIndex: Int = 0,
    val isLoading: Boolean = false,
    val error: String? = null
  )

- In init, load memories and resume at last viewed
- Methods:
  - fun jumpToMemory(index: Int)
  - fun updateLastViewed(memoryId: String)

Provide complete file.
```

**Expected Response:** Complete HomeViewModel.kt file
**Action:** Create file, paste, verify compiles

---

### P11.2: Create MemoryCard Component
```
Create ui/components/MemoryCard.kt composable.

Display:
1. Date/time stamp (formatted nicely)
2. Title (large, bold)
3. Emotional color indicator (border or background tint based on memory.emotionalTone)
4. Text content (if present)
5. Photo (if present, using Coil)
6. Audio player placeholder (if audio present, just show "🎵 Audio" text for now)

Use Card with elevation, rounded corners per design system.
Accept Memory parameter.

Provide complete file.
```

**Expected Response:** Complete MemoryCard.kt file
**Action:** Create file, paste, verify compiles

---

### P11.3: Create TimelineSlider Component
```
Create ui/components/TimelineSlider.kt composable.

Requirements:
- Horizontal slider at bottom
- Shows "currentIndex / totalCount"
- Draggable to jump to specific memory
- Parameters:
  - currentIndex: Int
  - totalCount: Int
  - onSliderChange: (Int) -> Unit

Use Slider from Material3.
Provide complete file.
```

**Expected Response:** Complete TimelineSlider.kt file
**Action:** Create file, paste, verify compiles

---

### P11.4: Create HomeScreen with VerticalPager
```
Create ui/screens/home/HomeScreen.kt.

Requirements:
- Use VerticalPager from Accompanist (or Compose Pager)
- Display MemoryCard for each memory
- Show TimelineSlider at bottom
- FAB to navigate to CreateMemory
- FAB to navigate to Index
- Resume at last viewed memory on launch
- Update last viewed on page change

Provide complete file.
```

**Expected Response:** Complete HomeScreen.kt file
**Action:** Create file, paste, verify compiles

---

### P11.5: Update NavGraph for HomeScreen
```
Replace Home placeholder in NavGraph with real HomeScreen.

Show me the change needed.
```

**Expected Response:** NavGraph update
**Action:** Update, verify compiles

---

### P11.6: Test Home Screen Flow
```
Guide me through testing:
1. Create 2-3 memories with different emotions
2. Restart app
3. Verify memories display in chronological order
4. Test swiping between memories
5. Test timeline slider jumping
6. Verify emotional colors display correctly
7. Close and reopen app - verify it resumes at last viewed

Report any issues.
```

**Expected Response:** Testing steps
**Action:** Test, report results

---

### P11.7: Git Checkpoint
```
Commit: "Add HomeScreen with VerticalPager and memory display"
```

**Expected Response:** Git commands
**Action:** Commit

---

## 🎵 Phase 12: Build Spotify-Style Audio Player

### P12.1: Create AudioPlayer Component
```
Create ui/components/AudioPlayer.kt composable.

Requirements:
- Fixed at bottom of screen (like Spotify)
- Play/Pause button
- Seekbar (scrubber)
- Current time / Total duration display
- Use MediaPlayer API
- Parameters:
  - audioFilePath: String
  - modifier: Modifier

Handle player lifecycle (prepare, release).
Provide complete file.
```

**Expected Response:** Complete AudioPlayer.kt file
**Action:** Create file, paste, verify compiles

---

### P12.2: Integrate AudioPlayer into MemoryCard
```
Update ui/components/MemoryCard.kt to:

1. Show AudioPlayer at bottom of card if memory has audio
2. Pass memory.audioFilePath to AudioPlayer
3. Ensure player appears below photo/text content

Show me the changes needed.
```

**Expected Response:** MemoryCard updates
**Action:** Update component, verify compiles

---

### P12.3: Test Audio Playback
```
Test:
1. Create memory with audio recording
2. View in HomeScreen
3. Verify AudioPlayer appears
4. Click play, verify audio plays
5. Test pause, seek controls
6. Swipe to next memory, verify previous audio stops

Report any issues.
```

**Expected Response:** Testing steps
**Action:** Test, report results

---

### P12.4: Git Checkpoint
```
Commit: "Add Spotify-style audio player component"
```

**Expected Response:** Git commands
**Action:** Commit

---

## 📇 Phase 13: Build Index Screen

### P13.1: Create IndexViewModel
```
Create ui/screens/index/IndexViewModel.kt.

Requirements:
- @HiltViewModel
- Inject GetMemoriesUseCase
- UI State:
  data class IndexUiState(
    val groupedMemories: Map<String, List<Memory>> = emptyMap(),
    val isLoading: Boolean = false
  )
- Group memories by date (YYYY-MM-DD format)
- Load on init

Provide complete file.
```

**Expected Response:** Complete IndexViewModel.kt file
**Action:** Create file, paste, verify compiles

---

### P13.2: Create IndexScreen UI
```
Create ui/screens/index/IndexScreen.kt.

Display:
1. List of dates (grouped headers)
2. Under each date, show memory titles
3. Tap date → navigate to Home at first memory of that day
4. Tap memory title → navigate to Home at that specific memory
5. Back button to return to Home

Use LazyColumn with sticky headers for dates.

Provide complete file.
```

**Expected Response:** Complete IndexScreen.kt file
**Action:** Create file, paste, verify compiles

---

### P13.3: Update NavGraph and HomeScreen Navigation
```
Two updates needed:

1. Replace Index placeholder in NavGraph with IndexScreen
2. Update HomeScreen FAB to navigate to Index
3. Add navigation from Index back to Home with specific memory ID

Show me both changes.
```

**Expected Response:** NavGraph and HomeScreen updates
**Action:** Update files, verify compiles

---

### P13.4: Test Index Navigation
```
Test:
1. Create 5+ memories across different dates
2. Open Index screen
3. Verify dates are grouped correctly
4. Tap a date, verify it jumps to first memory of that day
5. Go back to Index
6. Tap a specific memory title, verify it jumps to that memory

Report any issues.
```

**Expected Response:** Testing steps
**Action:** Test, report results

---

### P13.5: Git Checkpoint
```
Commit: "Add Index screen with date grouping and navigation"
```

**Expected Response:** Git commands
**Action:** Commit

---

## ✏️ Phase 14: Add Edit & Delete Functionality

### P14.1: Create MemoryDetailViewModel
```
Create ui/screens/detail/MemoryDetailViewModel.kt.

Requirements:
- @HiltViewModel
- Inject GetMemoryByIdUseCase, UpdateMemoryUseCase, DeleteMemoryUseCase, HideMemoryUseCase
- UI State with memory data + loading/error states
- Methods:
  - fun loadMemory(id: String)
  - fun deleteMemory()
  - fun toggleHide()
  - fun navigateToEdit()

Provide complete file.
```

**Expected Response:** Complete MemoryDetailViewModel.kt file
**Action:** Create file, paste, verify compiles

---

### P14.2: Create MemoryDetailScreen
```
Create ui/screens/detail/MemoryDetailScreen.kt.

Display:
1. Full memory content (like MemoryCard but full screen)
2. Edit button (navigates to CreateMemory screen in edit mode)
3. Delete button (with confirmation dialog)
4. Hide/Unhide toggle
5. Back button

Provide complete file.
```

**Expected Response:** Complete MemoryDetailScreen.kt file
**Action:** Create file, paste, verify compiles

---

### P14.3: Update CreateMemoryScreen for Edit Mode
```
Update CreateMemoryScreen to support editing:

1. Accept optional memoryId parameter
2. If memoryId provided, load existing memory data
3. Pre-populate all fields
4. Change "Save" to "Update" button text
5. Use UpdateMemoryUseCase instead of CreateMemoryUseCase

Show me the changes needed to CreateMemoryScreen and ViewModel.
```

**Expected Response:** Edit mode changes
**Action:** Update files, verify compiles

---

### P14.4: Update NavGraph for Detail and Edit
```
Update NavGraph to:
1. Replace MemoryDetail placeholder with real screen
2. Add navigation from MemoryDetail to CreateMemory with memoryId
3. Support long-press on MemoryCard in HomeScreen to open Detail

Show me all navigation updates.
```

**Expected Response:** Navigation changes
**Action:** Update, verify compiles

---

### P14.5: Test Edit & Delete Flow
```
Test:
1. Long-press a memory in HomeScreen
2. Verify MemoryDetail opens
3. Click Edit, verify CreateMemory opens with pre-filled data
4. Modify title/text, save
5. Verify changes reflect in HomeScreen
6. Open Detail again, click Delete
7. Confirm deletion
8. Verify memory disappears from HomeScreen

Report any issues.
```

**Expected Response:** Testing steps
**Action:** Test, report results

---

### P14.6: Git Checkpoint
```
Commit: "Add edit, delete, and memory detail functionality"
```

**Expected Response:** Git commands
**Action:** Commit

---

## 🎨 Phase 15: UI Polish & Refinements

### P15.1: Add Loading States
```
Review all screens and add proper loading indicators:
1. HomeScreen while loading memories
2. CreateMemory while saving
3. Index while loading

Show me where to add CircularProgressIndicator in each screen.
```

**Expected Response:** Loading state additions
**Action:** Update screens, verify

---

### P15.2: Add Empty States
```
Create empty state UI for:
1. HomeScreen when no memories exist
   - Friendly message: "Create your first memory"
   - Large "+" icon
2. Index screen when no memories

Show me the composables to add.
```

**Expected Response:** Empty state UI code
**Action:** Add to screens, verify

---

### P15.3: Add Error Handling UI
```
Add Snackbar for error messages in:
1. CreateMemory (validation errors, save failures)
2. Home (load failures)

Show me how to integrate SnackbarHost with Scaffold.
```

**Expected Response:** Error UI additions
**Action:** Update screens, verify

---

### P15.4: Add Animations
```
Add smooth transitions:
1. Fade-in animation for MemoryCard
2. Slide animation for screen transitions
3. Ripple effect on buttons

Show me the animation modifiers to add.
```

**Expected Response:** Animation code
**Action:** Add animations, verify

---

### P15.5: Refine Emotional Colors
```
Review emotional color application in MemoryCard.
Ensure:
1. Border color matches EmotionalTone
2. Colors are subtle (not overwhelming)
3. Text remains readable on all backgrounds

Test with memories of each emotion type.
Adjust colors if needed.

Report if any colors need adjustment.
```

**Expected Response:** Color review guidance
**Action:** Test, adjust if needed

---

### P15.6: Git Checkpoint
```
Commit: "Add UI polish: loading states, empty states, animations"
```

**Expected Response:** Git commands
**Action:** Commit

---

## 🧪 Phase 16: Testing & Bug Fixes

### P16.1: Manual Testing Checklist
```
I will go through this checklist. Create it for me:

1. Create memory with text only
2. Create memory with photo only
3. Create memory with audio only
4. Create memory with all three (text + photo + audio)
5. Edit existing memory
6. Delete memory
7. Hide memory (verify it disappears)
8. Unhide memory
9. Navigate via timeline slider
10. Navigate via Index
11. Resume at last viewed memory (close and reopen app)
12. Test with 0 memories (empty state)
13. Test with 50+ memories (performance)
14. Deny permissions, then grant
15. Test audio playback while swiping between memories
16. Test with very long text content
17. Test with very large photo
18. Test with 30-minute audio recording

Provide the checklist in copyable format.
After each test, I'll report pass/fail.
```

**Expected Response:** Detailed testing checklist
**Action:** Execute tests, report results

---

### P16.2: Bug Fix Iteration
```
Based on testing results, I'll report bugs in this format:

Bug: [Description]
Steps to reproduce: [Steps]
Expected: [Expected behavior]
Actual: [Actual behavior]

For each bug I report, provide:
1. Root cause analysis
2. Fix implementation
3. How to verify fix

Wait for my bug reports.
```

**Expected Response:** Acknowledgment, wait for bugs
**Action:** Report bugs as found, apply fixes

---

### P16.3: Performance Testing
```
Guide me through testing:
1. Create 100 memories using a script/loop
2. Test scroll performance in HomeScreen
3. Test Index load time
4. Check memory usage in Android Profiler

If any issues, suggest optimizations.
```

**Expected Response:** Performance testing steps
**Action:** Test, report metrics

---

### P16.4: Git Checkpoint
```
After all bugs fixed:
Commit: "Fix bugs from manual testing"
```

**Expected Response:** Git commands
**Action:** Commit

---

## 🚀 Phase 17: Final Polish & Release Prep

### P17.1: Add App Icon
```
Guide me through:
1. Generating app icon in multiple resolutions
2. Adding to res/mipmap folders
3. Updating AndroidManifest.xml

Provide step-by-step instructions.
```

**Expected Response:** Icon setup guide
**Action:** Follow steps, verify

---

### P17.2: Update App Name & Metadata
```
Update strings.xml and AndroidManifest.xml with:
1. App name: "Memory"
2. Any other user-facing strings

Show me what to change.
```

**Expected Response:** String updates
**Action:** Update files

---

### P17.3: ProGuard Configuration
```
Review and update proguard-rules.pro for:
1. Room database rules
2. Hilt rules
3. Coil rules

Show me what to add if anything is missing.
```

**Expected Response:** ProGuard rules
**Action:** Update if needed

---

### P17.4: Generate Signed APK
```
Guide me through:
1. Creating keystore
2. Configuring signing in build.gradle
3. Building signed release APK

Provide step-by-step instructions.
```

**Expected Response:** Signing setup guide
**Action:** Follow steps, generate APK

---

### P17.5: Final Testing on Physical Device
```
Install release APK on physical device and test:
1. All core flows work
2. No crashes
3. Permissions work correctly
4. Performance is acceptable

Report any release-specific issues.
```

**Expected Response:** Testing checklist
**Action:** Test, report

---

### P17.6: Git Checkpoint
```
Commit: "Prepare release build with app icon and signing"
Tag: v1.0.0-mvp
```

**Expected Response:** Git commands with tag
**Action:** Commit and tag

---

## 📝 Phase 18: Documentation Updates

### P18.1: Update README.md
```
Update README.md with:
1. Screenshots of app (if possible)
2. Updated setup instructions
3. Known limitations
4. How to build release APK

Show me what sections to update.
```

**Expected Response:** README updates
**Action:** Update README

---

### P18.2: Update TODO.md
```
Update TODO.md to:
1. Mark all MVP tasks as complete
2. Move V2 features to top
3. Add any new ideas discovered during development

Show me the updates.
```

**Expected Response:** TODO updates
**Action:** Update TODO

---

### P18.3: Create CHANGELOG.md
```
Create CHANGELOG.md with v1.0.0 release notes.

Include:
- All implemented features
- Known limitations
- Future improvements (V2)

Provide complete file.
```

**Expected Response:** Complete CHANGELOG.md
**Action:** Create file

---

### P18.4: Final Git Checkpoint
```
Commit: "Update documentation for v1.0.0 release"
Push all commits and tags to remote repository.
```

**Expected Response:** Git commands
**Action:** Commit and push

---

## 🎉 Post-MVP: Dogfooding & Iteration

### Dogfooding Phase
```
For the next X days (define X: 7, 14, 30?), I will:
1. Use the app daily
2. Create at least 1 memory per day
3. Note friction points in a separate doc
4. Collect ideas for improvements

After X days, we'll review and plan V2.

No coding during dogfooding - just usage and observation.
```

**Expected Response:** Acknowledgment and encouragement
**Action:** Use app, take notes

---

## 📊 Future: V2 Planning

### When Ready for V2
```
After dogfooding period, help me:
1. Prioritize V2 features based on learnings
2. Update product.md with V2 scope
3. Create new TODO.md sections for V2
4. Plan architecture changes if needed

Wait for my signal to begin V2 planning.
```

**Expected Response:** Acknowledgment
**Action:** Wait until ready

---

## 🆘 Emergency Prompts (Use Anytime)

### If Code Breaks
```
The app is crashing with this error:
[Paste full stack trace]

Help me:
1. Identify root cause
2. Suggest fix
3. Verify fix doesn't break other features
```

### If Lost in Code
```
I'm confused about [specific file/concept].

Explain:
1. What is this file responsible for?
2. How does it fit in the architecture?
3. What are the key methods/classes?

Reference ARCHITECTURE.md in your explanation.
```

### If Need to Rollback
```
I need to undo changes from last [N] commits.

Guide me through:
1. Reviewing what will be lost
2. Safe rollback using git
3. Verifying app still works after rollback
```

### If Scope Creep Temptation
```
I want to add [feature] but it's not in MVP scope.

Help me:
1. Evaluate if it's truly necessary for MVP
2. Estimate effort required
3. Decide: add now, defer to V2, or never

Be honest about scope creep risks.
```

---

## ✅ Usage Guidelines

**How to Use This Document:**

1. **Sequential Execution**: Follow prompts in order, don't skip ahead
2. **One Prompt at a Time**: Copy one prompt, get response, complete task, then next
3. **Verify Each Step**: Don't proceed if current step failed
4. **Git Frequently**: Commit after each phase for safety
5. **Customize as Needed**: Adjust prompts based on AI responses or your needs
6. **Mark Progress**: Check off completed prompts
7. **Update This Doc**: If you change approach, update prompts for future reference

**When AI Hallucinates or Makes Mistakes:**
- Don't accept outputs blindly
- Verify code compiles before moving on
- Test functionality before committing
- Ask AI to explain if something seems wrong
- Reference ARCHITECTURE.md to catch inconsistencies

**Prompt Adjustment Signals:**
- If AI gives generic responses → Add more context/constraints
- If AI skips details → Ask for "complete file" or "step-by-step"
- If AI makes assumptions → Add "do not assume" explicitly
- If AI combines steps → Break into smaller prompts

**Success Metrics:**
- ✅ Each phase completes without errors
- ✅ Git history is clean and organized
- ✅ App runs without crashes after each phase
- ✅ Code follows ARCHITECTURE.md patterns
- ✅ Features work as specified in product.md

---

**Remember:** This is a learning project. Take your time, understand each step, and don't rush to finish. The goal is to learn AI-assisted development, not just to ship an app.

**Good luck! 🚀**