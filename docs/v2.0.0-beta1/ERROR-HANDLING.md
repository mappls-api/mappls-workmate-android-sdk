[<img src="https://about.mappls.com/images/mappls-b-logo.svg" height="60"/>](https://www.mapmyindia.com/api)

# Error Code

[← Back to Documentation](README.md)

1. MISSING_CLIENT_ID (1, "Missing client id")
2. MISSING_CLIENT_SECRET (2, "Missing client secret")
3. MISSING_EMAIL (3, "Missing email")
4. MISSING_USER_INFO (4, "User not found")
5. INTOUCH_NOT_INITIALISED (5, "Intouch not initialised")
6. PERMISSION_GRANTED_ERROR (6, "Location Permission not provided")
7. WORKMATE_SDK_NOT_INITIALISED (7, "Workmate SDK not initialised call initWorkmateSDK first")
8. WORKMATE_SDK_NOT_INITIALISED_WITH_CONFIG (1000, "Workmate not initialised call initialize first")
9. LOCATION_NOT_AVAILABLE (1001, "Location not available")
10. INTERNET_NOT_AVAILABLE (1002, "Internet not available")
11. WORKDAY_NOT_STARTED (1003, "Workday not started")
12. ALREADY_CHECK_IN (1004, "You are already checked in")
13. CLIENT_ON_HOLD_CHECKIN (1005, "Client is on hold cannot check-in")
14. CLIENT_RESUME_CHECKIN (1006, "Client is resumed cannot check-in")
15. CLIENT_NOT_CHECKIN (1007, "Client is not check-in")
16. TASK_ON_HOLD_CHECKIN (1008, "Task is on hold cannot check-in")
17. TASK_RESUME_CHECKIN (1009, "Task is resumed cannot check-in")
18. TASK_NOT_CHECKIN (1010, "Task is not check-in")
19. NO_SYNC_DATA_AVAILABLE (1011, "No sync data available")
20. OFFLINE_LIMIT_EXCEED (1012, "Offline Limit Exceed")

> `OFFLINE_LIMIT_EXCEED` is reported with a suffix on the message: `insertOfflineClientIds` sends `"Offline Limit Exceed, set upto <n> Clients"` and `insertOfflineTaskIds` sends `"Offline Limit Exceed, set upto <n> Tasks"`, where `<n>` is the remaining offline capacity.

> Some errors are not part of this enum: starting a workday that is already active, and ending a workday when none is active, call `onError` with code `400` (`"Workday already started"` / `"No workday started"`). Network and server failures from list/pending calls are reported with code `-1` or the HTTP status code. The deletion calls (`deleteClientByIds`, `deleteTaskByIds`) report an exception with code `-1`.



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