# Отчёт по комнате: TryHackMe Windows PowerShell

## 🎯 Контекст и цель
**Платформа:** TryHackMe
**Путь:** Cyber Security 101
**Сложность:** Начальный (Easy)
**Цель:** Изучить PowerShell как объектно-ориентированную оболочку, освоить командлеты, конвейер, работу с процессами, службами, сетью, хешами и ADS.

## 🛠 Инструменты и методы
- **Навигация и файлы:** Get-ChildItem, Set-Location, New-Item, Remove-Item, Copy-Item, Move-Item, Get-Content
- **Справка и команды:** Get-Command, Get-Help, Get-Alias, Find-Module, Install-Module
- **Система:** Get-ComputerInfo, Get-LocalUser
- **Сеть:** Get-NetIPConfiguration, Get-NetIPAddress, Get-NetTCPConnection
- **Процессы и службы:** Get-Process, Get-Service
- **Безопасность:** Get-FileHash, Get-Item -Stream *
- **Конвейер:** |, Where-Object, Sort-Object, Select-Object, Select-String
- **Удалённое выполнение:** Invoke-Command

## 🔍 Ключевые находки и анализ

### 1. Объекты и командлеты
- PowerShell возвращает объекты, а не текст.
- Командлеты имеют синтаксис Глагол-Существительное: Get-Content, Set-Location, Remove-Item.
- Псевдонимы: dir → Get-ChildItem, cd → Set-Location, type → Get-Content.

### 2. Работа с файлами и папками
- Get-ChildItem — список содержимого, -Path — путь, -Recurse — рекурсивно.
- New-Item — создание файла/папки, -ItemType Directory/File.
- Remove-Item — удаление, Copy-Item/Move-Item — копирование/перемещение.
- Get-Content — чтение текстового файла.

### 3. Конвейер
- | передаёт объекты между командлетами.
- Sort-Object Length — сортировка по размеру.
- Where-Object -Property Extension -eq ".txt" — фильтр по свойству.
- Select-Object Name,Length — выбор свойств.
- Select-String — поиск текста (аналог grep/findstr).

### 4. Системная и сетевая информация
- Get-ComputerInfo — аналог systeminfo, но подробнее.
- Get-LocalUser — список локальных учётных записей.
- Get-NetIPConfiguration / Get-NetIPAddress — аналог ipconfig.
- Get-NetTCPConnection — TCP-соединения, OwningProcess — PID процесса.

### 5. Процессы, службы, хеши, ADS
- Get-Process — процессы (PID, CPU, память).
- Get-Service — службы (Running/Stopped).
- Get-FileHash — SHA256 хеш файла.
- Get-Item -Stream * — потоки файла (ADS), :$DATA — обычное содержимое.

### 6. Удалённое выполнение
- Invoke-Command -ComputerName <имя> -ScriptBlock { <команда> } — выполнить команду на удалённой машине.

### 7. Практика
- Найден пользователь p1r4t3, его девиз: "A merry life and a short one."
- Найден флаг: THM{p34rlInAsh3ll}
- Хеш файла с флагом: <71FC5EC11C2497A32F8F08E61399687D90ABE6E204D2964DF589543A613F3E08>
- Найдена подменённая служба (p1r4t3-s-compass)

## 📊 Итоги и выводы
- PowerShell — объектно-ориентированная оболочка, мощнее CMD.
- Конвейер позволяет строить цепочки обработки данных.
- Get-NetTCPConnection связывает соединения с процессами через OwningProcess.
- Get-FileHash и ADS важны для реагирования на инциденты.
- Invoke-Command — ключевой инструмент удалённого управления (и для атакующих тоже).

## ✅ Результат
Комната пройдена. Флаг: THM{p34rlInAsh3ll}. Закреплены навыки PowerShell для ИБ.
