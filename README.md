# Створити та активувати віртуальне середовище:
python -m venv .venv
.venv\Scripts\activate      # Windows
source .venv/bin/activate   # Linux/macOS

# Встановити залежності
pip install -r requirements.txt

# Міграції бази даних
python manage.py makemigrations
python manage.py migrate

# Створити суперкористувача
python manage.py createsuperuser

# Запустити сервер
python manage.py runserver
