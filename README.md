# Android Testing Complete Guide

## Testing Pyramid Overview

```
        /\
       /  \
      / UI \     <- Few tests (Slow, Expensive)
     /______\
    /        \
   /Integration\ <- Some tests (Medium speed)
  /__________\
 /            \
/  Unit Tests  \  <- Many tests (Fast, Cheap)
/________________\
```

## 1. Unit Testing

### What is Unit Testing?
- Tests individual components in isolation
- Fast execution (milliseconds)
- Run on JVM, not Android device
- Located in `src/test/java/`

### Key Frameworks

#### JUnit 5 (Recommended)
```kotlin
// build.gradle (Module)
testImplementation 'org.junit.jupiter:junit-jupiter:5.9.2'
testImplementation 'org.junit.jupiter:junit-jupiter-params:5.9.2'
```

#### Mockito for Mocking
```kotlin
testImplementation 'org.mockito:mockito-core:5.1.1'
testImplementation 'org.mockito.kotlin:mockito-kotlin:4.1.0'
```

### Practical Examples

#### Testing a Repository
```kotlin
class UserRepository(
    private val api: ApiService,
    private val cache: UserCache,
    private val preferences: UserPreferences
) {
    suspend fun getUser(userId: String): Result<User> {
        return try {
            // Try cache first
            val cachedUser = cache.getUser(userId)
            if (cachedUser != null && !cachedUser.isExpired()) {
                return Result.success(cachedUser.user)
            }
            
            // Fetch from API
            val user = api.getUser(userId)
            cache.saveUser(userId, CachedUser(user, System.currentTimeMillis()))
            
            Result.success(user)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
}

// Unit Tests
class UserRepositoryTest {
    
    @Mock
    private lateinit var apiService: ApiService
    
    @Mock
    private lateinit var cache: UserCache
    
    @Mock
    private lateinit var preferences: UserPreferences
    
    private lateinit var repository: UserRepository
    
    @BeforeEach
    fun setup() {
        MockitoAnnotations.openMocks(this)
        repository = UserRepository(apiService, cache, preferences)
    }
    
    @Test
    fun `getUser returns cached user when cache is valid`() = runTest {
        // Given
        val userId = "123"
        val expectedUser = User(userId, "John Doe", "john@example.com")
        val cachedUser = CachedUser(expectedUser, System.currentTimeMillis())
        
        `when`(cache.getUser(userId)).thenReturn(cachedUser)
        
        // When
        val result = repository.getUser(userId)
        
        // Then
        assertTrue(result.isSuccess)
        assertEquals(expectedUser, result.getOrNull())
        verify(apiService, never()).getUser(any())
    }
    
    @Test
    fun `getUser fetches from API when cache is empty`() = runTest {
        // Given
        val userId = "123"
        val expectedUser = User(userId, "John Doe", "john@example.com")
        
        `when`(cache.getUser(userId)).thenReturn(null)
        `when`(apiService.getUser(userId)).thenReturn(expectedUser)
        
        // When
        val result = repository.getUser(userId)
        
        // Then
        assertTrue(result.isSuccess)
        assertEquals(expectedUser, result.getOrNull())
        verify(cache).saveUser(eq(userId), any())
    }
    
    @ParameterizedTest
    @ValueSource(strings = ["", " ", "null"])
    fun `getUser handles invalid user IDs`(invalidId: String?) = runTest {
        // When
        val result = repository.getUser(invalidId ?: "null")
        
        // Then
        assertTrue(result.isFailure)
    }
}
```

#### Testing ViewModels with Coroutines
```kotlin
class RideBookingViewModel(
    private val rideRepository: RideRepository,
    private val locationService: LocationService
) : ViewModel() {
    
    private val _uiState = MutableStateFlow(RideBookingUiState())
    val uiState: StateFlow<RideBookingUiState> = _uiState.asStateFlow()
    
    fun bookRide(destination: String) {
        viewModelScope.launch {
            _uiState.value = _uiState.value.copy(isLoading = true)
            
            try {
                val currentLocation = locationService.getCurrentLocation()
                val ride = rideRepository.bookRide(currentLocation, destination)
                
                _uiState.value = _uiState.value.copy(
                    isLoading = false,
                    bookedRide = ride,
                    error = null
                )
            } catch (e: Exception) {
                _uiState.value = _uiState.value.copy(
                    isLoading = false,
                    error = e.message
                )
            }
        }
    }
}

// Test with Coroutines
@ExtendWith(MockitoExtension::class)
class RideBookingViewModelTest {
    
    @Mock
    private lateinit var rideRepository: RideRepository
    
    @Mock
    private lateinit var locationService: LocationService
    
    private lateinit var viewModel: RideBookingViewModel
    
    // Main dispatcher for testing
    @get:Rule
    val mainDispatcherRule = MainDispatcherRule()
    
    @BeforeEach
    fun setup() {
        viewModel = RideBookingViewModel(rideRepository, locationService)
    }
    
    @Test
    fun `bookRide updates UI state correctly on success`() = runTest {
        // Given
        val destination = "Mall of Emirates"
        val currentLocation = Location(25.1972, 55.2744)
        val expectedRide = Ride("ride123", currentLocation, destination)
        
        `when`(locationService.getCurrentLocation()).thenReturn(currentLocation)
        `when`(rideRepository.bookRide(currentLocation, destination)).thenReturn(expectedRide)
        
        // When
        viewModel.bookRide(destination)
        
        // Then
        val uiState = viewModel.uiState.value
        assertFalse(uiState.isLoading)
        assertEquals(expectedRide, uiState.bookedRide)
        assertNull(uiState.error)
    }
    
    @Test
    fun `bookRide handles location service error`() = runTest {
        // Given
        val destination = "Mall of Emirates"
        val errorMessage = "Location not available"
        
        `when`(locationService.getCurrentLocation()).thenThrow(
            LocationException(errorMessage)
        )
        
        // When
        viewModel.bookRide(destination)
        
        // Then
        val uiState = viewModel.uiState.value
        assertFalse(uiState.isLoading)
        assertNull(uiState.bookedRide)
        assertEquals(errorMessage, uiState.error)
    }
}
```

