

![CI](https://github.com/UndoWhynot/git-practice/actions/workflows/ci.yml/badge.svg)
![License](https://img.shields.io/badge/license-MIT-blue)
![Version](https://img.shields.io/badge/version-1.1.0-green)

Учебный проект по Git и GitHub: ветки, конфликты, CI, документация.
Внутри маленькая функция add с тестами, которые проверяет GitHub Actions.

git clone https://github.com/UndoWhynot/git-practice.git
cd git-practice
pip install -r requirements.txt

from app import add

print(add(2, 3))  # 5
Запуск тестов: pytest

| Возможность | Статус |
|---|---|
| Функция add | ✅ |
| Тесты и CI с матрицей 3.11 / 3.12 | ✅ |
| REST API (TODO) | 🚧 |
| Веб-интерфейс | ❌ |


- [Wiki](https://github.com/UndoWhynot/git-practice/wiki)
- [Changelog](CHANGELOG.md)
- [API](docs/API.md)



MIT
