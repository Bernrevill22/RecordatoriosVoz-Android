# 🎙️ Recordatorios de Voz

App nativa de Android para guardar tareas dictándolas al micrófono, con alarmas exactas y persistencia local.

## ✨ Características

- 🗣️ **Reconocimiento de voz:** guarda tareas dictando directamente al micrófono.
- 📂 **Categorías:** organiza pendientes por Universidad, SystemKW o Personal.
- 🔔 **Alarmas exactas:** programación de notificaciones con `AlarmManager`, incluso después de reiniciar el dispositivo.
- 🌙 **Modo oscuro:** interfaz minimalista diseñada para el ahorro de batería.
- 📦 **Persistencia local:** base de datos con **Room**.

## 🛠️ Tecnologías

- **Lenguaje:** Kotlin 2.0.0
- **UI:** Jetpack Compose con Material 3 (Compose BOM 2024.05.00)
- **Base de datos:** Room 2.6.1 con KSP
- **Asincronía:** Kotlin Coroutines
- **Build:** Android Gradle Plugin 8.4.0
- **SDK:** compileSdk / targetSdk 34, minSdk 26
- **Tests:** JUnit 4.13.2, Espresso 3.5.1, Compose UI Test

## 📋 Requisitos

- Android Studio (versión compatible con AGP 8.4.0)
- Android SDK 34
- JDK 17
- Un dispositivo o emulador Android con API 26 o superior

## 🚀 Instalación y ejecución

```bash
# Clona el repositorio
git clone https://github.com/Bernrevill22/RecordatoriosVoz-Android.git
cd RecordatoriosVoz-Android

# Compila el APK de depuración
./gradlew assembleDebug

# O instala directamente en un dispositivo conectado
./gradlew installDebug
```

También puedes abrir el proyecto en Android Studio y pulsar **Run**.

## 🔐 Permisos

La app solicita los siguientes permisos:

| Permiso | Uso |
|---|---|
| `RECORD_AUDIO` | Reconocimiento de voz |
| `POST_NOTIFICATIONS` | Mostrar las alarmas de los recordatorios |
| `SCHEDULE_EXACT_ALARM` | Programar alarmas exactas |
| `RECEIVE_BOOT_COMPLETED` | Reprogramar alarmas tras reiniciar el dispositivo |

## 📁 Estructura del proyecto

```
app/src/main/
├── AndroidManifest.xml
├── java/com/example/recordatoriosvoz/
│   ├── MainActivity.kt
│   ├── AlarmReceiver.kt
│   └── ui/
└── res/
```

## 👤 Autor

**Bernardo Hernández Bernal** — Ingeniero en Sistemas Computacionales

- GitHub: https://github.com/Bernrevill22