## 2. Integration Testing

### What is Integration Testing?
- Tests interaction between multiple components
- Runs on Android device/emulator
- Located in `src/androidTest/java/`
- Tests database, network, and component integration

### Key Frameworks

#### AndroidX Test
```kotlin
// build.gradle (Module)
androidTestImplementation 'androidx.test.ext:junit:1.1.5'
androidTestImplementation 'androidx.test:core:1.5.0'
androidTestImplementation 'androidx.test:runner:1.5.2'
androidTestImplementation 'androidx.test:rules:1.5.0'
```

#### Room Database Testing
```kotlin
androidTestImplementation 'androidx.room:room-testing:2.5.0'
```

### Practical Examples

#### Testing Room Database
```kotlin
@Dao
interface RideDao {
    @Query("SELECT * FROM rides WHERE userId = :userId ORDER BY createdAt DESC")
    suspend fun getRidesByUser(userId: String): List<RideEntity>
    
    @Insert
    suspend fun insertRide(ride: RideEntity): Long
    
    @Query("UPDATE rides SET status = :status WHERE id = :rideId")
    suspend fun updateRideStatus(rideId: Long, status: RideStatus)
}

// Integration Test
@RunWith(AndroidJUnit4::class)
class RideDaoTest {
    
    private lateinit var database: AppDatabase
    private lateinit var rideDao: RideDao
    
    @Before
    fun setup() {
        val context = ApplicationProvider.getApplicationContext<Context>()
        database = Room.inMemoryDatabaseBuilder(context, AppDatabase::class.java)
            .allowMainThreadQueries()
            .build()
        rideDao = database.rideDao()
    }
    
    @After
    fun teardown() {
        database.close()
    }
    
    @Test
    fun insertRide_andGetByUser_returnsCorrectRide() = runTest {
        // Given
        val userId = "user123"
        val ride = RideEntity(
            id = 0,
            userId = userId,
            pickup = "Downtown",
            destination = "Airport",
            status = RideStatus.REQUESTED,
            createdAt = System.currentTimeMillis()
        )
        
        // When
        val rideId = rideDao.insertRide(ride)
        val retrievedRides = rideDao.getRidesByUser(userId)
        
        // Then
        assertEquals(1, retrievedRides.size)
        val retrievedRide = retrievedRides[0]
        assertEquals(rideId, retrievedRide.id)
        assertEquals(userId, retrievedRide.userId)
        assertEquals("Downtown", retrievedRide.pickup)
    }
    
    @Test
    fun updateRideStatus_updatesCorrectly() = runTest {
        // Given
        val ride = RideEntity(
            id = 0,
            userId = "user123",
            pickup = "Home",
            destination = "Office",
            status = RideStatus.REQUESTED,
            createdAt = System.currentTimeMillis()
        )
        
        // When
        val rideId = rideDao.insertRide(ride)
        rideDao.updateRideStatus(rideId, RideStatus.ACCEPTED)
        
        // Then
        val updatedRides = rideDao.getRidesByUser("user123")
        assertEquals(RideStatus.ACCEPTED, updatedRides[0].status)
    }
}
```

