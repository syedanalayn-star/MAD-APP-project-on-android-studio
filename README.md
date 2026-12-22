# CampusMate — Android App with Common Screens

Assignment 2, 3 and 4 · Android Application Development (Java + XML)

CampusMate is a small student-portal app that implements the common screens found in most Android apps: splash, login, registration, password recovery, a dashboard of modules and a profile page. Authentication is simulated locally (no backend).

**Assignment 4** adds six new feature modules on top of the dashboard: offline storage (SharedPreferences + SQLite behind a ContentProvider) with cloud sync, a Retrofit web-service client tested in Postman, a WebView mini-browser with an embedded website, Google Maps, instant notifications with broadcasting, and Google ML Kit OCR (image-to-text). See the **Assignment 4 features** section below.

## Demo login

| Field | Value |
|---|---|
| Email | `student@campusmate.edu` |
| Username | `student` |
| Password | `Student@123` |

You can also register a new account and log in with it. Accounts are stored on the device with `SharedPreferences`.

## Screens and features

| Screen | Activity | What it does |
|---|---|---|
| Splash | `SplashActivity` | Shows the logo, app name and tagline for 2 seconds, then opens Login. |
| Login | `LoginActivity` | Email/username + password, Login button, links to Register and Forgot Password. Validates empty fields, email format and wrong credentials. |
| Register | `RegisterActivity` | Name, email, password, confirm password. Validates name, email format, duplicate email, password strength and matching passwords. Returns to Login with the email pre-filled. |
| Forgot Password | `ForgotPasswordActivity` | Accepts an email, checks it exists, shows a "sending" indicator and a dialog confirming a (simulated) recovery link. |
| Reset Password | `ResetPasswordActivity` | New password + confirm password with the same strength rules, and rejects reusing the old password. Saves it and returns to Login. |
| Dashboard | `DashboardActivity` | Greeting, today's date, semester banner and six module cards (Courses, Timetable, Attendance, Results, Notices, Profile) in a grid, each with an icon and text. |
| Profile | `ProfileActivity` | User's initials avatar, name, username, email and account type, a Dark theme switch, and Logout (with confirmation). |

Password rules: at least 8 characters, at least one letter and one number, no spaces.

## Navigation flow

```
Splash ──(2 s)──► Login ──(valid login)──► Dashboard ──► Profile ──(Logout)──► Login
                   │  ▲                       │
                   │  │                       └── module cards (Toast for demo modules)
                   │  └──(account created)── Register
                   │
                   └──► Forgot Password ──(link "sent")──► Reset Password ──(saved)──► Login
```

- Every move between screens uses an **explicit Intent** (`new Intent(this, TargetActivity.class)`).
- Data is passed with Intent extras (email to Dashboard/Profile/Reset, pre-filled email and messages back to Login).
- Register returns its result to Login with `registerForActivityResult`.
- Reset Password returns to Login with `FLAG_ACTIVITY_CLEAR_TOP`, so Forgot/Reset leave the back stack.
- Logout uses `FLAG_ACTIVITY_NEW_TASK | FLAG_ACTIVITY_CLEAR_TASK`, so Back cannot reopen the dashboard.

## How each technical requirement is met

| Requirement | Where |
|---|---|
| Default and alternative resources | `values/strings.xml` (all UI text), `values/colors.xml` + `values-night/colors.xml` (night-mode colours), `values/bools.xml` + `values-night/bools.xml` (status-bar icons), `values/integers.xml` + `values-land/integers.xml` (2 grid columns in portrait, 3 in landscape) |
| LinearLayout | Register, Forgot Password and Reset Password screens; form stacks and info rows |
| GridLayout | Dashboard module grid (`activity_dashboard.xml`) |
| ConstraintLayout | Splash, Login, Dashboard and Profile screens |
| Text / email / password controls | `TextInputEditText` with `textPersonName`, `textEmailAddress` and `textPassword` input types, password show/hide toggle |
| Button clicks and validation | All buttons use click listeners; field errors shown with `TextInputLayout.setError()`, shared rules in `ValidationUtils` |
| Explicit Intents | Every screen change (see flow above) |
| Consistent UI | One Material 3 theme, shared styles for inputs, buttons, cards and text, a shared back button layout (`view_back_button.xml`) |

