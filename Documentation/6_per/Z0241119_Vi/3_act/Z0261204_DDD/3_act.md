## Z026/12/04(五)

### Q:写一个工具，类似uu远程，让win8和mac，可以通过网络，协助访问

### A:Claude code

I'll build a cross-platform remote-assistance tool in Python: a relay server so machines can reach each other by device code, plus a client that can both be controlled and control others. Win8 can only run Python 3.8, so all the code stays 3.8-compatible.

Now the relay server.

Now the controlled-side (host) session: screen capture, diffing and input injection.

Now the viewer (controller) window.

Now the main application window.

Now tests: crypto, handshake, relay pairing, and the full host-streaming path end to end.

Core tests pass. Next I'm running the full GUI under a virtual display to check screen streaming and remote mouse input.

Python 3.12 has Tk. I'll use it for a headless end-to-end run.

Expected without a display. Now the full GUI run: one app instance that both hosts and connects to itself over LAN direct (127.0.0.1), plus a remote mouse-move check.

Self-connection checks out, but the pointer test landed off-target, likely because the viewer window shares the screen and feeds its own Motion events back. I'm checking the coordinate mapping on its own and reviewing the screenshot next.

Coordinate mapping checks out exactly, and the screenshot shows the expected mirror effect with the remote pointer drawn in. Next I'm fixing the mss deprecation warning while keeping the older version working, then testing the relay through the real GUI client.

The relay paired both sessions, with the wrong password rejected and the second session running for 11s. The test script stalled on a static screen, so I'm rerunning it with unbuffered output and a timeout.

Nothing printed at all, which points at the X server rather than the app. I'll start Xvfb directly.

The relay path checks out, and the timeout was only a static screen against a 10s socket timeout; I'm widening the test timeout and rerunning.

The relay was killed by the earlier background job finishing at the same moment. Rerunning cleanly:

The full relay path checks out, from device registration through to clean disconnect. I'm writing the build scripts, the server deployment file and the README next.

Last checks: confirm all code parses as Python 3.8 syntax (the Win8 target) and rerun the tests after the mss change.

RemoteDesk 完整源码（含打包脚本、中继服务器部署文件）和使用说明

我写好了一个远程协助工具 **RemoteDesk**，用法和 UU 远程类似：对方报出设备码和临时密码，你输入后就能看到并操作对方的屏幕。Windows 8 和 Mac 之间可以互相控制。不过目前只在 Linux 虚拟桌面上跑通过，**还没有在真实的 Win8 或 Mac 电脑上运行过**。源码压缩包和说明文档已经发给你。

**它由两部分组成：**
- **客户端**：同一个程序，既能被控，也能控制别人。界面显示本机设备码、临时密码，有“连接”入口；被控时会有红色提示和“断开被控”按钮。
- **中继服务器**：负责按设备码把两台电脑配对，跨网络连接时需要。要放在一台有公网 IP 的云服务器上，运行 `python3 relay.py --port 21116 --key 你的密钥`。服务器只需要 Python，不用装别的东西。
- 如果两台电脑在同一个局域网，可以不要服务器，直接输入对方界面上显示的 `IP:21118` 连接。

**已有功能：**
- 实时画面：只传变化的区域；有流畅、标准、高清三档画质；能切换多显示器；能看到对方的鼠标指针。
- 鼠标：移动、拖拽、左中右键、双击、滚轮。键盘：Windows 控 Mac 时，Ctrl 自动当作 Command 用（可关闭）。
- 双向剪贴板文字同步。
- 全程加密，中继服务器看不到画面和按键；连续输错 5 次密码锁定 1 分钟。

**测过的部分：**
- 加密、握手、中继配对的自动测试，9 项全部通过。
- 在 Linux 虚拟桌面上，用真实界面做了两种连接：局域网直连本机，以及经中继连接。画面约 15 帧/秒；鼠标位置换算准确；输错密码会被拒绝；断开后状态都能正确恢复。
- 代码按 Python 3.8 的语法检查过（Win8 能装的最高版本就是 3.8）。

**上真机前要注意：**
1. **Mac 被控端**要在“系统设置 → 隐私与安全性”里打开“屏幕录制”和“辅助功能”两个权限，否则对方只能看到桌面壁纸，也控制不了。程序会检测缺哪个权限，点“去授权”可直接跳到设置页。
2. **Win8** 上要装 Python 3.8.10。运行 `build_windows.bat` 能打包成单个 `RemoteDesk.exe`。
3. Mac 上运行 `build_mac.sh` 能打包成 `RemoteDesk.app`。
4. 这一版没做 P2P 直连：跨网络时，画面流量全部经过中继服务器。也还不支持文件传输和声音。
5. 为了在 Win8 上免装额外组件，加密只用了 Python 自带的功能。代价是：中继服务器的管理者理论上能截下握手数据，离线反复猜密码。所以中继服务器最好自己部署，固定密码设长一点。

