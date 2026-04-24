# Документация пользователя
## Kotlin Multiplatform проект (Android + iOS)

---

## 1. Общее описание

Это проект на базе **Kotlin Multiplatform (KMP)**, предназначенный для работы на платформах:

- Android
- iOS

Общая бизнес-логика и часть кода UI реализованы с использованием **Compose Multiplatform**, что позволяет переиспользовать код между платформами.

---

## 2. Структура проекта

Проект разделён на несколько модулей:

### `/composeApp`
Основной модуль общего приложения на Compose Multiplatform.

Содержит подкаталоги:

- `commonMain` — общий код для всех платформ (бизнес-логика, UI-компоненты)
- `androidMain` — код, специфичный для Android
- `iosMain` — код, специфичный для iOS (например, вызовы Apple Core APIs)
- `jvmMain` — код для Desktop (если используется JVM таргет)

---

### `/iosApp`
Нативное iOS-приложение.

Используется как entry point для запуска iOS версии приложения.

Также здесь используется SwiftUI для нативных экранов и интеграций.

---

### Дополнительные модули

- `core` — общие компоненты и бизнес-логика
- `feature` — функциональные модули (например, работа с фильмами)
- `gradle` — настройки сборки

---

## 3. Требования к окружению

Перед запуском проекта убедитесь, что установлено:

### Общие требования:
- JDK 17+
- Kotlin 1.9+ (или выше, в зависимости от проекта)
- Gradle

### Для Android:
- Android Studio Hedgehog или новее
- Android SDK

### Для iOS (только macOS):
- Xcode (последняя версия)
- CocoaPods (если используется)

---

## 4. Сборка и запуск проекта

### 4.1 Запуск Android приложения

#### Через IDE:
Используйте конфигурацию запуска в Android Studio.

#### Через терминал:

**macOS / Linux:**
```bash
./gradlew :composeApp:assembleDebug
```

**Windows:**
```bash
.\gradlew.bat :composeApp:assembleDebug
```

---

### 4.2 Запуск iOS приложения

#### Вариант 1 (рекомендуется):
Открыть проект в Xcode:

```
iosApp/
```

И запустить сборку через Xcode.

#### Вариант 2:
Использовать run configuration в IDE (если настроено Kotlin Multiplatform plugin).

---

## 5. Архитектура проекта

Проект использует модульную архитектуру:

- **core** — базовые компоненты и логика
- **feature** — отдельные функциональные блоки (например, Movies)
- **composeApp** — UI слой на Compose Multiplatform

Пример разделения ответственности:

- UI → Compose UI (commonMain)
- Business logic → core / feature
- Platform-specific code → androidMain / iosMain

---

## 6. Основные возможности приложения


Приложение включает:

### - Главную страницу приложения
<img width="350" height="600" alt="image" src="https://github.com/user-attachments/assets/b58d9ee8-970a-46b2-8c7a-7bec197a1133" />

### - Поиск фильма по названию
<img width="350" height="600" alt="image" src="https://github.com/user-attachments/assets/5ac7ad56-2eeb-4df6-b377-5fc191a71094" />

### - Просмотр списка актеров и возможность оставить отзыв
<img width="350" height="600" alt="image" src="https://github.com/user-attachments/assets/8f944eed-6bdd-4dff-8ddb-0c39c2777925" />

### - Похожие фильмы
<img width="350" height="600" alt="image" src="https://github.com/user-attachments/assets/a030e69e-c313-46a7-92e8-dbea9693eaa4" />

### - Настройки поиска
<img width="350" height="600" alt="image" src="https://github.com/user-attachments/assets/7a3bf31c-a3da-4d7e-8b00-df68c441b0e0" />

### - Возможность смены оформления
<img width="350" height="600" alt="image" src="https://github.com/user-attachments/assets/6e3662d2-ff84-4497-8d43-0c3d7ba17ec4" />

### - Коллекции фильмов
<img width="350" height="600" alt="image" src="https://github.com/user-attachments/assets/7be4d2b0-94f6-4c39-abd3-e68bddc0c5de" />




---

## 7. История изменений (кратко)

- Refactoring архитектуры пакетов
- Обновление логики Movies
- Переработка domain layer
- Добавление room-подобной логики

---

## 8. Возможные проблемы

### Android не собирается
- Проверьте JDK версии
- Выполните `./gradlew clean`

### iOS не запускается
- Проверьте Xcode version
- Убедитесь, что открываете `iosApp` в Xcode

---

## 9. Контакты / поддержка

Проект поддерживается в рамках учебной/разработческой среды.

---

## 10. Примечание

Это мультиплатформенное приложение, поэтому часть логики может отличаться между Android и iOS из-за особенностей платформ.

