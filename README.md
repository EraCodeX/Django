# Django 

A modern Django project with **Tailwind CSS**, featuring user authentication, profiles, followers, and a feed.

## Features

- User authentication (django-allauth)  
- Email verification  
- User profiles & avatars  
- Followers system  
- Feed with posts  
- Responsive UI with Tailwind CSS  
- Media uploads  

## Installation

git clone [https://github.com/EraCodeX/Django.git](https://github.com/EraCodeX/django-social-platform.git
)
- cd django-social-platform
- python -m venv venv
- venv\Scripts\activate   
- pip install -r requirements.txt
- python manage.py migrate
- python manage.py runserver
Start Tailwind CSS
cd frontend
npx tailwindcss -i ./styles/styles.css -o ../til/static/css/main.css --watch
