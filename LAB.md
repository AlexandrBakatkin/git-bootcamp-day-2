# LAB — день 2

Отчёт о выполнении домашнего задания дня 2 в рамках курса ["Интенсив по погружению в GIT"](https://slurm.io/git-intensive): настройка `gitconfig` и SSH, создание публичного репозитория, наполнение его служебными и стандартными файлами.

## Содержание

- [LAB — день 2](#lab--день-2)
  - [Содержание](#содержание)
  - [Настройка gitconfig](#настройка-gitconfig)
  - [SSH-ключ и подключение к GitHub](#ssh-ключ-и-подключение-к-github)
  - [Создание репозитория](#создание-репозитория)
  - [Служебные файлы](#служебные-файлы)
    - [`.gitignore`](#gitignore)
    - [`.gitattributes`](#gitattributes)
  - [Стандартные файлы и выбор лицензии](#стандартные-файлы-и-выбор-лицензии)
    - [Почему именно эта лицензия](#почему-именно-эта-лицензия)
  - [Markdown](#markdown)
  - [Финальный пуш](#финальный-пуш)

## Настройка gitconfig

Настроены параметры:
- user.name
- user.email
- init.defaultBranch - установлено значение main, вместо master
- core.editor - установлен редактор по-умолчанию - VS Code

Настроены alias'ы:
- alias.st=status
- alias.last=log -1 HEAD --stat
- alias.undo=reset HEAD~1 --mixed
- alias.lg=log --oneline --graph --all --decorate

Скриншот вывода `git config --global --list`:

![git config --global --list](screenshots/01-gitconfig.png)

Полный фрагмент моего конфига — в файле [`gitconfig.example`](gitconfig.example).

## SSH-ключ и подключение к GitHub

Использовался алгоритм `ed25519`, passphrase не использовал.

Скриншот ответа GitHub на `ssh -T git@github.com`:

![ssh -T git@github.com](screenshots/02-ssh.png)

Фрагмент моего `~/.ssh/config` — в файле [`ssh_config.example`](ssh_config.example).

## Создание репозитория

Была выбрана видимость Public, файлы README/license собирал локально вместе с остальными и пушил.

Скриншот свежесозданного репозитория:

![Создание репозитория](screenshots/03-repo-created.png)

## Служебные файлы

### `.gitignore`

Стек: `<Java>`. Выбрал, потому что на работе используется этот стек.

За основу взял шаблон с `https://www.toptal.com/developers/gitignore/api/java` и добавил/убрал правила для игнорирования секретов .env: .

### `.gitattributes`

Минимум — `* text=auto` для нормализации переносов строк между macOS/Linux и Windows, добавил дополнительные правила для Java:

```text
#General
* text=auto
# Java
*.java text
*.properties text
```

## Стандартные файлы и выбор лицензии

В корне лежат:

- [`README.md`](README.md) — визитка проекта.
- [`CHANGELOG.md`](CHANGELOG.md) — формат Keep a Changelog.
- [`LICENSE`](LICENSE) — выбранная лицензия.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — как контрибьютить.
- [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) — Contributor Covenant.
- [`SECURITY.md`](SECURITY.md) — политика раскрытия уязвимостей.

### Почему именно эта лицензия

- самый просто выбор для учебного проекта;
- позволяет другим изучать, копировать и использовать ваш код;
- требует сохранения вашего имени как автора и не дает разработчикам права судиться с вами.
Ссылка на дерево решений: https://choosealicense.com/licenses/mit/]

## Markdown

В этом отчёте и в `README.md` использованы:

- заголовки `H1`/`H2`/`H3`;
- оглавление в начале со ссылками на якоря;
- блоки кода с подсветкой (`bash`, `text`);
- сворачиваемый блок (см. ниже);
- ссылки на внешние URL.

<details>
<summary>Пример сворачиваемого блока</summary>

[FIXME: положите сюда что-нибудь полезное — например, пошаговую команду установки или подробный лог.]

</details>

## Финальный пуш

[FIXME: одним предложением — на какую ветку пушили (`main`), какие были предупреждения GitHub, как подтверждали что репо публичный.]

Терминал с пушем:

![git push](screenshots/04-push.png)

Главная страница репозитория после пуша:

![Главная страница репо](screenshots/05-rendered-readme.png)

