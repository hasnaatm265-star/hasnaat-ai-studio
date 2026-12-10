# Hasnaat AI Studio — Personal Gemini Agent

A local AI assistant with a polished browser UI, general Q&A, image understanding, website generation, and Flutter/Dart project generation.

## Features
- Gemini-powered general assistant and study helper
- Website Builder: creates a responsive HTML/CSS/JavaScript project from a plain-language instruction
- Flutter App Builder: generates Flutter project files using Dart
- Image upload and visual reference analysis
- Token usage display when returned by the API
- Project ZIP downloads
- Local generated-project workspace and basic path validation
- Configurable Gemini model and API key through `.env`

## Requirements
- Python 3.10+
- A Gemini API key from https://aistudio.google.com/app/apikey
- Internet connection for Gemini API calls

## Windows / VS Code setup
1. Extract the ZIP and open this folder in VS Code.
2. Open the integrated terminal in the project folder.
3. Create and activate a virtual environment:

```powershell
python -m venv .venv
.venv\\Scripts\\Activate.ps1
```

If PowerShell blocks activation, run `.venv\\Scripts\\python.exe` directly in the commands below.

4. Install dependencies:

```powershell
pip install -r requirements.txt
```

5. Copy `.env.example` to `.env`, then add your API key:

```env
GEMINI_API_KEY=your_real_key_here
GEMINI_MODEL=gemini-4-hydrogen
APP_NAME=Hasnaat AI Studio
MAX_UPLOAD_MB=10
```

Choose a model available to your Google AI Studio project. The model is configurable; if this default is unavailable, use a currently supported model from Google's model documentation.

6. Start the server:

```powershell
uvicorn backend.main:app --reload
```

7. Open http://127.0.0.1:8000

## How to use
- **AI Assistant:** ask general questions, request explanations, plans, or coding help.
- **Website Builder:** select Website Builder and describe the site. The app creates a project folder and offers a ZIP download.
- **Flutter App Builder:** select Flutter App Builder and describe the mobile app. It asks Gemini for Dart/Flutter source files.
- **Image:** use the + button to attach a screenshot or reference image, type what you want, and send.

## Important safety and limitations
- This is a local starter application, not an unrestricted autonomous computer operator.
- Generated code is not automatically executed. Review it before running.
- Flutter output requires Flutter SDK installed separately. Open the generated project in VS Code or Android Studio and run `flutter pub get`.
- The website generator creates source files; it does not deploy or publish your website.
- Do not expose this app directly to the public internet without authentication, rate limiting, HTTPS, and stronger access controls.
- Never share your Gemini API key. Keep `.env` private and do not upload it to GitHub.
- API usage may incur charges or be subject to quotas depending on your Google account and API plan.

## API routes
- `GET /api/status`
- `POST /api/chat`
- `POST /api/vision`
- `POST /api/build`
- `GET /api/download/{project_name}`