#### Testing Repository with Real Database
```kotlin
@RunWith(AndroidJUnit4::class)
class UserRepositoryIntegrationTest {
    
    private lateinit var database: AppDatabase
    private lateinit var repository: UserRepository
    private lateinit var mockApiService: ApiService
    
    @Before
    fun setup() {
        val context = ApplicationProvider.getApplicationContext<Context>()
        database = Room.inMemoryDatabaseBuilder(context, AppDatabase::class.java)
            .allowMainThreadQueries()
            .build()
        
        mockApiService = mockk()
        repository = UserRepository(
            api = mockApiService,
            userDao = database.userDao(),
            preferences = mockk(relaxed = true)
        )
    }
    
    @After
    fun teardown() {
        database.close()
    }
    
    @Test
    fun getUserProfile_cachesDataCorrectly() = runTest {
        // Given
        val userId = "user123"
        val userFromApi = User(userId, "John Doe", "john@careem.com")
        
        coEvery { mockApiService.getUser(userId) } returns userFromApi
        
        // When - First call (should hit API)
        val firstResult = repository.getUserProfile(userId)
        
        // When - Second call (should hit cache)
        val secondResult = repository.getUserProfile(userId)
        
        // Then
        assertTrue(firstResult.isSuccess)
        assertTrue(secondResult.isSuccess)
        assertEquals(userFromApi, firstResult.getOrNull())
        assertEquals(userFromApi, secondResult.getOrNull())
        
        // Verify API was called only once (second call used cache)
        coVerify(exactly = 1) { mockApiService.getUser(userId) }
    }
}
```

## 3. UI Testing (Instrumented Tests)

### What is UI Testing?
- Tests user interface interactions
- Runs on real devices/emulators
- Tests user flows and screen interactions
- Uses Espresso framework

### Key Frameworks

#### Espresso
```kotlin
androidTestImplementation 'androidx.test.espresso:espresso-core:3.5.1'
androidTestImplementation 'androidx.test.espresso:espresso-intents:3.5.1'
androidTestImplementation 'androidx.test.espresso:espresso-contrib:3.5.1'
```

#### Compose Testing
```kotlin
androidTestImplementation 'androidx.compose.ui:ui-test-junit4:1.4.3'
androidTestImplementation 'androidx.compose.ui:ui-test-manifest:1.4.3'
```

### Practical Examples

#### Testing Traditional Views with Espresso
```kotlin
@RunWith(AndroidJUnit4::class)
@LargeTest
class RideBookingActivityTest {
    
    @get:Rule
    val activityRule = ActivityScenarioRule(RideBookingActivity::class.java)
    
    @Before
    fun setup() {
        // Setup test data, mocks, etc.
        IdlingRegistry.getInstance().register(EspressoIdlingResource.countingIdlingResource)
    }
    
    @After
    fun teardown() {
        IdlingRegistry.getInstance().unregister(EspressoIdlingResource.countingIdlingResource)
    }
    
    @Test
    fun bookRide_displaysConfirmationDialog() {
        // Given - User enters destination
        onView(withId(R.id.destinationEditText))
            .perform(typeText("Dubai Mall"), closeSoftKeyboard())
        
        // When - User taps book ride button
        onView(withId(R.id.bookRideButton))
            .perform(click())
        
        // Then - Confirmation dialog is displayed
        onView(withText("Confirm Ride Booking"))
            .check(matches(isDisplayed()))
        
        onView(withText("Destination: Dubai Mall"))
            .check(matches(isDisplayed()))
        
        // And - Confirm button is clickable
        onView(withId(R.id.confirmButton))
            .check(matches(isEnabled()))
    }
    
    @Test
    fun bookRide_showsLoadingAndResult() {
        // Given
        onView(withId(R.id.destinationEditText))
            .perform(typeText("Mall of Emirates"), closeSoftKeyboard())
        
        // When
        onView(withId(R.id.bookRideButton))
            .perform(click())
        
        onView(withId(R.id.confirmButton))
            .perform(click())
        
        // Then - Loading indicator appears
        onView(withId(R.id.progressBar))
            .check(matches(isDisplayed()))
        
        // Wait for result (using IdlingResource)
        onView(withId(R.id.rideStatusText))
            .check(matches(withText(containsString("Ride booked successfully"))))
    }
    
    @Test
    fun invalidDestination_showsErrorMessage() {
        // Given - Empty destination
        onView(withId(R.id.destinationEditText))
            .perform(typeText(""), closeSoftKeyboard())
        
        // When
        onView(withId(R.id.bookRideButton))
            .perform(click())
        
        // Then - Error message is displayed
        onView(withText("Please enter a destination"))
            .check(matches(isDisplayed()))
    }
}
```

