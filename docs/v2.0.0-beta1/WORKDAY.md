[<img src="https://about.mappls.com/images/mappls-b-logo.svg" height="60"/>](https://www.mapmyindia.com/api)

# Manage the Workday

[← Back to Documentation](README.md)

---

## [Table of Contents]()

- [Start Work Day](#for-start-work-day)
- [End Work Day](#for-end-work-day)
- [Check Whether Workday Is Started](#to-get-workday-is-started-or-not)
- [Get Pending Workday](#get-pending-workday)

---

## For Start Work day
This function is used to mark attendance or start the Workday. The record is saved locally first and uploaded by the background sync, so it succeeds without a network connection.
```kotlin
WorkmateCoreManager.getInstance().manageStartWorkDay(object : IResponseListener<AttendanceInfo> {
                override fun onSuccess(attendanceInfo: AttendanceInfo) {
                    //Success
                }

                override fun onError(code: Int, message: String) {
                    //Failure
                }
            })
```
To pass remarks or an odometer reading, use the overload that takes a `ManageWorkdayRequest` (the same overload exists for `manageEndWorkDay`)
```kotlin
val startWorkdayRequest = ManageWorkdayRequest.Builder()
                .remarks("remarks")
                .odometer("odometer reading")
                .build()
WorkmateCoreManager.getInstance().manageStartWorkDay(startWorkdayRequest, object : IResponseListener<AttendanceInfo> {
                override fun onSuccess(attendanceInfo: AttendanceInfo) {
                    //Success
                }

                override fun onError(code: Int, message: String) {
                    //Failure
                }
            })
```
#### ManageWorkdayRequest parameter details
1. `remarks (String)`: Default: empty
2. `odometer (String?)`: Default: `null`

> If `MapplsWorkmateConfig.manageParallelStartWorkday` is `true` (default), starting a Workday while one is already active is rejected with code `400` and `"Workday already started"`.

#### AttendanceInfo parameter details
1. `attendanceId (String?)`
2. `inTimestamp (Long)`
3. `outTimestamp (Long)`
4. `isSyncWithServer (Boolean)`: `false` if the Workday is not yet synced with the server

## For End Work day
This function is used to end attendance or end the Workday. It ends the latest started Workday; if none is started, `onError` is called with code `400` and `"No workday started"`.
```kotlin
WorkmateCoreManager.getInstance().manageEndWorkDay(object : IResponseListener<AttendanceInfo> {
                override fun onSuccess(attendanceInfo: AttendanceInfo) {
                    //Success
                }

                override fun onError(code: Int, message: String) {
                    // Failure
                }
            })
```

## To Get Workday is Started or Not
This function is used to validate if the Workday is Started or not
```kotlin
WorkmateCoreManager.getInstance().isWorkdayStarted(object: IGetWorkdayStartedInfo {
            override fun isWorkdayStarted(attendanceInfo: AttendanceInfo?) {
                //If null no Workday is started otherwise get the info of Started Workday
            }
        })
```

## Get Pending Workday
To get the Information of pending workdays. When online the pending workdays are fetched from the server; when offline the locally started workdays are returned, or `onError` with `INTERNET_NOT_AVAILABLE (1002)` if there are none.
```kotlin
WorkmateCoreManager.getInstance().getPendingWorkday(object : IResponseListener<List<AttendanceInfo>> {
                override fun onSuccess(attendanceInfoList: List<AttendanceInfo>) {
                    //Success
                }

                override fun onError(code: Int, message: String) {
                    //Failure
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