## Project structure

```
app/src/main/
├── AndroidManifest.xml
├── java/com/campusmate/
│   ├── CampusMateApp.java          applies saved light/dark choice
│   ├── SplashActivity.java
│   ├── LoginActivity.java
│   ├── RegisterActivity.java
│   ├── ForgotPasswordActivity.java
│   ├── ResetPasswordActivity.java
│   ├── DashboardActivity.java
│   ├── ProfileActivity.java
│   ├── UserStore.java              simulated local accounts + session
│   └── ValidationUtils.java        shared validation rules
└── res/
    ├── layout/                     one XML layout per screen
    ├── drawable/                   vector icons and shapes
    ├── values/                     strings, colors, themes, dimens, integers, bools
    ├── values-night/               dark-mode colors and bools
    └── values-land/                landscape grid column count
```

## How to run

1. Open the `CampusMate` folder in Android Studio (Hedgehog or newer).
2. Let Gradle sync (Android Gradle Plugin 8.5.2, Gradle 8.7, compileSdk 34, minSdk 24).
3. Run on an emulator or phone and log in with the demo account.

To see the night-mode resources, turn on **Dark theme** in the Profile screen (or switch the device to dark mode). Rotate to landscape to see the 3-column grid.

## Assignment 4 features

Open the app, log in, and scroll the dashboard to the **Assignment 4 features** section. Each card opens one module.

| # | Feature | Screen / classes | What it demonstrates |
|---|---|---|---|
| 1 | Offline support | `NotesActivity`, `CampusDbHelper`, `CampusProvider`, `AppPrefs` | Notes saved in **SQLite** and reached through an **internal ContentProvider** (`content://com.campusmate.provider/notes`). **SharedPreferences** stores the last-sync time and settings. "Sync" pushes offline notes to the cloud REST API and marks them synced (offline-first). |
| 2 | Web services | `WebServiceActivity`, `ApiClient`, `ApiService`, `Post` | A **Retrofit** REST client: `GET /posts` lists data, `POST /posts` creates it. The same endpoints are tested in **Postman** (see the report). |
| 3 | Mini browser | `BrowserActivity` + `assets/campusmate_web/index.html` | A **WebView** browser with a URL bar and back/forward/reload/home. "Home" loads a website embedded inside the app — the basis for hybrid / progressive web apps. |
| 4 | Map integration | `MapActivity` | A **Google Map** centred on campus with a marker. Needs a Maps SDK key (below). |
| 5 | Instant alerts | `AlertsActivity`, `NotificationHelper`, `AlertReceiver` | One reusable `NotificationHelper.notify(...)` function drops an alert into the notification area. A **BroadcastReceiver** turns a broadcast intent into the same notification. |
| 6 | AI — OCR | `OcrActivity` | **Google ML Kit** on-device text recognition extracts text from a picked image (image → text). |

### REST endpoints (test these in Postman)

```
GET  https://jsonplaceholder.typicode.com/posts
POST https://jsonplaceholder.typicode.com/posts
     Body (JSON): { "userId": 1, "title": "CampusMate note", "body": "Created from the app" }
```

### Google Maps setup (feature 4)

1. In Google Cloud Console, enable **Maps SDK for Android** and create an API key.
2. Put the key in `app/src/main/res/values/strings.xml` → `google_maps_key`.
   Until then the Map screen opens but the tiles stay blank (expected).

### New dependencies (`app/build.gradle`)

Retrofit + Gson converter + OkHttp logging (web services), RecyclerView (lists),
Play Services Maps (map), ML Kit text-recognition (OCR).

## Notes

- Authentication and password recovery are simulated; no email is actually sent.
- Passwords are stored in plain text in `SharedPreferences` because this is a classroom simulation. A real app would use a backend and hashed passwords.
- The cloud-sync target (JSONPlaceholder) is a public mock API: it accepts the data and echoes an id back, which is enough to demonstrate syncing without standing up a server.
