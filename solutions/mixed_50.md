# Решения 50 смешанных заданий

Практические примеры подготовлены самостоятельно по формулировкам преподавателя. Фрагменты конфигурации нужно вносить в соответствующие файлы своего Flutter-проекта. Там, где результат зависит от внешней среды (Android SDK, Xcode, сеть, ключи API или реальные пакеты), приведена команда проверки, а не выдуманный результат запуска.

## Блок 1. Версионирование, SemVer и конфликты (1–10)

### 1. Несовместимые требования intl
Сначала проверить, существуют ли версии intl, удовлетворяющие обоим ограничениям:
```bash
flutter pub deps
flutter pub outdated
```
Если пересечения нет, предпочтительно обновить A и B до совместимых выпусков. Временный override допустим только после проверки API:
```yaml
dependency_overrides:
  intl: ^0.19.0
```
Override не исправляет несовместимость кода и может привести к ошибкам во время выполнения.

### 2. Alpha-версия flutter_bloc
Пре-релиз указывается полностью, без каретки, чтобы не разрешить неожиданный диапазон:
```yaml
dependencies:
  flutter_bloc: 9.0.0-alpha.1
```
Затем: `flutter pub get`. Пре-релиз следует использовать только если он действительно нужен проекту.

### 3. Аудит безопасности
У Dart Pub нет универсальной встроенной команды `dart pub audit` во всех версиях SDK. Проверить дерево и актуальность:
```bash
dart pub outdated
dart pub deps
```
Дополнительно запустить утверждённый организацией сканер уязвимостей зависимостей (например, OSV-Scanner) и изучить advisories для используемых пакетов. Зафиксировать версии SDK и дату проверки.

### 4. Откат dio
Выбрать совместимую предыдущую минорную версию и изменить ограничение:
```yaml
dependencies:
  dio: ^5.3.4
```
Затем:
```bash
flutter pub downgrade dio
flutter pub get
flutter test
```
Конкретная версия зависит от требований проекта; после изменения проверить lock-файл и тесты.

### 5. Строгая проверка lock-файла в CI
В CI использовать:
```bash
flutter pub get --enforce-lockfile
```
Команда завершится ошибкой, если lock-файл не соответствует манифесту. Файл `pubspec.lock` приложения следует хранить в Git.

### 6. Поиск похожих HTTP-клиентов
```bash
flutter pub deps --style=compact
```
Найти в графе `http`, `dio` и их транзитивные зависимости. Само наличие обоих пакетов не является ошибкой: решение зависит от фактического использования. Удалить неиспользуемый прямой пакет и повторить анализ.

### 7. Проверка Null Safety
Проверить ограничения SDK и состояние пакетов:
```bash
dart pub outdated
flutter analyze
```
Проверить исходники пакетов на старые объявления без null safety и их минимальную версию SDK. Устаревший флаг `--mode=null-safety` не следует применять, если текущая версия Pub его не поддерживает.

### 8. Ограничение платформ
В `pubspec.yaml` пакета можно объявить поддерживаемые платформы:
```yaml
platforms:
  android:
  ios:
```
Это метаданные поддержки пакета, а не запрет запуска приложения на других платформах. Реальную совместимость определяют реализации и тесты.

### 9. Анализ размера
```bash
flutter build appbundle --analyze-size
```
Flutter создаёт отчёт анализа размера для выбранной сборки. Открыть отчёт в DevTools и сравнить вклад библиотек и ресурсов. Числа нельзя указывать без фактического отчёта.

### 10. Замена устаревшего хранилища настроек
Добавить пакет:
```bash
flutter pub add shared_preferences
```
Пример адаптера:
```dart
import 'package:shared_preferences/shared_preferences.dart';

class SettingsStore {
  Future<void> saveTheme(String theme) async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString('theme', theme);
  }

  Future<String?> readTheme() async {
    final prefs = await SharedPreferences.getInstance();
    return prefs.getString('theme');
  }
}
```
Перед удалением старого пакета перенести данные и протестировать чтение/запись на целевых платформах.

---

