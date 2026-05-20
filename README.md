# Choose Your Own Adventure AI Game

An interactive, AI-powered choose-your-own-adventure game built with **FastAPI** (Python) on the backend and **React** (Vite) on the frontend. The application uses **LangChain** and **OpenAI (GPT-4o-mini)** to dynamically generate branching narrative paths and endings based on a theme provided by the user.

---

## 🏗️ Project Architecture & Directory Structure

The workspace has a nested structure. Here is the correct directory tree:

```
c:\Users\hp\Downloads\Choose-Your-Own-Adventure-AI-main\ (Workspace Root)
└── Choose-Your-Own-Adventure-AI-main/                  (Project Folder)
    ├── backend/                                        # FastAPI Backend
    │   ├── core/                                       # LLM configuration, prompts, and story logic
    │   ├── db/                                         # Database engine and session setup
    │   ├── models/                                     # SQLAlchemy models (Story, StoryNode, StoryJob)
    │   ├── routers/                                    # API endpoints (/stories, /jobs)
    │   ├── schemas/                                    # Pydantic data schemas
    │   ├── databse.db                                  # Local SQLite database (auto-generated)
    │   ├── main.py                                     # Application entry point
    │   ├── requirements.txt                            # Python dependencies
    │   └── .env                                        # Environment configurations
    │
    └── frontend/                                       # React + Vite Frontend
        ├── src/
        │   ├── components/                             # UI Components (Game, Loader, ThemeInput)
        │   ├── App.jsx                                 # App layout and routing
        │   ├── main.jsx                                # React entrypoint
        │   └── util.js                                 # Client configurations (API_BASE_URL)
        ├── package.json                                # Node dependencies & scripts
        └── vite.config.js                              # Vite build and proxy config
```

---

## 🚀 Getting Started

Follow these instructions to set up and run the project locally.

### Prerequisites
*   **Python 3.10+**
*   **Node.js (v18+) & npm**
*   **OpenAI API Key**

---

### 1. Backend Setup

1. Open a terminal at your workspace root and navigate to the backend directory:
   ```bash
   cd Choose-Your-Own-Adventure-AI-main/backend
   ```

2. Create and activate a virtual environment:
   ```powershell
   # On Windows (PowerShell)
   python -m venv venv
   .\venv\Scripts\Activate.ps1

   # On macOS/Linux
   python3 -m venv venv
   source venv/bin/activate
   ```

3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Configure your environment variables:
   Create or edit the `.env` file inside `Choose-Your-Own-Adventure-AI-main/backend/` and add the following:
   ```ini
   DATABASE_URL=sqlite:///./databse.db
   API_PREFIX=/api
   DEBUG=True
   ALLOWED_ORIGINS=http://localhost:3000,http://localhost:5173
   OPENAI_API_KEY=your_openai_api_key_here
   ```

5. Run the FastAPI server:
   ```bash
   python main.py
   ```
   The backend server will start at `http://localhost:8000`. You can access the interactive API documentation (Swagger UI) at `http://localhost:8000/docs`.

---

### 2. Frontend Setup

1. Open a new terminal at the workspace root and navigate to the frontend directory:
   ```bash
   cd Choose-Your-Own-Adventure-AI-main/frontend
   ```

2. Install the required node packages:
   ```bash
   npm install
   ```

3. Launch the local development server:
   ```bash
   npm run dev
   ```
   The frontend will start locally (usually at `http://localhost:5173`).

---

## 🛠️ Configuration Details

### Backend Database Configuration
*   **Debug Mode (`DEBUG=True`)**: Uses the local SQLite file defined by `DATABASE_URL` in `.env`.
*   **Production Mode (`DEBUG=False`)**: Automatically constructs a PostgreSQL connection string using environment variables:
    *   `DB_USER`
    *   `DB_PASSWORD`
    *   `DB_HOST`
    *   `DB_PORT`
    *   `DB_NAME`

### Frontend Proxying & APIs
*   In local development, the frontend configuration uses Vite's development proxy to route all requests starting with `/api` to `http://localhost:8000` (enabled if the environment variable `VITE_DEBUG="true"` is set).
*   The default `API_BASE_URL` in `frontend/src/util.js` is set to `/choreo-apis/choose-your-own-adventure/backend/v1/api` for Choreo deployments. For local testing without a proxy or if you run into connection issues, configure it to:
    ```javascript
    export const API_BASE_URL = "http://localhost:8000/api";
    ```

---

## 🧩 Key API Routes

*   **`POST /api/stories/create`**
    *   Accepts a theme (e.g., `{"theme": "cyberpunk"}`) and fires off a background generation job.
    *   Returns a `job_id` and initial status `pending`.
*   **`GET /api/jobs/{job_id}`**
    *   Used to poll the status of the story generation (`pending`, `processing`, `completed`, or `failed`).
*   **`GET /api/stories/{story_id}/complete`**
    *   Fetches the complete hierarchy of nodes and decisions for the generated story.

---

## 🐞 Known Issues & Fixes
*   **Winning Ending Bug**: Inside `frontend/src/components/StoryGame.jsx` (on line 23), there is a typo referencing `node.is_winning_endig`.
    *   *Fix*: Change `node.is_winning_endig` to `node.is_winning_ending` to ensure congratulations screens are correctly rendered.