#### Testing Jetpack Compose UI
```kotlin
@RunWith(AndroidJUnit4::class)
class RideBookingScreenTest {
    
    @get:Rule
    val composeTestRule = createComposeRule()
    
    @Test
    fun rideBookingScreen_displaysCorrectInitialState() {
        // Given
        val initialState = RideBookingUiState(
            isLoading = false,
            currentLocation = "Current Location",
            destination = "",
            estimatedFare = null,
            error = null
        )
        
        // When
        composeTestRule.setContent {
            RideBookingScreen(
                uiState = initialState,
                onDestinationChanged = {},
                onBookRide = {},
                onCurrentLocationClick = {}
            )
        }
        
        // Then
        composeTestRule
            .onNodeWithText("Current Location")
            .assertIsDisplayed()
        
        composeTestRule
            .onNodeWithText("Where to?")
            .assertIsDisplayed()
        
        composeTestRule
            .onNodeWithTag("BookRideButton")
            .assertIsDisplayed()
            .assertIsNotEnabled() // Should be disabled initially
    }
    
    @Test
    fun destinationInput_enablesBookButton() {
        // Given
        val viewModel = mockk<RideBookingViewModel>(relaxed = true)
        var currentDestination = ""
        
        // When
        composeTestRule.setContent {
            RideBookingScreen(
                uiState = RideBookingUiState(),
                onDestinationChanged = { currentDestination = it },
                onBookRide = {},
                onCurrentLocationClick = {}
            )
        }
        
        // When - User enters destination
        composeTestRule
            .onNodeWithTag("DestinationTextField")
            .performTextInput("Dubai Marina")
        
        // Then - Book button becomes enabled
        composeTestRule
            .onNodeWithTag("BookRideButton")
            .assertIsEnabled()
    }
    
    @Test
    fun bookingInProgress_showsLoadingState() {
        // Given
        val loadingState = RideBookingUiState(
            isLoading = true,
            destination = "Business Bay"
        )
        
        // When
        composeTestRule.setContent {
            RideBookingScreen(
                uiState = loadingState,
                onDestinationChanged = {},
                onBookRide = {},
                onCurrentLocationClick = {}
            )
        }
        
        // Then
        composeTestRule
            .onNodeWithTag("LoadingIndicator")
            .assertIsDisplayed()
        
        composeTestRule
            .onNodeWithTag("BookRideButton")
            .assertIsNotEnabled()
    }
}
```

#### Testing Complex User Flows
```kotlin
@RunWith(AndroidJUnit4::class)
class RideBookingFlowTest {
    
    @get:Rule
    val activityRule = ActivityScenarioRule(MainActivity::class.java)
    
    @Test
    fun completeRideBookingFlow_worksCorrectly() {
        // Step 1: Navigate to ride booking
        onView(withId(R.id.bookRideTab))
            .perform(click())
        
        // Step 2: Enter destination
        onView(withId(R.id.destinationEditText))
            .perform(typeText("Burj Khalifa"), closeSoftKeyboard())
        
        // Step 3: Select ride type
        onView(withText("Go"))
            .perform(click())
        
        // Step 4: Confirm booking
        onView(withId(R.id.bookRideButton))
            .perform(click())
        
        onView(withText("Confirm Booking"))
            .perform(click())
        
        // Step 5: Verify booking confirmation
        onView(withId(R.id.bookingConfirmationLayout))
            .check(matches(isDisplayed()))
        
        onView(withText("Looking for a captain..."))
            .check(matches(isDisplayed()))
        
        // Step 6: Navigate to ride tracking (simulate captain found)
        // This would typically involve IdlingResources for real async operations
        onView(withText("Captain Found!"))
            .check(matches(isDisplayed()))
        
        onView(withText("Ahmed"))
            .check(matches(isDisplayed()))
    }
}
```

## 4. End-to-End (E2E) Testing

### What is E2E Testing?
- Tests complete user journeys
- Includes backend integration
- Tests real user scenarios
- Often automated with tools like Appium or specialized frameworks

### Key Frameworks

#### Maestro (Modern E2E Testing)
```yaml
# ride_booking_flow.yaml
appId: com.careem.android
---
- launchApp
- tapOn: "Book a Ride"
- tapOn: "Where to?"
- inputText: "Dubai Mall"
- tapOn: "Confirm Location"
- tapOn: "Go"
- tapOn: "Book Now"
- assertVisible: "Looking for Captain..."
- waitForAnimationToEnd
- assertVisible: "Captain Found"
```

#### UI Automator for System-Level Testing
```kotlin
@RunWith(AndroidJUnit4::class)
class RideBookingE2ETest {
    
    private lateinit var device: UiDevice
    
    @Before
    fun setup() {
        device = UiDevice.getInstance(InstrumentationRegistry.getInstrumentation())
        
        // Start from home screen
        device.pressHome()
        
        // Launch the app
        val context = ApplicationProvider.getApplicationContext<Context>()
        val intent = context.packageManager.getLaunchIntentForPackage("com.careem.android")?.apply {
            addFlags(Intent.FLAG_ACTIVITY_CLEAR_TASK)
        }
        context.startActivity(intent)
        device.wait(Until.hasObject(By.pkg("com.careem.android").depth(0)), 5000)
    }
    
    @Test
    fun completeRideBookingWithLocationPermission() {
        // Handle location permission dialog
        val allowButton = device.wait(
            Until.findObject(By.text("Allow")), 3000
        )
        if (allowButton != null) {
            allowButton.click()
        }
        
        // Book a ride
        val bookRideButton = device.findObject(
            By.res("com.careem.android", "book_ride_button")
        )
        bookRideButton.click()
        
        // Enter destination
        val destinationField = device.findObject(
            By.res("com.careem.android", "destination_input")
        )
        destinationField.text = "Dubai International Airport"
        
        // Confirm booking
        val confirmButton = device.findObject(By.text("Book Now"))
        confirmButton.click()
        
        // Verify booking process started
        val lookingText = device.wait(
            Until.findObject(By.textContains("Looking for")), 10000
        )
        assertNotNull(lookingText)
    }
    
    @Test
    fun handleNetworkErrorGracefully() {
        // Disable network
        device.executeShellCommand("svc wifi disable")
        device.executeShellCommand("svc data disable")
        
        try {
            // Attempt to book ride
            val bookRideButton = device.findObject(
                By.res("com.careem.android", "book_ride_button")
            )
            bookRideButton.click()
            
            val destinationField = device.findObject(
                By.res("com.careem.android", "destination_input")
            )
            destinationField.text = "Mall of Emirates"
            
            val confirmButton = device.findObject(By.text("Book Now"))
            confirmButton.click()
            
            // Verify error message
            val errorMessage = device.wait(
                Until.findObject(By.textContains("network")), 5000
            )
            assertNotNull("Network error should be displayed", errorMessage)
            
        } finally {
            // Re-enable network
            device.executeShellCommand("svc wifi enable")
            device.executeShellCommand("svc data enable")
        }
    }
}
```

