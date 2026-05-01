Запуск сборки.
Перед запуском и настройкой сервера необходимо установить нужные программы:

1. Node JS v16.18.0 (ВАЖНО, на более новых версиях может не билдится проект)
Windows 32-bit Installer: https://nodejs.org/dist/v16.18.0/node-v16.18.0-x86.msi
Windows 64-bit Installer: https://nodejs.org/dist/v16.18.0/node-v16.18.0-x64.msi
2. Git-SCM - https://git-scm.com/
3. XAMPP - https://www.apachefriends.org/
4. HeidiSQL - https://www.heidisql.com/
5. Перезагрузить компьютер.

Установка сервера:
1. Распаковать папку с сервером в директорию без кириллицы в пути
2. Открыть распакованную папку с сервером, по пустому месту в папке нажать Shift + ПКМ
3. Выбрать "Открыть окно PowerShell здесь"
4. Поочередно ввести команды из списка ниже:
npm install

cd react
npm install

cd ..
npm run build
5. В xampp control panel запустить Apache и MySQL
6. С помощью phpmyadmin или HeidiSQL импортируем дамп бд, файл crp_db.sql в папке с сервером
7. В файле conf.json указываем данные от БД и данные от почты (чтобы отправлялись письма с кодами подтверждения)
Если почта гугл, то в настройках должна быть включена двухэтапная аутентификация, а в настройках безопасности нужно создать пароль приложения.
Пароль приложения прописать в conf.json в поле "emailPass"
8. Запустить сервер с помощью файла ragemp-server.exe
9. Дождаться сообщения в консоли "Все модули загружены"
Важно: после первого запуска сервера нужно закрыть консоль и запустить снова, чтобы появился файл .listcache в папке client_packages

Установка завершена. После перезагрузки компьютера нужно будет включать MySQL в XAMPP панели
---

Редактировать клиент в папке - client_files
Редактировать сервер в папке - packages
DLC в папке - client_files/game_resources/dlcpacks

Если на гта выйдет обновление, то скачать новый gameconfig.xml отсюда: https://github.com/pnwparksfan/gameconfig
Вставить сюда - client_files/game_resources/common/data
