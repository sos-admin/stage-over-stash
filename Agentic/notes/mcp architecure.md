It follows Simple client server architecutre

every client is connected to the single MCP server

MCP message structure is JSON-RPC it can go over the http, websocket or stdio in which ever way you build it you can still use it 

![[../images/Pasted image 20260423134443.png]]
![[../images/Pasted image 20260423134431.png]]

![[../images/Pasted image 20260423134539.png]]

 as the Agent initialise it will ask the tools and context from the server and MCP server will return the exact format of the messages to the agent and agent will use that 

MCP Clients are inside of the agent

MCP Server exposes tools, resources, prompts

![[../images/Pasted image 20260423134238.png]]