## 5. Snapshot Testing

### What is Snapshot Testing?
- Captures UI component output as "snapshots"
- Detects unintended UI changes
- Particularly useful for Compose components
- Compares current render with stored snapshot

### Implementation with Paparazzi

#### Setup
```kotlin
// build.gradle (Module)
testImplementation 'app.cash.paparazzi:paparazzi:1.3.1'
```

#### Snapshot Testing Examples
```kotlin
class RideBookingScreenSnapshotTest {
    
    @get:Rule
    val paparazzi = Paparazzi(
        deviceConfig = DeviceConfig.PIXEL_5,
        theme = "Theme.Careem",
        renderingMode = NORMAL
    )
    
    @Test
    fun rideBookingScreen_initialState() {
        paparazzi.snapshot {
            RideBookingScreen(
                uiState = RideBookingUiState(
                    currentLocation = "Downtown Dubai",
                    destination = "",
                    isLoading = false,
                    estimatedFare = null
                ),
                onDestinationChanged = {},
                onBookRide = {},
                onCurrentLocationClick = {}
            )
        }
    }
    
    @Test
    fun rideBookingScreen_withDestination() {
        paparazzi.snapshot {
            RideBookingScreen(
                uiState = RideBookingUiState(
                    currentLocation = "Downtown Dubai",
                    destination = "Dubai Mall",
                    isLoading = false,
                    estimatedFare = FareEstimate(25.0, "AED")
                ),
                onDestinationChanged = {},
                onBookRide = {},
                onCurrentLocationClick = {}
            )
        }
    }
    
    @Test
    fun rideBookingScreen_loadingState() {
        paparazzi.snapshot {
            RideBookingScreen(
                uiState = RideBookingUiState(
                    currentLocation = "Downtown Dubai",
                    destination = "Business Bay",
                    isLoading = true,
                    estimatedFare = null
                ),
                onDestinationChanged = {},
                onBookRide = {},
                onCurrentLocationClick = {}
            )
        }
    }
    
    @Test
    fun rideBookingScreen_errorState() {
        paparazzi.snapshot {
            RideBookingScreen(
                uiState = RideBookingUiState(
                    currentLocation = "Downtown Dubai",
                    destination = "Invalid Location",
                    isLoading = false,
                    error = "Unable to find this location"
                ),
                onDestinationChanged = {},
                onBookRide = {},
                onCurrentLocationClick = {}
            )
        }
    }
    
    @Test
    fun rideCard_multipleStates() {
        paparazzi.snapshot {
            Column {
                RideCard(
                    ride = Ride(
                        id = "1",
                        destination = "Dubai Mall",
                        status = RideStatus.REQUESTED,
                        fare = 25.0,
                        estimatedTime = "5 mins"
                    )
                )
                
                Spacer(modifier = Modifier.height(16.dp))
                
                RideCard(
                    ride = Ride(
                        id = "2",
                        destination = "DIFC",
                        status = RideStatus.DRIVER_ASSIGNED,
                        fare = 18.0,
                        estimatedTime = "2 mins",
                        driverName = "Ahmed"
                    )
                )
                
                Spacer(modifier = Modifier.height(16.dp))
                
                RideCard(
                    ride = Ride(
                        id = "3",
                        destination = "JBR",
                        status = RideStatus.COMPLETED,
                        fare = 35.0,
                        completedTime = "10:30 AM"
                    )
                )
            }
        }
    }
}
```

## Testing Best Practices

### 1. Test Structure (AAA Pattern)
```kotlin
@Test
fun `function_condition_expectedResult`() {
    // Arrange (Given)
    val input = "test input"
    val expected = "expected output"
    
    // Act (When)  
    val actual = functionUnderTest(input)
    
    // Assert (Then)
    assertEquals(expected, actual)
}
```

