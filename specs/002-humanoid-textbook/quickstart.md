# Quickstart

This guide provides instructions for setting up the development environment for the Humanoid Textbook project.

## Frontend (Docusaurus)

1.  **Navigate to the `frontend` directory:**
    ```bash
    cd frontend
    ```
2.  **Install dependencies:**
    ```bash
    npm install
    ```
3.  **Start the development server:**
    ```bash
    npm start
    ```
    The Docusaurus site will be available at `http://localhost:3000`.

## Backend (FastAPI RAG API)

1.  **Navigate to the `backend` directory:**
    ```bash
    cd backend
    ```
2.  **Create a virtual environment:**
    ```bash
    python -m venv venv
    ```
3.  **Activate the virtual environment:**
    -   **Windows:**
        ```bash
        .\venv\Scripts\activate
        ```
    -   **macOS/Linux:**
        ```bash
        source venv/bin/activate
        ```
4.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
5.  **Start the development server:**
    ```bash
    uvicorn main:app --reload
    ```
    The FastAPI server will be available at `http://localhost:8000`.
