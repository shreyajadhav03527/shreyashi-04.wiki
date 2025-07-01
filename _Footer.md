In devops, Docker is a platform that utilizes containerization to package and deploy applications. It allows developers to bundle their applications code,runtime,system tools,libraries,and dependencies into a single unit call as container.


FROM alpine
RUN apk add --no-cache curl
CMD ["echo", "Hello from Docker!"]
docker build -t my-alpine-app .
docker run my-alpine-app
mkdir myapp
cd myapp
ls
touch Dockerfile

FROM python:3
WORKDIR /app
COPY . /app
RUN pip install flask
CMD ["python", "app.py"]
from flask import Flask
app = Flask(__name__)

@app.route("/")
def index():
    return "Hello, Web from Docker!"

if __name__ == "__main__":
    app.run(host="0.0.0.0"