具体步骤见 README.md。需要的话，我可以接着加文件传输，或者做 P2P 直连来省掉服务器流量。

### Q2:做一版p2p直连，通过服务器的话，增加了安全风险。需要在win7以上和mac上能安装，直接用c语言写，把源码和安装文件，分别打包发出来。

### A2:Claude code

This is a big change, so here's the plan before I start:

- **P2P**: the server only does matchmaking. It swaps the two sides' public IP addresses, then the two machines punch a UDP hole and connect to each other directly. Screen and keyboard traffic never passes through the server.
- **Security**: the key is derived from the password with a PAKE (CPace on X25519), so even someone who controls the server can't take the captured data offline and brute-force the password. Data is encrypted with XChaCha20-Poly1305.
- **Language**: core logic, the Windows version and the matchmaking server are pure C. The Mac interface has to use Cocoa, so that layer is Objective-C (a superset of C).

Checking the build environment first:

Cross-compiler and installer tool are ready. Next I'll fetch the well-known open-source C libraries I'll bundle: Monocypher (crypto), stb (JPEG encode/decode) and KCP (reliable transport over UDP).

Monocypher 4.0.2 is fetched from its GitHub repo since the proxy blocked the original site. This Linux machine can't build the Mac .dmg, so I'm building the Windows installer here and will add a build script and GitHub Actions config for the Mac version.

Now the shared foundation: platform helpers (threads, time, random, UDP).

Now the protocol definitions and crypto (CPace PAKE + per-packet encryption):

Now the platform interface and the engine API that the UI layer uses:

Next the media code: screen diffing, JPEG encode/decode, and drawing the cursor.

Now the engine itself: rendezvous, hole punching, the handshake, KCP and streaming.

The engine is written, and I'm fixing review issues next: a possible deadlock between the framebuffer and engine locks, a mutex copied by value, a viewer settings message that would override the Ctrl/Cmd swap, and leftover scaffolding.

Now the rendezvous server. It only matches devices and swaps addresses, and never forwards any screen or keyboard data:

Now a test platform layer for Linux (synthetic screen, records injected input) and a test program that drives a real host↔viewer session:

Builds cleanly apart from style warnings, which I'll tidy. First, the real test: a server, a host and a viewer as three separate processes talking over UDP.

The core works end to end, with the P2P connection, wrong-password rejection, IP direct connect, offline reporting and frame decoding all passing. The script hung only on `wait` because the server never exits, so I'm reading the host's log next.

All checks pass so far: the click and Ctrl/Cmd swap behaved correctly, clipboard syncs both ways, and the server only saw registrations and connection requests. Next I'll test robustness with 20% packet loss and lockout after repeated wrong passwords.

Packet loss and lockout both checked out: the picture arrived intact under 20% loss, and the 1-minute lockout after 5 bad passwords held. Next I'm moving to the Windows platform layer, GDI capture and SendInput.

Config file paths need to handle non-ASCII Windows usernames (e.g. `C:\Users\张三`), so I'll open them with a wide-char path on Windows:

Now the Windows interface (Win32 API, pure C): main window, settings dialog and remote-view window.

The file is fine, just longer than I estimated. On to the Windows UI:

Enter in the password box comes through as IDOK in a non-dialog window, so I'm fixing that before compiling. Then I'll add the app icon and Windows resources (manifest, DPI awareness, modern controls).

Now cross-compiling for Windows (32-bit, so one exe runs on both 32- and 64-bit Win7+):

The exe relies only on classic msvcrt.dll and system DLLs, so I'm checking that none of its imports postdate Windows 7.

Every imported function runs on Windows 7, and the Win8.1-only DPI API is loaded dynamically. I'm installing Wine to test the Windows build while I write the Mac version.

While Wine installs, the Mac version. First the key-code table between Windows virtual keys (the wire format) and Mac key codes:

Now the Mac interface in Objective-C (Cocoa), with the same layout and behaviour as the Windows version:

Reviewing the Objective-C: several methods are called before the compiler has seen their declarations, which is an error under ARC. I'll declare them up front:

Wine is installed. A small type fix in the Objective-C first, then the Windows exe runs under Wine. Its config gets a fixed password so the Linux test viewer can connect to it.

