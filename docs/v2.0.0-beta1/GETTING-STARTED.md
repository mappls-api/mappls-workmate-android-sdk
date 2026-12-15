[<img src="https://about.mappls.com/images/mappls-b-logo.svg" height="60"/>](https://www.mapmyindia.com/api)

# Workmate SDK - Getting Started Guide

[← Back to Documentation](README.md)

This guide provides step-by-step instructions for integrating the modular Workmate SDK into your Android application for production release.

---

## [Table of Contents]()

- [Repository Setup](#1-repository-setup)
- [Dependencies Setup](#2-dependencies-setup)
- [Mappls Account Credentials](#3-mappls-account-credentials)
- [SDK Initialization](#4-sdk-initialization)
- [Core Managers Overview](#5-core-managers-overview)

---

## 1. Repository Setup

Add the Mappls and Workmate Maven repositories to your project-level build file or `settings.gradle.kts` (depending on your Gradle version):

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven {
            url = uri("https://maven.mappls.com/repository/mappls/")
        }
        maven {
            url = uri("https://maven.mappls.com/repository/workmate/")
        }
    }
}
```

## 2. Dependencies Setup

In your app-level `build.gradle.kts` (or `build.gradle`), add the required published Workmate SDK modules and dependencies:

```kotlin
dependencies {
    // Workmate Dependency
    implementation("com.mappls.sdk:workmate-workmate:2.0.0~beta1")
}
```

## 3. Mappls Account Credentials

Before initializing Workmate, set your Atlas Client ID and Client Secret via `MapplsAccountManager`:

```kotlin
MapplsAccountManager.getInstance().setAtlasClientId("<Enter CLIENT_ID>")
MapplsAccountManager.getInstance().setAtlasClientSecret("<Enter CLIENT_SECRET>")
```

## 4. SDK Initialization

### Automatic Initialization
The SDK context is initialized automatically at app start-up by `WorkmateProvider` (a `ContentProvider` declared in the `workmate-core` manifest).

### Manual Initialization (Optional)
If the provider is disabled or you need to initialize manually before any other SDK call:

```kotlin
WorkmateCoreManager.getInstance().initWorkmateSDK(applicationContext)
```

### User Authentication / Initialization
Initialize the SDK for a specific user using their email:

```kotlin
WorkmateCoreManager.getInstance().initialize("user@example.com", object : IWorkmateAuthListener {
    override fun onSuccess() {
        // Initialization and user authentication successful
    }

    override fun onError(code: Int, message: String) {
        // Handle initialization error
    }
})
```

## 5. Core Managers Overview

The SDK is organized into modular managers accessed via `getInstance()`:

1. **`WorkmateCoreManager`**: SDK initialisation, user sign-in, configuration, workday start/end (`manageStartWorkDay`, `manageEndWorkDay`), user info, and pending workday data.
2. **`WorkmateClientManager`**: Client lists (`getClientList`), client check-in/check-out (`manageClientCheckIn`, `manageClientCheckOut`), and offline client management.
3. **`WorkmateTaskManager`**: Task lists (`getTaskList`), task check-in/check-out (`manageTaskCheckIn`, `manageTaskCheckOut`), and pending check-ins/outs.
4. **`WorkmateOfflineManager` & `WorkmateOfflineUtility`**: Offline database storage (Room) and spatial utility queries (`getNearbyClients`, `getNearbyTasks`, `searchClients`).

See [Initialisation.md](INITIALISATION.md), [Clients.md](CLIENTS.md), [Tasks.md](TASKS.md), and the integration documentation under `documents/integration/` for detailed method references.


For any queries and support, please contact:

[<img src="https://about.mappls.com/images/mappls-logo.svg" height="40"/>](https://about.mappls.com/api/)

Email us at [wmsupport@mapmyindia.com](mailto:wmsupport@mapmyindia.com)

Need support? [Contact us](https://about.mappls.com/contact/)

[<p align="center"><img src="https://www.mapmyindia.com/api/img/icons/stack-overflow.png"/>](https://stackoverflow.com/questions/tagged/mappls-api) [![](https://www.mapmyindia.com/api/img/icons/blog.png)](https://about.mappls.com/blog/) [![](https://www.mapmyindia.com/api/img/icons/gethub.png)](https://github.com/mappls-api)

<div align="center">© Copyright 2026 CE Info Systems Ltd. All Rights Reserved.</div>

<div align="center">
  <a href="https://about.mappls.com/api/terms-&-conditions">Terms & Conditions</a> |
  <a href="https://about.mappls.com/about/privacy-policy">Privacy Policy</a>
</div>