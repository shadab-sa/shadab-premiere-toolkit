# Setup guide (Hinglish)

Yeh guide premiere-pro-mcp ko Claude Desktop ke saath chalane ke liye hai. Sab kuch usi computer par karna hai jahan Premiere Pro installed hai.

## Shuru karne se pehle

- Windows ya macOS
- Premiere Pro 2020-2026
- [Node.js](https://nodejs.org) 20.19 ya naya
- Claude Desktop

## Step 1: Install karo

Terminal (Mac) ya PowerShell (Windows) kholo aur yeh chalao:

```bash
npm install -g premiere-pro-mcp
```

Naam dhyan se check karo. `adobe-premiere-pro-mcp` ek alag package hai.

## Step 2: Premiere connector lagao

```bash
premiere-pro-mcp --install-cep
```

Yeh Adobe ka debug mode on karta hai, jisse unsigned extensions bhi chal sakte hain. Connector uninstall karne par bhi yeh setting on rehti hai.

Premiere 25.6 ya naya hai to original project UXP connector recommend karta hai. Uske steps [yahan](../uxp-plugin/DISTRIBUTION.md) hain.

## Step 3: Claude Desktop se jodo

Yeh file kholo:

- Mac: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`

Agar file khaali hai to yeh paste karo. Agar pehle se kuch likha hai to sirf `premiere-pro` wala hissa `mcpServers` ke andar jodo.

```json
{
  "mcpServers": {
    "premiere-pro": {
      "command": "premiere-pro-mcp"
    }
  }
}
```

## Step 4: Restart aur check

1. Claude Desktop aur Premiere Pro dono band karke dobara kholo.
2. Premiere mein apne project ki **copy** kholo, aur ek sequence open rakho.
3. **Window > Extensions > MCP for Adobe Premiere Pro** mein "Running" dikhna chahiye.
4. Claude mein likho: `Run verify_premiere_connection. Make no changes.`

Connection theek aaye tabhi editing shuru karo.

## Problem aaye to

- Yeh chalao: `premiere-pro-mcp --doctor`
- Check karo ki Premiere mein project aur sequence dono khule hain.
- Claude Desktop Microsoft Store se install kiya hai to [original README](../README.original.md) mein "Packaged Windows AI clients" wala hissa padho.
- [Troubleshooting page](https://premiere-pro-mcp.com/docs/troubleshooting/)

Based on premiere-pro-mcp by leancoderkavy (MIT).
