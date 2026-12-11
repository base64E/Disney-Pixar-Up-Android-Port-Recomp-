# Disney•Pixar Up — Android Port (Recomp)

<p align="center">
  <strong>A native Android recompilation project of Disney•Pixar Up (PlayStation 2).</strong>
  <br/>
  Developed by <strong>base64E</strong>
</p>

<p align="center">
  <a href="#қазақша">🇰🇿 Қазақша</a> ·
  <a href="#english">🇬🇧 English</a> ·
  <a href="#русский">🇷🇺 Русский</a>
</p>

---

<a id="қазақша"></a>
## 🇰🇿 Қазақша

**Disney•Pixar Up — Android Port (Recomp)** — PlayStation 2 платформасындағы Disney•Pixar Up ойынын Android құрылғыларына нативті рекомпиляция арқылы бейімдеу жобасы.

Жобаның мақсаты — PS2 ойынының рекомпиляцияланған кодын Android жүйесінде нативті түрде орындау және графикалық жүйені Android ортасына бейімдеу.

### ⚙️ Технологиялар

- **ps2-native-recomp** — PlayStation 2 кодының нативті рекомпиляциясы.
- **PCSX2 GS** — PlayStation 2 графикалық жүйесі.
- **C++** — нативті қозғалтқыш және Android интеграциясы.
- **Kotlin** — Android қолданбасының интерфейсі.
- **JNI** — Kotlin және C++ арасындағы байланыс.
- **Vulkan** — графикалық құрылғы мен рендеринг интерфейсі.

### 🎯 Жобаның мақсаттары

- Android құрылғыларында нативті орындауды қамтамасыз ету.
- ARM64 архитектурасын қолдау.
- PS2 графикасын Android жүйесіне бейімдеу.
- Сенсорлық басқаруды қолдау.
- Өнімділік пен тұрақтылықты оңтайландыру.
- Ойынның түпнұсқа көрінісі мен атмосферасын сақтау.

### 📊 Даму мәртебесі

**Experimental · Work in Progress**

- [x] PS2 кодының рекомпиляциясын интеграциялау
- [x] Android APK құрастыру
- [x] ARM64 нативті кітапханаларын жинақтау
- [x] Android жүйесінде Vulkan құрылғысы мен графикалық swap chain құру
- [ ] Graphics Synthesizer тұрақтылығын түзету
- [ ] Өнімділікті оңтайландыру
- [ ] Ойын процесін толық тестілеу

**Қазіргі шектеу:** APK құрастырылады және қолданба ашылады, алайда PLAY басылғаннан кейін графикалық жүйеде қате болып, қолданба жабылады. Бұл мәселе әзірге зерттеліп жатыр.

### 💿 Ойын файлдары

Ойынның ISO файлы репозиторийге қосылмайды. Оны пайдаланушы өз құрылғысына бөлек орналастыруы керек.

### 🤝 Үлес қосу

Қателер туралы хабарламалар мен техникалық ұсыныстар құпталады.

---

<a id="english"></a>
## 🇬🇧 English

**Disney•Pixar Up — Android Port (Recomp)** is a project focused on bringing the PlayStation 2 version of Disney•Pixar Up to Android devices through native recompilation.

The goal is to execute the recompiled PS2 game code natively on Android and adapt the graphics subsystem to the Android environment.

### ⚙️ Technologies

- **ps2-native-recomp** — native recompilation of PlayStation 2 code.
- **PCSX2 GS** — PlayStation 2 graphics subsystem.
- **C++** — native runtime and Android integration.
- **Kotlin** — Android application interface.
- **JNI** — communication between Kotlin and C++.
- **Vulkan** — graphics device and rendering interface.

### 🎯 Project Goals

- Native execution on Android devices.
- ARM64 architecture support.
- Adaptation of PS2 graphics for Android.
- Touchscreen controls.
- Performance and stability improvements.
- Preservation of the original game's visual style and atmosphere.

### 📊 Development Status

**Experimental · Work in Progress**

- [x] PS2 code recompilation integrated
- [x] Android APK build support
- [x] ARM64 native libraries
- [x] Vulkan device and graphics swap chain initialization on Android
- [ ] Graphics Synthesizer stability fixes
- [ ] Performance optimization
- [ ] Complete gameplay testing

**Current limitation:** The APK builds and the application opens, but pressing PLAY causes a crash in the graphics subsystem. The issue is currently under investigation.

### 💿 Game Files

The game ISO is not included in this repository. Users must provide their own game image separately.

### 🤝 Contributing

Bug reports and technical suggestions are welcome.

---

<a id="русский"></a>
## 🇷🇺 Русский

**Disney•Pixar Up — Android Port (Recomp)** — проект по переносу версии Disney•Pixar Up для PlayStation 2 на Android с использованием нативной рекомпиляции.

Цель проекта — нативное выполнение рекомпилированного кода PS2 на Android и адаптация графической подсистемы для Android-среды.

### ⚙️ Технологии

- **ps2-native-recomp** — нативная рекомпиляция кода PlayStation 2.
- **PCSX2 GS** — графическая подсистема PlayStation 2.
- **C++** — нативная среда выполнения и интеграция с Android.
- **Kotlin** — интерфейс Android-приложения.
- **JNI** — взаимодействие между Kotlin и C++.
- **Vulkan** — графическое устройство и интерфейс рендеринга.

### 🎯 Цели проекта

- Нативное выполнение на Android-устройствах.
- Поддержка архитектуры ARM64.
- Адаптация графики PS2 для Android.
- Поддержка сенсорного управления.
- Оптимизация производительности и стабильности.
- Сохранение оригинального визуального стиля и атмосферы игры.

### 📊 Статус разработки

**Experimental · Work in Progress**

- [x] Интеграция рекомпиляции кода PS2
- [x] Поддержка сборки Android APK
- [x] Нативные библиотеки ARM64
- [x] Инициализация Vulkan-устройства и графической swap chain на Android
- [ ] Исправление стабильности Graphics Synthesizer
- [ ] Оптимизация производительности
- [ ] Полное тестирование игрового процесса

**Текущее ограничение:** APK собирается, приложение запускается, однако после нажатия PLAY происходит сбой графической подсистемы и приложение закрывается. Проблема находится в стадии исследования.

### 💿 Файлы игры

ISO-образ игры не включён в репозиторий. Пользователь должен предоставить собственный образ отдельно.

### 🤝 Участие в проекте

Приветствуются сообщения об ошибках и технические предложения.

---

<p align="center">
  <strong>Disney•Pixar Up — Android Port (Recomp)</strong>
  <br/>
  Developed by <strong>base64E</strong>
  <br/>
  <sub>Native Recompilation · Android · ARM64</sub>
</p>
