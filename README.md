# SJ Ecosystem - Cursor MCP Plugin

This is the official Model Context Protocol (MCP) plugin for the **SJ Delivery Super App Ecosystem**. 

Connect Cursor directly to your SJ account to instantly deploy Web Apps, Mini-Games, and Web3 Smart Contracts to your live SJ profile!

## Features
- **One-Click Deploy:** Build a game in Cursor and deploy it live to `sjone.xyz` instantly.
- **Web3 Integration:** Deploy tokens on Solana, TON, and EVM right from the IDE.
- **Social Graph:** Connect your apps to the SJ social graph and e-commerce marketplace.

## Authentication (OAuth 2.0 PKCE)
To use this plugin, you must authenticate it with your SJ account.

When setting up the MCP Connector in Cursor, use these exact OAuth endpoints:
- **Server URL (SSE):** `https://us-central1-sj-one.cloudfunctions.net/mcpSse/SJ_MCP_SEC`
- **Auth URL:** `https://sjone.xyz/oauth/authorize`
- **Token URL:** `https://us-central1-sj-one.cloudfunctions.net/mcpSse/oauthToken`
- **Authorization Server Base:** `https://sjone.xyz`

## Support
For support, visit [sjone.xyz/community](https://sjone.xyz/community).
