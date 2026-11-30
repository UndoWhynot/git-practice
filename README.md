# git-practice

![CI](https://github.com/UndoWhynot/git-practice/actions/workflows/ci.yml/badge.svg)
![License](https://img.shields.io/badge/license-MIT-blue)
![Version](https://img.shields.io/badge/version-1.1.0-green)
![Python](https://img.shields.io/badge/python-3.11%20%7C%203.12-blue)

Учебный проект по Git и GitHub: ветки, конфликты, CI, документация.
Внутри маленькая функция add с тестами, которые проверяет GitHub Actions.

## Установка

git clone https://github.com/UndoWhynot/git-practice.git
cd git-practice
pip install -r requirements.txt
## Использование

from app import add

print(add(2, 3))  # 5
Запуск тестов: pytest

## Возможности

| Возможность | Статус |
|---|---|
| Функция add | ✅ |
| Тесты и CI с матрицей 3.11 / 3.12 | ✅ |
| REST API (TODO) | 🚧 |
| Веб-интерфейс | ❌ |

## Документация

- [Wiki](https://github.com/UndoWhynot/git-practice/wiki)
- [Changelog](CHANGELOG.md)
- [API](docs/API.md)
- [Сайт проекта](https://undowhynot.github.io/git-practice/)
## Contributing

Предлагайте изменения через Pull Request: создайте ветку, внесите правки,
дождитесь зелёного CI и откройте PR в main.

## Лицензия

MIT
