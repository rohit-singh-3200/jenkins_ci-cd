# Jenkins CI/CD for a Flask gallery

The [Jenkins pipeline](jenkinsfile) builds a Docker image, publishes two tags to Docker Hub and invokes Docker Compose over SSH on an Ubuntu EC2 host. The build number identifies a particular image even after the latest tag changes.

```mermaid
flowchart TD
    A[Jenkins workspace] --> B[Docker build]
    B --> C[Tag with build number and latest]
    C --> D[Docker Hub]
    D --> E[SSH deployment stage]
    E --> F[Remote Compose pull and up]
    F --> G[Check the running image on EC2]
```

## Run the gallery locally

With Docker and Compose v2 installed, run these commands from the repository root.

```bash
docker compose up -d --build
docker compose ps
curl -fsS http://127.0.0.1:5000/
docker compose down
```

The [Compose file](docker-compose.yml) uses `build: .` for the `gallery` service and maps port 5000. Keep this Flask debug server on an isolated development machine.

## Configure Jenkins

1. Create a Pipeline from SCM job for this repository. Set the script path to lowercase `jenkinsfile`. Ensure the agent checks out the source before the stages. The named checkout stage prints a message.
2. Use an isolated agent with Docker access. Configure Jenkins credentials binding, the SSH Agent plugin, a Docker Hub username and token under `DOCKER`, and an SSH private key under `ssh_agent`.
3. Configure your own destination host and verify its host key. Set up Docker Compose on the target and prepare the `jenkins` directory in the remote user's home. Review the SSH command before using it in your environment.
4. On the target, supply a Compose file that references the image published by Jenkins. For example, the following service reads the Docker Hub namespace and image tag from the host environment.

```yaml
services:
  gallery:
    image: "${DOCKER_USER}/gallery-app:${IMAGE_TAG}"
    ports:
      - "127.0.0.1:5000:5000"
```

Set `DOCKER_USER` on the host and use `IMAGE_TAG=latest` for the current pull command, or set a specific published build number before deploying. The pipeline does not forward its build number to the host.

## Verify the release

The checked-in local Compose file has no registry image reference. Copying that file unchanged to EC2 cannot select the image just published. Check `docker compose images` and `docker compose ps` on the host, then test the local HTTP response. Compare the running image ID with the intended release before declaring success.

For rollback, select a known good numbered tag in the host configuration, pull it, recreate the service and repeat the checks. Remove unused lab resources when finished.
