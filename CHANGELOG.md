# ReplayForge 0.10.0

## Russian

**Что нового:**
- Добавлен выбор формата экспорта: MP4, MKV и MP3.
- Теперь можно сохранять только звук из видео с учётом обрезки, выбранных дорожек и настроек аудио.
- Добавлено всплывающее уведомление о выходе новой версии.
- В верхней части приложения и меню трея теперь отображается доступное обновление с номером версии.
- Текущая версия приложения отображается в заголовке окна.
- Исправлена читаемость всплывающих подсказок при использовании светлой темы Windows.

## English

**What's new:**
- Added export format selection: MP4, MKV and MP3.
- You can now export audio only, preserving trimming, selected tracks and audio adjustments.
- Added a pop-up notification when a new version is available.
- Available updates and their version numbers are now displayed in the application header and system tray menu.
- The current application version is now displayed in the window title.
- Fixed tooltip readability when using the Windows light theme.

# ReplayForge 0.8.4

## Russian

- Если микрофон появляется не сразу после запуска ReplayForge, повтор дождётся его и запустится автоматически.
- Если Windows изменила идентификатор выбранного микрофона, ReplayForge восстановит выбор, когда найдёт ровно одно устройство с тем же именем.
- Недоступный микрофон больше не подсвечивается как «По умолчанию».
- При попытке сохранить откат уведомление различает три ситуации: повтор не запущен, буфер ещё набирается или микрофон недоступен.

## English

- If the microphone isn’t available when ReplayForge opens, replay starts automatically once it becomes available.
- If Windows changes the selected microphone’s device ID, ReplayForge restores the selection when exactly one available device has the same name.
- An unavailable microphone is no longer highlighted as the default device.
- When you try to save a replay, the notification distinguishes between replay not running, the buffer still filling, and the microphone being unavailable.

# ReplayForge 0.8.3

## Russian

- Улучшена совместимость с Windows 10/11 и разными видеокартами.
- Улучшено восстановление записи и повтора после сбоев видеоустройства.
- Исправлен вылет после переустановки драйвера NVIDIA.
- Исправлена потеря временно недоступных приложений в микшере, убраны лишние системные источники.
- Исправлены построение звуковых волн и сохранение позиции просмотра при сворачивании.
- При отказе аппаратного кодировщика экспорт может продолжиться через процессор.
- Уведомления приведены к единому виду и показываются на основном мониторе.
- Добавлен запуск повтора вместе с программой, отдельно от автозапуска Windows.
- К выпуску приложены исходники, лицензии и инструкции сборки.

## English

- Improved compatibility with Windows 10/11 and different GPUs.
- Improved recording and replay recovery after capture-device failures.
- Fixed a crash after reinstalling the NVIDIA driver.
- Fixed temporarily unavailable applications disappearing from the mixer and removed unwanted system sources.
- Fixed audio waveform generation and playback-position retention when minimizing.
- Export can fall back to CPU encoding if the hardware encoder fails.
- Unified notifications and placed them on the primary monitor.
- Added replay startup with the application, independently of Windows startup.
- Included source code, licenses, and build instructions.

# ReplayForge 0.7.0

## Russian

- Список изменений обновления показывается на русском или английском в зависимости от языка интерфейса.
- В разделе «Обратная связь» добавлена ссылка на GitHub ReplayForge.

## English

- Update release notes now follow the interface language: Russian or English.
- Added the ReplayForge GitHub link to Feedback settings.

# ReplayForge 0.6.2

- Исправлено восстановление окна после полноэкранного просмотра.
- Улучшено восстановление аудиопотока при сбросе часов и смене устройств.
- Улучшена диагностика записи звука.
- Добавлены обновления через GitHub, горячая клавиша открытия окна и раздел обратной связи.
