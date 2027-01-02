# Code Guide

## How the Code Works

ReadmeForge is built as a Flask web application that interfaces with the Google Generative AI API (`gemini-pro`) to analyze repository details and generate a comprehensive README.md file. The user inputs a GitHub repository URL into the web interface, which sends a POST request to the backend API. The backend communicates with the Gemini model to construct a Markdown-formatted README based on the repository's name and URL.

## Main Modules and Functions

### `app.py`

- **Configuration**: Configures the Flask application and the Google Generative AI API using the `GEMINI_API_KEY` environment variable.
- `index()`: Handles `GET` requests to the root URL and renders `templates/index.html`.
- `api_generate_readme()`: Handles `POST` requests at `/api/index`. Validates the provided GitHub repository URL, builds a prompt for the Gemini model, requests the content generation, cleans up any code block markers, and returns the generated README alongside repository metadata in JSON format.

### `api/index.py`

- Acts as a bridge for Vercel deployment, importing the Flask `app` instance from `app.py` to serve as the serverless function entry point.

### `templates/index.html`

- Provides the user interface containing the URL input form, loading spinners, error alerts, repository info display, and client-side scripts using Marked and Highlight.js for rendering and copying/downloading the generated Markdown.

## Configuration

- **Environment Variables**: Requires `GEMINI_API_KEY` to authenticate requests with the Google Generative AI service.
- **Dependencies (`requirements.txt`)**:
  - `Flask==2.3.3`
  - `google-generativeai==0.3.1`
  - `requests==2.31.0`

## Inputs and Outputs

### Inputs

- **API Request (`/api/index`)**: A JSON payload containing a `repo_url` string pointing to a public GitHub repository (e.g., `{"repo_url": "https://github.com/username/repository"}`).

### Outputs

- **API Response (`/api/index`)**: A JSON object containing:
  - `success` (boolean)
  - `readme` (string of raw Markdown content)
  - `repo_info` (object containing `name`, `description`, `language`, `stars`, and `forks`)
  - `error` (string, included only if an exception or validation failure occurs)
