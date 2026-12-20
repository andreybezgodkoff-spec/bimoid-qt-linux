# Bimoid Qt

Клиент мессенджера Bimoid для протокола OBIMP под Linux.

## О проекте

Клиент создан для работы в корпоративных сетях, где используется мессенджер Bimoid,
и собран под Astra Linux (Debian-based).

- Платформа: Linux (Debian, ALT Linux), Qt Widgets.
- Протокол: OBIMP

## Возможности

- вход по паролю;
- список контактов, статусы;
- обмен сообщениями с отчётами о доставке;
- уведомления о наборе;
- запросы и отзывы авторизации;
- офлайн-сообщения;
- локальная история переписки;
- передача файлов (BEX 0x0007);
- эмодзи (UTF-8);
- автозапуск при старте системы;
- отправка скриншота в один клик;
- выбор темы оформления / theme selection;
- мульти-рассылка сообщений / multi-broadcast messaging;
- аватары
- карточка профиля

## Не реализовано

- шифрование;
- настройка транспортов.

## Установка

Скачайте `.deb`-пакет со страницы [Releases](https://github.com/andreybezgodkoff-spec/bimoid-qt-linux/releases/tag/v1.0.9) и установите:

```bash
sudo dpkg -i bimoidqt_1.0.9_amd64.deb
```
Если при установке не хватило зависимостей, выполните:
```bash
sudo apt install -f
```
ALT Linux
```bash
sudo rpm -i bimoidqt-1.0.9-alt1.x86_64.rpm
# или через apt-get:
sudo apt-get install ./bimoidqt-1.0.9-alt1.x86_64.rpm
