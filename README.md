# Luma 2.0.1

Каталог приложений для Windows и Linux. Выберите несколько программ и установите их за один раз. В разделе «Мои приложения» можно проверить обновления или удалить программу.

## Скачать

| Система | Файл |
| --- | --- |
| Windows 10 и 11 | [Luma.exe](https://github.com/d6726174-stack/Luma/releases/download/v2.0.1/Luma-2.0.1.exe) |
| Debian 12 · amd64 | [Пакет DEB](https://github.com/d6726174-stack/Luma/releases/download/v2.0.1/luma-linux_2.0.1-1_debian12_amd64.deb) |
| Debian 13 · amd64 | [Пакет DEB](https://github.com/d6726174-stack/Luma/releases/download/v2.0.1/luma-linux_2.0.1-1_debian13_amd64.deb) |
| Arch Linux · x86_64 · Python 3.14 | [Пакет pacman](https://github.com/d6726174-stack/Luma/releases/download/v2.0.1/luma-linux-2.0.1-1-x86_64.pkg.tar) |

[Все файлы релиза](https://github.com/d6726174-stack/Luma/releases/tag/v2.0.1) · [Контрольные суммы SHA-256](https://github.com/d6726174-stack/Luma/releases/download/v2.0.1/SHA256SUMS.txt)

## Windows

Откройте скачанный EXE от обычного пользователя. Для работы нужны интернет, .NET Framework 4.8 и WinGet из «Установщика приложений» Microsoft. Отдельные установщики запрашивают подтверждение или права администратора. Некоторые карточки ведут на сайт издателя. Zapret скачивается отдельно и по умолчанию только распаковывается.

## Linux

Откройте терминал в папке с загруженным файлом. Выполните команду для своей системы.

**Debian 12**

```sh
sudo apt install ./luma-linux_2.0.1-1_debian12_amd64.deb
```

**Debian 13**

```sh
sudo apt install ./luma-linux_2.0.1-1_debian13_amd64.deb
```

**Arch Linux**

```sh
sudo pacman -U ./luma-linux-2.0.1-1-x86_64.pkg.tar
```

Запустите Luma из меню приложений или командой `luma-linux` от обычного пользователя. Нужны графический рабочий стол, X11 или XWayland и агент polkit. Сборки содержат байт-код для системного Python 3.11 в Debian 12, 3.13 в Debian 13 и 3.14 в Arch.

Каталог зависит от дистрибутива и доступности пакетов. **В Arch установка или обновление программ через Luma запускает полное обновление системы** через `pacman -Syu`. В Debian используются пакеты main.

## О сборках

Файлы не подписаны. Linux-пакеты проверены по структуре и индексам репозиториев, установка на реальных системах Linux пока не проверена. Для скачивания приложения используйте файлы из таблицы. Автоматические архивы GitHub содержат только документацию и лицензии.

Значки интерфейса — [Lucide](https://github.com/d6726174-stack/Luma/blob/HEAD/licenses/Lucide.txt). Логотипы EA и Ubisoft — [Simple Icons](https://simpleicons.org/). Дополнительные списки доменов Windows — [V2Ray](https://github.com/d6726174-stack/Luma/blob/HEAD/licenses/V2Ray.txt). Названия и логотипы программ принадлежат их владельцам.
