# 🚀 PeerFlux

**Connections that think.**

> Self-optimizing peer-to-peer networking for games and real-time apps.
> Direct when possible. Relay when needed.

---

## ✨ What is PeerFlux?

PeerFlux is a lightweight networking SDK that automatically finds the best way to connect players:

* 🌐 **IPv6-first** — direct connections whenever possible
* 🔗 **P2P by default** — no unnecessary servers
* 🔄 **Automatic fallback** — seamlessly uses relay when needed
* ⚡ **Real-time optimized** — built for games and interactive apps

> Every packet finds its best path.

---

## 🧠 Why PeerFlux?

Most multiplayer solutions force you into a single model:

* Server-based (expensive 💸)
* Or manual P2P setup (complex 😵)

**PeerFlux does something different:**

```text
IPv6 Direct → P2P (NAT Traversal) → Relay (Fallback)
```

All handled automatically.

---

## 🔥 Key Features

* 🧠 **Self-optimizing connections**
* 🌍 **IPv6-first networking**
* 🔌 **Simple API (engine-friendly)**
* 💸 **Reduced relay/server cost**
* 🕹️ **Designed for multiplayer games**
* 🔍 **Connection diagnostics & insights**

---

## 📦 Installation

> (Coming soon)

For now, clone the repository:

```bash
git clone https://github.com/yourname/peerflux
```

---

## 🚀 Quick Start (Godot)

```gdscript
var pf = PeerFlux.new()

pf.init({
    "signaling_url": "wss://your-server"
})

pf.join_room("room_123")

pf.on_peer_connected(func(peer_id):
    print("Connected:", peer_id)
)

pf.on_message(func(peer_id, data):
    print(data)
)

pf.send(peer_id, {"type": "move", "x": 10})
```

---

## 🔍 Connection Strategy

PeerFlux automatically selects the best connection path:

| Priority | Method      | Description              |
| -------- | ----------- | ------------------------ |
| 1        | IPv6 Direct | Fastest, zero relay cost |
| 2        | P2P (UDP)   | NAT traversal via ICE    |
| 3        | Relay       | Reliable fallback        |

---

## 🧪 Debugging

Enable debug logs to see what’s happening under the hood:

```gdscript
pf.enable_debug(true)
```

Example output:

```
[PeerFlux] Trying IPv6 direct...
[PeerFlux] Falling back to P2P...
[PeerFlux] Using relay (TURN)
```

---

## 🏗️ Architecture

PeerFlux is built on top of:

* WebRTC (data channels, ICE)
* Custom signaling layer
* Adaptive connection strategy engine

---

## 🎯 Use Cases

* 🎮 Multiplayer games (indie / AA)
* 🧩 Game engines (Godot, Unity soon)
* 🤖 Real-time AI agents
* 🌐 Peer-to-peer apps

---

## 🆚 Comparison

| Feature             | PeerFlux | Photon | Nakama |
| ------------------- | -------- | ------ | ------ |
| P2P-first           | ✅        | ❌      | ❌      |
| IPv6 optimization   | ✅        | ❌      | ❌      |
| Auto path selection | ✅        | ❌      | ❌      |
| Cost efficiency     | ⭐⭐⭐⭐     | ⭐⭐     | ⭐⭐⭐    |

---

## 🗺️ Roadmap

* [ ] v0.1 Basic P2P connection
* [ ] IPv6 priority routing
* [ ] Relay fallback (TURN)
* [ ] Godot plugin
* [ ] Unity SDK
* [ ] Matchmaking layer
* [ ] AI-assisted routing (experimental)

---

## 🤝 Contributing

Contributions are welcome!

Open an issue or submit a PR 🚀

---

## 📄 License

MIT License

---

## 🌐 Vision

PeerFlux is not just a networking library.

It’s a step toward:

> **A smarter, self-optimizing internet layer for real-time applications.**

