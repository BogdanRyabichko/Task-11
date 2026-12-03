# Темы практической работы №11
## Управление зависимостями Flutter

Материал организован по пяти темам задания преподавателя. Кодовые фрагменты написаны заново для этой работы. Перед применением следует сверить версии библиотек с используемыми версиями Flutter и Dart.

---

## Тема 1. Категории зависимостей и SemVer

В `pubspec.yaml` используются три важные секции:
- `dependencies` — пакеты, необходимые приложению во время работы;
- `dev_dependencies` — тестовые инструменты, генераторы и утилиты разработки;
- `dependency_overrides` — принудительное временное переопределение выбранной зависимости.

SemVer имеет формат `MAJOR.MINOR.PATCH`. Каретка ограничивает обновления совместимым диапазоном. Например, `^2.1.0` соответствует `>=2.1.0 <3.0.0`, а `^0.4.5` — `>=0.4.5 <0.5.0`.

### Задания для закрепления

**1. Разобрать ограничения версий.**  
`^2.1.0` допускает версии от 2.1.0 до 3.0.0, не включая 3.0.0.  
`^0.4.5` допускает версии от 0.4.5 до 0.5.0, не включая 0.5.0.  
`>=1.0.0 <1.5.0` задаёт явный диапазон.

**2. Перенести генератор в dev_dependencies.**
```yaml
dev_dependencies:
  build_runner: ^2.4.8
```
Генератор запускается при разработке, но не требуется приложению в рантайме.

**3. Зафиксировать точную версию path_provider.**
```yaml
dependencies:
  path_provider: 2.1.2
```
Точную версию нужно выбирать с учётом совместимости SDK.

**4. Пример dependency_overrides.**
```yaml
dependency_overrides:
  crypto: 3.0.0
```
Это принудительно задаёт версию для графа зависимостей, но не гарантирует совместимость API. После переопределения обязательны анализ и тесты.

**5. Избегать any.**  
Ограничение `any` делает разрешение версий менее предсказуемым. Лучше указывать осмысленный диапазон и сохранять `pubspec.lock` в Git для приложения.

Пример корректного манифеста:
```yaml
name: dependency_demo
version: 1.0.0+1
environment:
  sdk: ">=3.3.0 <4.0.0"
dependencies:
  flutter:
    sdk: flutter
  dio: ^5.4.1
dev_dependencies:
  flutter_test:
    sdk: flutter
  build_runner: ^2.4.8
```

