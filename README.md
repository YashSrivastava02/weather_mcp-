# Weather MCP

A Model Context Protocol (MCP) server that provides weather data from the National Weather Service API.

## Features

- Get weather alerts for any US state
- Greeting resource endpoint

## Usage

```bash
uv run main.py
```

Or use with the MCP CLI:

```bash
mcp run server/weather.py
```

## Tools

- **get_alerts** - Fetch active weather alerts for a US state (e.g., CA, NY)

## Resources

- **greeting://{name}** - Returns a personalized greeting

## License

MIT
