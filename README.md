# Local LLM Server with OpenWebUI and LiteLLM

This project provides a dockerized setup for running a local, self-hosted environment for interacting with Large Language Models (LLMs). It uses OpenWebUI as the user-facing interface and LiteLLM as a proxy to manage and standardize API calls to various LLMs.

## Components

- **OpenWebUI**: A user-friendly, extensible, and feature-rich web UI for LLMs.
- **LiteLLM**: A powerful proxy that provides a unified OpenAI-compatible API endpoint for over 100 LLMs. It handles caching, routing, load balancing, and provides detailed usage tracking.
- **PostgreSQL**: Two separate PostgreSQL instances are used for data persistence: one for OpenWebUI and one for LiteLLM.
- **Redis**: Used by LiteLLM for response caching to speed up repeated queries.
- **Watchtower**: Automatically checks for and pulls the latest Docker images for both OpenWebUI and LiteLLM, keeping the services up-to-date.

## Prerequisites

- Docker
- Docker Compose

## Project Structure

```
.
├── litellm/
│   ├── .env.template
│   ├── config.yaml
│   └── docker-compose.yaml
└── openwebui/
    ├── .env.template
    └── docker-compose.yaml
```

- The `litellm` directory contains the configuration for the LiteLLM proxy, Redis cache, and its PostgreSQL database.
- The `openwebui` directory contains the configuration for the OpenWebUI frontend and its own PostgreSQL database.

## Setup and Configuration

1.  **Clone the repository or download the files.**

2.  **Configure LiteLLM:**
    - Navigate to the `litellm` directory: `cd litellm`
    - Create a `.env` file from the template: `cp .env.template .env`
    - Edit the `.env` file and provide strong, unique values for the following variables:
      - `LITELLM_MASTER_KEY`: The master key for accessing the LiteLLM API.
      - `LITELLM_SALT_KEY`: A salt key for hashing.
      - `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`: Credentials for the LiteLLM database.
      - `REDIS_PASSWORD`: Password for the Redis cache.

3.  **Configure OpenWebUI:**
    - Navigate to the `openwebui` directory: `cd ../openwebui`
    - Create a `.env` file from the template: `cp .env.template .env`
    - Edit the `.env` file and provide strong, unique values for the following variables:
      - `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`: Credentials for the OpenWebUI database.
      - `WEBUI_SECRET_KEY`: A secret key for OpenWebUI sessions.

**Note:** The `litellm/config.yaml` is pre-configured to integrate with OpenWebUI by tracking usage based on the `X-OpenWebUI-User-Email` header passed by the UI.

## How to Run

You need to start the services in both directories. It is recommended to start the `litellm` stack first.

1.  **Start the LiteLLM stack:**
    ```bash
    cd litellm
    docker compose up -d
    ```

2.  **Start the OpenWebUI stack:**
    ```bash
    cd ../openwebui
    docker compose up -d
    ```

The `-d` flag runs the containers in detached mode.

## Accessing the Services

- **OpenWebUI**: `http://localhost:8080`
- **LiteLLM API Endpoint**: `http://localhost:4000`

After starting the services, open your web browser and navigate to OpenWebUI. You will need to create an admin account.

### Integrating LiteLLM with OpenWebUI

To use the models served by LiteLLM within OpenWebUI, you need to configure the API endpoint:

1.  Log in to your OpenWebUI account.
2.  Go to **Settings -> Connections**.
3.  Under "Models", in the "Add a model..." section, enter the following URL in the API Base URL field:
    ```
    http://host.docker.internal:4000
    ```
4.  Provide your `LITELLM_MASTER_KEY` as the API Key.
5.  Click "Connect". OpenWebUI will now be able to pull and display the models available through your LiteLLM instance.

## Stopping the Services

To stop the services and remove the containers, run the following command in each directory (`litellm` and `openwebui`):

```bash
docker compose down
```
To preserve your database volumes, do not use the `-v` flag.
