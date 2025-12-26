# Alfred AI Floating Translator

An elegant, high-performance translation tool designed for macOS users, powered by **Gemini 2.0 Flash** and **DeepSeek V3**.

![Screenshot](https://via.placeholder.com/800x400?text=Screenshot+Placeholder)

## Features

-   **Floating GUI Window**: A beautiful, minimalist Card UI (Light Mode) that floats above your apps.
-   **Smart AI Translation**:
    -   **Primary**: Google Gemini 2.0 Flash (Instant speed, ~1s).
    -   **Fallback**: DeepSeek V3 (High quality).
    -   **Offline Fallback**: Google Translate (via `deep-translator`).
-   **No Distractions**: Single-instance mode ensures only one translation window is open at a time.
-   **Auto Copy**: Automatically copies the result to clipboard (configurable).

## Installation

1.  **Clone the repo**:
    ```bash
    git clone https://github.com/your-username/Alfred-AI-Translator.git
    cd Alfred-AI-Translator
    ```

2.  **Install Dependencies**:
    The only external dependency is for the fallback Google Translate function.
    ```bash
    pip3 install -r requirements.txt
    ```

## Usage

### Method 1: Command Line
```bash
python3 translate.py "Hello, world!"
```

### Method 2: Alfred Workflow (Recommended)
1.  Create a **Run Script** action in Alfred.
2.  Set language to `/bin/bash` or `zsh`.
3.  Script:
    ```bash
    # Replace with your actual path
    export OPENROUTER_API_KEY="sk-or-v1-..."
    /usr/bin/python3 /path/to/translate.py "{query}"
    ```
4.  Bind it to a hotkey.

## Configuration

You can configure the tool using environment variables (e.g., in Alfred's workflow environment settings):

| Variable | Description | Default |
| :--- | :--- | :--- |
| `OPENROUTER_API_KEY` | Your AI Model API Key | (Empty) |
| `AUTO_COPY` | Auto-copy translation to clipboard | `true` |

## License

MIT