### 2. Test Data Builders
```kotlin
class RideTestDataBuilder {
    private var id: String = "default_id"
    private var userId: String = "default_user"
    private var destination: String = "default_destination"
    private var status: RideStatus = RideStatus.REQUESTED
    private var fare: Double = 25.0
    
    fun withId(id: String) = apply { this.id = id }
    fun withUserId(userId: String) = apply { this.userId = userId }
    fun withDestination(destination: String) = apply { this.destination = destination }
    fun withStatus(status: RideStatus) = apply { this.status = status }
    fun withFare(fare: Double) = apply { this.fare = fare }
    
    fun build() = Ride(
        id = id,
        userId = userId,
        destination = destination,
        status = status,
        fare = fare,
        createdAt = System.currentTimeMillis()
    )
}

// Usage in tests
@Test
fun `calculateTotalFare_includesServiceFee`() {
    val ride = RideTestDataBuilder()
        .withFare(20.0)
        .withDestination("Dubai Mall")
        .build()
    
    val total = fareCalculator.calculateTotal(ride)
    
    assertEquals(22.0, total) // 20.0 + 2.0 service fee
}
```

### 3. Custom Matchers for Espresso
```kotlin
object CustomMatchers {
    fun withRecyclerViewSize(expectedSize: Int): Matcher<View> {
        return object : BoundedMatcher<View, RecyclerView>(RecyclerView::class.java) {
            override fun describeTo(description: Description) {
                description.appendText("RecyclerView should have $expectedSize items")
            }
            
            override fun matchesSafely(recyclerView: RecyclerView): Boolean {
                return recyclerView.adapter?.itemCount == expectedSize
            }
        }
    }
    
    fun withDrawableResource(resourceId: Int): Matcher<View> {
        return object : BoundedMatcher<View, ImageView>(ImageView::class.java) {
            override fun describeTo(description: Description) {
                description.appendText("has drawable resource $resourceId")
            }
            
            override fun matchesSafely(imageView: ImageView): Boolean {
                val expectedDrawable = ContextCompat.getDrawable(imageView.context, resourceId)
                return imageView.drawable?.constantState == expectedDrawable?.constantState
            }
        }
    }
}

// Usage
@Test
fun ridesList_displaysCorrectNumberOfRides() {
    onView(withId(R.id.ridesRecyclerView))
        .check(matches(withRecyclerViewSize(3)))
}
```

### 4. Test Configuration
```kotlin
// TestApplication.kt
class TestApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        
        // Use test implementations
        if (BuildConfig.DEBUG) {
            // Initialize test-specific configurations
            StrictMode.enableDefaults()
        }
    }
}

// Custom Test Runner
class CustomTestRunner : AndroidJUnitRunner() {
    override fun newApplication(cl: ClassLoader?, name: String?, context: Context?): Application {
        return super.newApplication(cl, TestApplication::class.java.name, context)
    }
}
```

### 5. Idling Resources for Async Operations
```kotlin
// Custom Idling Resource for Network Calls
class NetworkIdlingResource : IdlingResource {
    private var callback: IdlingResource.ResourceCallback? = null
    private var isIdleNow = true
    
    override fun getName(): String = "NetworkIdlingResource"
    
    override fun isIdleNow(): Boolean = isIdleNow
    
    override fun registerIdleTransitionCallback(callback: IdlingResource.ResourceCallback?) {
        this.callback = callback
    }
    
    fun setNetworkBusy() {
        isIdleNow = false
    }
    
    fun setNetworkIdle() {
        isIdleNow = true
        callback?.onTransitionToIdle()
    }
}

// OkHttp Interceptor for Idling Resource
class IdlingResourceInterceptor(
    private val idlingResource: NetworkIdlingResource
) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        idlingResource.setNetworkBusy()
        try {
            val response = chain.proceed(chain.request())
            idlingResource.setNetworkIdle()
            return response
        } catch (e: Exception) {
            idlingResource.setNetworkIdle()
            throw e
        }
    }
}
```

## Advanced Testing Techniques

### 6. Testing with Dependency Injection (Hilt)
```kotlin
// Test Module
@Module
@TestInstallIn(
    components = [SingletonComponent::class],
    replaces = [NetworkModule::class]
)
object TestNetworkModule {
    
    @Provides
    @Singleton
    fun provideTestApiService(): ApiService = mockk(relaxed = true)
    
    @Provides
    @Singleton
    fun provideTestDatabase(@ApplicationContext context: Context): AppDatabase {
        return Room.inMemoryDatabaseBuilder(context, AppDatabase::class.java)
            .allowMainThreadQueries()
            .build()
    }
}

// Test with Hilt
@HiltAndroidTest
@RunWith(AndroidJUnit4::class)
class RideRepositoryHiltTest {
    
    @get:Rule
    var hiltRule = HiltAndroidRule(this)
    
    @Inject
    lateinit var repository: RideRepository
    
    @Inject
    lateinit var apiService: ApiService
    
    @Before
    fun setup() {
        hiltRule.inject()
    }
    
    @Test
    fun getRides_returnsDataFromRepository() = runTest {
        // Given
        val expectedRides = listOf(
            Ride("1", "user1", "Dubai Mall", RideStatus.COMPLETED),
            Ride("2", "user1", "JBR", RideStatus.CANCELLED)
        )
        
        coEvery { apiService.getUserRides("user1") } returns expectedRides
        
        // When
        val result = repository.getUserRides("user1")
        
        // Then
        assertTrue(result.isSuccess)
        assertEquals(expectedRides, result.getOrNull())
    }
}
```