![Скриншот к теме 1](https://github.com/user-attachments/assets/bad1f392-c45a-4c86-bf30-740bbf54e6fc)

---

## Тема 2. Источники пакетов

Pub поддерживает зависимости из pub.dev, Git-репозиториев, локальных каталогов и альтернативных hosted-реестров.

### Задания для закрепления

**1. Подключить ветку Git.**
```yaml
dependencies:
  ui_kit:
    git:
      url: https://github.com/example/ui_kit.git
      ref: feature/dark-theme
```

**2. Закрепить Git-коммит.**
```yaml
dependencies:
  core_network:
    git:
      url: https://github.com/example/core_network.git
      ref: e83c5163316f89bfbde7d9ab23ca2e25604af290
```
Указанный SHA — пример формата; перед использованием он должен существовать в выбранном репозитории.

**3. Подключить локальный пакет.**
```yaml
dependencies:
  my_math:
    path: ../packages/my_math
```
В каталоге пакета должны быть собственные `pubspec.yaml` и исходники, например:
```dart
int add(int a, int b) => a + b;
```

**4. Переопределить пакет локальным форком.**
```yaml
dependencies:
  http: ^1.2.0
dependency_overrides:
  http:
    path: ../local_forks/http
```
Локальный форк обязан быть полноценным пакетом и сохранять требуемый интерфейс.

**5. Подключить hosted-реестр.**
```yaml
dependencies:
  auth_sdk:
    hosted:
      name: auth_sdk
      url: https://packages.example.org
    version: ^2.4.1
```
Доступ к приватному реестру настраивается отдельно. Пароли и токены нельзя хранить в открытом виде в репозитории.

![Скриншот к теме 2](https://github.com/user-attachments/assets/3df9e29f-d715-4b84-8005-0ec8c5bc687c)

---

## Тема 3. Разрешение конфликтов и pubspec.lock

Pub использует алгоритм PubGrub для подбора версий, которые удовлетворяют ограничениям прямых и транзитивных зависимостей. Если совместимого набора нет, Pub выводит сообщение о конфликте.

`pubspec.yaml` задаёт ограничения, а `pubspec.lock` сохраняет выбранные версии. Для приложений lock-файл обычно добавляют в Git, чтобы установки были воспроизводимыми.

### Задания для закрепления

**1. Получить дерево зависимостей.**
```bash
flutter pub deps --style=compact
```
По выводу можно определить прямые и транзитивные пакеты, а также цепочки подключения.

**2. Сравнить get и upgrade.**
```bash
flutter pub get
flutter pub upgrade
```
Первая команда использует lock-файл, если он согласован с манифестом. Вторая пересчитывает версии в пределах ограничений.

**3. Изучить устаревшие пакеты.**
```bash
flutter pub outdated
```
Отчёт показывает текущие, доступные в рамках ограничений и последние опубликованные версии. Не все последние версии обязательно совместимы с проектом.

**4. Очистить кэш Pub.**
```bash
dart pub cache clean
flutter pub get
```
После очистки потребуется повторно загрузить пакеты из сети.

**5. Проверить целостность lock-файла.**  
Lock-файл содержит сведения о выбранных версиях и источниках пакетов, а в поддерживаемых форматах — данные контрольной целостности архива. Он помогает воспроизводить разрешение зависимостей, но не является сканером уязвимостей.

![Скриншот к теме 3](https://github.com/user-attachments/assets/184372ab-4c0a-4bd2-a704-15d88104c6b4)

---

## Тема 4. Кодогенерация и build_runner

Кодогенераторы создают повторяющиеся фрагменты Dart-кода по аннотациям и моделям. Пакеты аннотаций обычно входят в `dependencies`, а генераторы и build_runner — в `dev_dependencies`.

### Пример json_serializable

```yaml
dependencies:
  json_annotation: ^4.9.0
dev_dependencies:
  build_runner: ^2.4.8
  json_serializable: ^6.8.0
```

Файл `lib/models/user.dart`:
```dart
import 'package:json_annotation/json_annotation.dart';

part 'user.g.dart';

@JsonSerializable()
class User {
  final int id;
  final String name;

  const User({required this.id, required this.name});

  factory User.fromJson(Map<String, dynamic> json) =>
      _$UserFromJson(json);

  Map<String, dynamic> toJson() => _$UserToJson(this);
}
```

### Задания для закрепления

**1. Сгенерировать user.g.dart.**
```bash
dart run build_runner build --delete-conflicting-outputs
```
Файл создаёт генератор; его не следует подменять вручную написанным примером.

**2. Преобразовывать имена полей в snake_case.**
```dart
@JsonSerializable(fieldRename: FieldRename.snake)
class User {
  final String firstName;
  const User({required this.firstName});
}
```
При сериализации поле `firstName` будет представлено как `first_name`.

**3. Очистить кэш генератора.**
```bash
dart run build_runner clean
```

**4. Исключить служебный каталог из Git.**
```gitignore
.dart_tool/build/
```

**5. Замерить время генерации.**
```bash
time dart run build_runner build --delete-conflicting-outputs
```
`part` и `part of` объединяют файлы в одну библиотеку Dart и позволяют генератору формировать часть этой библиотеки. Они не гарантируют ускорение сами по себе; результат зависит от числа файлов, builder-ов и кэша.

![Скриншот к теме 4](https://github.com/user-attachments/assets/1819a6f2-641d-44b2-833a-647e3a50312b)

---

## Тема 5. Нативные плагины: Gradle и CocoaPods

Flutter-плагины могут содержать нативные части. Android использует Gradle, а iOS — Xcode и CocoaPods. Конкретные файлы и синтаксис зависят от версии Flutter-шаблона.

### Задания для закрепления

**1. Добавить geolocator.**
```bash
flutter pub add geolocator
flutter pub get
```
После установки изучить изменения платформенных проектов и документацию установленной версии.

**2. Настроить минимальную версию Android.**
```gradle
android {
    defaultConfig {
        minSdkVersion 23
    }
}
```
Значение должно соответствовать минимальному API, требуемому конкретной версией плагина.

**3. Проверить Pods.**
```bash
cd ios
pod outdated
```
Список нативных зависимостей можно дополнительно изучить в `Podfile.lock`.

**4. Добавить разрешение камеры.**  
Android, `AndroidManifest.xml`:
```xml
<uses-permission android:name="android.permission.CAMERA" />
```
iOS, `Info.plist`:
```xml
<key>NSCameraUsageDescription</key>
<string>Камера используется для съёмки внутри приложения.</string>
```
Добавлять только те разрешения, которые действительно нужны функциям приложения.

**5. Проверить Web-сборку.**
```bash
flutter build web
```
Если плагин не поддерживает Web, следует использовать условную реализацию или платформенный адаптер. Наличие нативного плагина само по себе не означает, что весь проект обязательно несовместим с Web.

![Скриншот к теме 5](https://github.com/user-attachments/assets/6ee0195d-33ed-43a1-8731-636f1502b1e1)

---

## Вывод

В пяти темах рассмотрены диапазоны SemVer, типы зависимостей, Git и локальные источники, lock-файл, кодогенерация и нативные плагины. Команды, требующие установленного SDK или платформенных инструментов, должны быть запущены в реальной среде; демонстрационный код не является доказательством успешной сборки.
