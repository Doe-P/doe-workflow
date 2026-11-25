# Template variables

`{{VAR}}` placeholders used across `base/` and `stacks/flutter/`. "Scan" = how to detect it.
If a value can't be detected or asked, write `TODO(doe-init): <what>`.

## Project

| Variable | Meaning | Scan / source |
|---|---|---|
| `PROJECT_NAME` | Package name | `name:` in `pubspec.yaml` |
| `PRODUCT_NAME` | Human product name | README title, else ask |
| `PRODUCT_DESC` | One line: what it is, who uses it | Ask |
| `PLATFORMS` | e.g. Android/iOS | Platform folders present (`android/`, `ios/`, `web/`, …) |
| `LANGUAGES` | UI languages, names (e.g. English, Thai) | Translation folders / `supportedLocales`, confirm with user |
| `LOCALE_CODES` | e.g. `en,th` | Same |
| `FLAVORS` | e.g. dev / uat / prod | `lib/main_*.dart`, `lib/main/main_*.dart`, `android/app/build.gradle*` productFlavors (names only) |
| `FLAVOR_OPTIONS` | Flavors as a YAML list body for issue dropdowns, e.g. `dev, uat, prod` (or `production` when there are no flavors) | Derived from `FLAVORS` |
| `ENTRY_POINTS` | Entry files | Same |
| `ENV_CONFIG` | Env/flavor settings file | grep for the class that holds base URLs |
| `RUN_CMD` | How to run | README / `*.sh` scripts / `flutter run --flavor …` |
| `FLUTTER_VERSION` | Pinned Flutter | `.fvmrc`, `.github/workflows/*` `flutter-version`, else `flutter --version` |
| `DART_SDK` | Dart constraint | `environment.sdk` in `pubspec.yaml` |
| `FORBIDDEN_FILES` | Secret / signing files | File names only (see SKILL.md hard rules) |
| `GENERATED_DIRS` | Generated code never edited by hand | `lib/generated/`, `*.g.dart`, `*.freezed.dart` |

## Architecture

| Variable | Meaning | Scan / source |
|---|---|---|
| `FEATURES_DIR` | Feature root | e.g. `lib/features/`; else describe the real layout |
| `FEATURES_DIR_NO_LIB` | `FEATURES_DIR` without the leading `lib/` (for test paths) | Derived |
| `CORE_DIR` | Shared code root | e.g. `lib/core/` |
| `CORE_SUBDIRS` | Its sub-folders, as spelled | `ls` |
| `LAYER_LAYOUT` | data/domain/presentation sub-folders, as used | Sample 2–3 features |
| `NAMING_QUIRKS` | Misspellings / inconsistent folder names to keep | Observed while scanning |
| `STATE_LIB` | flutter_bloc / provider / riverpod / getx | Dependencies + a sample screen |
| `STATE_PATTERN` | e.g. Cubit + Equatable state with copyWith | Sample state class |
| `DI_LIB` / `DI_PATH` | get_it/injectable/riverpod + setup file | grep `GetIt.instance`, `@InjectableInit`, `ProviderScope` |
| `NETWORK_CLIENT` | Wrapper class over dio/http | grep `Dio(`, `http.Client` in `lib/core` |
| `RESULT_TYPE` | e.g. `Either<Failure, T>` (dartz/fpdart), exceptions, Result class | Sample repository |
| `ERROR_HANDLING` | How datasources catch/log | Sample datasource |
| `USECASE_BASE` | Base use case class + params type | grep `abstract class UseCase` |
| `ENDPOINTS_FILE` | Where endpoint constants live | grep for base-path constants |
| `RESPONSE_CODES` | Success/session codes holder | grep `ResponseCode`, `statusCode ==` |
| `ROUTER` / `ROUTER_FILE` | go_router / auto_route / Navigator | Dependencies + grep |
| `ROUTE_PATHS_FILE` / `ROUTE_ARGS` | Path constants + how args pass | Router sample |
| `I18N_LIB` / `TRANSLATION_PATHS` | easy_localization / intl arb / … and the files the app actually loads | Loader code, not only `assets/` |
| `TRANSLATION_GLOBS` | YAML list of globs matching the translation files | Derived from `TRANSLATION_PATHS` |
| `THEME_FILE` | Colors/text styles source | grep `ThemeData`, `ThemeExtension`, color constants |
| `SIZING` | flutter_screenutil design size / none | `ScreenUtilInit(designSize:` |
| `FONT` | App font family | `fonts:` in `pubspec.yaml` |
| `TEST_LIBS` | mocktail / mockito / bloc_test | dev_dependencies |
| `LINT_SETUP` | lints package + custom plugins | `analysis_options.yaml` |

## Process

| Variable | Meaning | Scan / source |
|---|---|---|
| `BASE_BRANCH` | Integration branch | `git symbolic-ref refs/remotes/origin/HEAD`, `dev` if it exists; confirm |
| `BRANCH_MODEL` | feature-branch model or direct to base | Ask (default: feature-branch model in base/docs/README.md) |
| `REVIEWERS` | GitHub handles for code review | Ask |
| `DEVELOPER` | Approver GitHub handle | `gh api user -q .login` or ask |
| `DESIGN_TOOL` | FigCraft / Figma / none, and file path | Ask |
| `IMPLEMENTER` | Agent that implements issues (e.g. Cursor CLI) | Ask; default Cursor CLI |
| `WORKTREE_PATTERN` | e.g. `../<PROJECT_NAME>-<issue#>` | Default `../{{PROJECT_NAME}}-<N>` |
| `ANALYZE_BASELINE` / `TEST_BASELINE` / `BASELINE_SHA` | Gate numbers | Step 4 of SKILL.md |
| `CI` | CI that runs on PRs, if any | `.github/workflows/`, `Jenkinsfile`, `codemagic.yaml` |
| `TODAY` | Date | `date +%F` |
