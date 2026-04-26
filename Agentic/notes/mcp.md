Why MCP?

Developed by Anthropic because they are doing same thing over and over like creating custom prompts, custom database access layer, tool calls etc for there AI development whenever they have need connection to the outer world/application

They standardised this by introducing the MCP which is something like LSP or REST but for Agent and Model communication

MCP becomes standardised open source protocol and MCP servers comes into the picture where many developers started creating there MCP servers which can provide the context, tools and prompts to the agent, when agent start it will fetch all this list from MCP and use it when ever necessary.

Now Agent have MCP client in that by which it can connect to the different MCP servers.

Mostly MCP Servers wraps your system(REST, database, whatever) and provides agent a way to use them just by natural language. 