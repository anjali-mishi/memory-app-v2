# Architecture Documentation

## Overview

Memory follows **Clean Architecture** principles with **MVVM** pattern, ensuring clear separation of concerns and testability.

```
┌─────────────────────────────────────────────────────────┐
│                     Presentation Layer                   │
│  (UI - Jetpack Compose, ViewModels, Navigation)         │
└────────────────┬────────────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────────────┐
│                      Domain Layer                        │
│          (Use Cases, Business Logic)                     │
└────────────────┬────────────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────────────┐
│                       Data Layer                         │
│  (Repositories, Room Database, File Storage)             │
└─────────────────────────────────────────────────────────┘
```

---

## Package Structure

```
com.anjaligupta.memoryapp/
│
├── di/                              # Dependency Injection (Hilt)
│   ├── AppModule.kt                 # Application-level dependencies
│   ├── DatabaseModule.kt            # Room database provider
│   ├── RepositoryModule.kt          # Repository bindings
│   └── UseCaseModule.kt             # Use case providers
│
├── data/                            # Data Layer
│   ├── local/
│   │   ├── database/
│   │   │   ├── MemoryDatabase.kt    # Room database instance
│   │   │   └── Converters.kt        # Type converters for Room
│   │   ├── dao/
│   │   │   └── MemoryDao.kt         # Database access object
│   │   └── entity/
│   │       └── MemoryEntity.kt      # Room entity
│   │
│   ├── repository/
│   │   └── MemoryRepositoryImpl.kt  # Repository implementation
│   │
│   └── model/
│       ├── Memory.kt                # Domain model
│       └── EmotionalTone.kt         # Enum for emotion types
│
├── domain/                          # Domain Layer (Business Logic)
│   ├── repository/
│   │   └── MemoryRepository.kt      # Repository interface
│   │
│   └── usecase/
│       ├── CreateMemoryUseCase.kt
│       ├── GetMemoriesUseCase.kt
│       ├── GetMemoryByIdUseCase.kt
│       ├── UpdateMemoryUseCase.kt
│       ├── DeleteMemoryUseCase.kt
│       ├── HideMemoryUseCase.kt
│       ├── DetectEmotionUseCase.kt
│       └── GetLastViewedMemoryUseCase.kt
│
├── ui/                              # Presentation Layer
│   ├── screens/
│   │   ├── home/
│   │   │   ├── HomeScreen.kt        # Main memory viewing screen
│   │   │   └── HomeViewModel.kt
│   │   ├── create/
│   │   │   ├── CreateMemoryScreen.kt
│   │   │   └── CreateMemoryViewModel.kt
│   │   ├── detail/
│   │   │   ├── MemoryDetailScreen.kt
│   │   │   └── MemoryDetailViewModel.kt
│   │   └── index/
│   │       ├── IndexScreen.kt       # Date/title navigation
│   │       └── IndexViewModel.kt
│   │
│   ├── components/                  # Reusable UI components
│   │   ├── MemoryCard.kt
│   │   ├── AudioPlayer.kt           # Spotify-style player
│   │   ├── TimelineSlider.kt        # Kindle-style bottom slider
│   │   ├── EmotionColorIndicator.kt
│   │   └── PhotoViewer.kt
│   │
│   ├── navigation/
│   │   ├── NavGraph.kt              # Navigation setup
│   │   └── Screen.kt                # Screen routes/destinations
│   │
│   └── theme/
│       ├── Color.kt                 # Color palette
│       ├── Type.kt                  # Typography scale
│       ├── Theme.kt                 # Material3 theme
│       └── Dimensions.kt            # Spacing system
│
├── util/                            # Utilities
│   ├── FileManager.kt               # File storage helper
│   ├── PermissionHelper.kt          # Runtime permissions
│   ├── DateFormatter.kt             # Date/time formatting
│   └── Constants.kt                 # App-wide constants
│
└── MainActivity.kt                  # Single activity host

```

---

## Data Flow (MVVM)

### 1. User Interaction → ViewModel → Use Case → Repository → Data Source

```
User clicks "Save Memory"
         ↓
CreateMemoryScreen (Compose UI)
         ↓
CreateMemoryViewModel.saveMemory()
         ↓
CreateMemoryUseCase.invoke()
         ↓
MemoryRepository.insertMemory()
         ↓
MemoryDao.insert() → Room Database
         ↓
FileManager.savePhoto/Audio() → Internal Storage
         ↓
Result flows back up the chain via Flow/LiveData
         ↓
UI updates automatically
```

