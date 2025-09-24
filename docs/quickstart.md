# Quick Start Guide

Get up and running with JavaStudy in just a few minutes! This guide covers the essential setup and basic usage to help you start learning Java effectively.

## Prerequisites

- Java 11 or higher
- Maven 3.6+ or Gradle 6+
- IDE (IntelliJ IDEA, Eclipse, or VS Code recommended)
- Git for version control

## Installation

### Option 1: Maven Dependency

Add JavaStudy to your `pom.xml`:

```xml
<dependency>
    <groupId>com.javastudy</groupId>
    <artifactId>javastudy-core</artifactId>
    <version>1.0.0</version>
</dependency>
```

### Option 2: Gradle Dependency

Add to your `build.gradle`:

```gradle
implementation 'com.javastudy:javastudy-core:1.0.0'
```

### Option 3: Clone and Build

```bash
git clone https://github.com/your-org/javastudy.git
cd javastudy
mvn clean install
```

## Basic Setup

### 1. Create Your First Study Material

```java
import com.javastudy.model.StudyMaterial;
import com.javastudy.model.StudyCategory;
import com.javastudy.model.DifficultyLevel;

// Create a study material using the Builder pattern
StudyMaterial material = new StudyMaterial.Builder()
    .id("java-basics-001")
    .title("Java Hello World")
    .description("Your first Java program")
    .category(StudyCategory.FUNDAMENTALS)
    .difficulty(DifficultyLevel.BEGINNER)
    .content("public class HelloWorld { public static void main(String[] args) { System.out.println(\"Hello, World!\"); } }")
    .addTag("java")
    .addTag("basics")
    .addTag("hello-world")
    .build();

System.out.println("Created material: " + material.getTitle());
```

### 2. Track Your Progress

```java
import com.javastudy.service.ProgressTracker;
import com.javastudy.service.WeightedAverageStrategy;

// Create a progress tracker
ProgressTracker tracker = new ProgressTracker("your-user-id", new WeightedAverageStrategy());

// Update progress as you learn
tracker.updateProgress("java-basics-001", 0.25);  // 25% complete
tracker.updateProgress("java-basics-001", 0.50);  // 50% complete
tracker.updateProgress("java-basics-001", 1.0);   // 100% complete

// Check overall progress
double overallProgress = tracker.getOverallProgress();
System.out.println("Overall progress: " + (overallProgress * 100) + "%");
```

### 3. Start a Study Session

```java
import com.javastudy.session.StudySession;
import com.javastudy.session.SessionFactory;
import com.javastudy.session.SessionConfiguration;

// Configure session settings
SessionConfiguration config = SessionConfiguration.builder()
    .maxInactivityMinutes(30)
    .enableTimeTracking(true)
    .build();

// Start a study session
StudySession session = SessionFactory.createSession("your-user-id", config);

// Access study materials
session.accessMaterial("java-basics-001");
session.recordActivity(); // Record that you're actively studying

// When done
session.complete();
System.out.println("Study session completed!");
```

## 5-Minute Tutorial

Let's build a complete mini-application that demonstrates the core features:

```java
import com.javastudy.model.*;
import com.javastudy.service.*;
import com.javastudy.session.*;
import java.time.Duration;

public class QuickStartExample {
    
    public static void main(String[] args) {
        System.out.println("=== JavaStudy Quick Start ===\n");
        
        // 1. Create study materials
        StudyMaterial[] materials = createStudyMaterials();
        
        // 2. Set up progress tracking
        ProgressTracker tracker = new ProgressTracker("quickstart-user", new WeightedAverageStrategy());
        
        // 3. Start a study session
        StudySession session = SessionFactory.createSession("quickstart-user");
        
        // 4. Simulate studying each material
        for (StudyMaterial material : materials) {
            studyMaterial(session, tracker, material);
        }
        
        // 5. Complete session and show results
        session.complete();
        showResults(session, tracker);
    }
    
    private static StudyMaterial[] createStudyMaterials() {
        return new StudyMaterial[] {
            new StudyMaterial.Builder()
                .id("basics-001")
                .title("Variables and Data Types")
                .description("Learn about Java variables and primitive data types")
                .category(StudyCategory.FUNDAMENTALS)
                .difficulty(DifficultyLevel.BEGINNER)
                .addTag("variables")
                .addTag("data-types")
                .build(),
                
            new StudyMaterial.Builder()
                .id("basics-002")
                .title("Control Flow")
                .description("Understanding if-else, loops, and switch statements")
                .category(StudyCategory.FUNDAMENTALS)
                .difficulty(DifficultyLevel.BEGINNER)
                .addTag("control-flow")
                .addTag("loops")
                .build(),
                
            new StudyMaterial.Builder()
                .id("oop-001")
                .title("Classes and Objects")
                .description("Introduction to Object-Oriented Programming")
                .category(StudyCategory.OOP)
                .difficulty(DifficultyLevel.INTERMEDIATE)
                .addTag("oop")
                .addTag("classes")
                .build()
        };
    }
    
    private static void studyMaterial(StudySession session, ProgressTracker tracker, StudyMaterial material) {
        System.out.println("📚 Studying: " + material.getTitle());
        
        // Access the material
        session.accessMaterial(material.getId());
        
        // Simulate progressive learning
        for (int progress = 25; progress <= 100; progress += 25) {
            double progressPercent = progress / 100.0;
            tracker.updateProgress(material.getId(), progressPercent);
            session.recordActivity();
            
            System.out.println("   Progress: " + progress + "%");
            
            // Simulate study time
            try { Thread.sleep(500); } catch (InterruptedException e) { break; }
        }
        
        System.out.println("   ✅ Completed!\n");
    }
    
    private static void showResults(StudySession session, ProgressTracker tracker) {
        System.out.println("=== Study Session Results ===");
        
        SessionStatistics stats = session.getStatistics();
        System.out.println("📊 Session Duration: " + formatDuration(stats.getTotalDuration()));
        System.out.println("📈 Materials Studied: " + stats.getMaterialCount());
        System.out.println("🎯 Overall Progress: " + String.format("%.0f%%", tracker.getOverallProgress() * 100));
        
        System.out.println("\n🎉 Congratulations! You've completed the quick start tutorial!");
    }
    
    private static String formatDuration(Duration duration) {
        long seconds = duration.getSeconds();
        return String.format("%d:%02d", seconds / 60, seconds % 60);
    }
}
```