![Скриншот блока 1 — задания 1–10](https://github.com/user-attachments/assets/becb5a1c-1ca2-4c96-bef0-fecef1b0a20d)

---

## Блок 2. Монорепозитории и Git-пакеты (11–20)

### 11. Структура монорепозитория
```text
workspace/
  app/
    pubspec.yaml
  packages/
    api_client/pubspec.yaml
    ui_kit/pubspec.yaml
    core_utils/pubspec.yaml
```
Каждый каталог пакета должен содержать собственный корректный `pubspec.yaml`. Команды выполняются из `app/` либо из каждого пакета отдельно.

### 12. Связь локальных пакетов
В `packages/ui_kit/pubspec.yaml`:
```yaml
dependencies:
  core_utils:
    path: ../core_utils
```
Путь рассчитывается относительно каталога пакета, в котором находится данный pubspec.

### 13. Закрытый Git-пакет по SSH
```yaml
dependencies:
  private_tools:
    git:
      url: git@gitlab.com:team/private_tools.git
      ref: stable
```
На машине сборки должен быть установлен и зарегистрирован SSH-ключ с доступом к репозиторию. Приватный ключ не добавляют в Git.

### 14. Melos
Добавить Melos как dev-инструмент согласно актуальной документации и создать конфигурацию:
```yaml
name: sample_workspace
packages:
  - app
  - packages/**
scripts:
  get:
    run: melos exec -- flutter pub get
  analyze:
    run: melos exec -- dart analyze
```
Синтаксис команд сверить с установленной версией Melos; выполнить `melos bootstrap`, затем `melos run analyze`.

### 15. Проверка публикации
Из каталога пакета:
```bash
dart pub publish --dry-run
```
Команда проверяет готовность пакета, но не публикует его. Исправить предупреждения о README, CHANGELOG, лицензии, примерах и метаданных.

### 16. .pubignore
Пример в корне пакета:
```text
tool/local_*.sh
test/fixtures/private/
build/
.dart_tool/
```
Не исключать файлы, необходимые пользователям пакета. Список проверить через `dart pub publish --dry-run`.

### 17. README и CHANGELOG
README должен описывать назначение, установку, минимальный пример и ограничения. CHANGELOG — содержать версии, даты и список изменений. Проверить публикационный пакет командой `dart pub publish --dry-run`; Pub Points оценивает набор критериев, а не только наличие двух файлов.

### 18. Единое версионирование
Простой скрипт Python, обновляющий только поле version во всех pubspec:
```python
from pathlib import Path
import re
import sys

version = sys.argv[1]
for file in Path("packages").glob("*/pubspec.yaml"):
    text = file.read_text(encoding="utf-8")
    updated, count = re.subn(
        r"(?m)^version:\s*[^\n]+$",
        f"version: {version}",
        text,
        count=1,
    )
    if count:
        file.write_text(updated, encoding="utf-8")
        print(f"Updated {file} -> {version}")
    else:
        print(f"Skipped {file}: version field not found")
```
Скрипт не обновляет диапазоны зависимостей автоматически: их нужно согласовать отдельно.

### 19. Example для Flutter-плагина
Внутри плагина создать каталог `example/` отдельным Flutter-приложением. В `example/pubspec.yaml`:
```yaml
dependencies:
  my_plugin:
    path: ../
```
Из `example/` выполнить `flutter pub get` и запустить пример на поддерживаемом устройстве.

### 20. Конфликт транзитивных Git-веток
Сначала проверить, можно ли перевести оба модуля на один стабильный тег или commit SHA. Если нет, согласовать единый ref и временно зафиксировать его через `dependency_overrides`. Пример:
```yaml
dependency_overrides:
  shared_git_package:
    git:
      url: https://github.com/example/shared_git_package.git
      ref: 0123456789abcdef0123456789abcdef01234567
```
SHA должен существовать в репозитории. После override выполнить тесты обоих модулей.

---

![Скриншот блока 2 — задания 11–20](https://github.com/user-attachments/assets/a20b8bd7-269a-4fd2-9d66-a08c6690df26)

---

## Блок 3. Кодогенерация и build_runner (21–30)

### 21. Freezed-модель
Зависимости:
```yaml
dependencies:
  freezed_annotation: ^2.4.1
dev_dependencies:
  build_runner: ^2.4.8
  freezed: ^2.5.2
```
Модель:
```dart
import 'package:freezed_annotation/freezed_annotation.dart';
part 'profile.freezed.dart';

@freezed
class Profile with _$Profile {
  const factory Profile({
    required String id,
    required String displayName,
  }) = _Profile;
}
```
Генерация: `dart run build_runner build --delete-conflicting-outputs`. Версии пакетов согласовать с SDK проекта.

### 22. AutoRoute
Добавить `auto_route` и `auto_route_generator` вместе с `build_runner`. Объявить класс роутера с аннотацией `@AutoRouterConfig`, перечислить страницы в `routes`, затем запустить build_runner. Сгенерированный файл не редактировать вручную.

### 23. FlutterGen
Установить генератор и настроить его в `pubspec.yaml`:
```yaml
flutter:
  assets:
    - assets/images/
```
После настройки FlutterGen сгенерировать Dart-класс ассетов согласно документации используемой версии. Проверить, что файлы действительно существуют и попадают в сборку.

### 24. Ограничение области генерации
Пример `build.yaml` для builder-а, который поддерживает `generate_for`:
```yaml
targets:
  $default:
    builders:
      json_serializable:
        generate_for:
          - lib/models/*.dart
```
Настройка действует только для указанного builder-а; шаблон glob и имя builder-а сверить с документацией пакета.

### 25. Retrofit-клиент
Зависимости: `dio`, `retrofit`, `retrofit_generator`, `json_annotation`, `json_serializable`, `build_runner`.
```dart
import 'package:dio/dio.dart';
import 'package:retrofit/retrofit.dart';

part 'user_api.g.dart';

@RestApi(baseUrl: 'https://example.org')
abstract class UserApi {
  factory UserApi(Dio dio, {String? baseUrl}) = _UserApi;

  @GET('/users/{id}')
  Future<Map<String, dynamic>> getUser(@Path('id') String id);
}
```
Запустить build_runner. Для реального сервиса добавить обработку ошибок, тайм-ауты и тесты.

### 26. Injectable и GetIt
Зависимости: `get_it`, `injectable`, `injectable_generator`, `build_runner`.
```dart
import 'package:injectable/injectable.dart';

@singleton
class SessionService {
  bool get isActive => false;
}
```
Создать модуль и функцию инициализации с аннотацией `@InjectableInit`, затем выполнить генерацию. Вызвать сгенерированную функцию до получения сервисов из GetIt.

### 27. Drift / SQLite
Добавить `drift`, `drift_flutter` (если используется Flutter), `drift_dev` и `build_runner). Объявить таблицу:
```dart
import 'package:drift/drift.dart';

class Users extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get name => text()();
}
```
Описать класс базы с `@DriftDatabase(tables: [Users])`, затем сгенерировать код и протестировать миграции. Не смешивать этот пример с Floor: это разные ORM.

### 28. Замер build_runner
```bash
time dart run build_runner build --delete-conflicting-outputs
```
Сравнить время повторных запусков на одном и том же проекте и машине. Не утверждать, что `--performance` включает параллельность: доступные параметры зависят от версии build_runner. Сохранить фактический вывод команды.

### 29. Конфликт *.g.dart
Сгенерированные файлы не следует вручную объединять по строкам. Разрешить конфликт в исходной модели, удалить конфликтный артефакт при необходимости и пересоздать:
```bash
dart run build_runner build --delete-conflicting-outputs
dart analyze
```
Затем просмотреть diff и закоммитить обновлённый результат.

### 30. Проверка генерации в CI
Если сгенерированные файлы хранятся в Git:
```bash
dart run build_runner build --delete-conflicting-outputs
git diff --exit-code
```
Ненулевой код завершения `git diff` означает, что генерация изменила отслеживаемые файлы. CI должен завершить job ошибкой и попросить обновить generated-файлы.

---

![Скриншот блока 3 — задания 21–30](https://github.com/user-attachments/assets/00ff399e-7268-4526-98c7-942635a5b706)

---

## Блок 4. Нативные плагины, CocoaPods и Gradle (31–40)

### 31. Ошибка checkDebugAarMetadata
Изучить полное сообщение Gradle: обычно оно указывает библиотеку и требуемые compileSdk/minSdk. Обновить compileSdk до подходящего уровня в конфигурации приложения и согласовать версии Android Gradle Plugin и библиотек:
```bash
flutter doctor -v
cd android
./gradlew :app:checkDebugAarMetadata
```
Не менять версии наугад: ориентироваться на требования конкретного AAR.

### 32. MultiDex
В `android/app/build.gradle`:
```gradle
android {
    defaultConfig {
        multiDexEnabled true
    }
}
```
Для старых Android API может потребоваться библиотека multidex и настройка Application. Для современных minSdk проверьте необходимость дополнительной зависимости по документации Android.

### 33. Очистка CocoaPods на Apple Silicon
На Mac с Apple Silicon сначала использовать нативные инструменты и актуальный Ruby/CocoaPods:
```bash
cd ios
pod deintegrate
rm -rf Pods
pod install --repo-update
```
Запуск через Rosetta `arch -x86_64` нужен только при конкретной несовместимости архитектур и наличии x86_64 Ruby/CocoaPods; это не универсальный способ исправления.

### 34. Google Maps API
Android: в `AndroidManifest.xml` внутри `<application>`:
```xml
<meta-data
    android:name="com.google.android.geo.API_KEY"
    android:value="${MAPS_API_KEY}" />
```
iOS: ключ передаётся SDK в соответствии с документацией используемого Flutter-плагина, обычно при инициализации Maps SDK. Секреты хранить в локальной конфигурации/CI secrets, не коммитить реальные ключи. Ограничить ключ по приложениям и API в Google Cloud.

### 35. Версия Kotlin
В современных Flutter-шаблонах версия Kotlin часто задаётся в `android/settings.gradle` внутри блока plugins:
```gradle
plugins {
    id "org.jetbrains.kotlin.android" version "1.9.22" apply false
}
```
Выбранная версия должна быть совместима с Android Gradle Plugin и Gradle wrapper. Не добавлять второй конфликтующий способ объявления версии.

### 36. Статические фреймворки CocoaPods
В `ios/Podfile`, внутри target Runner:
```ruby
target 'Runner' do
  use_frameworks! :linkage => :static
  flutter_install_all_ios_pods File.dirname(File.realpath(__FILE__))
end
```
После изменения выполнить `cd ios && pod install` и проверить сборку в Xcode. Не включать эту настройку без необходимости совместимости плагинов.

### 37. Фоновая геолокация iOS
В `Info.plist`:
```xml
<key>UIBackgroundModes</key>
<array>
  <string>location</string>
</array>
<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
<string>Местоположение используется для заявленной фоновой функции.</string>
```
Добавлять фоновые разрешения только если приложение действительно реализует такую функцию и соответствует правилам платформы. Также проверить требования App Store и документацию плагина.

### 38. Условные вызовы для Web
```dart
import 'package:flutter/foundation.dart';

Future<void> initializePlatformFeature() async {
  if (kIsWeb) {
    // Web-реализация или безопасный отказ от функции.
    return;
  }
  // Здесь вызывается поддерживаемая нативная реализация.
}
```
Если используется `dart:io`, не импортировать его безусловно в код, который должен компилироваться для Web; применить условные импорты или пакетную абстракцию.

### 39. Firebase Messaging
Добавить `firebase_core` и `firebase_messaging`, выполнить настройку проекта через FlutterFire CLI:
```bash
flutter pub add firebase_core firebase_messaging
flutterfire configure
```
Инициализация:
```dart
import 'package:firebase_core/firebase_core.dart';
import 'firebase_options.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );
  runApp(const MyApp());
}
```
Файлы платформенной конфигурации должны соответствовать Firebase-проекту. Запросить разрешение пользователя на уведомления там, где это требуется.

### 40. Современный Gradle Plugins DSL
Пример `android/settings.gradle`:
```gradle
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
plugins {
    id "dev.flutter.flutter-plugin-loader" version "1.0.0"
    id "com.android.application" version "8.2.1" apply false
    id "org.jetbrains.kotlin.android" version "1.9.22" apply false
}
include ":app"
```
Версии Android Gradle Plugin и Kotlin должны соответствовать версии Gradle wrapper и шаблону Flutter SDK. После миграции выполнить сборку Android.

---

## Блок 5. Безопасность, лицензирование, аудит и CI/CD (41–50)

### 41. Экран лицензий
Во Flutter можно открыть стандартный экран:
```dart
showLicensePage(
  context: context,
  applicationName: 'Dependency Demo',
);
```
Для собственной лицензии шрифта зарегистрировать текст через `LicenseRegistry.addLicense` на старте приложения. Убедиться, что лицензия действительно разрешает выбранный способ использования.

### 42. Экспорт лицензий
Добавить утилиту `flutter_oss_licenses` как dev-зависимость и использовать её CLI согласно установленной версии:
```bash
dart run flutter_oss_licenses:generate
```
Проверить `--help` для доступных форматов и параметров. Сгенерированный JSON включить в артефакты сборки или проверить автоматическим скриптом.

### 43. Проверка GPL/AGPL
Сформировать список зависимостей и лицензий, например через flutter_oss_licenses, затем проверить каждую лицензию по утверждённой политике организации. Сам факт наличия GPL/AGPL не всегда означает одинаковый юридический результат: оценку распространения и совместимости лицензий должен подтвердить ответственный специалист.

### 44. Кэш Pub в GitHub Actions
Пример workflow:
```yaml
name: Flutter CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          channel: stable
      - uses: actions/cache@v4
        with:
          path: ~/.pub-cache
          key: pub-${{ runner.os }}-${{ hashFiles('**/pubspec.lock') }}
          restore-keys: |
            pub-${{ runner.os }}-
      - run: flutter pub get
      - run: flutter analyze
      - run: flutter test
