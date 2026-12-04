# MSG91

MSG91 is a cloud communication platform that helps businesses improve customer engagement, streamline communication workflows, and increase operational efficiency through reliable, multi-channel communication solutions.
Our platform provides APIs and tools for SMS, WhatsApp, email, voice calls, and OTP verification, enabling businesses to integrate communication directly into their websites, mobile applications, and products. Businesses can automate notifications, verify users, send transactional messages, run targeted campaigns, and deliver personalized customer interactions across their preferred channels.

MSG91 also offers contact management, campaign automation, customer support tools, and delivery tracking to help businesses manage communications more effectively and build stronger customer relationships.
With developer-friendly APIs, integration guides, and automation capabilities, MSG91 helps businesses simplify communication, reduce manual effort, and create better experiences for their users.
This MCP connector enables compatible AI assistants to access the MSG91 API operations supported by the integration, making communication workflows easier to manage through natural-language requests. Available capabilities depend on the connector's configured tools and the permissions of the connected account.

## MCP server

- URL: `https://mcp.msg91.com/mcp` (Streamable HTTP)
- Auth: OAuth (protected-resource metadata published); initialize and tools/list work without sign-in

When a tool needs a signed-in account, complete the browser sign-in that Gemini CLI opens. To sign in again, run `/mcp auth msg91`.

## Tools

The live tools from this server are:

- `search_msg91_docs`
- `get_msg91_api_docs`
- `call_any_read_api_of_msg91`
- `call_any_api_of_msg91`
- `quickstart-msg91`

Use only these tools. Do not assume other capabilities.

## Links

- Website: https://msg91.com/
- Product MCP repo: https://github.com/walkover-mcp/msg91
- Privacy: https://msg91.com/privacy-policy
