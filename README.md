# ReadmeForge

ReadmeForge is a tool that generates professional README.md files for GitHub repositories using AI.

## Features

- AI-powered README generation using Google Gemini
- Public GitHub repository URL processing
- Repository information display (Name, Description, Language, Stars, Forks)
- Markdown rendering with code highlighting
- Copy to clipboard and download functionality
- Vercel serverless deployment support

## Installation

1. Clone the repository.
2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

3. Configure your environment variables by setting the `GEMINI_API_KEY` for the Google Gemini API.

## How to Run

Start the application locally by running:

```bash
python app.py
```

Open your web browser and navigate to `http://127.0.0.1:5000`.

## Project Layout

- `app.py`: Main Flask application and routing
- `api/index.py`: Entry point for Vercel serverless functions
- `requirements.txt`: Python package dependencies
- `vercel.json`: Vercel configuration file
- `templates/index.html`: Frontend user interface

For more details on how the code works, refer to [docs/GUIDE.md](docs/GUIDE.md).