```
Скорость зависит от кэша, сети и проекта; фиксированное ускорение в три раза гарантировать нельзя.

### 45. Токен приватного реестра
Хранить токен как GitHub Actions Secret, не выводить его в лог:
```yaml
- name: Configure private package access
  env:
    PUB_TOKEN: ${{ secrets.PUB_TOKEN }}
  run: |
    test -n "$PUB_TOKEN"
    echo "Private registry token is configured"
```
Сам способ аутентификации зависит от реестра. Не передавать токен аргументом командной строки и не коммитить его в YAML.

### 46. Защита от typosquatting
Сверить точное имя пакета, владельца, репозиторий, дату публикации, историю релизов и число зависимых проектов. Пример: не принимать `providar` за `provider` только из-за похожего названия. Проверять пакеты на pub.dev и в официальном репозитории до добавления.

### 47. Offline mode
```bash
flutter pub get --offline
```
Команда может завершиться успешно, если все нужные версии уже присутствуют в локальном Pub Cache и lock-файл согласован с pubspec. При отсутствии пакета в кэше оффлайн-разрешение не сможет его скачать.

### 48. Совместимость с новой версией Flutter
```bash
flutter --version
flutter pub outdated
flutter analyze
flutter test
```
Проверить ограничения SDK у каждого пакета и release notes. Старый флаг `--mode=null-safety` может отсутствовать в актуальном Pub; не использовать его без проверки `dart pub outdated --help`.

### 49. Dependabot
Файл `.github/dependabot.yml`:
```yaml
version: 2
updates:
  - package-ecosystem: pub
    directory: "/"
    schedule:
      interval: weekly
    open-pull-requests-limit: 5
