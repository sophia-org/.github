# Sophia

Sophia is a display server inspired by Plan 9. It runs on Linux today and aims to run on other operating systems. It has atomic display transactions, a namespace for every client and a native X11 server. Engine owns the input devices and the display. The window manager and the shell run as separate processes, so a crash in either one doesn't take your session down.

X11 is a full frontend, served by Sophia's own X server. Everything else talks to Sophia over one shared 9P2000.L core. Each role keeps its own endpoint, file tree and permissions, even though they all share one server implementation.

## Three goals

Three goals guide Sophia. **Security** means each program gets only the access it needs. **Portability** means a feature follows the same rules on every system that offers it. **Speed and low resource use** mean doing less work per frame. We measure how much CPU time each frame takes.

When the goals conflict, security comes first. [Secure, light and portable](https://sophia.gg/blog/secure-light-portable/) explains why, and says what isn't finished.

## The shape

```text
  X11 clients              9P clients: WM · shells · output
        │                  lock · factotum · inspection · portals
        ▼                              │
  ┌────────────────┐          ┌────────────────────┐
  │ X AUTHORITY    │          │ SHARED 9P CORE     │
  │ Native X11     │          │ 9P2000.L           │
  │ server         │          │ Separate exports   │
  │                │          │ and endpoints      │
  └───────┬────────┘          └────────┬───────────┘
          │     admitted transactions, │
          │     proposals and commands │
          └──────────────┬─────────────┘
                         ▼
 ┌───────────────────────────────────────────────┐
 │                SESSION OWNERS                 │
 │         admission · routing · policy          │
 └───────────────────────┬───────────────────────┘
                         ▼
 ┌───────────────────────────────────────────────┐
 │                 SOPHIA ENGINE                 │
 │ input · scene · commits · rendering · scanout │
 └───────────────────────┬───────────────────────┘
                         ▼
 ┌───────────────────────────────────────────────┐
 │                   DRM / KMS                   │
 └───────────────────────────────────────────────┘
```

Engine commits each window's geometry and pixels together. The window manager proposes layout and focus from anonymous nodes and never sees titles, process IDs or pixels. Shells draw panels, launchers and switchers through their own interfaces, and they get window metadata only with separate permission.

Administration and the metadata broker joined the shared 9P core in November. Existing applications use X11 today. The 9P application frontend for new applications and the shared contract between frontends and Engine are still planned.

## What Sophia borrows from Plan 9

A namespace is everything a connection can reach. The session builds each client's socket directory and discovery file from trusted policy, and every endpoint serves its own tree and checks what the client may do. A client proves its identity when it connects, and that identity is fixed for the connection. A path, an attach name or an open file doesn't grant permission on its own. X11 keeps its own admission checks.

The roles share file operations, not a record format. Small commands and discovery use lines of text; window-manager and shell traffic keeps compact binary records. Clients speak 9P directly. Kernel mounts aren't a security boundary, and Sophia doesn't use Plan 9's draw protocol.

## How applications share data

When you paste text from a confined browser into a terminal, both programs speak X11. Sophia's X authority asks the [portal service](https://github.com/sophia-org/sophia/blob/master/docs/portal-authority.md) over 9P whether the terminal may receive the text. The grant covers that transfer alone. A paste in the other direction needs its own grant.

An installed desktop has passed clipboard, PRIMARY and screen capture checks. A capture grant lets a client read one output through its 9P files. It grants no input control. Locking the screen cuts off further reads.

All 32 captures succeeded in a [test with mirrored displays](https://github.com/sophia-org/sophia/blob/master/docs/notes/investigations/hok3zvgt-deliver-the-admitted-observer-output-status-and-capture-path.md#current-resumption). We observed the session for more than five minutes, too briefly to judge long-term stability.

The [target architecture](https://github.com/sophia-org/sophia#target-portal-architecture) brings X11 applications and native C and Rust clients to the same portal service. Sophia is testing local shared-memory rings alongside sockets for portal traffic. Drag-and-drop, file and URI handoff, trusted prompts and notifications are still in development.

Wayland is possible but off the roadmap. Someone could write a compatibility layer as a client of the planned 9P application frontend, once that frontend exists.

## Agents and remote control

Agent and remote control over 9P is in development. Agents and remote operators use the same interfaces as every other client, each with its own identity and revocable grants. Private trials work in disposable desktops, including one over SSH. An ordinary login issues no operator grants yet. [Who is driving the desktop?](https://sophia.gg/blog/who-is-driving/) explains the design, and the [operator security guide](https://github.com/sophia-org/sophia/blob/master/docs/sophia-operator-security.md) covers its limits.

## Repositories

- **[sophia](https://github.com/sophia-org/sophia):** Engine, the X server, the shared 9P core, portals and session supervision. The [roadmap](https://github.com/sophia-org/sophia/blob/master/docs/strategic-roadmap.md) tracks the remaining work.
- **[sophia-website](https://github.com/sophia-org/sophia-website):** The source for [sophia.gg](https://sophia.gg), its documentation and blog.
- **[hagia](https://github.com/sophia-org/hagia):** The reference window manager, a tiling window manager written in Nim. It uses Sophia's window-manager files over 9P and never sees window titles or contents.
- **[narthex](https://github.com/sophia-org/narthex):** A reference shell that describes panels for Engine to draw and reserves screen space through Sophia's shell files.
- **[sophia-desktop-sdk-c](https://github.com/sophia-org/sophia-desktop-sdk-c):** Native C99 client libraries for every Sophia role. They build without a Sophia checkout, and Nim and other languages can call them.
- **[sophia-desktop-sdk-rs](https://github.com/sophia-org/sophia-desktop-sdk-rs):** The same role clients for Rust.
- **[lom](https://github.com/sophia-org/lom):** A native shell drawn on the GPU with Masonry and Vello.
- **[provlita](https://github.com/sophia-org/provlita):** A native GPU dock built with Xilem and Vello.
- **[kleis](https://github.com/sophia-org/kleis):** A native screen locker for Sophia's lock role.
- **[niltempus](https://github.com/sophia-org/niltempus):** One person's desktop assembled from Sophia, Hagia, Lom and bemenu, with its installer and qualification tools.

## Build on Sophia

Window managers and shells run outside Engine, so you can write them in any language without taking over composition or input. If a supervised window manager or shell exits, Engine keeps the last frame on screen while the session restarts it.

Start with [Building on Sophia](https://sophia.gg/docs/building-on-sophia/), the [architecture map](https://sophia.gg/docs/architecture/) and the [protocols list](https://sophia.gg/docs/protocols/). The C and Rust SDKs above implement the client side. The [one-core decision](https://github.com/sophia-org/sophia/blob/master/docs/notes/decisions/zsx0tk4k-serve-every-public-role-from-one-9p-core-with-namespaces-as-composed-trees-and-portals-as-binds.md) explains where Sophia is headed, and the [status section](https://sophia.gg/#status) on the site says what's built today. Sophia is experimental and not yet a daily-driver desktop.

Agents can start from [sophia.gg/llms.txt](https://sophia.gg/llms.txt), a short map of the docs, specifications and code.
