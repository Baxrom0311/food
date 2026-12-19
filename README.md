# Food API

Django REST backend for nutrition tracking: a food database seeded from
**Open Food Facts**, meal logging, water logs, and AI analysis of meal photos.

[![Django](https://img.shields.io/badge/Django-REST-092E20?logo=django&logoColor=white)](config/)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)](Dockerfile)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## Apps

| App | Responsibility |
|---|---|
| `users` | Custom user model, plus `calculators.py` — BMR / TDEE / macro targets |
| `food` | Food items and categories; `openfoodfacts.py` imports from the public database |
| `meals` | Meal and water logs; `ai_analysis.py` estimates contents from a photo |
| `nutrition` | Derived nutrition figures |
| `analytics` | Aggregates and reporting |

Settings are split into `base` / `development` / `production` under
`config/settings/`, with matching requirement files in `requirements/`.

## Run

```bash
cp .env.example .env
pip install -r requirements/development.txt
python manage.py migrate
python manage.py seed_foods        # import from Open Food Facts
python manage.py create_demo       # demo user and sample logs
python manage.py runserver
```

`check_db.py` verifies connectivity before a deploy; `build.sh` and `start.sh` are
the container entry points.

This backend also ships inside
[nutriplan-uz](https://github.com/Baxrom0311/nutriplan-uz) together with its web client.

## License

MIT — see [LICENSE](LICENSE).