```
Для монорепозитория добавить отдельные записи с директориями пакетов. Проверить поддержку выбранной экосистемы актуальной версией Dependabot.

### 50. Комплексная проверка зависимостей
Пример минимального сценария:
1. Добавить локальный пакет через `path:`.
2. Добавить Git-пакет с закреплённым commit SHA.
3. Подключить генератор (например, json_serializable) в dev_dependencies.
4. Добавить три публичных пакета с совместимыми диапазонами версий.
5. Проверить граф: `flutter pub deps`.
6. Проверить конфликт только после выяснения совместимых версий; override использовать как временное и документированное решение.
7. Выполнить генерацию: `dart run build_runner build --delete-conflicting-outputs`.
8. Выполнить `dart analyze` и `flutter test`.
9. Собрать целевую платформу: `flutter build apk` или соответствующую команду для платформы.

Watch-режим build_runner не гарантирует нулевое время сборки: он может сокращать повторную работу за счёт инкрементального анализа, но фактическое время зависит от проекта и машины. Флаг `--fatal-warnings` не является универсальным флагом Flutter build; для строгого анализа Dart использовать `dart analyze`, а параметры сборки сверять с `flutter build <target> --help`. В отчёт вносить только реально полученные результаты.

---

## Контрольный список перед сдачей

- [ ] Все пять тем оформлены и содержат примеры.
- [ ] Для 50 смешанных заданий приведены решения или воспроизводимые шаги.
- [ ] Команды проверки выполнены в подходящей среде.
- [ ] Настоящие снимки экрана получены из IDE/терминала после запуска.
- [ ] В отчёте не указаны вымышленные результаты сборки.
