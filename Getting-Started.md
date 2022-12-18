# Prerequisites

- Repo is cloned to your machine
- Spotify API token
- Docker

# Deploying

1. Navigate to the repo: `cd SpotifyApp`
2. Build the Docker images with `make all`
3. Run the containers with `make up`
4. Navigate to [http://localhost:8000](http://localhost:8000)
5. Stop the containers with `make down`
