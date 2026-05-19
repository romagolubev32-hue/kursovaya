TeamFinder
TeamFinder — это веб-приложение, позволяющее разработчикам, дизайнерам и другим специалистам находить команду для совместной работы над pet-проектами.

Пользователи могут:
создавать проекты
присоединяться к проектам других пользователей
управлять своим профилем
добавлять навыки
находить участников по навыкам

Используемые технологии:
Python 3
Django
PostgreSQL
HTML / CSS / JavaScript
AJAX (для работы с навыками без перезагрузки страницы)

Запуск проекта локально

1. Клонирование репозитория

git clone <ссылка_на_репозиторий>

2. Создание виртуального окружения

python -m venv venv

Активация:
Windows:

venv\Scripts\activate
Mac/Linux:

source venv/bin/activate

3. Установка зависимостей
pip install -r requirements.txt

 4. Настройка переменных окружения
Создай файл .env в корне проекта и вставь:

env
DJANGO_SECRET_KEY=your_secret_key
DJANGO_DEBUG=True
DJANGO_ALLOWED_HOSTS=127.0.0.1,localhost

POSTGRES_DB=team_finder
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_password
POSTGRES_HOST=localhost
POSTGRES_PORT=5432

5. Применение миграций
python manage.py makemigrations
python manage.py migrate

6. Создание тестовых данных
python manage.py seed_data

Будут созданы:
пользователи
навыки
проекты

7. Запуск сервера
python manage.py runserver

Проект будет доступен по адресу:
http://127.0.0.1:8000/
