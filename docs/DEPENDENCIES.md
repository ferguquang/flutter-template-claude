# Dependencies

## Core

| Package                  | Purpose                          | Layer        |
| ------------------------ | -------------------------------- | ------------ |
| `flutter_riverpod`       | State management                 | All          |
| `riverpod_annotation`    | Codegen for providers            | All          |
| `go_router`              | Declarative navigation           | Presentation |
| `dio`                    | HTTP client                      | Data         |
| `freezed_annotation`     | Immutable data classes           | Domain       |
| `json_annotation`        | JSON serialization               | Data         |

## Storage

| Package                  | Purpose                          |
| ------------------------ | -------------------------------- |
| `shared_preferences`     | Simple key-value (settings, flags) |
| `flutter_secure_storage` | Encrypted storage (tokens)       |
| `hive_flutter`           | Fast local NoSQL DB (offline cache) |

## UI

| Package                  | Purpose                          |
| ------------------------ | -------------------------------- |
| `cached_network_image`   | Image loading + disk cache       |
| `shimmer`                | Loading skeleton placeholders    |
| `flutter_svg`            | SVG rendering                    |
| `intl`                   | Date/number formatting, i18n     |

## Dev / Build

| Package                  | Purpose                          |
| ------------------------ | -------------------------------- |
| `build_runner`           | Code generation runner           |
| `riverpod_generator`     | Generates provider code          |
| `freezed`                | Generates freezed classes        |
| `json_serializable`      | Generates fromJson/toJson        |
| `mocktail`               | Mocking for tests                |
| `very_good_analysis`     | Strict lint rules (optional)     |

## pubspec.yaml Snippet

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^2.6.1
  riverpod_annotation: ^2.6.1
  go_router: ^14.8.1
  dio: ^5.7.0
  freezed_annotation: ^2.4.4
  json_annotation: ^4.9.0
  shared_preferences: ^2.3.4
  flutter_secure_storage: ^9.2.3
  cached_network_image: ^3.4.1
  intl: ^0.19.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  build_runner: ^2.4.13
  riverpod_generator: ^2.6.3
  freezed: ^2.5.7
  json_serializable: ^6.8.0
  mocktail: ^1.0.4
  very_good_analysis: ^6.0.0
```

> ⚠️ Version numbers are reference only. Always run `flutter pub outdated` and update.
