<p align="center">
<a href="README.md"><img src="https://img.shields.io/badge/English-18181b?style=for-the-badge&labelColor=09090b" alt="English"></a> <a href="README.ru.md"><img src="https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-27272a?style=for-the-badge&labelColor=09090b" alt="Русский"></a>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=09090b&height=124&text=Voima&fontColor=f4f4f5&fontSize=44&desc=AvaToch&descAlignY=80&descColor=71717a" alt="Voima">

# Voima

Передавайте клипы в микрофон ME6S и слушайте микс в наушниках.

<a href="https://github.com/AvaToch/Voima/releases/latest"><img src="https://img.shields.io/badge/%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C-18181b?style=for-the-badge&labelColor=09090b" alt="Скачать"></a> <a href="https://github.com/AvaToch/Voima/releases"><img src="https://img.shields.io/badge/Windows%20x64-27272a?style=for-the-badge&labelColor=09090b" alt="Windows x64"></a>

## Архитектура

Панель Tauri и React управляет движком Rust, библиотекой SQLite и модулем обработки звука Windows (APO). Медиа декодирует FFmpeg.

## Системные требования и ограничения

Windows 11 x64, WebView2, наушники и ME6S с частотой 48 кГц. Сборка привязана к конкретному ID аудиовхода. Даже у другого ME6S он может отличаться. При несовпадении не подключайте APO.

## Быстрый старт и руководство пользователя

1. Скачайте из одного релиза [Voima-Setup-x64.exe](https://github.com/AvaToch/Voima/releases/latest/download/Voima-Setup-x64.exe) и [SHA256SUMS.txt](https://github.com/AvaToch/Voima/releases/latest/download/SHA256SUMS.txt). В PowerShell сравните хеш с записью для этого файла. При расхождении остановитесь.

   ```powershell
   Get-FileHash .\Voima-Setup-x64.exe -Algorithm SHA256
   ```

2. Установите и откройте Voima. В настройках выберите выход WASAPI. Импортируйте короткий клип как копию или ссылку на оригинал. Сначала прослушайте локально.

3. В игре оставьте вход ME6S. Если APO неактивен, завершите звонки, нажмите «Подключить» и подтвердите UAC. Служба Windows Audio перезапустится. Громкость мониторинга регулируется отдельно, по умолчанию 75%.

4. Ctrl+F7 начинает и завершает запись. Ctrl+F8 играет последнюю запись один раз, Ctrl+F9 запускает повтор. Alt+Esc останавливает воспроизведение и мониторинг, запись продолжается. Чтобы вернуть системное сочетание, переназначьте его в настройках.

5. Экспортируйте библиотеку в ZIP и выйдите через трей. Для отката снова откройте установщик. Для удаления сначала выполните `.\Voima.SetupHelper.exe remove` в PowerShell администратора из папки приложения, затем нажмите «Удалить» в установщике. Откат сохраняет APO и библиотеку. ZIP восстанавливается в пустую библиотеку.

## Обратная связь и сообщения об ошибках

Укажите версию программы, сборку Windows, шаги воспроизведения, ожидаемый и фактический результат. Уберите ключи, личные пути и данные из снимков и логов.

[ambroztimur@gmail.com](mailto:ambroztimur@gmail.com) · [GitHub Issues](https://github.com/AvaToch/Voima/issues) · [Telegram @avatoch](https://t.me/avatoch)

Copyright (c) 2026 AvaToch - [All Rights Reserved](LICENSE)