### 7. Testing Background Work (WorkManager)
```kotlin
@RunWith(AndroidJUnit4::class)
class LocationUpdateWorkerTest {
    
    private lateinit var context: Context
    private lateinit var workManager: TestWorkManager
    
    @Before
    fun setup() {
        context = ApplicationProvider.getApplicationContext()
        workManager = TestWorkManager(context)
        WorkManagerTestInitHelper.initializeTestWorkManager(context, workManager)
    }
    
    @Test
    fun locationUpdateWorker_updatesLocationSuccessfully() {
        // Given
        val inputData = Data.Builder()
            .putString("user_id", "user123")
            .putDouble("latitude", 25.2048)
            .putDouble("longitude", 55.2708)
            .build()
        
        val request = OneTimeWorkRequestBuilder<LocationUpdateWorker>()
            .setInputData(inputData)
            .build()
        
        // When
        workManager.enqueue(request).result.get()
        
        // Then
        val workInfo = workManager.getWorkInfoById(request.id).get()
        assertEquals(WorkInfo.State.SUCCEEDED, workInfo.state)
        
        // Verify location was updated in database
        val updatedUser = runBlocking { 
            userRepository.getUser("user123")
        }
        assertEquals(25.2048, updatedUser.latitude, 0.001)
        assertEquals(55.2708, updatedUser.longitude, 0.001)
    }
}
```

### 8. Testing Navigation (Navigation Component)
```kotlin
@RunWith(AndroidJUnit4::class)
class RideNavigationTest {
    
    @Test
    fun navigateToRideDetails_fromRidesList() {
        // Given
        val mockNavController = mockk<NavController>(relaxed = true)
        val scenario = launchFragmentInContainer<RidesListFragment>()
        
        scenario.onFragment { fragment ->
            Navigation.setViewNavController(fragment.requireView(), mockNavController)
        }
        
        // When - Click on first ride item
        onView(withId(R.id.ridesRecyclerView))
            .perform(RecyclerViewActions.actionOnItemAtPosition<RecyclerView.ViewHolder>(
                0, click()
            ))
        
        // Then - Navigation to ride details should be triggered
        verify {
            mockNavController.navigate(
                RidesListFragmentDirections.actionToRideDetails("ride_id_1")
            )
        }
    }
}
```

## Test Organization and Structure

### 9. Test Suites
```kotlin
// Small Tests (Unit Tests)
@RunWith(Suite::class)
@Suite.SuiteClasses(
    UserRepositoryTest::class,
    RideBookingViewModelTest::class,
    FareCalculatorTest::class,
    LocationUtilsTest::class
)
class UnitTestSuite

// Medium Tests (Integration Tests)
@RunWith(Suite::class)
@Suite.SuiteClasses(
    RideDaoTest::class,
    UserRepositoryIntegrationTest::class,
    NetworkRepositoryTest::class
)
class IntegrationTestSuite

// Large Tests (UI Tests)
@RunWith(Suite::class)
@Suite.SuiteClasses(
    RideBookingActivityTest::class,
    RideBookingScreenTest::class,
    RideBookingFlowTest::class
)
class UITestSuite
```

### 10. Test Configuration Files

#### gradle.properties
```properties
# Enable parallel test execution
org.gradle.parallel=true
org.gradle.configureondemand=true

# Test configuration
android.testInstrumentationRunnerArguments.class=com.careem.tests.SmallTestSuite
```

