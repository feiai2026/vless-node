# vless-node

Minimal Xray VLESS + WebSocket node. All configuration comes from environment variables — no secrets in this repo:

- `UUID` (required): VLESS client UUID
- `WS_PATH` (optional, default `/xray`): WebSocket path
- `PORT` (optional, default `8080`): listen port; the platform sets this

Deploys on any container PaaS that builds a Dockerfile and terminates TLS in front of it (ZevCloud, Vexlo, Royat, Cloady, ...). The platform's HTTPS endpoint fronts the WebSocket, so the node is reached as VLESS + WS + TLS on port 443.
