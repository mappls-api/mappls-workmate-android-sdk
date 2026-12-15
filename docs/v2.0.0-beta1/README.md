[<img src="https://about.mappls.com/images/mappls-b-logo.svg" height="60"/>](https://www.mapmyindia.com/api)

# Workmate SDK v2.0.0-beta1 — Android

**Field-Force Management SDK for Android Applications**

Workmate SDK is a comprehensive field-force management platform built on Mappls infrastructure. It enables organisations to track, coordinate, and manage distributed field workforces — covering attendance, movement tracking, client visits, task management, offline synchronization, and route optimization.

Version **v2.0.0-beta** introduces a complete modular refactor of the SDK, decomposing the monolithic `Workmate` class into specialized manager singletons, introducing automatic context initialization via `ContentProvider`, enhancing offline Room caching and spatial queries, standardizing callback listeners, and removing legacy password-based authentication.

---

## 🚀 What's New & Latest Features in v2.0.0-beta

### 1. Modular Architecture
The SDK has been restructured into lightweight, independent modules allowing fine-grained dependency management:
- **`workmate-core`**: Core lifecycle, configuration, user authentication, and workday management.

### 2. Dedicated Manager Singletons
Functionality is cleanly separated into specialized manager singletons accessed via `.getInstance()`:
- **`WorkmateCoreManager`**: Manages SDK initialization, user authentication, configuration settings, workday state (`manageStartWorkDay`, `manageEndWorkDay`), user profile info (`getUserInfo`), and pending workday queries.
- **`WorkmateClientManager`**: Handles client directory listing (`getClientList`), client check-in (`manageClientCheckIn`), client check-out (`manageClientCheckOut`), and pending check-ins.
- **`WorkmateTaskManager`**: Manages task directory listing (`getTaskList`), task check-in (`manageTaskCheckIn`), task check-out (`manageTaskCheckOut`), and pending task check-ins.
- **`WorkmateOfflineManager` & `WorkmateOfflineUtility`**: Provides local Room database storage, offline record limit management, and spatial utility queries (`getNearbyClients`, `getNearbyTasks`, `searchClients`).

### 3. Automatic SDK Context Initialization
- The SDK context is initialized automatically at application startup using `WorkmateProvider` (a manifest-declared `ContentProvider` in `workmate-core`).
- Eliminates manual context passing for every API call. Manual initialization via `WorkmateCoreManager.getInstance().initWorkmateSDK(context)` is only required if the content provider is explicitly disabled.

### 4. Modernized Authentication (Password-Less)
- Credentials (`Atlas Client ID` & `Atlas Client Secret`) are configured globally using `MapplsAccountManager`.
- User initialization requires only the user's email address via `WorkmateCoreManager.getInstance().initialize(email, listener)`. Password parameters have been completely removed.

### 5. Dedicated Check-In & Check-Out Operations with Builder Requests
- Replaced monolithic check-in/out calls with explicit `manageClientCheckIn`, `manageClientCheckOut`, `manageTaskCheckIn`, and `manageTaskCheckOut` methods.
- Standardized request payload generation using `ManageCheckInOutRequest.Builder()`.
- Standardized workday initialization using `ManageWorkdayRequest.Builder()` supporting optional parameters such as `remarks` and `odometer` readings.

### 6. Robust Offline Caching & Incremental Sync
- **Local Room Database**: Clients, tasks, and attendance entries are cached locally for seamless offline operation.
- **Background Sync**: Attendance and check-in records created offline are stored locally and automatically uploaded when network connectivity is restored.
- **Incremental List Sync**: Supports HTTP 204 responses for unchanged cached client/task lists, reducing data overhead.
- **Spatial Utility Queries**: Search nearby clients or tasks offline using localized spatial queries.

### 7. Standardized Error Handling
- Callback listeners utilize standard `IResponseListener<T>` interfaces returning structured error codes (e.g., `WORKDAY_NOT_STARTED`, `INTERNET_NOT_AVAILABLE`, `OFFLINE_LIMIT_EXCEED`).

---

## [Table of Contents]()

### Setup
- [Getting Started & Installation](GETTING-STARTED.md)
- [Repository Setup](GETTING-STARTED.md#1-repository-setup)
- [Dependencies Setup](GETTING-STARTED.md#2-dependencies-setup)
- [Mappls Account Credentials](GETTING-STARTED.md#3-mappls-account-credentials)
- [SDK Initialization](GETTING-STARTED.md#4-sdk-initialization)
- [Core Managers Overview](GETTING-STARTED.md#5-core-managers-overview)

### Users & Authentication
- [Initialisation](INITIALISATION.md#initialisation)
- [Get User Info](INITIALISATION.md#get-user-info)

### Attendance & Workday
- [Start Work Day](WORKDAY.md#for-start-work-day)
- [End Work Day](WORKDAY.md#for-end-work-day)
- [Check Whether Workday Is Started](WORKDAY.md#to-get-workday-is-started-or-not)
- [Get Pending Workday](WORKDAY.md#get-pending-workday)

### Clients
- [Get Client List](CLIENTS.md#get-client-list)
- [Client Check In](CLIENTS.md#client-check-in)
- [Client Check Out](CLIENTS.md#client-check-out)
- [Get Pending Check In Out](CLIENTS.md#get-pending-check-in-out)

### Tasks
- [Get Task List](TASKS.md#get-task-list)
- [Task Check In](TASKS.md#task-check-in)
- [Task Check Out](TASKS.md#task-check-out)

### Error Handling
- [Error Codes](<Error Handling.md#error-code>)

### Migration
- [Migration Guide (v1.x to v2.0.0-beta)](MIGRATION-GUIDE.md)
- [Key Architectural Changes](MIGRATION-GUIDE.md#key-architectural-changes)
- [Method Mapping Reference](MIGRATION-GUIDE.md#method-mapping-reference)
- [Step-by-Step Migration Example](MIGRATION-GUIDE.md#step-by-step-migration-example)
- [Summary of Benefits](MIGRATION-GUIDE.md#summary-of-benefits)

---

## 💻 Quick Code Examples

### 1. Account Credentials & SDK Initialization
```kotlin
// 1. Set global Mappls Atlas credentials
MapplsAccountManager.getInstance().setAtlasClientId("<Enter CLIENT_ID>")
MapplsAccountManager.getInstance().setAtlasClientSecret("<Enter CLIENT_SECRET>")

// 2. Initialize Workmate user session with user email
WorkmateCoreManager.getInstance().initialize("user@example.com", object : IWorkmateAuthListener {
    override fun onSuccess() {
        // User session initialized successfully
    }

    override fun onError(code: Int, message: String) {
        // Handle initialization failure
    }
})
```

### 2. Workday Management (Start & End Workday)
```kotlin
// Start Workday with optional remarks and odometer reading
val startRequest = ManageWorkdayRequest.Builder()
    .remarks("Starting morning shift")
    .odometer("45230")
    .build()

WorkmateCoreManager.getInstance().manageStartWorkDay(startRequest, object : IResponseListener<AttendanceInfo> {
    override fun onSuccess(attendanceInfo: AttendanceInfo) {
        // Workday started successfully
    }

    override fun onError(code: Int, message: String) {
        // Handle error (e.g., 400 "Workday already started")
    }
})

// End Workday
WorkmateCoreManager.getInstance().manageEndWorkDay(object : IResponseListener<AttendanceInfo> {
    override fun onSuccess(attendanceInfo: AttendanceInfo) {
        // Workday ended successfully
    }

    override fun onError(code: Int, message: String) {
        // Handle error (e.g., 400 "No workday started")
    }
})
```

### 3. Client Check-In & Check-Out
```kotlin
// Client Check-In
val clientCheckInRequest = ManageCheckInOutRequest.Builder()
    .clientId(clientId)
    .build()

WorkmateClientManager.getInstance().manageClientCheckIn(clientCheckInRequest, object : IResponseListener<CheckInOutInfo> {
    override fun onSuccess(response: CheckInOutInfo) {
        // Client checked in successfully
    }

    override fun onError(code: Int, message: String) {
        // Handle error
    }
})

// Client Check-Out
val clientCheckOutRequest = ManageCheckInOutRequest.Builder()
    .clientId(clientId)
    .build()

WorkmateClientManager.getInstance().manageClientCheckOut(clientCheckOutRequest, object : IResponseListener<CheckInOutInfo> {
    override fun onSuccess(response: CheckInOutInfo) {
        // Client checked out successfully
    }

    override fun onError(code: Int, message: String) {
        // Handle error
    }
})
```

### 4. Task Check-In & Check-Out
```kotlin
// Task Check-In
val taskCheckInRequest = ManageCheckInOutRequest.Builder()
    .clientId(clientId)
    .taskId(taskId)
    .build()

WorkmateTaskManager.getInstance().manageTaskCheckIn(taskCheckInRequest, object : IResponseListener<CheckInOutInfo> {
    override fun onSuccess(response: CheckInOutInfo) {
        // Task checked in successfully
    }

    override fun onError(code: Int, message: String) {
        // Handle error
    }
})

// Task Check-Out
val taskCheckOutRequest = ManageCheckInOutRequest.Builder()
    .clientId(clientId)
    .taskId(taskId)
    .build()

WorkmateTaskManager.getInstance().manageTaskCheckOut(taskCheckOutRequest, object : IResponseListener<CheckInOutInfo> {
    override fun onSuccess(response: CheckInOutInfo) {
        // Task checked out successfully
    }

    override fun onError(code: Int, message: String) {
        // Handle error
    }
})
```

---

## 🔄 Migration Cheat-Sheet (Legacy vs v2.0.0-beta)

| Feature | Legacy `Workmate` Method | New Modular v2.0.0-beta Manager API |
|---|---|---|
| Credentials | `Workmate.initialize(context, id, secret, ...)` | `MapplsAccountManager.getInstance().setAtlasClientId(...)` |
| User Init | `Workmate.initialize(..., email, password, ...)` | `WorkmateCoreManager.getInstance().initialize(email, listener)` |
| Start Workday | `Workmate.manageWorkday(...)` | `WorkmateCoreManager.getInstance().manageStartWorkDay(...)` |
| End Workday | `Workmate.manageWorkday(...)` | `WorkmateCoreManager.getInstance().manageEndWorkDay(...)` |
| Client List | `Workmate.getClientList(activity, ...)` | `WorkmateClientManager.getInstance().getClientList(listener)` |
| Task List | `Workmate.getTaskList(activity, ...)` | `WorkmateTaskManager.getInstance().getTaskList(listener)` |
| Client Check-In | `Workmate.clientCheckIn(...)` | `WorkmateClientManager.getInstance().manageClientCheckIn(request, listener)` |
| Client Check-Out | `Workmate.clientCheckOut(...)` | `WorkmateClientManager.getInstance().manageClientCheckOut(request, listener)` |
| Task Check-In | `Workmate.taskCheckIn(...)` | `WorkmateTaskManager.getInstance().manageTaskCheckIn(request, listener)` |
| Task Check-Out | `Workmate.taskCheckOut(...)` | `WorkmateTaskManager.getInstance().manageTaskCheckOut(request, listener)` |

---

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
