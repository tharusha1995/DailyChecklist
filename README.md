# Daily Checklist — Android App

A clean Android app built with Kotlin for managing daily tasks. Tasks automatically reset every morning so you always start fresh.

---

## Features

- ✅ Add daily tasks quickly
- ✅ Check/uncheck tasks with a progress bar
- ✅ Delete individual tasks
- ✅ Clear all completed tasks at once
- ✅ Tasks **auto-reset each day** (completion status clears, tasks remain)
- ✅ Data persists locally (SharedPreferences + Gson)
- ✅ Material Design UI

---

## Project Structure

```
DailyChecklist/
├── app/src/main/
│   ├── java/com/example/dailychecklist/
│   │   ├── Task.kt              # Data model
│   │   ├── TaskRepository.kt    # Data layer + daily reset logic
│   │   ├── TaskViewModel.kt     # Business logic (MVVM)
│   │   ├── TaskAdapter.kt       # RecyclerView adapter
│   │   └── MainActivity.kt      # UI controller
│   └── res/
│       ├── layout/
│       │   ├── activity_main.xml   # Main screen layout
│       │   └── item_task.xml       # Task row layout
│       ├── values/
│       │   ├── colors.xml
│       │   ├── strings.xml
│       │   └── themes.xml
│       ├── drawable/
│       │   └── progress_drawable.xml
│       └── menu/
│           └── menu_main.xml
└── build.gradle, settings.gradle, etc.
```

---

## How to Run

### Prerequisites
- Android Studio (Hedgehog 2023.1.1 or newer)
- Android SDK 24+
- Kotlin plugin

### Steps

1. **Open in Android Studio**
   - File → Open → select the `DailyChecklist` folder

2. **Sync Gradle**
   - Android Studio will prompt you to sync. Click "Sync Now".

3. **Run the app**
   - Connect an Android device (USB debugging on) **or** start an emulator
   - Click the ▶ Run button (or Shift+F10)

---

## Extending the App

| Feature | How to add |
|---|---|
| Reminders/notifications | Add `AlarmManager` + `BroadcastReceiver` |
| Task categories | Add a `category: String` field to `Task.kt` and group in adapter |
| Dark mode | Already supported via `DayNight` theme — no extra work |
| Cloud sync | Replace `TaskRepository` with a Room DB + Firebase backend |
| Widget | Create an `AppWidgetProvider` reading from the same SharedPreferences |

---

## Architecture

**MVVM** (Model-View-ViewModel)

```
MainActivity (View)
    ↕ observes LiveData
TaskViewModel (ViewModel)
    ↕ reads/writes
TaskRepository (Model)
    ↕ persists to
SharedPreferences (Storage)
```