### 2. State Management

```kotlin
// ViewModel exposes UI state
data class HomeUiState(
    val memories: List<Memory> = emptyList(),
    val currentMemoryIndex: Int = 0,
    val isLoading: Boolean = false,
    val error: String? = null
)

// UI observes state
val uiState by viewModel.uiState.collectAsState()
```

---

## Data Layer Details

### Room Database Schema

```kotlin
@Entity(tableName = "memories")
data class MemoryEntity(
    @PrimaryKey
    val id: String,
    
    val timestamp: Long,
    
    val title: String,
    
    @ColumnInfo(name = "text_content")
    val textContent: String? = null,
    
    @ColumnInfo(name = "audio_file_path")
    val audioFilePath: String? = null,
    
    @ColumnInfo(name = "photo_file_path")
    val photoFilePath: String? = null,
    
    @ColumnInfo(name = "emotional_tone")
    val emotionalTone: String? = null, // Stored as string, converted via enum
    
    @ColumnInfo(name = "is_hidden")
    val isHidden: Boolean = false,
    
    @ColumnInfo(name = "last_viewed_at")
    val lastViewedAt: Long? = null,
    
    @ColumnInfo(name = "created_at")
    val createdAt: Long,
    
    @ColumnInfo(name = "updated_at")
    val updatedAt: Long
)
```

### DAO Operations

```kotlin
@Dao
interface MemoryDao {
    @Query("SELECT * FROM memories WHERE is_hidden = 0 ORDER BY timestamp DESC")
    fun getAllMemoriesFlow(): Flow<List<MemoryEntity>>
    
    @Query("SELECT * FROM memories WHERE id = :id")
    suspend fun getMemoryById(id: String): MemoryEntity?
    
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insert(memory: MemoryEntity)
    
    @Update
    suspend fun update(memory: MemoryEntity)
    
    @Delete
    suspend fun delete(memory: MemoryEntity)
    
    @Query("SELECT * FROM memories WHERE is_hidden = 0 ORDER BY last_viewed_at DESC LIMIT 1")
    suspend fun getLastViewedMemory(): MemoryEntity?
    
    @Query("SELECT DISTINCT date(timestamp/1000, 'unixepoch') as date FROM memories WHERE is_hidden = 0 ORDER BY date DESC")
    fun getUniqueDates(): Flow<List<String>>
}
```

### File Storage Strategy

```
Internal Storage Structure:
/data/data/com.anjaligupta.memoryapp/files/
├── photos/
│   ├── [memory_id]_photo.jpg
│   └── [memory_id]_photo_2.jpg
└── audio/
    ├── [memory_id]_audio.m4a
    └── [memory_id]_audio_2.m4a

- Photos referenced by path in database
- Audio files referenced by path in database
- Files are named using memory ID for easy cleanup
- On memory deletion, associated files are also deleted
```

---

## Domain Layer (Use Cases)

Each use case encapsulates a single business operation:

```kotlin
class CreateMemoryUseCase @Inject constructor(
    private val repository: MemoryRepository,
    private val detectEmotionUseCase: DetectEmotionUseCase,
    private val fileManager: FileManager
) {
    suspend operator fun invoke(
        title: String,
        textContent: String?,
        photoUri: Uri?,
        audioUri: Uri?
    ): Result<Memory> {
        return try {
            // 1. Detect emotion from text
            val emotion = textContent?.let { 
                detectEmotionUseCase(it) 
            }
            
            // 2. Save files to internal storage
            val photoPath = photoUri?.let { fileManager.savePhoto(it) }
            val audioPath = audioUri?.let { fileManager.saveAudio(it) }
            
            // 3. Create memory object
            val memory = Memory(
                id = UUID.randomUUID().toString(),
                timestamp = System.currentTimeMillis(),
                title = title,
                textContent = textContent,
                photoFilePath = photoPath,
                audioFilePath = audioPath,
                emotionalTone = emotion,
                isHidden = false,
                lastViewedAt = null,
                createdAt = System.currentTimeMillis(),
                updatedAt = System.currentTimeMillis()
            )
            
            // 4. Save to repository
            repository.insertMemory(memory)
            
            Result.success(memory)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
}
```

---

## Presentation Layer (UI)

### Navigation Structure

