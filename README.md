# Containerized Flask app on AWS: Docker, ECR and ECS Fargate

A small Flask web app packaged as a Docker image, stored in a private Amazon ECR repository, and run on AWS ECS Fargate with no servers to manage. Built to practise the full path from code to a running container in the cloud.

## Architecture

```
app.py + Dockerfile  ->  docker build  ->  image  ->  Amazon ECR (private registry)
                                                         |
                                  ECS task definition (image, CPU, memory, port 5000)
                                                         |
                                       ECS cluster -> Fargate task -> public IP :5000
```

| Piece | What it does |
|---|---|
| Dockerfile | Recipe that builds the image |
| Image | Frozen package: Python 3.12, Flask, gunicorn, the app, a non-root user |
| Amazon ECR | Private registry that stores the image |
| ECS task definition | The run settings: image, 0.25 vCPU, 0.5 GB memory, container port 5000 |
| ECS cluster + Fargate | Runs the container on AWS-managed compute |
| Security group | Firewall that opened TCP 5000 for the test |
| IAM execution role | Lets ECS pull from ECR and write logs |

## The app

`app.py`

```python
from flask import Flask
app = Flask(__name__)

@app.route("/")
def home():
    return "Version 4"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

`requirements.txt`

```
flask
gunicorn
```

## The Dockerfile

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
RUN useradd --create-home appuser
COPY . .
USER appuser
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
```

Design choices:
- **Layer order:** requirements are copied and installed before the code, so a code change rebuilds in seconds instead of reinstalling packages.
- **Non-root user:** the container runs as `appuser` (checked with `whoami`), which limits damage if the app is compromised.
- **gunicorn:** a production server instead of Flask's built-in development server. The `if __name__ == "__main__":` guard keeps Flask's own server from starting when gunicorn imports the file.

## Build, test and push

```bash
docker build -t project4-flask:v6 .
docker run -d --name test -p 5000:5000 project4-flask:v6
curl localhost:5000; echo          # Version 4
docker rm -f test

REGION=us-east-2
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
REGISTRY=$ACCOUNT.dkr.ecr.$REGION.amazonaws.com
aws ecr get-login-password --region $REGION | docker login --username AWS --password-stdin $REGISTRY
docker tag project4-flask:v6 $REGISTRY/project4-flask:v6
docker push $REGISTRY/project4-flask:v6
```

The push was run from AWS CloudShell, which is already signed in as my console user, so no access keys were created or stored. `get-login-password` returns a temporary token valid for 12 hours.

## Run on ECS Fargate

1. Created an ECS cluster (Fargate only).
2. Created a task definition: Fargate, Linux/X86_64, 0.25 vCPU, 0.5 GB, one container from the ECR image, container port 5000, execution role `ecsTaskExecutionRole`.
3. Ran one task in the default VPC with a new security group allowing TCP 5000 and a public IP.
4. Opened `http://<public-ip>:5000` and got `Version 4`.

![Version 4 served from the Fargate task](version4.png)

## What I learned

- Image vs container: the image is the frozen result of the Dockerfile, a container is a running copy.
- ECR only stores images. ECS decides how to run them, Fargate supplies the compute.
- The container port in the task definition must match the port the app listens on (`--bind 0.0.0.0:5000`).
- A security group attaches to a running network interface, so it is set when the task is run, not on the registry.
- A cluster with running tasks can't be deleted: stop the tasks first. Task definition revisions can't be edited, only replaced with a new revision.
- A region-restricting SCP shows up as an explicit deny, and an explicit deny beats any IAM allow.

## Cost and cleanup

The task ran for under an hour at about one cent per hour. Everything was deleted the same day: task stopped, cluster deleted, task definition deregistered, security group deleted. Only the ECR repository (about 50 MB) and the execution role remain.

## Next steps

- Put the task behind an Application Load Balancer and run it as an ECS service
- Send logs to CloudWatch and alarm on failures
- Build and push the image automatically with GitHub Actions
