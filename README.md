# IoT Stack — Modbus TCP Simulator + Node-RED

Local development stack for testing Modbus TCP register decoding workflows in Node-RED.

## Stack

| Service | Image | Port | Purpose |
|---|---|---|---|
| `modbus-sim` | `oitc/modbus-server` | 5020 | Modbus TCP simulator — test bench for all data types |
| `nodered` | `nodered/node-red` | 1880 | Flow editor for reading and decoding registers |

Both containers run on the `iot-net` bridge network and address each other by container name.

## Prerequisites

- Docker Engine + Docker Compose v2
- Ports `1880` and `5020` free on host

## Init

```bash
cd "~/SiravichU/BGrimm/Energy Intelligent/iot-stack"
docker compose up -d
docker compose ps      # verify both containers are "Up"
```

Persistent state is bind-mounted:
- `./nodered-data/` → Node-RED `/data` (flows, settings, palette)
- `./modbus-config/server_config.json` → simulator config (read-only)

Flows and register values survive `docker compose down` / restart.

## First-time Node-RED setup

1. Open <http://localhost:1880>
2. **Menu → Manage palette → Install** `node-red-contrib-modbus`
3. *(Recommended)* also install `node-red-contrib-buffer-parser` — gives a drop-down for byte order and one-click 32-bit / float decoding
4. In a Modbus Read node, configure the server:
   - **Type:** `TCP`
   - **Host:** `modbus-sim` *(container name — works because both containers share `iot-net`)*
   - **Port:** `5020`
   - **Unit-Id:** `1`
   - **Reconnect:** Yes

## Sanity test

Read holding register at **0-based address 99** (= config key `"100"`) with FC 3, quantity 1.
Expected: `msg.payload[0] === 12345`. If yes, your connection and addressing offset are correct.

Then read 0-based 399 quantity 2 as FLOAT32 (ABCD) — must equal `75.5`. If not, byte/word order is wrong.

## Register map (test bench)

See `modbus-config/server_config.annotated.json` for descriptions per register. Addresses below are **1-based** (as in the config file) — subtract 1 when configuring Node-RED.

| Range | Type | Notes |
|---|---|---|
| 100–103 | UINT16 | 12345, 65000, 0, 32768 |
| 110–113 | INT16 | -100, 32767, -32768, 100 |
| 200–207 | INT32 (ABCD) | 123456789, -100, 1000000, -2000000000 |
| 300–307 | UINT32 (ABCD) | 4000000000, 86400, 65536, 12345678 |
| 400–409 | FLOAT32 (IEEE 754, ABCD) | 75.5, 3.14159, -25.75, 100.123, 0.001 |
| 500–524 | STRING (ASCII) | `PUMP-01`, `MOTOR-A`, `Bgrimm-AI` |
| 600–602 | BIT-PACKED | 0x4115 (bits 0,2,4,8,14), 0x0000, 0xFFFF |
| 700–711 | Engineering values | temp ×10, pressure ×10, flow, setpoints |
| Coils 1–6 | Boolean R/W (FC 1 / 5 / 15) | pump cmd, valve, alarm-reset |
| DI 1–3 | Boolean RO (FC 2) | e-stop, level, door |

Byte / word order across the bench: **ABCD** (big-endian byte, big-endian word).

## Editing register values

1. Edit `modbus-config/server_config.json`
2. Restart only the simulator: `docker compose restart modbus-sim`

Node-RED keeps running — no flow loss.

## Common commands

```bash
docker compose up -d                  # start
docker compose down                   # stop and remove containers (volumes kept)
docker compose restart modbus-sim     # apply server_config.json edits
docker compose logs -f nodered        # tail Node-RED logs
docker compose logs -f modbus-sim     # tail simulator logs
```

## File structure

```
iot-stack/
├── docker-compose.yml
├── README.md
├── modbus-config/
│   ├── server_config.json             # active config (mounted into modbus-sim)
│   └── server_config.annotated.json   # same registers + per-address descriptions
└── nodered-data/                      # Node-RED /data volume
```

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Connection refused from Node-RED | Use host `modbus-sim` (not `localhost`) — both containers must be on `iot-net` |
| Reads return all zeros | Off-by-one — Node-RED is 0-based, config is 1-based |
| 32-bit value swings wildly | Wrong word order — try CDAB |
| Float looks like garbage | Wrong byte order — swap to BADC / DCBA via buffer-parser |
| Negative INT16 looks like 65436 | Reading as UINT16 — apply `if (v > 32767) v -= 65536` |
| String has odd characters | Hi/lo byte swap inside register |