Run this example and you'll see:

```
=== JavaStudy Quick Start ===

📚 Studying: Variables and Data Types
   Progress: 25%
   Progress: 50%
   Progress: 75%
   Progress: 100%
   ✅ Completed!

📚 Studying: Control Flow
   Progress: 25%
   Progress: 50%
   Progress: 75%
   Progress: 100%
   ✅ Completed!

📚 Studying: Classes and Objects
   Progress: 25%
   Progress: 50%
   Progress: 75%
   Progress: 100%
   ✅ Completed!

=== Study Session Results ===
📊 Session Duration: 0:04
📈 Materials Studied: 3
🎯 Overall Progress: 100%

🎉 Congratulations! You've completed the quick start tutorial!
```

## Common Use Cases

### 1. Create a Learning Path

```java
// Define a structured learning path
List<StudyMaterial> javaFundamentalsPath = Arrays.asList(
    createMaterial("Variables", StudyCategory.FUNDAMENTALS, DifficultyLevel.BEGINNER),
    createMaterial("Methods", StudyCategory.FUNDAMENTALS, DifficultyLevel.BEGINNER),
    createMaterial("Classes", StudyCategory.OOP, DifficultyLevel.INTERMEDIATE),
    createMaterial("Inheritance", StudyCategory.OOP, DifficultyLevel.INTERMEDIATE),
    createMaterial("Collections", StudyCategory.COLLECTIONS, DifficultyLevel.ADVANCED)
);

// Track progress through the path
ProgressTracker pathTracker = new ProgressTracker("learner", new WeightedAverageStrategy());
for (StudyMaterial material : javaFundamentalsPath) {
    // Study and track progress
    pathTracker.updateProgress(material.getId(), 1.0); // Mark as complete
}
```

### 2. Add Progress Notifications

```java
// Create a progress tracker with observers
ProgressTracker tracker = new ProgressTracker("user", new WeightedAverageStrategy());

// Add a simple console logger
tracker.addObserver(new ProgressObserver() {
    @Override
    public void onProgressUpdated(String userId, String materialId, double oldProgress, double newProgress) {
        System.out.println("🔄 Progress updated: " + (newProgress * 100) + "%");
    }
    
    @Override
    public void onMaterialCompleted(String userId, String materialId) {
        System.out.println("🎉 Material completed: " + materialId);
    }
});

// Now updates will trigger notifications
tracker.updateProgress("material-001", 1.0); // Will print completion message
```

### 3. Session Management

```java
// Create a session manager for handling multiple users
public class SimpleSessionManager {
    private final Map<String, StudySession> activeSessions = new HashMap<>();
    
    public StudySession startSession(String userId) {
        StudySession session = SessionFactory.createSession(userId);
        activeSessions.put(userId, session);
        System.out.println("Started session for user: " + userId);
        return session;
    }
    
    public void endSession(String userId) {
        StudySession session = activeSessions.remove(userId);
        if (session != null) {
            session.complete();
            System.out.println("Ended session for user: " + userId);
        }
    }
    
    public StudySession getSession(String userId) {
        return activeSessions.get(userId);
    }
}
```

## Next Steps

Now that you have the basics working, explore these advanced features:

1. **📖 [API Documentation](./api/README.md)** - Build REST APIs for your study platform
2. **🔧 [Function Documentation](./functions/README.md)** - Use utility functions for common tasks
3. **🧩 [Component Documentation](./components/README.md)** - Deep dive into component architecture
4. **📚 [Examples](./examples/README.md)** - See comprehensive examples and patterns

## Getting Help

- 📚 **Documentation**: Browse the complete documentation in the `docs/` folder
- 💬 **Issues**: Report bugs or request features on GitHub
- 🤝 **Contributing**: See `CONTRIBUTING.md` for contribution guidelines

## Configuration

### Application Properties

Create an `application.properties` file:

```properties
# Database configuration
javastudy.database.url=jdbc:h2:mem:javastudy
javastudy.database.username=sa
javastudy.database.password=

# Session configuration
javastudy.session.max-inactivity-minutes=30
javastudy.session.auto-save-interval-minutes=5
javastudy.session.enable-time-tracking=true

# API configuration
javastudy.api.version=v1
javastudy.api.rate-limit-per-hour=1000
javastudy.api.enable-cors=true
```

### Spring Boot Integration

For Spring Boot applications, add this configuration:

```java
@SpringBootApplication
@EnableConfigurationProperties(JavaStudyConfig.class)
public class JavaStudyApp {
    public static void main(String[] args) {
        SpringApplication.run(JavaStudyApp.class, args);
    }
    
    @Bean
    public StudyMaterialService studyMaterialService() {
        return new StudyMaterialService();
    }
    
    @Bean
    public ProgressTracker progressTracker() {
        return new ProgressTracker("default-user", new WeightedAverageStrategy());
    }
}
```

That's it! You're now ready to build powerful Java learning applications with JavaStudy. Happy coding! 🚀