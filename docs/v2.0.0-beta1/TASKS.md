[<img src="https://about.mappls.com/images/mappls-b-logo.svg" height="60"/>](https://www.mapmyindia.com/api)

# Tasks

[← Back to Documentation](README.md)

---

## [Table of Contents]()

- [Get Task List](#get-task-list)
- [Task Check In](#task-check-in)
- [Task Check Out](#task-check-out)

---

## Get Task List
To get the Task List Info

```kotlin
WorkmateTaskManager.getInstance().getTaskList(object: IResponseListener<List<TaskInfo>> {
            override fun onSuccess(tasks: List<TaskInfo>) {
                // Success
            }

            override fun onError(errorCode: Int, errorMessage: String) {
                // Failure
            }

        })
```
> The locally cached task list is returned first (and, if `MapplsWorkmateConfig.allowAutoFetchTasks` is `true`, refreshed from the server in the background). If nothing is cached and `allowAutoFetchTasks` is `true`, the list is fetched from the server; if the device is also offline, `onError` is called with `INTERNET_NOT_AVAILABLE (1002)`. If nothing is cached and `allowAutoFetchTasks` is `false`, `onError` is called with `NO_SYNC_DATA_AVAILABLE (1011)`.
>
> Only tasks whose `syncStatus` is `RESOLVED` are returned from the local store.
#### TaskInfo parameter details
1. `id (Long)`
2. `name (String?)`
3. `status (Int?)`
4. `updationTime (Long?)`
5. `dueDate (Long?)`
6. `assigneeId (Long?)`
7. `clientId (Long?)`
8. `assigneeName (String?)`
9. `clientName (String?)`
10. `departmentName (String?)`
11. `creationDate (Long?)`

## Task Check In
```kotlin
val checkInRequest = ManageCheckInOutRequest.Builder()
                .clientId(clientId)
                .taskId(taskId)
                .build()
WorkmateTaskManager.getInstance().manageTaskCheckIn(checkInRequest, object : IResponseListener<CheckInOutInfo> {
        override fun onSuccess(response: CheckInOutInfo) {
            // Success
        }

        override fun onError(code: Int, message: String) {
            // Failure
        }
    })
```

## Task Check Out
```kotlin
val checkOutRequest = ManageCheckInOutRequest.Builder()
                .clientId(clientId)
                .taskId(taskId)
                .build()
WorkmateTaskManager.getInstance().manageTaskCheckOut(checkOutRequest, object : IResponseListener<CheckInOutInfo> {
        override fun onSuccess(response: CheckInOutInfo) {
            // Success
        }

        override fun onError(code: Int, message: String) {
            // Failure
        }
    })
```

#### ManageCheckInOutRequest parameter details
1. `clientId (String)`: Id of the client the task belongs to
2. `taskId (Int)`: Id of the task to check in / check out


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
