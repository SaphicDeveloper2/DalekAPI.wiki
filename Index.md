# Getting Started with DalekAPI

This guide will walk you through setting up your development environment and integrating the DalekAPI into your Minecraft mod project.

## 1. Project Setup

Before you can use the DalekAPI, you need to add it as a dependency to your mod's development environment. The recommended way to do this is by using **CurseMaven**.

### Add the API as a Dependency

1.  **Find the Project Slug and File ID**:
    *   Go to the [Whoniverse API CurseForge page](https://www.curseforge.com/minecraft/mc-mods/whoniverse-api).
    *   The **Project Slug** is the part of the URL after `/mc-mods/`. For the DalekAPI, it's typically `whoniverse-api`.
    *   Click on the **Files** tab, then click on the specific version of the API you want to use.
    *   The **File ID** will be listed on that page (e.g., `4567890`).

2.  **Update `build.gradle`:** Open your `build.gradle` file and add the CurseForge maven repository and the DalekAPI as a dependency. Replace the placeholder values with the actual Project Slug and File ID you found on CurseForge.

    ```groovy
    // In your build.gradle file
    repositories {
        // ... other repositories

        // Add the CurseForge maven repository
        maven {
            url "https://www.cursemaven.com"
            content {
                includeGroup "curse.maven"
            }
        }
    }

    dependencies {
        // ... other dependencies

        // Add the Whoniverse API as a dependency
        // Replace the slug and file ID with the ones you found on CurseForge
        implementation fg.deobf("curse.maven:whoniverse-api-543210") // Example: "curse.maven:whoniverse-api-4567890"
    }
    ```

    **Important Note:** The project slug (`whoniverse-api`) and especially the file ID (e.g., `543210`) will change with every new version of the API. Always check the official CurseForge page for the correct and up-to-date dependency string.

3.  **Refresh Gradle:** After saving the `build.gradle` file, refresh your Gradle project in your Integrated Development Environment (IDE) to download the necessary dependencies.

