# AI Server Builder

A dark, bilingual (English/Arabic) front-end starter for an AI-assisted Discord server planner.

## Run locally
Open `index.html` in a modern browser. The current Generate action creates a **sample preview** so you can test the interface. It does not call an AI model or modify a Discord server yet.

## What is needed for real AI + Discord creation
This starter intentionally does not contain API keys or pretend that Discord creation is already connected. Add a backend before enabling real creation:

1. A Node.js server (Express or similar) to receive the user's description.
2. An AI API call on the backend to convert the description into validated JSON:
   `{ "categories": [{"name":"...","channels":["..."]}], "roles":["..."] }`
3. Validate and limit all generated names, channel types, role permissions and counts.
4. Discord OAuth2 authorization using the `bot` and `applications.commands` scopes. The server owner must explicitly invite the bot and approve its permissions.
5. A Discord bot token stored only in server environment variables. Never put tokens or AI keys in browser JavaScript.
6. Use Discord API endpoints to create categories, channels and roles in the selected guild, respecting role hierarchy and the permissions granted by the server owner.
7. Show a final confirmation screen before applying changes. Start with minimal permissions; do not request Administrator unless truly necessary.

## Important
- The Connect Discord and Create buttons are UI placeholders until the backend is implemented.
- Use a private test Discord server first.
- Do not share your Discord bot token, client secret, or AI API key.
