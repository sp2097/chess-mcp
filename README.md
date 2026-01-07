Install this MCP server by adding the following JSON code to your JSON config file.

'''Json
{
  "mcpServers": {
	"Server": {
      "command": "uvx",
      "args": [
        "--from"
        "git+https://github.com/sp2097/chess-mcp.git"
        "chess"
      ]
    }
  }
}

'''