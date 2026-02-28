<div align="center">

```
 ██████╗██████╗  █████╗ ███████╗████████╗
██╔════╝██╔══██╗██╔══██╗██╔════╝╚══██╔══╝
██║     ██████╔╝███████║█████╗     ██║
██║     ██╔══██╗██╔══██║██╔══╝     ██║
╚██████╗██║  ██║██║  ██║██║        ██║
 ╚═════╝╚═╝  ╚═╝╚═╝  ╚═╝╚═╝        ╚═╝
```

### **C**lean **R**epository **A**rchitecture for **F**lutter **T**eams

*A backend-agnostic, feature-first Flutter project template.*
*Works with REST, Firebase, Supabase, GraphQL, local-only — or any combination.*

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter)
![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?logo=dart)
![BLoC](https://img.shields.io/badge/State-BLoC%20%2F%20Cubit-purple)
![License](https://img.shields.io/badge/License-MIT-green)

</div>

---

## What is CRAFT?

**CRAFT** is an opinionated Flutter project structure built around three rules:

1. **Features are self-contained.** Everything a feature needs lives inside its own folder.
2. **Layers never reach across boundaries.** UI → BLoC → Repository → DataSource. No skipping.
3. **The backend is a detail.** Swap REST for Firebase for Supabase for Hive without touching your BLoC.

It combines **feature-first organisation** with the **repository pattern** and **BLoC state management** — giving you predictable data flow, isolated testability, and a structure any developer can navigate in seconds.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                    │
│          Pages  ·  Widgets  ·  BLoC / Cubit             │
└───────────────────────┬─────────────────────────────────┘
                        │  depends on (abstract contracts only)
┌───────────────────────▼─────────────────────────────────┐
│                      DATA LAYER                          │
│         Repositories  ·  Models  ·  Exceptions          │
└───────────┬───────────────────────────┬─────────────────┘
            │                           │
┌───────────▼──────────┐   ┌────────────▼────────────────┐
│   REMOTE SOURCES     │   │      LOCAL SOURCES           │
│  REST · Firebase     │   │  Hive · SQLite · Prefs       │
│  Supabase · GraphQL  │   │  Secure Storage · Files      │
└──────────────────────┘   └─────────────────────────────┘
```

**Unidirectional data flow:**
```
User taps button
  → Widget dispatches Event to BLoC
    → BLoC calls Repository method
      → Repository orchestrates DataSource(s)
        → DataSource hits network / disk
      → Repository maps raw data → typed model, catches exceptions
    → BLoC emits new State
  → Widget rebuilds
```

---

## Folder Structure

```
lib/
│
├── core/                            # App-wide infrastructure (no business logic)
│   ├── assets/
│   │   ├── png_assets.dart          # Static const paths for PNG assets
│   │   └── svg_assets.dart          # Static const paths for SVG assets
│   │
│   ├── config/
│   │   ├── app_config.dart          # Environment config (baseUrl, apiKey, flavors)
│   │   ├── remote_config.dart       # Remote feature flags (optional)
│   │   └── db_config.dart           # Local DB names, box names, table names
│   │
│   ├── constants/
│   │   ├── api_endpoints.dart       # All API paths in one place
│   │   ├── db_keys.dart             # Hive box names, SharedPrefs keys, SQL tables
│   │   └── asset_keys.dart          # Named keys mapping to asset paths
│   │
│   ├── di/
│   │   └── dependency_injection.dart  # GetIt service locator setup
│   │
│   ├── router/
│   │   └── router.dart              # GoRouter config + AppRoutes constants
│   │
│   ├── services/
│   │   ├── local_storage_service.dart   # Hive / SharedPrefs wrapper
│   │   ├── secure_storage_service.dart  # flutter_secure_storage wrapper
│   │   ├── permission_service.dart      # Camera, gallery, location, notifications
│   │   ├── connectivity_service.dart    # Online / offline detection
│   │   └── system_service.dart          # Orientation, status bar, wakelock
│   │
│   └── theme/
│       ├── app_theme.dart           # ThemeData light + dark
│       ├── app_colors.dart          # Color palette constants
│       └── app_text_styles.dart     # TextStyle constants
│
├── data/                            # Everything that touches external systems
│   ├── exception/
│   │   └── app_exception.dart       # Typed exception: code + message + original
│   │
│   ├── models/                      # Plain Dart models (fromJson / toJson / fromMap)
│   │   ├── user_model.dart
│   │   ├── order_model.dart
│   │   ├── product_model.dart
│   │   └── message_model.dart
│   │
│   ├── repositories/
│   │   ├── auth_repo.dart           # Concrete: _guard(), maps exceptions
│   │   ├── auth_repo_base.dart      # Abstract contract — BLoCs see only this
│   │   ├── data_repo.dart           # Concrete: main app data
│   │   └── data_repo_base.dart      # Abstract contract
│   │
│   └── sources/
│       ├── remote/                  # Network / cloud (swap without touching BLoC)
│       │   ├── remote_data_source.dart       # Concrete: REST / Firebase / Supabase
│       │   ├── remote_data_source_base.dart  # Abstract contract
│       │   ├── auth_remote_source.dart       # Auth-specific remote ops
│       │   └── auth_remote_source_base.dart
│       │
│       └── local/                   # On-device storage
│           ├── local_data_source.dart        # Concrete: Hive / SQLite / Prefs
│           ├── local_data_source_base.dart   # Abstract contract
│           └── auth_local_source.dart        # Tokens, session cache
│
├── presentation/
│   ├── features/                    # One folder per feature — fully self-contained
│   │   │
│   │   ├── authentication/          # ── FEATURE: Auth ──────────────────────────
│   │   │   ├── bloc/
│   │   │   │   ├── auth_bloc.dart   # Use BLoC when events are complex / async
│   │   │   │   ├── auth_event.dart
│   │   │   │   └── auth_state.dart
│   │   │   ├── signin/
│   │   │   │   ├── ui/
│   │   │   │   │   └── signin_page.dart
│   │   │   │   └── widgets/
│   │   │   │       └── signin_form.dart
│   │   │   ├── signup/
│   │   │   │   ├── ui/
│   │   │   │   │   └── signup_page.dart
│   │   │   │   └── widgets/
│   │   │   │       ├── signup_form.dart
│   │   │   │       └── avatar_picker.dart
│   │   │   └── forgot_password/
│   │   │       ├── ui/
│   │   │       │   └── forgot_password_page.dart
│   │   │       └── widgets/
│   │   │           ├── reset_form_view.dart
│   │   │           └── reset_sent_view.dart
│   │   │
│   │   ├── home/                    # ── FEATURE: Home ──────────────────────────
│   │   │   ├── bloc/
│   │   │   │   ├── home_bloc.dart
│   │   │   │   ├── home_event.dart
│   │   │   │   └── home_state.dart
│   │   │   ├── ui/
│   │   │   │   └── home_page.dart
│   │   │   └── widgets/
│   │   │       ├── home_header.dart
│   │   │       ├── featured_card.dart
│   │   │       └── section_header.dart
│   │   │
│   │   ├── profile/                 # ── FEATURE: Profile ───────────────────────
│   │   │   ├── cubit/               # Use Cubit when state is simple / no events
│   │   │   │   ├── profile_cubit.dart
│   │   │   │   └── profile_state.dart
│   │   │   ├── ui/
│   │   │   │   └── profile_page.dart
│   │   │   └── widgets/
│   │   │       └── profile_header.dart
│   │   │
│   │   ├── detail/                  # ── FEATURE: Detail / Item view ─────────────
│   │   │   ├── ui/
│   │   │   │   └── detail_page.dart
│   │   │   └── widgets/
│   │   │       └── detail_info_card.dart
│   │   │
│   │   ├── cart/                    # ── FEATURE: Cart / Basket ──────────────────
│   │   ├── orders/                  # ── FEATURE: Orders / History ───────────────
│   │   ├── chat/                    # ── FEATURE: Chat / Messaging ───────────────
│   │   ├── notifications/           # ── FEATURE: Notifications ──────────────────
│   │   ├── settings/                # ── FEATURE: Settings ───────────────────────
│   │   ├── onboarding/              # ── FEATURE: Onboarding ─────────────────────
│   │   │
│   │   ├── splash/                  # ── FEATURE: Splash ─────────────────────────
│   │   │   ├── ui/
│   │   │   │   └── splash_page.dart
│   │   │   └── widgets/
│   │   │
│   │   └── main/                    # ── FEATURE: Shell / Bottom Nav ─────────────
│   │       ├── cubit/
│   │       │   ├── nav_cubit.dart
│   │       │   └── nav_state.dart
│   │       ├── ui/
│   │       │   └── main_page.dart
│   │       └── widgets/
│   │           └── bottom_nav_bar.dart
│   │
│   └── shared/                      # Reusable across ALL features
│       ├── models/
│       │   └── page_state.dart      # Generic: PageInitial / Loading / Success / Error
│       ├── ui/
│       │   └── not_found_page.dart
│       └── widgets/
│           ├── primary_button.dart
│           ├── secondary_button.dart
│           ├── app_text_field.dart
│           ├── app_header.dart
│           ├── loading_overlay.dart
│           ├── empty_state_view.dart
│           ├── error_state_view.dart
│           ├── custom_back_button.dart
│           ├── avatar_widget.dart
│           └── shimmer_box.dart     # Skeleton loading placeholder
│
├── utils/                           # Pure Dart — zero Flutter/Firebase imports
│   ├── extensions/
│   │   ├── string_ext.dart          # .capitalize() .isValidEmail() .toSlug() .initials()
│   │   ├── datetime_ext.dart        # .timeAgo() .toReadable() .isToday() .toIso()
│   │   ├── context_ext.dart         # context.screenWidth .push() .theme .isDark
│   │   ├── list_ext.dart            # .firstOrNull() .groupBy() .paginate() .safeGet()
│   │   └── num_ext.dart             # .toCurrency() .toFileSize() 24.h 16.w 8.r
│   │
│   ├── helpers/
│   │   ├── snackbar_helper.dart     # SnackbarHelper.success() .error() .info()
│   │   ├── dialog_helper.dart       # DialogHelper.confirm() .alert() .bottomSheet()
│   │   ├── validator.dart           # Validators.email() .password() .phone() .required()
│   │   ├── date_helper.dart         # Format, parse, diff, relative time
│   │   ├── file_helper.dart         # Pick, compress, resize, MIME check
│   │   └── logger.dart              # App-wide structured logging wrapper
│   │
│   └── typedefs.dart                # JsonMap, VoidCallback aliases, common types
│
├── bloc_providers.dart              # Single file: all MultiBlocProvider entries
└── main.dart
```

---

## BLoC vs Cubit — When to Use Which

| Situation | Use |
|---|---|
| Complex async flows (auth, payments) | **BLoC** with explicit Events |
| Simple toggle / counter / tab state | **Cubit** — less boilerplate |
| Two-way user interactions with history | **BLoC** — events are traceable |
| Reading/displaying data, no mutations | **Cubit** |

```dart
// BLoC — when you need named events
class AuthBloc extends Bloc<AuthEvent, AuthState> { ... }

// Cubit — when state transitions are simple
class NavCubit extends Cubit<NavState> {
  void setTab(int index) => emit(NavState(index));
}
```

---

## Backend Variants

CRAFT makes no assumption about your backend. The `remote/` data source is the only layer that changes.

### REST API
```dart
class RemoteDataSource implements RemoteDataSourceBase {
  final Dio _client;
  Future<UserModel> getUser(String id) async {
    final res = await _client.get('/users/$id');
    return UserModel.fromJson(res.data);
  }
}
```

### Firebase / Firestore
```dart
class RemoteDataSource implements RemoteDataSourceBase {
  final FirebaseFirestore _db;
  Future<UserModel> getUser(String id) async {
    final snap = await _db.collection('users').doc(id).get();
    return UserModel.fromMap(snap.id, snap.data()!);
  }
}
```

### Supabase
```dart
class RemoteDataSource implements RemoteDataSourceBase {
  final SupabaseClient _client;
  Future<UserModel> getUser(String id) async {
    final data = await _client.from('users').select().eq('id', id).single();
    return UserModel.fromJson(data);
  }
}
```

### Local-only (Hive / SQLite)
```dart
class LocalDataSource implements RemoteDataSourceBase {
  final Box<UserModel> _box;
  Future<UserModel> getUser(String id) async => _box.get(id)!;
}
```

> The BLoC, Repository, and every UI file stays **identical** across all four variants. Only the DataSource changes.

---

## App Type Presets

### 🌐 Online-only
```
RemoteDataSource (REST / Firebase / Supabase)
     ↓
Repository (maps + error handling)
     ↓
BLoC (loading / success / error states)
```
No `local/` sources needed. Repository calls remote directly.

### 📦 Offline-first
```
RemoteDataSource + LocalDataSource
     ↓
Repository: read local first → sync remote → update local
     ↓
BLoC: shows cached data immediately, then refreshes
```
Repository orchestrates both sources. UI always gets data fast.

### 💾 Local-only
```
LocalDataSource (Hive / SQLite / SharedPrefs)
     ↓
Repository (thin wrapper)
     ↓
BLoC
```
No network code. Great for tools, journals, games, utility apps.

---

## Exception Handling

Every repository method is wrapped in `_guard()`. BLoCs only ever catch `AppException`.

```dart
// data/exception/app_exception.dart
class AppException implements Exception {
  final String code;
  final String message;
  final Object? original;
  const AppException({required this.code, required this.message, this.original});
}

// In every repository
Future<T> _guard<T>(Future<T> Function() fn) async {
  try {
    return await fn();
  } on AppException {
    rethrow; // already mapped, let it through
  } on DioException catch (e) {
    throw AppException(code: e.response?.statusCode.toString() ?? 'network',
        message: _mapHttpError(e));
  } on FirebaseException catch (e) {
    throw AppException(code: e.code, message: _mapFirebaseError(e.code));
  } catch (e) {
    throw AppException(code: 'unknown', message: 'Something went wrong.');
  }
}
```

---

## Dependency Injection

Registration order matters — sources first, then repos, then BLoCs.

```dart
// core/di/dependency_injection.dart

void initDependencies() {
  // 1. Infrastructure
  getIt.registerSingleton<AppThemes>(AppThemes());
  getIt.registerSingleton<LocalStorageService>(LocalStorageService());

  // 2. Data sources (lazySingleton — created on first use)
  getIt.registerLazySingleton<RemoteDataSourceBase>(() => RemoteDataSource());
  getIt.registerLazySingleton<LocalDataSourceBase>(() => LocalDataSource());
  getIt.registerLazySingleton<AuthRemoteSourceBase>(
    () => AuthRemoteSource(localSource: getIt()),
  );

  // 3. Repositories (lazySingleton)
  getIt.registerLazySingleton<DataRepoBase>(
    () => DataRepo(remote: getIt(), local: getIt()),
  );
  getIt.registerLazySingleton<AuthRepo>(
    () => AuthRepo(source: getIt()),
  );

  // 4. BLoCs (factory — fresh instance per route)
  getIt.registerFactory<AuthBloc>(() => AuthBloc(authRepo: getIt()));
  getIt.registerFactory<HomeBloc>(() => HomeBloc(repo: getIt()));
}
```

---

## Naming Conventions

| Type | Convention | Example |
|---|---|---|
| Files & folders | `snake_case` | `auth_bloc.dart`, `home/` |
| Classes | `PascalCase` | `AuthBloc`, `UserModel` |
| Constants | `UPPER_SNAKE_CASE` | `API_TIMEOUT`, `MAX_FILE_SIZE` |
| Variables & methods | `camelCase` | `isLoading`, `fetchUser()` |
| BLoC events | `VerbNounEvent` | `SignInWithEmailEvent` |
| BLoC states | `NounAdjective` | `AuthLoading`, `AuthSuccess` |
| Abstract classes | suffix `Base` | `AuthRepoBase`, `RemoteDataSourceBase` |
| Concrete impl | no suffix | `AuthRepo`, `RemoteDataSource` |
| Extensions | suffix `Ext` | `string_ext.dart`, `context_ext.dart` |
| GetIt registration | always concrete type | `getIt<AuthRepo>()` not `getIt<AuthRepoBase>()` |
| Widget files | suffix `_view` for stateless data views, `_page` for routed screens | `reset_sent_view.dart`, `signin_page.dart` |

---

## Layer Import Rules

| Layer | ✅ Can import | ❌ Cannot import |
|---|---|---|
| `data/sources` | `dart:io`, `http`, SDK packages | BLoC, UI, repositories |
| `data/repositories` | Sources, models, exceptions | BLoC, UI, SDK packages |
| `presentation/bloc` | Repository abstract contracts, models | Data sources, SDK packages |
| `presentation/ui` | BLoC, shared widgets, router | Repositories, data sources |
| `utils/` | `dart:core` only | Everything else |
| `core/` | Flutter SDK, third-party infra | Business logic, repositories |

> If a file in `presentation/` has `import 'package:firebase_core/...` — that's an architecture violation.

---

## Adding a New Feature (Checklist)

```
□ 1. Create presentation/features/<feature_name>/
□ 2. Add bloc/ or cubit/ with event, state, bloc files
□ 3. Add ui/<feature>_page.dart
□ 4. Add widgets/ for local-only widgets
□ 5. Add data/repositories/<feature>_repo_base.dart
□ 6. Add data/repositories/<feature>_repo.dart  (with _guard)
□ 7. Register source + repo + bloc in dependency_injection.dart
□ 8. Add route to router.dart (AppRoutes constant + GoRoute)
□ 9. Add BLoC to bloc_providers.dart
□ 10. Add any new model to data/models/
```

---

## Core Packages

| Purpose | Package | Notes |
|---|---|---|
| State management | `flutter_bloc` | BLoC + Cubit |
| Dependency injection | `get_it` | Service locator |
| Navigation | `go_router` | Declarative routing |
| HTTP client | `dio` | REST + interceptors |
| Local storage | `hive_flutter` | Fast key-value |
| Secure storage | `flutter_secure_storage` | Tokens, credentials |
| Permissions | `permission_handler` | Camera, gallery, location |
| Image picking | `image_picker` | Gallery + camera |
| Equality | `equatable` | Value comparison for states |
| Logging | `color_log` or `logger` | Structured output |
| Connectivity | `connectivity_plus` | Online/offline detection |
| Env config | `flutter_dotenv` | `.env` per flavor |

---

## Getting Started

```bash
# 1. Use this template
git clone https://github.com/yourusername/craft-flutter-template.git my_app
cd my_app

# 2. Rename the app
# → pubspec.yaml: change `name:`
# → android/app/build.gradle: change applicationId
# → ios/Runner.xcodeproj: change bundle identifier

# 3. Pick your backend and fill in:
#    core/config/app_config.dart        — base URL, keys
#    core/constants/api_endpoints.dart  — your API paths
#    data/sources/remote/               — your RemoteDataSource impl

# 4. Install
flutter pub get

# 5. Run
flutter run
```

---

## Project Variants in This Repo

| Branch | Backend | Use case |
|---|---|---|
| `main` | Agnostic (interface only) | Start here — fill in your own |
| `example/rest` | Dio + REST API | Standard backend |
| `example/firebase` | Firebase Auth + Firestore | Google ecosystem |
| `example/local` | Hive only | Offline / no backend |

---

<div align="center">
  <sub>CRAFT — Clean Repository Architecture for Flutter Teams</sub><br/>
  <sub>MIT License · Built for any backend · Any app type</sub>
</div>
