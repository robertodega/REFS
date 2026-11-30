# Docker Installation

- sudo apt-get update
- sudo apt-get upgrade

- Required Packages
  
      sudo apt-get install \
        ca-certificates \
        curl \
        gnupg \
        lsb-release

- Docker's Official GPG Key
  
      sudo mkdir -p /etc/apt/keyrings
      curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

- Docker Repository

      echo \
      "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
      $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

- Docker Engine
  
      sudo apt-get update
      sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

- Verify Installation
  
      sudo docker run hello-world

- Manage Docker as a Non-Root User
  
      sudo usermod -aG docker $USER
      Uscita e rientro account utente per applicazione modifiche

- Verify Installation
  
      docker run hello-world

- sudo systemctl start docker
- sudo systemctl restart docker
- sudo systemctl status docker

- Docker null containers/images removal

      docker container prune    # <none> container
      docker image prune        # <none> images
      docker image prune -a     # unused images

# Docker settings

- DOCKERFILE

      FROM python:3.12-slim                                                           #   Base Image
      WORKDIR /app                                                                    #   work directory set in container
      ENV PYTHONDONTWRITEBYTECODE=1
      ENV PYTHONUNBUFFERED=1
      COPY requirements.txt .                                                         #   requirements file copy
      RUN pip install --no-cache-dir -r requirements.txt mysql-connector-python       #   dependences installation
      RUN useradd --create-home appuser
      COPY --chown=appuser:appuser . .
      USER appuser
      EXPOSE 8000                                                                     #   port expose
      HEALTHCHECK --interval=30s --timeout=5s \
      CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health')"
      CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
      
- compose.yml

      services:
        <PROJECT_NAME>:
          image: <PROJECT_NAME>:1.0.0
          container_name: <PROJECT_NAME>
          build:
            context: .
            dockerfile: Dockerfile

          ports:
            - "8100:8100"
      
          env_file:
            - .env
      
          restart: unless-stopped

          volumes:
            - app_data:/app/data

      volumes:
        app_data:

- .dockerignore

      .git
      .venv
      venv
      __pycache__
      *.pyc
      .env
      .env.*
      !.env.example
      .idea
      .vscode
      logs/
      *.log

- healthcheck endpoint

      @app.get("/health", include_in_schema=False)
      async def health():
            return {"status": "ok"}

# Docker image preparation & build

      > cd <PROJECT_NAME>
      > docker compose up -d --build                              #     docker build
      > docker compose ps                                         #     container check
      > docker compose logs -f                                    #     log check
      > Invoke-RestMethod http://localhost:8000/health            #     endpoints check
      > docker images                                             #     docker images list
      > docker tag <APP_NAME>:<APP_VERSION> bakeka:latest         #     docker tag as latest
      > docker save -o <APP_NAME>_DOCKER.tar <APP_NAME>:latest    #     <APP_NAME>_DOCKER.tar will contain docker project image

# Docker image run

      - run container
            > docker start bakeka

      - delete container & run from scratch
            > docker rm <CONTAINER_NAMES>
            > docker compose up -d --build
            > docker compose ps

# Docker image import & run

      > docker load -i bakeka.tar                                 #     image load
      > docker images                                             #     image check

# Docker utils

- Check

      docker exec -it <PROJECT_NAME> bash                     #   container access
      docker ps                                               #   Container in execution
      docker logs <CONTAINER_NAME>                            #   project output (debugging)
      docker stop <CONTAINER_NAME>                            #   Stops the container.
      http://localhost:8080                                   #   Application access

- Docker null containers/images removal

      docker compose down     # stop & remove container
      docker container prune  # <none> container
      docker image prune      # <none> images
      docker image prune -a   # unused images
