# TeamCity Project

This project is designed to demonstrate the integration of TeamCity with a Kotlin application. It includes a CI/CD pipeline configuration using TeamCity's Kotlin DSL.

## Project Structure

```
teamcity-project
├── .teamcity
│   ├── settings.kts       # TeamCity Kotlin DSL configuration
│   └── pom.xml            # Maven configuration file
├── src
│   └── main
│       └── kotlin
│           └── Config.kt  # Main configuration class
├── tests
│   └── main
│       └── kotlin
│           └── ConfigTest.kt # Unit tests for Config class
├── build.gradle.kts       # Gradle build script
└── README.md              # Project documentation
```

## Setup Instructions

1. **Clone the Repository**: 
   Clone this repository to your local machine using:
   ```
   git clone <repository-url>
   ```

2. **Build the Project**: 
   Navigate to the project directory and run the following command to build the project:
   ```
   ./gradlew build
   ```

3. **Run Tests**: 
   Execute the tests to ensure everything is functioning correctly:
   ```
   ./gradlew test
   ```

4. **TeamCity Configuration**: 
   The TeamCity configuration is defined in the `.teamcity/settings.kts` file. You can customize the build configurations and triggers as needed.

## Usage

After setting up the project, you can modify the `Config.kt` file to change the application's behavior. The unit tests in `ConfigTest.kt` can be updated to reflect any changes made to the configuration logic.

## Additional Information

For more details on TeamCity and its integration with Kotlin projects, refer to the [TeamCity Documentation](https://www.jetbrains.com/help/teamcity/).