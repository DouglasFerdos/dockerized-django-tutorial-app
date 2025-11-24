# dockerized-django-tutorial-app
Dockerized app from Django official documentation tutorial. Uses Python 3.14 and Django 5.2.8.

## The following steps can be used to execute the app yourself:

1. Clone the repository:
   ```
   git clone https://github.com/DouglasFerdos/dockerized-django-tutorial-app.git
   ```   
2. Add your ENV variables into a .env file.
   * The necessary one is this project are:
   ```
   DJANGO_SECRET_KEY='django-insecure-0^zd!6k&nzwrip@ui1c!0s3n#p4xui4cc4_+9-ozj$4qbq7jjk'
   DEBUG=True
   DJANGO_LOGLEVEL=info
   DJANGO_ALLOWED_HOSTS=localhost
   ```
3. Run the application with docker-compose:
   ```
   docker-compose up --build
   ```
