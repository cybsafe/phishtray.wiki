Clone the repo
`git clone https://github.com/cybsafe/phishtray.git`

Build the docker containers
`docker-compose up -d --build`

Bash the box
`docker exec -it phishtray_web_1 bash`

Run DB migrations
`python manage.py migrate`

Run the server
`python manage.py runserver 0.0.0.0:8000`