# Luma

**Arch Linux 2.0.4** · Исправлено пустое окно Кадра. После установки Кадр открывается автоматически.

**Windows и Debian 2.0.3**

Каталог приложений для Windows и Linux. Выберите несколько программ и установите их за один раз. В разделе «Мои приложения» можно проверить обновления или удалить программу.

## Новое в 2.0.3

Исправлена иконка Кадра в каталоге Windows и Linux.

## Возможности

[Кадр](https://github.com/d6726174-stack/Kadr/releases) загружается напрямую из GitHub Releases. В Windows x64 откройте «Медиа» и выберите «Кадр · Kadr». Luma проверяет SHA-256, распаковывает portable-версию в отдельную папку и создаёт ярлык в меню «Пуск». Предыдущие папки сохраняются. В Linux откройте «Графика» и выберите релиз на карточке Kadr.

В Arch Linux появился раздел [Zapret Linux](https://github.com/gdgdgdgeo10-svg/zapret-linux/releases). Выберите релиз, подтвердите установку и запустите командой `zapret-linux`. Для Debian издатель пакет не публикует. В Windows остаётся отдельная сборка Flowseal.

Для пакетов GitHub Luma сверяет SHA-256 из метаданных релиза. В Linux скачанный файл устанавливается через pacman -U или APT. Для остальных приложений Arch по-прежнему используется полное обновление системы. Установка сторонних пакетов требует доверия к издателю.

## Скачать

| Система | Файл |
| --- | --- |
| Windows 10 и 11 | [Luma.exe](https://github.com/d6726174-stack/Luma/releases/download/v2.0.3/Luma-2.0.3.exe) |
| Debian 12 · amd64 | [Пакет DEB](https://github.com/d6726174-stack/Luma/releases/download/v2.0.3/luma-linux_2.0.3-1_debian12_amd64.deb) |
| Debian 13 · amd64 | [Пакет DEB](https://github.com/d6726174-stack/Luma/releases/download/v2.0.3/luma-linux_2.0.3-1_debian13_amd64.deb) |
| Arch Linux · x86_64 · Python 3.14 | [Пакет pacman](https://github.com/d6726174-stack/Luma/releases/download/v2.0.4/luma-linux-2.0.4-1-x86_64.pkg.tar) |

[Все релизы](https://github.com/d6726174-stack/Luma/releases)

## Windows

Откройте скачанный EXE от обычного пользователя. Для работы нужны интернет, .NET Framework 4.8 и WinGet из «Установщика приложений» Microsoft. Отдельные установщики запрашивают подтверждение или права администратора. Некоторые карточки ведут на сайт издателя. Zapret скачивается отдельно и по умолчанию только распаковывается.

## Linux

Откройте терминал в папке с загруженным файлом. Выполните команду для своей системы.

**Debian 12**

```sh
sudo apt install ./luma-linux_2.0.3-1_debian12_amd64.deb
```

**Debian 13**

```sh
sudo apt install ./luma-linux_2.0.3-1_debian13_amd64.deb
```

**Arch Linux**

```sh
sudo pacman -U ./luma-linux-2.0.4-1-x86_64.pkg.tar
```

Запустите Luma из меню приложений или командой `luma-linux` от обычного пользователя. Нужны графический рабочий стол, X11 или XWayland и агент polkit. Сборки содержат байт-код для системного Python 3.11 в Debian 12, 3.13 в Debian 13 и 3.14 в Arch.

Каталог зависит от дистрибутива и доступности пакетов. **В Arch установка или обновление программ из core и extra запускает полное обновление системы** через `pacman -Syu`. В Debian каталог main дополнен Kadr с GitHub.

## О сборках

Файлы не подписаны. Linux-пакеты проверены по структуре и индексам репозиториев, установка на реальных системах Linux пока не проверена. Для скачивания приложения используйте файлы из таблицы. Автоматические архивы GitHub содержат только документацию и лицензии.

Значки интерфейса — [Lucide](https://github.com/d6726174-stack/Luma/blob/HEAD/licenses/Lucide.txt). Логотипы EA и Ubisoft — [Simple Icons](https://simpleicons.org/). Дополнительные списки доменов Windows — [V2Ray](https://github.com/d6726174-stack/Luma/blob/HEAD/licenses/V2Ray.txt). Названия и логотипы программ принадлежат их владельцам.

