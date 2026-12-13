<p align="center">
<a href="README.md"><img src="https://img.shields.io/badge/English-18181b?style=for-the-badge&labelColor=09090b" alt="English"></a> <a href="README.ru.md"><img src="https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-27272a?style=for-the-badge&labelColor=09090b" alt="Русский"></a>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=09090b&height=124&text=AutoTyper&fontColor=f4f4f5&fontSize=44&desc=AvaToch&descAlignY=80&descColor=71717a" alt="AutoTyper">

# AutoTyper

Отправляйте подготовленный текст построчно в выбранное окно Windows.

<a href="https://github.com/AvaToch/AutoTyper/releases/latest"><img src="https://img.shields.io/badge/%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C-18181b?style=for-the-badge&labelColor=09090b" alt="Скачать"></a> <a href="https://github.com/AvaToch/AutoTyper/releases"><img src="https://img.shields.io/badge/Windows%20x64-27272a?style=for-the-badge&labelColor=09090b" alt="Windows x64"></a>

## Архитектура

Контроллер Python связывает редактор WebView2 с буфером Win32 и вводом Unicode. При ошибке записи в буфер программа отменяет вставку до отправки Ctrl+V.

## Системные требования и ограничения

Windows 11 x64 и WebView2. Некоторые приложения блокируют программный ввод. История буфера и сохранённый текст могут содержать данные. Не вводите пароли и личные сведения.

## Быстрый старт и руководство пользователя

1. Скачайте из одного релиза [AutoTyper.exe](https://github.com/AvaToch/AutoTyper/releases/latest/download/AutoTyper.exe) и [SHA256SUMS.txt](https://github.com/AvaToch/AutoTyper/releases/latest/download/SHA256SUMS.txt). В PowerShell сравните хеш с записью для этого файла. При расхождении остановитесь.

   ```powershell
   Get-FileHash .\AutoTyper.exe -Algorithm SHA256
   ```

2. Сохраните портативный EXE в отдельную папку. Откройте Блокнот, запустите AutoTyper и выберите целевое окно. Добавьте две тестовые строки. Отключите автоматический Enter и поставьте один повтор.

3. Выберите вставку через Ctrl+V или посимвольный ввод Unicode. Настройте отсчёт, задержки строк и символов. Перед запуском проверьте фокус окна.

4. F6 по умолчанию запускает и останавливает задание. Esc прерывает активный ввод. Проверьте результат перед включением Enter или повторов.

5. Остановите ввод и закройте приложение. Скопируйте `%APPDATA%\AutoTyper\data.json` перед переименованием для сброса настроек и текста. Чтобы удалить приложение, удалите EXE.

## Обратная связь и сообщения об ошибках

Укажите версию программы, сборку Windows, шаги воспроизведения, ожидаемый и фактический результат. Уберите ключи, личные пути и данные из снимков и логов.

[ambroztimur@gmail.com](mailto:ambroztimur@gmail.com) · [GitHub Issues](https://github.com/AvaToch/AutoTyper/issues) · [Telegram @avatoch](https://t.me/avatoch)

Copyright (c) 2026 AvaToch - [All Rights Reserved](LICENSE)