```kotlin
sealed class Screen(val route: String) {
    object Home : Screen("home")
    object CreateMemory : Screen("create_memory")
    object MemoryDetail : Screen("memory_detail/{memoryId}") {
        fun createRoute(memoryId: String) = "memory_detail/$memoryId"
    }
    object Index : Screen("index")
}

@Composable
fun NavGraph(navController: NavHostController) {
    NavHost(
        navController = navController,
        startDestination = Screen.Home.route
    ) {
        composable(Screen.Home.route) {
            HomeScreen(navController = navController)
        }
        composable(Screen.CreateMemory.route) {
            CreateMemoryScreen(navController = navController)
        }
        composable(
            route = Screen.MemoryDetail.route,
            arguments = listOf(navArgument("memoryId") { type = NavType.StringType })
        ) { backStackEntry ->
            val memoryId = backStackEntry.arguments?.getString("memoryId")
            MemoryDetailScreen(memoryId = memoryId, navController = navController)
        }
        composable(Screen.Index.route) {
            IndexScreen(navController = navController)
        }
    }
}
```

### Kindle-Style Navigation Implementation

```kotlin
// HomeScreen.kt - Main memory viewing interface
@Composable
fun HomeScreen(
    viewModel: HomeViewModel = hiltViewModel(),
    navController: NavController
) {
    val uiState by viewModel.uiState.collectAsState()
    val pagerState = rememberPagerState(
        initialPage = uiState.currentMemoryIndex,
        pageCount = { uiState.memories.size }
    )
    
    Scaffold { padding ->
        Box(modifier = Modifier.fillMaxSize()) {
            // Vertical pager for swiping through memories
            VerticalPager(
                state = pagerState,
                modifier = Modifier.fillMaxSize()
            ) { page ->
                MemoryCard(memory = uiState.memories[page])
            }
            
            // Bottom timeline slider (Kindle-style)
            TimelineSlider(
                currentIndex = pagerState.currentPage,
                totalCount = uiState.memories.size,
                onSliderChange = { index ->
                    viewModel.jumpToMemory(index)
                },
                modifier = Modifier
                    .align(Alignment.BottomCenter)
                    .padding(16.dp)
            )
            
            // Floating action buttons
            FloatingActionButton(
                onClick = { navController.navigate(Screen.CreateMemory.route) },
                modifier = Modifier
                    .align(Alignment.BottomEnd)
                    .padding(16.dp)
            ) {
                Icon(Icons.Default.Add, "Add Memory")
            }
            
            FloatingActionButton(
                onClick = { navController.navigate(Screen.Index.route) },
                modifier = Modifier
                    .align(Alignment.TopEnd)
                    .padding(16.dp)
            ) {
                Icon(Icons.Default.List, "Index")
            }
        }
    }
    
    // Save last viewed position
    LaunchedEffect(pagerState.currentPage) {
        viewModel.updateLastViewed(uiState.memories[pagerState.currentPage].id)
    }
}
```

---

## Dependency Injection (Hilt)

### Module Setup

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object DatabaseModule {
    @Provides
    @Singleton
    fun provideDatabase(@ApplicationContext context: Context): MemoryDatabase {
        return Room.databaseBuilder(
            context,
            MemoryDatabase::class.java,
            "memory_database"
        ).build()
    }
    
    @Provides
    fun provideMemoryDao(database: MemoryDatabase): MemoryDao {
        return database.memoryDao()
    }
}

@Module
@InstallIn(SingletonComponent::class)
abstract class RepositoryModule {
    @Binds
    abstract fun bindMemoryRepository(
        impl: MemoryRepositoryImpl
    ): MemoryRepository
}
```

---

## Emotion Detection Algorithm

### Simple Keyword Matching (MVP)

```kotlin
class DetectEmotionUseCase @Inject constructor() {
    
    private val emotionKeywords = mapOf(
        EmotionalTone.HAPPY to listOf(
            "happy", "joy", "excited", "love", "amazing", 
            "great", "wonderful", "smile", "laugh", "fun"
        ),
        EmotionalTone.SAD to listOf(
            "sad", "cry", "miss", "lost", "hurt", 
            "pain", "upset", "disappointed", "lonely"
        ),
        EmotionalTone.ANXIOUS to listOf(
            "anxious", "worry", "stress", "nervous", "scared", 
            "afraid", "panic", "overwhelmed", "tense"
        ),
        EmotionalTone.CALM to listOf(
            "calm", "peace", "relax", "quiet", "serene", 
            "tranquil", "content", "comfortable"
        ),
        EmotionalTone.EXCITED to listOf(
            "excited", "thrilled", "can't wait", "pumped", 
            "energized", "eager", "hyped"
        )
    )
    
