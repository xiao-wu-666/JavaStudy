# Usage Examples and Best Practices

This section provides comprehensive examples and best practices for using the JavaStudy project components. Each example includes complete, runnable code with explanations.

## Table of Contents

1. [Getting Started](#getting-started)
2. [API Usage Examples](#api-usage-examples)
3. [Function Usage Examples](#function-usage-examples)
4. [Component Integration Examples](#component-integration-examples)
5. [Best Practices](#best-practices)
6. [Common Patterns](#common-patterns)
7. [Error Handling](#error-handling)
8. [Performance Optimization](#performance-optimization)

## Getting Started

### Basic Project Setup

```java
// Main application class
package com.javastudy;

import com.javastudy.model.StudyMaterial;
import com.javastudy.service.StudyMaterialService;
import com.javastudy.service.ProgressTracker;
import com.javastudy.session.StudySession;
import com.javastudy.session.SessionFactory;

/**
 * Main application demonstrating JavaStudy usage.
 * 
 * This example shows basic setup and usage of core components.
 */
public class JavaStudyApplication {
    
    public static void main(String[] args) {
        // Initialize services
        StudyMaterialService materialService = new StudyMaterialService();
        ProgressTracker progressTracker = createProgressTracker("user123");
        
        // Create a study session
        StudySession session = SessionFactory.createSession("user123");
        
        // Demonstrate basic workflow
        demonstrateBasicWorkflow(materialService, progressTracker, session);
        
        // Clean up
        session.complete();
        System.out.println("Study session completed successfully!");
    }
    
    private static void demonstrateBasicWorkflow(
            StudyMaterialService materialService,
            ProgressTracker progressTracker,
            StudySession session) {
        
        // Create study material
        StudyMaterial material = materialService.createBasicMaterial(
            "Java Fundamentals",
            "Introduction to Java programming concepts"
        );
        
        // Start studying
        session.accessMaterial(material.getId());
        
        // Simulate progress
        progressTracker.updateProgress(material.getId(), 0.5); // 50% complete
        
        // Get progress summary
        double overallProgress = progressTracker.getOverallProgress();
        System.out.println("Overall progress: " + (overallProgress * 100) + "%");
    }
    
    private static ProgressTracker createProgressTracker(String userId) {
        ProgressCalculationStrategy strategy = new WeightedAverageStrategy();
        return new ProgressTracker(userId, strategy);
    }
}
```

### Configuration Example

```java
// Configuration class
package com.javastudy.config;

import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.context.annotation.Configuration;

/**
 * Application configuration properties.
 */
@Configuration
@ConfigurationProperties(prefix = "javastudy")
public class JavaStudyConfig {
    
    private Database database = new Database();
    private Session session = new Session();
    private Api api = new Api();
    
    public static class Database {
        private String url = "jdbc:h2:mem:javastudy";
        private String username = "sa";
        private String password = "";
        private int maxPoolSize = 10;
        
        // Getters and setters
        public String getUrl() { return url; }
        public void setUrl(String url) { this.url = url; }
        // ... other getters and setters
    }
    
    public static class Session {
        private int maxInactivityMinutes = 30;
        private int autoSaveIntervalMinutes = 5;
        private boolean enableTimeTracking = true;
        
        // Getters and setters
        public int getMaxInactivityMinutes() { return maxInactivityMinutes; }
        public void setMaxInactivityMinutes(int minutes) { this.maxInactivityMinutes = minutes; }
        // ... other getters and setters
    }
    
    public static class Api {
        private String version = "v1";
        private int rateLimitPerHour = 1000;
        private boolean enableCors = true;
        
        // Getters and setters
        public String getVersion() { return version; }
        public void setVersion(String version) { this.version = version; }
        // ... other getters and setters
    }
    
    // Main getters and setters
    public Database getDatabase() { return database; }
    public void setDatabase(Database database) { this.database = database; }
    
    public Session getSession() { return session; }
    public void setSession(Session session) { this.session = session; }
    
    public Api getApi() { return api; }
    public void setApi(Api api) { this.api = api; }
}
```

## API Usage Examples

### REST Client Implementation

```java
package com.javastudy.client;

import com.fasterxml.jackson.databind.ObjectMapper;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.net.URI;
import java.time.Duration;
import java.util.List;
import java.util.concurrent.CompletableFuture;

/**
 * Client for interacting with JavaStudy REST API.
 * 
 * This client provides both synchronous and asynchronous methods
 * for all API operations with proper error handling and retry logic.
 */
public class JavaStudyApiClient {
    private final HttpClient httpClient;
    private final ObjectMapper objectMapper;
    private final String baseUrl;
    private final String apiKey;
    
    public JavaStudyApiClient(String baseUrl, String apiKey) {
        this.baseUrl = baseUrl.endsWith("/") ? baseUrl.substring(0, baseUrl.length() - 1) : baseUrl;
        this.apiKey = apiKey;
        this.objectMapper = new ObjectMapper();
        this.httpClient = HttpClient.newBuilder()
            .connectTimeout(Duration.ofSeconds(10))
            .build();
    }
    
    /**
     * Retrieves all study materials with optional filtering.
     * 
     * @param category optional category filter
     * @param difficulty optional difficulty filter
     * @param page page number (1-based)
     * @param size items per page
     * @return API response containing study materials
     * @throws ApiException if the request fails
     */
    public ApiResponse<StudyMaterialList> getStudyMaterials(
            String category, String difficulty, int page, int size) throws ApiException {
        
        StringBuilder urlBuilder = new StringBuilder(baseUrl + "/api/v1/study-materials");
        urlBuilder.append("?page=").append(page).append("&size=").append(size);
        
        if (category != null && !category.isEmpty()) {
            urlBuilder.append("&category=").append(category);
        }
        if (difficulty != null && !difficulty.isEmpty()) {
            urlBuilder.append("&difficulty=").append(difficulty);
        }
        
        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create(urlBuilder.toString()))
            .header("Authorization", "Bearer " + apiKey)
            .header("Content-Type", "application/json")
            .GET()
            .build();
        
        try {
            HttpResponse<String> response = httpClient.send(request, 
                HttpResponse.BodyHandlers.ofString());
            
            if (response.statusCode() == 200) {
                return objectMapper.readValue(response.body(), 
                    new TypeReference<ApiResponse<StudyMaterialList>>() {});
            } else {
                throw new ApiException("HTTP " + response.statusCode() + ": " + response.body());
            }
            
        } catch (Exception e) {
            throw new ApiException("Failed to get study materials", e);
        }
    }
    
    /**
     * Creates a new study material asynchronously.
     * 
     * @param request the create material request
     * @return CompletableFuture containing the created material
     */
    public CompletableFuture<ApiResponse<StudyMaterial>> createStudyMaterialAsync(
            CreateMaterialRequest request) {
        
        return CompletableFuture.supplyAsync(() -> {
            try {
                String requestBody = objectMapper.writeValueAsString(request);
                
                HttpRequest httpRequest = HttpRequest.newBuilder()
                    .uri(URI.create(baseUrl + "/api/v1/study-materials"))
                    .header("Authorization", "Bearer " + apiKey)
                    .header("Content-Type", "application/json")
                    .POST(HttpRequest.BodyPublishers.ofString(requestBody))
                    .build();
                
                HttpResponse<String> response = httpClient.send(httpRequest,
                    HttpResponse.BodyHandlers.ofString());
                
                if (response.statusCode() == 201) {
                    return objectMapper.readValue(response.body(),
                        new TypeReference<ApiResponse<StudyMaterial>>() {});
                } else {
                    throw new ApiException("HTTP " + response.statusCode() + ": " + response.body());
                }
                
            } catch (Exception e) {
                throw new RuntimeException("Failed to create study material", e);
            }
        });
    }
    
    /**
     * Batch operation example - creates multiple materials efficiently.
     */
    public List<StudyMaterial> createMultipleMaterials(List<CreateMaterialRequest> requests) {
        List<CompletableFuture<ApiResponse<StudyMaterial>>> futures = requests.stream()
            .map(this::createStudyMaterialAsync)
            .collect(Collectors.toList());
        
        return futures.stream()
            .map(CompletableFuture::join)
            .map(ApiResponse::getData)
            .collect(Collectors.toList());
    }
}

// Usage example
public class ApiClientExample {
    public static void main(String[] args) {
        JavaStudyApiClient client = new JavaStudyApiClient(
            "http://localhost:8080", 
            "your-api-key"
        );
        
        try {
            // Get all materials
            ApiResponse<StudyMaterialList> materials = client.getStudyMaterials(
                null, null, 1, 10
            );
            
            System.out.println("Found " + materials.getData().getTotalItems() + " materials");
            
            // Create new material
            CreateMaterialRequest request = new CreateMaterialRequest();
            request.setTitle("Advanced Java Concepts");
            request.setCategory("advanced");
            request.setDifficulty("hard");
            request.setDescription("Deep dive into advanced Java features");
            
            CompletableFuture<ApiResponse<StudyMaterial>> future = 
                client.createStudyMaterialAsync(request);
                
            StudyMaterial created = future.get().getData();
            System.out.println("Created material: " + created.getTitle());
            
        } catch (Exception e) {
            System.err.println("API call failed: " + e.getMessage());
        }
    }
}
```

## Function Usage Examples

### Utility Function Combinations

```java
package com.javastudy.examples;

import com.javastudy.util.StringUtils;
import com.javastudy.util.ValidationUtils;
import com.javastudy.util.DateUtils;
import com.javastudy.util.CollectionUtils;

/**
 * Examples demonstrating effective use of utility functions.
 */
public class UtilityFunctionExamples {
    
    /**
     * User registration form validation example.
     */
    public static class UserRegistrationValidator {
        
        public ValidationResult validateRegistration(RegistrationForm form) {
            ValidationResult result = new ValidationResult();
            
            // Validate email
            if (StringUtils.isEmpty(form.getEmail())) {
                result.addError("email", "Email is required");
            } else if (!ValidationUtils.isValidEmail(form.getEmail())) {
                result.addError("email", "Invalid email format");
            }
            
            // Validate name
            if (StringUtils.isEmpty(form.getFirstName())) {
                result.addError("firstName", "First name is required");
            } else {
                // Capitalize name for display
                form.setFirstName(StringUtils.capitalize(form.getFirstName().toLowerCase()));
            }
            
            // Validate birth date
            if (form.getBirthDate() != null) {
                String formattedDate = DateUtils.formatDate(form.getBirthDate(), "yyyy-MM-dd");
                if (formattedDate == null) {
                    result.addError("birthDate", "Invalid birth date format");
                }
            }
            
            // Validate interests (optional list)
            if (!CollectionUtils.isNullOrEmpty(form.getInterests())) {
                if (form.getInterests().size() > 10) {
                    result.addError("interests", "Too many interests (maximum 10)");
                }
            }
            
            return result;
        }
    }
    
    /**
     * Data processing pipeline example.
     */
    public static class DataProcessor {
        
        public List<ProcessedUser> processUserData(List<RawUserData> rawData) {
            if (CollectionUtils.isNullOrEmpty(rawData)) {
                return Collections.emptyList();
            }
            
            return rawData.stream()
                .filter(this::isValidUser)
                .map(this::processUser)
                .collect(Collectors.toList());
        }
        
        private boolean isValidUser(RawUserData user) {
            return !StringUtils.isEmpty(user.getEmail()) &&
                   ValidationUtils.isValidEmail(user.getEmail()) &&
                   !StringUtils.isEmpty(user.getName());
        }
        
        private ProcessedUser processUser(RawUserData raw) {
            ProcessedUser processed = new ProcessedUser();
            
            // Clean and format name
            String cleanName = raw.getName().trim();
            processed.setDisplayName(StringUtils.capitalize(cleanName.toLowerCase()));
            
            // Normalize email
            processed.setEmail(raw.getEmail().toLowerCase().trim());
            
            // Format registration date
            if (raw.getRegistrationDate() != null) {
                String formattedDate = DateUtils.formatDate(
                    raw.getRegistrationDate(), 
                    "MMMM d, yyyy"
                );
                processed.setFormattedRegistrationDate(formattedDate);
            }
            
            return processed;
        }
    }
    
    /**
     * Search and filtering example.
     */
    public static class SearchService {
        
        public SearchResult<StudyMaterial> searchMaterials(SearchRequest request) {
            List<StudyMaterial> allMaterials = getAllMaterials();
            
            // Apply filters
            List<StudyMaterial> filtered = allMaterials.stream()
                .filter(material -> matchesSearchCriteria(material, request))
                .collect(Collectors.toList());
            
            // Sort results
            if (!StringUtils.isEmpty(request.getSortBy())) {
                filtered = sortResults(filtered, request.getSortBy());
            }
            
            // Paginate
            int totalResults = filtered.size();
            List<StudyMaterial> paginatedResults = paginateResults(
                filtered, 
                request.getPage(), 
                request.getSize()
            );
            
            return new SearchResult<>(paginatedResults, totalResults, request.getPage());
        }
        
        private boolean matchesSearchCriteria(StudyMaterial material, SearchRequest request) {
            // Text search
            if (!StringUtils.isEmpty(request.getQuery())) {
                String query = request.getQuery().toLowerCase();
                boolean titleMatch = material.getTitle().toLowerCase().contains(query);
                boolean descMatch = material.getDescription() != null && 
                    material.getDescription().toLowerCase().contains(query);
                
                if (!titleMatch && !descMatch) {
                    return false;
                }
            }
            
            // Category filter
            if (!CollectionUtils.isNullOrEmpty(request.getCategories())) {
                if (!request.getCategories().contains(material.getCategory().toString())) {
                    return false;
                }
            }
            
            // Date range filter
            if (request.getStartDate() != null) {
                if (material.getCreatedAt().toLocalDate().isBefore(request.getStartDate())) {
                    return false;
                }
            }
            
            return true;
        }
    }
}
```

## Component Integration Examples

### Complete Study Application

```java
package com.javastudy.examples;

/**
 * Complete example showing integration of all major components.
 */
public class StudyApplicationExample {
    
    private final StudyMaterialService materialService;
    private final ProgressTracker progressTracker;
    private final StudySessionManager sessionManager;
    private final NotificationService notificationService;
    
    public StudyApplicationExample() {
        // Initialize services with proper dependencies
        this.materialService = new StudyMaterialService(
            new StudyMaterialRepository(),
            new ValidationService()
        );
        
        this.progressTracker = new ProgressTracker(
            "user123",
            new WeightedAverageStrategy()
        );
        
        this.sessionManager = new StudySessionManager(
            SessionConfiguration.defaultConfig()
        );
        
        this.notificationService = new NotificationService();
        
        // Set up observers
        progressTracker.addObserver(new ProgressNotificationObserver(notificationService));
        progressTracker.addObserver(new ProgressPersistenceObserver());
    }
    
    /**
     * Simulates a complete study workflow.
     */
    public void simulateStudyWorkflow() {
        try {
            // 1. Create study materials
            List<StudyMaterial> materials = createSampleMaterials();
            
            // 2. Start study session
            StudySession session = sessionManager.startSession("user123");
            System.out.println("Started study session: " + session.getSessionId());
            
            // 3. Study materials progressively
            for (StudyMaterial material : materials) {
                studyMaterial(session, material);
                
                // Simulate time between materials
                Thread.sleep(1000);
            }
            
            // 4. Complete session
            sessionManager.endSession(session.getSessionId());
            
            // 5. Show final results
            showFinalResults(session);
            
        } catch (Exception e) {
            System.err.println("Study workflow failed: " + e.getMessage());
        }
    }
    
    private List<StudyMaterial> createSampleMaterials() {
        List<StudyMaterial> materials = new ArrayList<>();
        
        // Create materials with different difficulties
        materials.add(createMaterial("Java Basics", StudyCategory.FUNDAMENTALS, DifficultyLevel.BEGINNER));
        materials.add(createMaterial("Object-Oriented Programming", StudyCategory.OOP, DifficultyLevel.INTERMEDIATE));
        materials.add(createMaterial("Advanced Collections", StudyCategory.COLLECTIONS, DifficultyLevel.ADVANCED));
        
        return materials;
    }
    
    private StudyMaterial createMaterial(String title, StudyCategory category, DifficultyLevel difficulty) {
        CreateMaterialRequest request = new CreateMaterialRequest();
        request.setTitle(title);
        request.setCategory(category);
        request.setDifficulty(difficulty);
        request.setDescription("Study material for " + title);
        request.setContent(generateSampleContent(title));
        
        return materialService.createMaterial(request);
    }
    
    private void studyMaterial(StudySession session, StudyMaterial material) {
        System.out.println("Studying: " + material.getTitle());
        
        // Access material in session
        session.accessMaterial(material.getId());
        
        // Simulate progressive learning
        for (int progress = 25; progress <= 100; progress += 25) {
            double progressPercent = progress / 100.0;
            progressTracker.updateProgress(material.getId(), progressPercent);
            
            System.out.println("  Progress: " + progress + "%");
            
            // Record activity
            session.recordActivity();
            
            try {
                Thread.sleep(500); // Simulate study time
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                break;
            }
        }
        
        System.out.println("  Completed: " + material.getTitle());
    }
    
    private void showFinalResults(StudySession session) {
        System.out.println("\n=== Study Session Results ===");
        
        SessionStatistics stats = session.getStatistics();
        System.out.println("Session Duration: " + formatDuration(stats.getTotalDuration()));
        System.out.println("Active Time: " + formatDuration(stats.getActiveTime()));
        System.out.println("Materials Studied: " + stats.getMaterialCount());
        
        double overallProgress = progressTracker.getOverallProgress();
        System.out.println("Overall Progress: " + String.format("%.1f%%", overallProgress * 100));
        
        // Show material-specific progress
        System.out.println("\nMaterial Progress:");
        Map<String, MaterialProgress> materialProgress = progressTracker.getMaterialProgress();
        for (MaterialProgress progress : materialProgress.values()) {
            System.out.println("  " + progress.getMaterialId() + ": " + 
                String.format("%.1f%%", progress.getProgress() * 100));
        }
    }
    
    private String formatDuration(Duration duration) {
        long minutes = duration.toMinutes();
        long seconds = duration.toSecondsPart();
        return String.format("%d:%02d", minutes, seconds);
    }
    
    private String generateSampleContent(String title) {
        return "This is sample content for " + title + ". " +
               "In a real application, this would contain detailed educational material, " +
               "examples, exercises, and interactive content.";
    }
    
    public static void main(String[] args) {
        StudyApplicationExample app = new StudyApplicationExample();
        app.simulateStudyWorkflow();
    }
}
```

### Observer Pattern Implementation

```java
package com.javastudy.examples.observers;

/**
 * Example observers for progress tracking and notifications.
 */
public class ProgressObserverExamples {
    
    /**
     * Observer that logs progress changes.
     */
    public static class ProgressLogger implements ProgressObserver {
        private static final Logger logger = LoggerFactory.getLogger(ProgressLogger.class);
        
        @Override
        public void onProgressUpdated(String userId, String materialId, 
                                    double oldProgress, double newProgress) {
            logger.info("User {} progress on material {}: {:.1f}% -> {:.1f}%", 
                userId, materialId, oldProgress * 100, newProgress * 100);
        }
        
        @Override
        public void onMaterialCompleted(String userId, String materialId) {
            logger.info("User {} completed material {}", userId, materialId);
        }
        
        @Override
        public void onMilestoneReached(String userId, ProgressMilestone milestone) {
            logger.info("User {} reached milestone: {}", userId, milestone.getDescription());
        }
    }
    
    /**
     * Observer that sends notifications to users.
     */
    public static class ProgressNotificationObserver implements ProgressObserver {
        private final NotificationService notificationService;
        
        public ProgressNotificationObserver(NotificationService notificationService) {
            this.notificationService = notificationService;
        }
        
        @Override
        public void onProgressUpdated(String userId, String materialId, 
                                    double oldProgress, double newProgress) {
            // Send notification for significant progress
            if (newProgress - oldProgress >= 0.25) { // 25% or more
                Notification notification = Notification.builder()
                    .userId(userId)
                    .type(NotificationType.PROGRESS_UPDATE)
                    .title("Great Progress!")
                    .message(String.format("You've made significant progress on your study material: %.0f%% complete", 
                        newProgress * 100))
                    .build();
                
                notificationService.sendNotification(notification);
            }
        }
        
        @Override
        public void onMaterialCompleted(String userId, String materialId) {
            Notification notification = Notification.builder()
                .userId(userId)
                .type(NotificationType.MATERIAL_COMPLETED)
                .title("Material Completed! 🎉")
                .message("Congratulations! You've successfully completed a study material.")
                .build();
            
            notificationService.sendNotification(notification);
        }
        
        @Override
        public void onMilestoneReached(String userId, ProgressMilestone milestone) {
            Notification notification = Notification.builder()
                .userId(userId)
                .type(NotificationType.MILESTONE_REACHED)
                .title("Milestone Reached! 🏆")
                .message("You've reached a new milestone: " + milestone.getDescription())
                .build();
            
            notificationService.sendNotification(notification);
        }
    }
    
    /**
     * Observer that persists progress to database.
     */
    public static class ProgressPersistenceObserver implements ProgressObserver {
        private final ProgressRepository progressRepository;
        private final ExecutorService executorService;
        
        public ProgressPersistenceObserver() {
            this.progressRepository = new ProgressRepository();
            this.executorService = Executors.newFixedThreadPool(2);
        }
        
        @Override
        public void onProgressUpdated(String userId, String materialId, 
                                    double oldProgress, double newProgress) {
            // Asynchronous persistence to avoid blocking
            executorService.submit(() -> {
                try {
                    ProgressRecord record = new ProgressRecord();
                    record.setUserId(userId);
                    record.setMaterialId(materialId);
                    record.setProgress(newProgress);
                    record.setUpdatedAt(LocalDateTime.now());
                    
                    progressRepository.save(record);
                } catch (Exception e) {
                    logger.error("Failed to persist progress update", e);
                }
            });
        }
        
        @Override
        public void onMaterialCompleted(String userId, String materialId) {
            executorService.submit(() -> {
                try {
                    CompletionRecord completion = new CompletionRecord();
                    completion.setUserId(userId);
                    completion.setMaterialId(materialId);
                    completion.setCompletedAt(LocalDateTime.now());
                    
                    progressRepository.saveCompletion(completion);
                } catch (Exception e) {
                    logger.error("Failed to persist material completion", e);
                }
            });
        }
    }
}
```

## Best Practices

### Error Handling Patterns

```java
/**
 * Comprehensive error handling examples.
 */
public class ErrorHandlingExamples {
    
    /**
     * Service layer with proper exception handling.
     */
    public class StudyMaterialService {
        private final StudyMaterialRepository repository;
        private final ValidationService validationService;
        
        public StudyMaterial createMaterial(CreateMaterialRequest request) 
                throws ValidationException, ServiceException {
            
            try {
                // Validate input
                ValidationResult validation = validationService.validate(request);
                if (!validation.isValid()) {
                    throw new ValidationException("Invalid request", validation.getErrors());
                }
                
                // Check for duplicates
                if (repository.existsByTitle(request.getTitle())) {
                    throw new DuplicateResourceException("Material with title already exists: " + 
                        request.getTitle());
                }
                
                // Create and save
                StudyMaterial material = buildMaterialFromRequest(request);
                StudyMaterial saved = repository.save(material);
                
                logger.info("Created study material: {}", saved.getId());
                return saved;
                
            } catch (ValidationException | DuplicateResourceException e) {
                // Re-throw business exceptions
                throw e;
            } catch (DataAccessException e) {
                // Wrap data access exceptions
                throw new ServiceException("Failed to create study material", e);
            } catch (Exception e) {
                // Wrap unexpected exceptions
                logger.error("Unexpected error creating study material", e);
                throw new ServiceException("Internal error occurred", e);
            }
        }
        
        public Optional<StudyMaterial> findById(String id) {
            try {
                if (StringUtils.isEmpty(id)) {
                    return Optional.empty();
                }
                
                return repository.findById(id);
                
            } catch (DataAccessException e) {
                logger.warn("Database error finding material by ID: {}", id, e);
                return Optional.empty(); // Graceful degradation
            }
        }
        
        public List<StudyMaterial> findAll(SearchCriteria criteria) throws ServiceException {
            try {
                // Set reasonable defaults
                if (criteria.getPageSize() <= 0 || criteria.getPageSize() > 100) {
                    criteria.setPageSize(20);
                }
                
                return repository.findByCriteria(criteria);
                
            } catch (DataAccessException e) {
                throw new ServiceException("Failed to retrieve study materials", e);
            }
        }
    }
    
    /**
     * Controller with comprehensive error handling.
     */
    @RestController
    @RequestMapping("/api/v1/study-materials")
    public class StudyMaterialController {
        
        private final StudyMaterialService service;
        
        @PostMapping
        public ResponseEntity<ApiResponse<StudyMaterial>> createMaterial(
                @Valid @RequestBody CreateMaterialRequest request) {
            
            try {
                StudyMaterial created = service.createMaterial(request);
                
                ApiResponse<StudyMaterial> response = ApiResponse.<StudyMaterial>builder()
                    .success(true)
                    .data(created)
                    .message("Study material created successfully")
                    .build();
                
                return ResponseEntity.status(HttpStatus.CREATED).body(response);
                
            } catch (ValidationException e) {
                return handleValidationError(e);
            } catch (DuplicateResourceException e) {
                return handleDuplicateError(e);
            } catch (ServiceException e) {
                return handleServiceError(e);
            }
        }
        
        private ResponseEntity<ApiResponse<StudyMaterial>> handleValidationError(ValidationException e) {
            ApiResponse<StudyMaterial> response = ApiResponse.<StudyMaterial>builder()
                .success(false)
                .error(ApiError.builder()
                    .code("VALIDATION_ERROR")
                    .message(e.getMessage())
                    .details(e.getValidationErrors())
                    .build())
                .build();
            
            return ResponseEntity.badRequest().body(response);
        }
        
        private ResponseEntity<ApiResponse<StudyMaterial>> handleDuplicateError(DuplicateResourceException e) {
            ApiResponse<StudyMaterial> response = ApiResponse.<StudyMaterial>builder()
                .success(false)
                .error(ApiError.builder()
                    .code("DUPLICATE_RESOURCE")
                    .message(e.getMessage())
                    .build())
                .build();
            
            return ResponseEntity.status(HttpStatus.CONFLICT).body(response);
        }
        
        private ResponseEntity<ApiResponse<StudyMaterial>> handleServiceError(ServiceException e) {
            logger.error("Service error in createMaterial", e);
            
            ApiResponse<StudyMaterial> response = ApiResponse.<StudyMaterial>builder()
                .success(false)
                .error(ApiError.builder()
                    .code("INTERNAL_ERROR")
                    .message("An internal error occurred")
                    .build())
                .build();
            
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(response);
        }
    }
}
```

### Configuration and Dependency Injection

```java
/**
 * Spring configuration examples.
 */
@Configuration
@EnableConfigurationProperties(JavaStudyConfig.class)
public class ApplicationConfig {
    
    @Bean
    @Primary
    public StudyMaterialService studyMaterialService(
            StudyMaterialRepository repository,
            ValidationService validationService) {
        return new StudyMaterialService(repository, validationService);
    }
    
    @Bean
    public ProgressTracker progressTracker(
            @Value("${javastudy.user.id:default}") String userId,
            ProgressCalculationStrategy calculationStrategy) {
        
        ProgressTracker tracker = new ProgressTracker(userId, calculationStrategy);
        
        // Add default observers
        tracker.addObserver(new ProgressLogger());
        tracker.addObserver(progressNotificationObserver());
        tracker.addObserver(progressPersistenceObserver());
        
        return tracker;
    }
    
    @Bean
    public ProgressCalculationStrategy progressCalculationStrategy() {
        return new WeightedAverageStrategy();
    }
    
    @Bean
    public SessionConfiguration sessionConfiguration(JavaStudyConfig config) {
        return SessionConfiguration.builder()
            .maxInactivityMinutes(config.getSession().getMaxInactivityMinutes())
            .autoSaveInterval(Duration.ofMinutes(config.getSession().getAutoSaveIntervalMinutes()))
            .enableTimeTracking(config.getSession().isEnableTimeTracking())
            .build();
    }
    
    @Bean
    public StudySessionManager sessionManager(
            SessionConfiguration config,
            SessionRepository sessionRepository) {
        return new StudySessionManager(config, sessionRepository);
    }
    
    // Conditional beans based on profiles
    @Bean
    @Profile("development")
    public StudyMaterialRepository devRepository() {
        return new InMemoryStudyMaterialRepository();
    }
    
    @Bean
    @Profile("production")
    public StudyMaterialRepository prodRepository(DataSource dataSource) {
        return new JdbcStudyMaterialRepository(dataSource);
    }
}
```

## Performance Optimization

### Caching Strategies

```java
/**
 * Caching implementation examples.
 */
@Service
public class CachedStudyMaterialService {
    
    private final StudyMaterialRepository repository;
    private final Cache<String, StudyMaterial> materialCache;
    private final Cache<String, List<StudyMaterial>> searchCache;
    
    public CachedStudyMaterialService(StudyMaterialRepository repository) {
        this.repository = repository;
        
        // Configure material cache
        this.materialCache = Caffeine.newBuilder()
            .maximumSize(1000)
            .expireAfterWrite(Duration.ofMinutes(30))
            .recordStats()
            .build();
        
        // Configure search results cache
        this.searchCache = Caffeine.newBuilder()
            .maximumSize(100)
            .expireAfterWrite(Duration.ofMinutes(10))
            .recordStats()
            .build();
    }
    
    public StudyMaterial findById(String id) {
        return materialCache.get(id, this::loadMaterialById);
    }
    
    public List<StudyMaterial> search(SearchCriteria criteria) {
        String cacheKey = generateSearchCacheKey(criteria);
        return searchCache.get(cacheKey, key -> repository.findByCriteria(criteria));
    }
    
    public StudyMaterial save(StudyMaterial material) {
        StudyMaterial saved = repository.save(material);
        
        // Update cache
        materialCache.put(saved.getId(), saved);
        
        // Invalidate search cache
        searchCache.invalidateAll();
        
        return saved;
    }
    
    private StudyMaterial loadMaterialById(String id) {
        return repository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Material not found: " + id));
    }
    
    private String generateSearchCacheKey(SearchCriteria criteria) {
        return String.format("search:%s:%s:%d:%d", 
            criteria.getCategory(), 
            criteria.getDifficulty(),
            criteria.getPage(),
            criteria.getSize());
    }
    
    // Cache statistics endpoint
    @GetMapping("/cache/stats")
    public Map<String, Object> getCacheStats() {
        Map<String, Object> stats = new HashMap<>();
        
        CacheStats materialStats = materialCache.stats();
        stats.put("materialCache", Map.of(
            "size", materialCache.estimatedSize(),
            "hitRate", materialStats.hitRate(),
            "missRate", materialStats.missRate(),
            "evictionCount", materialStats.evictionCount()
        ));
        
        CacheStats searchStats = searchCache.stats();
        stats.put("searchCache", Map.of(
            "size", searchCache.estimatedSize(),
            "hitRate", searchStats.hitRate(),
            "missRate", searchStats.missRate(),
            "evictionCount", searchStats.evictionCount()
        ));
        
        return stats;
    }
}
```

### Batch Processing

```java
/**
 * Batch processing examples for better performance.
 */
public class BatchProcessingExamples {
    
    /**
     * Batch progress updates to reduce database calls.
     */
    public class BatchProgressTracker {
        private final Map<String, Double> pendingUpdates = new ConcurrentHashMap<>();
        private final ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(1);
        private final ProgressRepository repository;
        
        public BatchProgressTracker(ProgressRepository repository) {
            this.repository = repository;
            
            // Schedule batch processing every 30 seconds
            scheduler.scheduleAtFixedRate(this::processBatch, 30, 30, TimeUnit.SECONDS);
        }
        
        public void updateProgress(String materialId, double progress) {
            pendingUpdates.put(materialId, progress);
        }
        
        private void processBatch() {
            if (pendingUpdates.isEmpty()) {
                return;
            }
            
            Map<String, Double> batch = new HashMap<>(pendingUpdates);
            pendingUpdates.clear();
            
            try {
                repository.batchUpdateProgress(batch);
                logger.info("Processed batch of {} progress updates", batch.size());
            } catch (Exception e) {
                logger.error("Failed to process progress batch", e);
                // Re-add failed updates for retry
                pendingUpdates.putAll(batch);
            }
        }
    }
    
    /**
     * Batch material creation with validation.
     */
    public class BatchMaterialService {
        private final StudyMaterialService materialService;
        private final ValidationService validationService;
        
        public BatchCreateResult createMaterials(List<CreateMaterialRequest> requests) {
            BatchCreateResult result = new BatchCreateResult();
            
            // Validate all requests first
            List<CreateMaterialRequest> validRequests = new ArrayList<>();
            for (int i = 0; i < requests.size(); i++) {
                CreateMaterialRequest request = requests.get(i);
                ValidationResult validation = validationService.validate(request);
                
                if (validation.isValid()) {
                    validRequests.add(request);
                } else {
                    result.addFailure(i, "Validation failed", validation.getErrors());
                }
            }
            
            // Process valid requests in batches
            int batchSize = 10;
            for (int i = 0; i < validRequests.size(); i += batchSize) {
                List<CreateMaterialRequest> batch = validRequests.subList(
                    i, Math.min(i + batchSize, validRequests.size())
                );
                
                processBatch(batch, result);
            }
            
            return result;
        }
        
        private void processBatch(List<CreateMaterialRequest> batch, BatchCreateResult result) {
            List<StudyMaterial> materials = batch.stream()
                .map(this::createMaterialSafely)
                .filter(Optional::isPresent)
                .map(Optional::get)
                .collect(Collectors.toList());
            
            try {
                List<StudyMaterial> saved = materialService.saveAll(materials);
                result.addSuccesses(saved);
            } catch (Exception e) {
                logger.error("Failed to save material batch", e);
                batch.forEach(request -> 
                    result.addFailure(request, "Save failed", e.getMessage())
                );
            }
        }
        
        private Optional<StudyMaterial> createMaterialSafely(CreateMaterialRequest request) {
            try {
                return Optional.of(buildMaterialFromRequest(request));
            } catch (Exception e) {
                logger.warn("Failed to create material from request", e);
                return Optional.empty();
            }
        }
    }
}
```

---

This comprehensive documentation provides practical examples and best practices for using all aspects of the JavaStudy project. Each example includes complete, runnable code with detailed explanations and error handling patterns.