#### Test Gradle Configuration
```kotlin
android {
    testOptions {
        unitTests {
            isIncludeAndroidResources = true
            isReturnDefaultValues = true
        }
        
        animationsDisabled = true
        
        execution = "ANDROIDX_TEST_ORCHESTRATOR"
    }
}

dependencies {
    // Test orchestrator
    androidTestUtil("androidx.test:orchestrator:1.4.2")
    
    // Core testing
    testImplementation("junit:junit:4.13.2")
    testImplementation("org.mockito:mockito-core:5.1.1")
    testImplementation("org.mockito.kotlin:mockito-kotlin:4.1.0")
    
    // Coroutines testing
    testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:1.6.4")
    
    // Architecture components testing
    testImplementation("androidx.arch.core:core-testing:2.2.0")
    
    // AndroidX Test
    androidTestImplementation("androidx.test.ext:junit:1.1.5")
    androidTestImplementation("androidx.test:core:1.5.0")
    androidTestImplementation("androidx.test:runner:1.5.2")
    androidTestImplementation("androidx.test:rules:1.5.0")
    
    // Espresso
    androidTestImplementation("androidx.test.espresso:espresso-core:3.5.1")
    androidTestImplementation("androidx.test.espresso:espresso-intents:3.5.1")
    androidTestImplementation("androidx.test.espresso:espresso-contrib:3.5.1")
    
    // Compose testing
    androidTestImplementation("androidx.compose.ui:ui-test-junit4:$compose_version")
    debugImplementation("androidx.compose.ui:ui-test-manifest:$compose_version")
    
    // Hilt testing
    testImplementation("com.google.dagger:hilt-android-testing:$hilt_version")
    kaptTest("com.google.dagger:hilt-compiler:$hilt_version")
    androidTestImplementation("com.google.dagger:hilt-android-testing:$hilt_version")
    kaptAndroidTest("com.google.dagger:hilt-compiler:$hilt_version")
    
    // Room testing
    testImplementation("androidx.room:room-testing:$room_version")
    
    // WorkManager testing
    androidTestImplementation("androidx.work:work-testing:$work_version")
    
    // MockWebServer for API testing
    testImplementation("com.squareup.okhttp3:mockwebserver:4.11.0")
    
    // Snapshot testing
    testImplementation("app.cash.paparazzi:paparazzi:1.3.1")
}
```

## Common Interview Questions & Answers

### Q: How would you test a complex user flow like ride booking at Careem?

**A: Multi-layered Testing Approach:**

1. **Unit Tests:** Test individual components (ViewModel, Repository, Utils)
2. **Integration Tests:** Test database operations and API integrations
3. **UI Tests:** Test screen interactions and user flows
4. **E2E Tests:** Test complete scenarios including backend integration

```kotlin
// Example: Testing ride booking flow
class RideBookingFlowTest {
    
    @Test
    fun completeRideBookingFlow() {
        // Unit level - Test fare calculation
        val fare = fareCalculator.calculateFare(pickup, destination)
        assertEquals(25.0, fare)
        
        // Integration level - Test ride creation
        val ride = repository.createRide(request)
        assertTrue(ride.isSuccess)
        
        // UI level - Test user interaction
        composeTestRule.onNodeWithText("Book Ride").performClick()
        composeTestRule.onNodeWithText("Booking Confirmed").assertIsDisplayed()
    }
}
```

### Q: How do you handle flaky tests in UI testing?

**A: Strategies to Reduce Flakiness:**

1. **Use IdlingResources** for async operations
2. **Implement proper waits** instead of Thread.sleep()
3. **Use Test Orchestrator** for test isolation
4. **Disable animations** in test environment
5. **Use stable selectors** (content descriptions, test tags)

```kotlin
// Good practices
@Before
fun disableAnimations() {
    InstrumentationRegistry.getInstrumentation()
        .uiAutomation
        .executeShellCommand("settings put global window_animation_scale 0")
}

@Test
fun testWithProperWaiting() {
    // Instead of Thread.sleep(2000)
    onView(withId(R.id.loadingView))
        .perform(waitUntilGone(5000))
    
    onView(withId(R.id.resultView))
        .check(matches(isDisplayed()))
}
```

### Q: What's your approach to testing ViewModels with LiveData/StateFlow?

**A: Testing Reactive Components:**

```kotlin
class ViewModelTest {
    
    @get:Rule
    val instantExecutorRule = InstantTaskExecutorRule()
    
    @get:Rule
    val mainDispatcherRule = MainDispatcherRule()
    
    @Test
    fun `viewModel state updates correctly`() = runTest {
        // Test StateFlow
        val states = mutableListOf<UiState>()
        val job = launch {
            viewModel.uiState.collect { states.add(it) }
        }
        
        viewModel.performAction()
        
        assertEquals(2, states.size)
        assertTrue(states[0].isLoading)
        assertFalse(states[1].isLoading)
        
        job.cancel()
    }
}
```

### Q: How would you test location-based features in a ride-sharing app?

**A: Mock Location Services:**

```kotlin
@Test
fun testLocationBasedRideMatching() {
    // Mock location service
    val mockLocation = Location(25.2048, 55.2708) // Dubai coordinates
    `when`(locationService.getCurrentLocation()).thenReturn(mockLocation)
    
    // Test ride matching based on location
    val nearbyDrivers = rideService.findNearbyDrivers(mockLocation)
    
    assertTrue(nearbyDrivers.isNotEmpty())
    nearbyDrivers.forEach { driver ->
        val distance = calculateDistance(mockLocation, driver.location)
        assertTrue("Driver should be within 5km", distance <= 5.0)
    }
}
```

This comprehensive guide covers all the testing aspects you'll need for a senior Android engineer interview at Careem. Focus on understanding the concepts and being able to write actual test code during the interview.
