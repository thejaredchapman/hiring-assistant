# AI-Powered Hiring Assistant (MCP + Greenhouse)

This project demonstrates how to build an **LLM-native hiring assistant** that connects **Claude** to your **Greenhouse ATS** using the **Model Context Protocol (MCP)**.

With this integration, you can ask Claude to:
- "List the latest candidates for the Senior AI Engineer role."
- "Summarize the resume of candidate #201."
- "Draft a rejection email for candidate #103 and save it as a note."

## Project Structure

- `server.py`: The Python script that runs the MCP server and talks to Greenhouse (or mocks it).
- `requirements.txt`: Python dependencies.
- `.env`: Where you store your Greenhouse API Key.

## Setup Instructions

### 1. Install Dependencies

Open your terminal and navigate to this directory:

```bash
cd hiring-assistant
pip install -r requirements.txt
```

### 2. Configure Environment

Copy the example environment file:

```bash
cp .env.example .env
```

If you have a real Greenhouse Harvest API key, edit `.env` and paste it there.
If you **don't** have a key, just leave it as is! The server includes a "Mock Mode" so you can test it immediately with fake data.

### 3. Connect to Claude Desktop

To use this with the Claude Desktop app, you need to tell it where to find your MCP server.

1.  Open or create your config file:
    - **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
    - **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

2.  Add the following configuration (I've pre-filled the path for you):

```json
{
  "mcpServers": {
    "greenhouse-hiring": {
      "command": "python3",
      "args": [
        "/Users/chapmjx/vibe_coding/learning/hiring-assistant/server.py"
      ],
      "env": {
        "GREENHOUSE_API_KEY": "your_api_key_here"
      }
    }
  }
}
```

> **Note:** If you have Python installed differently (e.g., in a virtual environment), replace `python3` with the full path to your python executable.

### 4. Restart Claude

Completely quit the Claude Desktop app and restart it. You should see a plug icon indicating the "greenhouse-hiring" server is connected.

## How It Works

1.  **MCP Server**: The `server.py` script starts a local server that speaks the Model Context Protocol.
2.  **Tools**: It exposes tools like `list_recent_applications`, `get_candidate_details`, and `add_screening_note`.
3.  **Claude**: When you ask Claude a question, it sees these tools and calls them automatically to get real-time data from your ATS.

## Example Prompts to Try

Once connected, try asking Claude:

- "Show me the recent applications."
- "Who is applying for the Senior AI Engineer role?"
- "Get details for candidate 201 and draft a polite email inviting them to a phone screen. Then save that draft as a note."
