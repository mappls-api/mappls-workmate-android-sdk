[<img src="https://about.mappls.com/images/mappls-b-logo.svg" height="60"/>](https://www.mapmyindia.com/api)

# Clients

[← Back to Documentation](README.md)

---

## [Table of Contents]()

- [Get Client List](#get-client-list)
- [Client Check In](#client-check-in)
- [Client Check Out](#client-check-out)
- [Get Pending Check In Out](#get-pending-check-in-out)

---

## Get Client List
To get the Client List Info
```kotlin
WorkmateClientManager.getInstance().getClientList(object: IResponseListener<List<ClientInfo>> {
            override fun onSuccess(clientList: List<ClientInfo>) {
                //Success
            }
            override fun onError(code: Int, message: String) {
                //Failure
            }
        })
```

> The locally cached client list is returned first (and, if `MapplsWorkmateConfig.allowAutoFetchClients` is `true`, refreshed from the server in the background). If nothing is cached and `allowAutoFetchClients` is `true`, the list is fetched from the server; if the device is also offline, `onError` is called with `INTERNET_NOT_AVAILABLE (1002)`. If nothing is cached and `allowAutoFetchClients` is `false`, `onError` is called with `NO_SYNC_DATA_AVAILABLE (1011)`. A `204` from the server means nothing changed since the last incremental sync and is reported as success with the cached list.
>
> The list contains every locally stored client, including clients saved by id only that are not yet resolved (`syncStatus = false`, other fields empty/zero).
#### ClientInfo parameter details
1. `clientId (Long)`
2. `name (String)`
3. `latitude (Double)`
4. `longitude (Double)`
5. `address (String)`
6. `userId (Long)`
7. `emailId (String)`
8. `creationTime (Long)`
9. `status (Int)`: client status as returned by the server; `0` when unknown or not yet resolved
10. `syncStatus (Boolean)`: `true` when the client details are synced (resolved); `false` for a client saved by id that is still unresolved or failed to resolve

## Client Check In
```kotlin
val checkInRequest = ManageCheckInOutRequest.Builder()
                .clientId(clientId)
                .build()
WorkmateClientManager.getInstance().manageClientCheckIn(checkInRequest, object : IResponseListener<CheckInOutInfo> {
        override fun onSuccess(response: CheckInOutInfo) {
            // Success
        }

        override fun onError(code: Int, message: String) {
            // Failure
        }
    })
```

## Client Check Out
```kotlin
val checkOutRequest = ManageCheckInOutRequest.Builder()
                .clientId(clientId)
                .build()
WorkmateClientManager.getInstance().manageClientCheckOut(checkOutRequest, object : IResponseListener<CheckInOutInfo> {
        override fun onSuccess(response: CheckInOutInfo) {
            // Success
        }

        override fun onError(code: Int, message: String) {
            // Failure
        }

    })
```
#### ManageCheckInOutRequest parameter details
1. `clientId (String)`: Id of the client to check in / check out

#### CheckInOutInfo parameter details
1. `id (String?)`: Check-in/out id
2. `inTimestamp (Long)`: Check-in time (epoch)


## Get Pending Check In Out
To get the pending check-in/out info from the server (requires internet; otherwise `onError` is called with `INTERNET_NOT_AVAILABLE (1002)`). If the server returns a non-200 response, `onError` is called with that HTTP code and `"No pending check-out found"`; a network failure is reported with code `-1`.
```kotlin
WorkmateTaskManager.getInstance().getPendingCheckInOut(object : IResponseListener<List<CheckInOutInfo>> {
        override fun onSuccess(response: List<CheckInOutInfo>) {
            // Success
        }

        override fun onError(code: Int, message: String) {
            // Failure
        }
    })
```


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