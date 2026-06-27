# Mobile App Development Assignment

**Student:** Ali Asghar  
**Student ID:** SE-221050  
**Branch:** `feature/offline-cache-and-state-manangement`

## Overview

Flutter multi-screen mobile application developed for Mobile App Development coursework. The app uses separated UI, validation, services/controllers, and reusable models.

## Screenshots

- [Registration](screenshots/registration.svg)
- [Login](screenshots/login.svg)
- [Dashboard](screenshots/dashboard.svg)
- [Details / Courses](screenshots/details.svg)

## Tools and Packages Used

- JSONPlaceholder REST API
- `http` for API calls
- `shared_preferences` for local course cache and remembered login
- `connectivity_plus` for online/offline checks
- `provider` for state management

## Architecture

`UI -> State Management -> Repository -> API Service -> Local Database`

The API service only performs HTTP requests. The repository decides whether to use remote API data or cached local data. The provider manages loading, success, empty, and error states for the UI.

## Offline and State Management Approach

After a successful API fetch, courses are saved locally. When offline, cached courses are loaded from local storage. Update and delete actions use optimistic UI updates with rollback if an API request fails.

## UX Improvements

Pull-to-refresh, search/filter, empty state display, and loading/error states are included.


## Run

```bash
flutter pub get
flutter run
```
