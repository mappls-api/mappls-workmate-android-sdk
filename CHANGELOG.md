[<img src="https://about.mappls.com/images/mappls-b-logo.svg" height="60"/>](https://www.mapmyindia.com/api)


## 2.0.0-beta1 — 15 Dec, 2026

### Added
- **Modular SDK Architecture** — Refactored the SDK into independent, specialized modules, Core initialization, session management, workday lifecycle, client and task management singletons (`WorkmateCoreManager`, `WorkmateClientManager`, `WorkmateTaskManager`).
- **Offline Storage & Spatial Querying** — Local Room database integration supporting offline client/task access and geographic bounding box filtering (`getNearbyClients`, `getNearbyTasks`, `searchClients`).
---

# Workmate SDK — Changelog

## 1.4.0 — 19 Jun, 2026

### Updated
- Mandatory security update.

---

## 1.3.2 — 25 Mar, 2026

### Updated
- Updated AGP and Gradle version to support 16KB alignment for all architectures.

---

## 1.3.1 — 18 Mar, 2026

### Updated
- Updated Intouch SDK to support 16KB page size.

---

## 1.3.0 — 27 Feb, 2026

### Added
- **Task Check-In / Check-Out** — Previously the system supported only Client Check-In / Check-Out. Task-level check-in and check-out are now fully supported.
- **Separate Check-In and Check-Out functions** — A single combined function previously handled both operations. Dedicated `checkIn` and `checkOut` functions have been introduced for both tasks and clients.
- **New task-related functions:**
  - Get Task List
  - Get Assigned Tasks
- **New client-related function:**
  - Get Client List
- **Improved error handling** — All errors are now returned as structured error objects containing:
  - Error Code
  - Error Message
- **Automatic route optimization** — User-assigned plans linked to locations are now automatically arranged using an optimized route to improve field efficiency.

---

For any queries and support, please contact:

[<img src="https://about.mappls.com/images/mappls-logo.svg" height="40"/>](https://about.mappls.com/api/)

Email us at [wmsupport@mapmyindia.com](mailto:wmsupport@mapmyindia.com)

Need support? [Contact us](https://about.mappls.com/contact/)

<div align="center">© Copyright 2026 CE Info Systems Ltd. All Rights Reserved.</div>

<div align="center">
  <a href="https://about.mappls.com/api/terms-&-conditions">Terms & Conditions</a> |
  <a href="https://about.mappls.com/about/privacy-policy">Privacy Policy</a>
</div>
