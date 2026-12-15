[<img src="https://about.mappls.com/images/mappls-b-logo.svg" height="60"/>](https://www.mapmyindia.com/api)

# Workmate SDK - Migration Guide

[← Back to Documentation](README.md)

This guide outlines the migration steps from the legacy monolithic `Workmate` class (previously in the `Workmatesdk` module / `mappls-workmate` artifact) to the new modular architecture (`workmate-core`, `workmate-apis`, `workmate-offline-utility`, and widget modules).

---

---

## [Table of Contents]()

- [Method Mapping Reference](#method-mapping-reference)
- [Step-by-Step Migration Example](#step-by-step-migration-example)
- [Summary of Benefits](#summary-of-benefits)

---

## Key Architectural Changes

1. **Removal of the Monolithic `Workmate` Facade**: 
   - Previously, all SDK capabilities were accessed via static methods on the `Workmate` class (e.g., `Workmate.initialize(...)`, `Workmate.getTaskList(...)`).
   - In the new architecture, functionality is separated into dedicated, modular manager singletons (`WorkmateCoreManager`, `WorkmateClientManager`, `WorkmateTaskManager`).
2. **Password-Based Initialization Removed**:
   - Password parameters have been completely removed from SDK initialization. Initialization is now handled via user email and `IWorkmateAuthListener`.
3. **Modular Dependency Structure**:
   - The SDK has been split into independent modules (`workmate-core`, `workmate-apis`, `workmate-offline-utility`) allowing finer control and cleaner separation of concerns.

---

## Method Mapping Reference

| Legacy `Workmate` Method | New Modular SDK Method | Module / Manager |
|---|---|---|
| `Workmate.initialize(context, email, password, listener)` | `WorkmateCoreManager.getInstance().initialize(email, listener)` | `workmate-core` (`WorkmateCoreManager`) |
| `Workmate.initialize(context, email, listener)` | `WorkmateCoreManager.getInstance().initialize(email, listener)` | `workmate-core` (`WorkmateCoreManager`) |
| `Workmate.manageWorkday(...)` | `WorkmateCoreManager.getInstance().manageStartWorkDay(...)` / `manageEndWorkDay(...)` | `workmate-core` (`WorkmateCoreManager`) |
| `Workmate.getTaskList(activity, ...)` | `WorkmateTaskManager.getInstance().getTaskList(...)` | `workmate-core` (`WorkmateTaskManager`) |
| `Workmate.getClientList(activity, ...)` | `WorkmateClientManager.getInstance().getClientList(...)` | `workmate-core` (`WorkmateClientManager`) |
| `Workmate.clientCheckIn(...)` | `WorkmateClientManager.getInstance().manageClientCheckIn(...)` | `workmate-core` (`WorkmateClientManager`) |
| `Workmate.clientCheckOut(...)` | `WorkmateClientManager.getInstance().manageClientCheckOut(...)` | `workmate-core` (`WorkmateClientManager`) |
| `Workmate.taskCheckIn(...)` | `WorkmateTaskManager.getInstance().manageTaskCheckIn(...)` | `workmate-core` (`WorkmateTaskManager`) |
| `Workmate.taskCheckOut(...)` | `WorkmateTaskManager.getInstance().manageTaskCheckOut(...)` | `workmate-core` (`WorkmateTaskManager`) |

---

## Step-by-Step Migration Example

### 1. Initialization

#### **Before (Legacy `Workmate.kt`)**
```kotlin
Workmate.initialize(
    context,
    "<CLIENT_ID>",
    "<CLIENT_SECRET>",
    "user@example.com",
    object : WMAuthListener {
        override fun onSuccess() {
            // Initialized
        }
        override fun onError(code: Int, message: String) {
            // Error
        }
    }
)
```

#### **After (Modular Architecture)**
```kotlin
// 1. Set credentials on MapplsAccountManager
MapplsAccountManager.getInstance().setAtlasClientId("<CLIENT_ID>")
MapplsAccountManager.getInstance().setAtlasClientSecret("<CLIENT_SECRET>")

// 2. Initialize SDK via WorkmateCoreManager (Context init is automatic via ContentProvider)
WorkmateCoreManager.getInstance().initialize("user@example.com", object : IWorkmateAuthListener {
    override fun onSuccess() {
        // Initialized
    }
    override fun onError(code: Int, message: String) {
        // Error
    }
})
```

---

### 2. Fetching Task List

#### **Before (Legacy `Workmate.kt`)**
```kotlin
Workmate.getTaskList(activity, userId, object : WMTaskListListener {
    override fun onSuccess(tasks: List<TaskInfo>?) {
        // Success
    }
    override fun onError(code: Int, message: String?) {
        // Error
    }
})
```

#### **After (Modular Architecture)**
```kotlin
WorkmateTaskManager.getInstance().getTaskList(object : IResponseListener<List<TaskInfo>> {
    override fun onSuccess(tasks: List<TaskInfo>) {
        // Success
    }
    override fun onError(code: Int, message: String) {
        // Error
    }
})
```

---

### 3. Client Check-In

#### **Before (Legacy `Workmate.kt`)**
```kotlin
Workmate.clientCheckIn(
    context,
    clientId,
    metaData,
    tag,
    object : WMClientCheckInOutListener {
        override fun onSuccess(response: CheckInOutInfo?) {}
        override fun onError(code: Int, message: String?) {}
    }
)
```

#### **After (Modular Architecture)**
```kotlin
val request = ManageCheckInOutRequest.Builder()
    .clientId(clientId)
    .build()

WorkmateClientManager.getInstance().manageClientCheckIn(request, object : IResponseListener<CheckInOutInfo> {
    override fun onSuccess(response: CheckInOutInfo) {
        // Success
    }
    override fun onError(code: Int, message: String) {
        // Error
    }
})
```

---

## Summary of Benefits
- **Clean Separation of Concerns**: Logic is divided into specialized modules (`workmate-core`, `workmate-apis`, `workmate-offline-utility`).
- **Improved Performance & Caching**: Robust Room database caching and offline synchronization via `workmate-offline-utility`.
- **Cleaner APIs**: Standardized `IResponseListener<T>` callbacks and builder patterns for requests.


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