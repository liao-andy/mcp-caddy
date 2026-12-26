# mcp-caddy

One [Caddy](https://caddyserver.com) for several MCP servers on one VPS. Each server gets its own hostname with HTTPS, and they all share port 443.

## Set up

You need Docker with the Compose plugin, and TCP port 443 open to the internet in your provider's firewall. Port 80 can stay closed.

Then download this repository and start Caddy:

```bash
git clone https://github.com/liao-andy/mcp-caddy && cd mcp-caddy
docker compose up -d
```

## Add an MCP server

1. **Point a hostname at the VPS** with a DNS `A` record. Do this first: Let's Encrypt limits how often a certificate request may fail.

2. **Put the server on Caddy's network**, in the server's own `compose.yaml`. It doesn't have to publish a port, but inside its container it has to listen on `0.0.0.0`.

   ```yaml
   services:
     my-mcp:
       container_name: my-mcp
       networks:
         - mcp-caddy

   networks:
     mcp-caddy:
       external: true
   ```

3. **Add a site file**, `caddy/sites/my-mcp.caddy`, with the container's name and the port it listens on:

   ```
   my-mcp.example.com {
       import mcp my-mcp:8000
   }
   ```

4. **Reload Caddy.** The other servers stay online.

   ```bash
   docker compose exec caddy kill -USR1 1
   docker compose logs --tail 20 caddy
   ```

The server is now at `https://my-mcp.example.com/mcp`. If a site file has a mistake, the log says so and Caddy keeps running with the old configuration.

To remove a server, delete its site file and reload.

## Good to know

- **Only `/mcp` reaches the server.** Everything else gets a 404. A server with its own OAuth sign-in needs more paths, which you list after its address:

  ```
  import mcp my-mcp:8000 /authorize /token /register /.well-known/*
  ```

- **Caddy adds no sign-in.** Anyone with the URL can use a server that has none of its own.
- **Don't reload with `docker kill -s USR1` or `docker compose kill`.** Docker then treats Caddy as stopped by hand and doesn't start it after a reboot.
- **Your site files stay out of Git**, so your hostnames don't end up in a public repository.
