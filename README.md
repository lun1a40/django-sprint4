# Блогикум. Часть 3

Учебный блог на Django. Пользователи публикуют записи с изображениями,
планируют публикации на будущее и оставляют комментарии. Авторы могут
редактировать или удалять собственные материалы.

## Локальный запуск

Для запуска потребуется Python 3.12. Из корня проекта выполните следующие команды.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python blogicum/manage.py migrate
python blogicum/manage.py runserver
```

Откройте [главную страницу](http://127.0.0.1:8000/). Чтобы создать категории
или местоположения, выполните `python blogicum/manage.py createsuperuser`
и войдите в [панель администратора](http://127.0.0.1:8000/admin/).
На пустой базе для знакомства с проектом можно загрузить учебные записи
командой `python blogicum/manage.py loaddata db.json`.

Изображения сохраняются в `blogicum/media/`. Письма для восстановления
пароля можно открыть в `blogicum/sent_emails/`.

## Проверка

В активном виртуальном окружении запустите `python -m pytest` из корня
проекта. Тесты и шаблоны взяты из
[репозитория курса](https://github.com/yandex-praktikum/django-sprint4).