    operator fun invoke(text: String): EmotionalTone {
        val lowerText = text.lowercase()
        val emotionScores = mutableMapOf<EmotionalTone, Int>()
        
        emotionKeywords.forEach { (emotion, keywords) ->
            val score = keywords.count { keyword -> 
                lowerText.contains(keyword) 
            }
            emotionScores[emotion] = score
        }
        
        return emotionScores.maxByOrNull { it.value }?.key 
            ?: EmotionalTone.NEUTRAL
    }
}
```

---

## File Management

```kotlin
class FileManager @Inject constructor(
    @ApplicationContext private val context: Context
) {
    private val photosDir = File(context.filesDir, "photos").apply { mkdirs() }
    private val audioDir = File(context.filesDir, "audio").apply { mkdirs() }
    
    suspend fun savePhoto(uri: Uri): String = withContext(Dispatchers.IO) {
        val fileName = "${UUID.randomUUID()}_photo.jpg"
        val destFile = File(photosDir, fileName)
        
        context.contentResolver.openInputStream(uri)?.use { input ->
            destFile.outputStream().use { output ->
                input.copyTo(output)
            }
        }
        
        destFile.absolutePath
    }
    
    suspend fun saveAudio(uri: Uri): String = withContext(Dispatchers.IO) {
        val fileName = "${UUID.randomUUID()}_audio.m4a"
        val destFile = File(audioDir, fileName)
        
        context.contentResolver.openInputStream(uri)?.use { input ->
            destFile.outputStream().use { output ->
                input.copyTo(output)
            }
        }
        
        destFile.absolutePath
    }
    
    suspend fun deleteFile(path: String) = withContext(Dispatchers.IO) {
        File(path).delete()
    }
}
```

---

## Performance Considerations

### 1. Image Loading (Coil)
- Lazy loading with Coil's async image loader
- Memory caching enabled by default
- Disk caching for frequently viewed memories

### 2. Database Queries
- Use Flow for reactive updates (no manual polling)
- Index on `timestamp` for fast chronological sorting
- Index on `is_hidden` for filtered queries

### 3. Memory Pagination (Future)
- If user has 1000+ memories, implement paging
- Load memories in chunks of 50
- Not needed for MVP

---

## Error Handling Strategy

```kotlin
sealed class UiState<out T> {
    object Loading : UiState<Nothing>()
    data class Success<T>(val data: T) : UiState<T>()
    data class Error(val message: String) : UiState<Nothing>()
}

// ViewModel usage
private val _uiState = MutableStateFlow<UiState<List<Memory>>>(UiState.Loading)
val uiState: StateFlow<UiState<List<Memory>>> = _uiState.asStateFlow()

fun loadMemories() {
    viewModelScope.launch {
        _uiState.value = UiState.Loading
        try {
            repository.getAllMemories().collect { memories ->
                _uiState.value = UiState.Success(memories)
            }
        } catch (e: Exception) {
            _uiState.value = UiState.Error(e.message ?: "Unknown error")
        }
    }
}
```

---

## Testing Strategy (Future)

### Unit Tests
- Use cases with mock repositories
- Emotion detection algorithm
- File manager utilities

### Integration Tests
- Repository with in-memory Room database
- DAO operations

### UI Tests
- Critical user flows (create, view, edit memory)
- Navigation testing

---

## Build & Deployment

### Build Variants

```kotlin
android {
    buildTypes {
        debug {
            isDebuggable = true
            applicationIdSuffix = ".debug"
        }
        release {
            isMinifyEnabled = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
}
```

---

## Future Architecture Improvements (Post-MVP)

1. **Add Domain Models** separate from entities (currently same for simplicity)
2. **Implement Paging3** for large memory collections
3. **Add WorkManager** for background tasks (auto-backup)
4. **Migrate to Media3/ExoPlayer** for advanced audio features
5. **Add Encrypted Storage** option for sensitive memories
6. **Implement Backup/Restore** with encrypted export

---

This architecture is designed to be:
- ✅ **Scalable**: Easy to add features without refactoring
- ✅ **Testable**: Clear separation enables unit testing
- ✅ **Maintainable**: Standard patterns, well-organized
- ✅ **Performant**: Efficient data flow, reactive updates