The core engine, matchmaking server and Windows build are written, with the Windows exe compiling for Win7+ but not run under Wine since it crashes in this sandbox. Next up are the Windows installer, the Mac build script and packaging.

Now the build scripts for all three targets, the Mac app bundle metadata, and a GitHub Actions workflow that builds the Mac `.dmg` on a real Mac runner:

Windows 安装包和服务器都已生成，正在写说明文档并打包。

源码包和安装文件包（Windows 安装版和免安装版、Linux 配对服务器；Mac 版需要在 Mac 上编译）

P2P 直连版已经用 C 语言写好，源码和安装文件分别打成两个包发给你了。Windows 安装包已生成，但还没在真实的 Windows 上运行过。Mac 版的代码从来没有编译过，安装包要你在 Mac 上自己生成。

## 安全性

- **画面、键鼠、剪贴板都在两台电脑之间直接传输，不经过服务器。** 服务器只负责交换双方的 IP 地址。即使服务器被入侵，也拿不到任何画面和操作。
- **可以完全不用服务器：** 直接输入对方的 IP 就能连。局域网内直接可用；跨公网要在被控端路由器上把 UDP 21118 映射到被控电脑。
- **密码不会在网络上传输：** 双方用一种专门的密码验证协议（CPace），别人抓包也无法离线暴力破解密码。
- **全程加密：** 每次连接用新的密钥，数据用 XChaCha20-Poly1305 加密。加密库是公开且经过审计的 Monocypher。
- **防爆破：** 5 分钟内输错 5 次密码，锁定 60 秒。

## 两个包的内容

**源码包（RemoteDesk-2.0.0-源码.zip）**
- 全部 C 代码。Mac 的界面部分只能用 Objective-C 写，这是 macOS 系统的限制。
- Windows、Mac、服务器三个构建脚本。
- 一个 GitHub 自动构建配置：没有 Mac 的话，把源码推到 GitHub（私有仓库也可以），它会在云端 Mac 上生成 .dmg 安装包。
- 测试脚本和详细说明文档 README.md。

**安装文件包（RemoteDesk-2.0.0-安装文件.zip）**
- **Windows：**
  - `RemoteDesk-Setup-2.0.0.exe` 是安装版，安装时会自动放行防火墙。
  - `RemoteDesk-2.0.0-win-portable.exe` 是免安装的单文件版。
  - 都是 32 位程序，Win7 到 Win11 的 32 位和 64 位系统都能用。
- **配对服务器：** `rd-server-linux-x64` 和服务配置文件。只有用"设备码"连接时才需要。
  - 放到任意一台有公网 IP 的 Linux 云服务器上，放行 UDP 21116 端口。
  - 然后在两端的"设置"里填上 `服务器IP:21116`。
- **Mac：** 一份说明，写了如何生成安装包。Mac 安装包只能在 Mac 上编译，这台 Linux 机器做不了。在 Mac 上运行 `./build_mac.sh` 就能生成，Intel 和 M 系列芯片都能用。

## 测试情况

**已测试通过：** 在 Linux 上用三个进程模拟服务器、被控端和控制端，走真实网络传输，以下都正常：
- 用设备码 P2P 连接（约 20 毫秒连上）
- IP 直连
- 错误密码被拒绝
- 连续输错后的锁定
- 20% 丢包下仍能正常连接
- 画面传输
- 键鼠操作，包括多显示器坐标和 Ctrl/Command 互换
- 剪贴板双向同步

**没有测试的：**
- **Windows 界面和截屏：** 程序编译成功，也确认了用到的系统接口在 Win7 上都有，但没有在真实的 Windows 上运行过。Linux 上用来模拟 Windows 的 Wine 自身会崩溃，没法测。
- **Mac 版：** 代码从来没有编译过，第一次在 Mac 上编译时可能需要改几处小错误。如果报错，把错误信息发给我。

## 已知限制

- **有的网络环境连不上：** 部分 4G/5G 网络和公司网络无法打通。这时可以改用 IP 直连加端口映射。我有意没有做服务器中转，因为中转正是你担心的安全风险。
- **Mac 需要信任和授权：**
  - 程序没有做苹果公证。第一次打开要右键选"打开"。
  - 作为被控端，要在"隐私与安全性"里打开"屏幕录制"和"辅助功能"。
- **有些界面无法远程操作：** Windows 的管理员权限确认窗口、登录界面，以及 Mac 的锁屏界面。
- **其他：** 暂时不支持文件传输和声音。

