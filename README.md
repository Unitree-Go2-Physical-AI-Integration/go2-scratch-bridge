# go2-scratch-bridge

Keyboard control for the Unitree Go2 through TurboWarp. A Python bridge publishes WebSocket velocity commands to ROS 2 as `/cmd_vel`, and a C++ node forwards them to the Unitree Sport API. Both stages enforce velocity limits and issue a stop when input goes silent.

![ROS 2 Foxy](https://img.shields.io/badge/ROS%202-Foxy-22314E?logo=ros)
![Python 3.8](https://img.shields.io/badge/Python-3.8-3776AB?logo=python&logoColor=white)
![TurboWarp](https://img.shields.io/badge/TurboWarp-blocks-FF4C4C)
![Robot: Unitree Go2](https://img.shields.io/badge/Robot-Unitree%20Go2-black)

## Highlights

- **No custom extension needed.** The project uses TurboWarp's gallery WebSocket extension (`gsaWebsocket`) and plain Scratch blocks: variables, `join` and a forever loop.
- **Simple wire protocol.** One JSON object per message, `{"vx":0.2,"vy":0,"wz":0.7}`, sent at about 20 Hz (`wait 0.05`). Missing keys default to 0; bad messages are logged and ignored.
- **Arm/disarm on the keyboard.** <kbd>Space</kbd> toggles the `armed` variable. When disarmed, the loop keeps sending all-zero commands and resets `vx` and `wz`.
- **Two layers of limits.** The laptop bridge clamps to ±0.6 m/s (`vx`), ±0.3 m/s (`vy`) and ±1.2 rad/s (`wz`). The robot-side node applies the same limits again as ROS parameters.
- **Two watchdogs.** The laptop bridge publishes a zero `Twist` if no message arrives for 0.5 s and on every WebSocket disconnect. The robot node sends a single stop `Move` if `/cmd_vel` is silent for 0.25 s.
- **Direct Sport API request.** `cmd_vel_unitree_bridge` publishes `unitree_api/msg/Request` on `/api/sport/request` with `api_id = 1008` (Move) and parameters `{"x":vx,"y":vy,"z":wz}`.

## Architecture

```mermaid
flowchart LR
    subgraph Browser["Laptop: TurboWarp"]
        TW["go2_teleop.sb3<br/>forever loop, 20 Hz<br/>Space = arm/disarm, R = demo"]
    end
    subgraph Laptop["Laptop: ROS 2 Foxy"]
        WS["scratch_cmdvel_ws.py<br/>ws://0.0.0.0:8765<br/>clamp + 0.5 s watchdog"]
    end
    subgraph Robot["Go2 onboard computer"]
        BR["cmd_vel_unitree_bridge<br/>clamp + 0.25 s timeout"]
        SP[Go2 sport service]
    end
    TW -->|"JSON {vx, vy, wz}<br/>WebSocket"| WS
    WS -->|"/cmd_vel (Twist)<br/>CycloneDDS"| BR
    BR -->|"/api/sport/request<br/>api_id 1008 Move"| SP
```

The TurboWarp program builds the JSON string with `join` blocks and sends it with the WebSocket extension. The Python node (`scratch_cmdvel_ws_bridge`) runs an `asyncio` WebSocket server and spins `rclpy` in the same loop. `/cmd_vel` crosses to the robot over CycloneDDS. The C++ node on the robot converts each `Twist` into a Sport API request.

## The block program (`turbowarp_project/go2_teleop.sb3`)

| Script | Behaviour |
|---|---|
| When green flag clicked | Connect to `ws://127.0.0.1:8765`, wait 1 s, then loop forever: if `armed = 1`, build `msg = {"vx":<vx>,"vy":0,"wz":<wz>}`, show it in a speech bubble and send it; otherwise send `{"vx":0,"vy":0,"wz":0}`. Wait 0.05 s. |
| When <kbd>Space</kbd> pressed | `armed = 1 - armed`; on disarm, set `vx` and `wz` to 0 |
| When <kbd>R</kbd> pressed | Demo routine: forward at 0.5 m/s for 3 s, turn at 0.7 rad/s for 4 s, then stop |

Students change behaviour by setting the `vx` and `wz` variables from their own scripts.

## Hardware & software

| | |
|---|---|
| Robot | Unitree Go2, with `unitree_ros2` on the onboard computer |
| Laptop | Ubuntu 20.04, ROS 2 Foxy, Python 3.8, `websockets` |
| Front end | TurboWarp (desktop or web) with the `gsaWebsocket` extension |
| Middleware | CycloneDDS between laptop and robot (`CYCLONEDDS_URI`) |
| Robot-side node | C++ / `rclcpp`, `geometry_msgs`, `unitree_api` |

## Quick start

**On the laptop**

```bash
cd ros2_ws_bridge
pip3 install --user -r requirements.txt
source ~/unitree_ros2/setup.sh          # ROS 2 Foxy + CycloneDDS config
python3 scratch_cmdvel_ws.py            # logs: WebSocket listening on ws://0.0.0.0:8765
```

Open TurboWarp, load `turbowarp_project/go2_teleop.sb3` and click the green flag. If TurboWarp runs on another device, change the URL block to `ws://<LAPTOP_IP>:8765` and open port 8765 in the firewall.

Check that commands flow:

```bash
ros2 topic hz /cmd_vel     # about 20 Hz while the bridge runs
```

**On the robot**

Build `ros2_cmd_vel_bridge/cmd_vel_unitree_bridge.cpp` in an `ament_cmake` package named `cmd_vel_unitree_bridge` with executable `cmd_vel_unitree_bridge_node` (depends on `rclcpp`, `geometry_msgs`, `unitree_api`). The package files are not in this repo yet. Then:

```bash
source ~/unitree_ros2/cyclonedds_ws/install/setup.bash
source <your_ws>/install/setup.bash
ros2 run cmd_vel_unitree_bridge cmd_vel_unitree_bridge_node \
  --ros-args -p max_vx:=0.4 -p timeout_s:=0.25
```

See [docs/setup.md](docs/setup.md) and [docs/troubleshooting.md](docs/troubleshooting.md).

## Configuration

| Name | Where | Default | Meaning |
|---|---|---|---|
| `HOST`, `PORT` | `scratch_cmdvel_ws.py` | `0.0.0.0`, `8765` | WebSocket listen address |
| `MAX_VX`, `MAX_VY`, `MAX_WZ` | `scratch_cmdvel_ws.py` | 0.6, 0.3, 1.2 | Clamp limits (m/s, m/s, rad/s) |
| `WATCHDOG_SEC` | `scratch_cmdvel_ws.py` | 0.5 s | Zero `Twist` after this much silence |
| `WATCHDOG_TICK_SEC` | `scratch_cmdvel_ws.py` | 0.05 s | Watchdog timer period |
| `max_vx`, `max_vy`, `max_wz` | ROS params, C++ node | 0.6, 0.3, 1.2 | Robot-side clamp limits |
| `timeout_s` | ROS param, C++ node | 0.25 s | Send one stop `Move` after this much silence |
| URL block | `go2_teleop.sb3` | `ws://127.0.0.1:8765` | Bridge address |

## Repository layout

```text
.
├── ros2_ws_bridge/
│   ├── scratch_cmdvel_ws.py        # WebSocket -> /cmd_vel (laptop)
│   └── requirements.txt            # websockets
├── ros2_cmd_vel_bridge/
│   └── cmd_vel_unitree_bridge.cpp  # /cmd_vel -> /api/sport/request (robot)
├── turbowarp_project/
│   └── go2_teleop.sb3              # block program
└── docs/                           # setup + troubleshooting
```

## Limitations & next steps

- The WebSocket server has no authentication and listens on all interfaces. Anyone on the network can send commands. Run it on an isolated network and bind to `127.0.0.1` when TurboWarp is on the same laptop.
- While the bridge runs it publishes zero `Twist` at 20 Hz even when idle. The robot then keeps receiving `Move(0,0,0)`, which overrides other controllers (app, Nav2). Stop the bridge before using another controller.
- The block program always sends `vy = 0`; sideways motion is not exposed yet.
- Package files (`package.xml`, `CMakeLists.txt`) for the robot-side node are not in the repo.
- `requirements.txt` is unpinned. The handler uses the two-argument `(websocket, path)` form, which `websockets` 14+ no longer calls. Use `websockets<14`.
- Tested on ROS 2 Foxy only.
- Next: arrow-key and 8-direction presets mapped to `vx`, `vy` and `wz`, and student-friendly blocks such as "walk forward N seconds".

## Related projects

- [go2-voice-nav](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-voice-nav): voice commands to Nav2 goals
- [go2-react-controller](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-react-controller): ReAct agent with robot tools via the Unitree SDK
- [go2-visitor-assistant](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-visitor-assistant): face-recognition reception and escort
- [go2-slam-nav2](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-slam-nav2): SLAM Toolbox + AMCL + Nav2 on the real Go2
- [go2-gazebo-slam](https://github.com/Unitree-Go2-Physical-AI-Integration/go2-gazebo-slam): Gazebo simulation of Go2 SLAM
- Article: [From Mapping to Movement: Nav2 Navigation and AI Agent Control on the Unitree Go2 EDU](https://medium.com/@sahaseashangalle/from-mapping-to-movement-nav2-navigation-and-ai-agent-control-on-the-unitree-go2-edu-e37041259d08)

## Credits

Built by Sahas Eashan during the Robotics Engineering internship at WSO2 (now Choreo Labs), 2025–26.

Uses the TurboWarp WebSocket extension by GodSlayerAKP (`extensions.turbowarp.org/godslayerakp/ws.js`) and the stock Scratch "Dog2" sprite.

## License

Apache-2.0, see [LICENSE](LICENSE).
