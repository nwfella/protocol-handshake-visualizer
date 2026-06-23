# 🌐 Network Protocol Handshakes

**TCP · QUIC · HTTP/1.1 vs HTTP/2 vs HTTP/3**

A real-time animated timeline visualization that shows packets flying between Client and Server across three protocols loading the same 6 resources.

### Why it's incredible to watch

| Protocol | Behavior | Visual |
|----------|----------|--------|
| **HTTP/1.1** | Painfully queues 6 resources one-by-one — 6 round trips | 🔴 Sequential, slow |
| **HTTP/2** | Fires all 6 in one connection, multiplexed streams | 🟢 One connection, interleaved |
| **HTTP/3 (QUIC)** | Skips the handshake entirely with 0-RTT, survives connection migration | 🔵 Fastest, migrates mid-flight |

### Features

- ⚡ **Real-time packet animation** — watch SYN/SYN-ACK/ACK, GET requests, and 200 OK responses fly between Client and Server
- 📊 **Live stats comparison** — total time, packets sent, connection overhead tracked in real-time
- 📈 **Waterfall chart** — classic devtools waterfall showing resource load times side-by-side
- 🏆 **Winner detection** — fastest protocol highlighted at the end
- 🎮 **Playback controls** — Play, Restart, and variable speed (0.3×–5×)
- 🌙 **Dark theme** — easy on the eyes, portfolio-ready

### Live Demo

👉 **[https://nwfella.github.io/protocol-handshake-visualizer/](https://nwfella.github.io/protocol-handshake-visualizer/)**

### Tech Stack

- Pure HTML/CSS/JavaScript — zero dependencies
- `requestAnimationFrame`-based animation loop
- DOM-based packet rendering with CSS transitions
- Responsive layout (works on mobile)

### Educational Value

This visualization makes concrete one of the most impactful performance improvements in web history:

- **HTTP/1.1**: One resource at a time — head-of-line blocking at the application layer
- **HTTP/2**: Multiplexed streams solve application-layer HOL blocking
- **HTTP/3 (QUIC)**: 0-RTT handshake + connection migration solves transport-layer HOL blocking over UDP

---

MIT — built as a portfolio project. [nwfella](https://github.com/nwfella)
