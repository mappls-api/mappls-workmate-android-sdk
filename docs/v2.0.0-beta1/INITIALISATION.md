[<img src="https://about.mappls.com/images/mappls-b-logo.svg" height="60"/>](https://www.mapmyindia.com/api)

# Workmate SDK - Android

[← Back to Documentation](README.md)

---

## [Table of Contents]()

- [Initialisation](#initialisation)
- [Get User Info](#get-user-info)

---

## Initialisation

This function is used to initialise the Workmate SDK:

- To set the clientId & Client Secret
```kotlin
MapplsAccountManager.getInstance().setAtlasClientId("<Enter CLIENT_ID>")
MapplsAccountManager.getInstance().setAtlasClientSecret("<Enter CLIENT_SECRET>")
```

- The SDK context is set up automatically at app start-up by `WorkmateProvider` (a `ContentProvider` that calls `initWorkmateSDK(context)`), so you do not normally need to call it yourself. If the provider is disabled, call it manually before any other method:
```kotlin
WorkmateCoreManager.getInstance().initWorkmateSDK(applicationContext)
```
- To initialise the Workmate SDK:
```kotlin
WorkmateCoreManager.getInstance().initialize(email, object:
            IWorkmateAuthListener {
            override fun onSuccess() {
                // Initialisation Success
            }

            override fun onError(code: Int, message: String) {
                //Initialisation failure
            }

        })
```

- To validate if th Workmate SDK is already initialised:
```kotlin
val isInitialised = WorkmateCoreManager.getInstance().isInitialised()
```

## Get User Info
To get the User info this only work if the SDK is already initialised:
```kotlin
val userInfo = WorkmateCoreManager.getInstance().getUserInfo()
```
#### UserInfo parameter details:
1. `emailId (String?)`: EmailId of the user
2. `userName (String?)`: User Name
3. `mobile (String?)`: Mobile number of the User
4. `id (Long?)`: UserId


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