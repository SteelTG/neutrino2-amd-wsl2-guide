# Neutrino-2 on AMD (WSL2)

Run [Fermion Research Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2) (26B, ~5.2 GB packed) locally on an **AMD Radeon RX 6700 XT** under **Windows 11 + WSL2**.

**Version:** 0.1.0 · **Date:** 2026-12-27

English | [Русский](README.ru.md)

> **Note on placeholders:** this guide uses `youruser` as the WSL username. Replace it with your actual username throughout (for example, via Find & Replace). In `.bat` files, `~` does not expand in non-interactive shells, so full paths like `/home/youruser/...` are used intentionally.

---

## Tested on

| Component | Value |
|---|---|
| GPU | AMD Radeon RX 6700 XT (RDNA2, 12 GB VRAM) |
| OS | Windows 11 + WSL2 (Ubuntu 26.04 LTS) |
| Windows driver | AMD Adrenalin **26.2.2+** (required for WSL2 GPU) |
| llama.cpp | **v1.1.1** (build `1579b02`) — do not upgrade |
| neutrino2-vulkan | commit `f1681f63` (24 Dec 2026) |
| Mesa | 26.3.3 (kisak/kisak-mesa PPA) |
| Nix | 2.36.1 (flakes enabled) |
| fermion-research (Collider) | 0.3.40 |

> ⚠️ Only RX 6700 XT was tested. Other RDNA2/RDNA3 cards (RX 6xxx/7xxx) will likely work but are untested. **NVIDIA is NOT supported by this path** (use the official `fermion` runtime instead).

---

## What you get

- **Neutrino-2** running on GPU via Vulkan → Dozen (D3D12 translation layer in WSL2)
- **OpenAI-compatible API** at `http://127.0.0.1:8090/v1`
- **Web chat UI** at `http://127.0.0.1:8090/`
- **Fermion Collider** CLI agent (file read/write, terminal, search)
- **One-click autostart** via a Windows `.bat` file
- Speed: **~47 tok/s** on empty context, ~34 tok/s at 4K context

---

## Requirements

- AMD Radeon RX 6700 XT (or another RDNA2/RDNA3 card — untested)
- Windows 10/11 with WSL2
- ~15 GB free disk space (Nix store + weights + GGUF)
- Internet connection for initial setup

---

## Build steps

### 1. WSL2 + Ubuntu

In PowerShell (Administrator):

```powershell
wsl --install -d Ubuntu
```

Reboot, launch Ubuntu, create a user (`youruser` is used in examples below).

Check `systemd` (required for Nix daemon):

```bash
systemctl --user status
```

Expected: `active (running)`. If not, add `systemd=true` under `[boot]` in `/etc/wsl.conf`, then in PowerShell:

```powershell
wsl --shutdown
```

…and re-enter Ubuntu.

### 2. AMD driver in Windows

Download and install **AMD Software: Adrenalin Edition 26.2.2 or newer** from AMD's website. Reboot.

Verify: `AMD Software: Adrenalin Edition` → System → Driver Version.

### 3. Vulkan in WSL2 (Dozen)

In Ubuntu:

```bash
sudo apt update
sudo apt install -y vulkan-tools mesa-vulkan-drivers
sudo usermod -aG render youruser
sudo usermod -aG video youruser
```

Restart WSL (in PowerShell):

```powershell
wsl --shutdown
```

…then re-enter Ubuntu and install Dozen via PPA:

```bash
sudo add-apt-repository -y ppa:kisak/kisak-mesa
sudo apt install -y mesa-vulkan-drivers
```

Verify:

```bash
vulkaninfo --summary | grep deviceName
```

Expected: `deviceName = Microsoft Direct3D12 (AMD Radeon RX 6700 XT)`.

If you see `llvmpipe` — Dozen is not picked up. Check the PPA, the Windows driver version, and group membership.

### 4. Nix

```bash
curl --proto '=https' --tlsv1.2 -L https://nixos.org/nix/install | sh -s -- --daemon
```

Close and reopen the terminal. Enable flakes:

```bash
mkdir -p ~/.config/nix && echo "experimental-features = nix-command flakes" >> ~/.config/nix/nix.conf
```

Verify:

```bash
nix --version
nix show-config | grep experimental-features
```

### 5. Clone `neutrino2-vulkan`

```bash
git clone https://github.com/danslo/neutrino2-vulkan.git
cd /mnt/c/Windows/system32/neutrino2-vulkan   # example path
```

### 6. Download weights

```bash
nix develop --command just download
```

Downloads `neutrino-2-server.weights` (4.8 GB) and draft (0.13 GB) to `~/.fermion/models/`, verifies SHA-256.

### 7. Convert to GGUF

```bash
nix develop --command just convert
```

Creates:

- `~/.fermion/models/neutrino-2-packed.gguf` (~5.22 GB)
- `~/.fermion/models/neutrino-2-draft.gguf` (~0.24 GB)

### 8. Start the server on GPU

> **Important:** the server and the Collider agent must run in **two separate Ubuntu terminal windows**. The server window stays busy while running — do not close it. Open a second Ubuntu window for Collider.

**Critical:** the Nix environment is isolated and does not see system `libvulkan_dzn.so` / `libd3d12.so`. Pass the paths explicitly:

```bash
cd /mnt/c/Windows/system32/neutrino2-vulkan
nix develop --command env \
  LD_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu:/usr/lib/wsl/lib \
  VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/dzn_icd.json \
  llama-server \
  -m /home/youruser/.fermion/models/neutrino-2-packed.gguf \
  -ngl 99 -c 65536 --temp 0.6 --top-p 0.95 --reasoning-budget 4096 \
  --host 127.0.0.1 --port 8090
```

Wait for `listening on http://127.0.0.1:8090`.

Verify from a **second** Ubuntu window:

```bash
curl -s http://127.0.0.1:8090/v1/models
```

### 9. Collider (agent)

In a **new Ubuntu terminal window** (the server from step 8 keeps running in its own window):

```bash
sudo apt install -y python3-pip python3-venv
python3 -m venv ~/collider-env
source ~/collider-env/bin/activate && pip install -U fermion-research
```

Run:

```bash
source ~/collider-env/bin/activate
collider --no-autostart --base-url http://127.0.0.1:8090/v1
```

Tools: `list_dir`, `read_file`, `edit_file`, `terminal`, `search_files`, `write_file`.

Exit: `/exit` or `Ctrl+C`.

### 10. Web chat

Built into `llama-server`. Open in a Windows browser:

```
http://127.0.0.1:8090/
```

### 11. Autostart (one click)

The `.bat` launches two Ubuntu windows: one runs the server, the second runs Collider. The `.bat` polls `/health` until the server answers (no fixed delay), so it works on slower machines too. On the test machine the server becomes ready in ~13 s.

#### 11.1. `~/start-neutrino.sh`

Create the file in Ubuntu:

```bash
cat > ~/start-neutrino.sh << 'EOF'
#!/bin/bash
export PATH="$HOME/.nix-profile/bin:$PATH"
cd /mnt/c/Windows/system32/neutrino2-vulkan
nix develop --command env \
  LD_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu:/usr/lib/wsl/lib \
  VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/dzn_icd.json \
  llama-server \
  -m /home/youruser/.fermion/models/neutrino-2-packed.gguf \
  -ngl 99 -c 65536 --temp 0.6 --top-p 0.95 --reasoning-budget 4096 \
  --host 127.0.0.1 --port 8090
EOF
chmod +x ~/start-neutrino.sh
```

#### 11.2. `~/start-collider.sh`

```bash
cat > ~/start-collider.sh << 'EOF'
#!/bin/bash
source ~/collider-env/bin/activate
collider --no-autostart --base-url http://127.0.0.1:8090/v1
EOF
chmod +x ~/start-collider.sh
```

#### 11.3. `start-neutrino.bat` (Windows desktop)

1. Open **Notepad**.
2. Paste the lines below.
3. **File → Save As**, in the **Save as type** dropdown choose **All Files (\*.\*)**.
4. Name the file `start-neutrino.bat` and save it to your **Desktop**.
5. Do not let Notepad add `.txt` to the end.

```bat
@echo off
start wsl -d Ubuntu -e bash -c "export PATH=/nix/var/nix/profiles/default/bin:$PATH; /home/youruser/start-neutrino.sh"
:wait
timeout /t 1 /nobreak >nul
curl -s -f http://127.0.0.1:8090/health >nul 2>&1
if errorlevel 1 goto wait
start wsl -d Ubuntu -e bash -c "/home/youruser/start-collider.sh"
start http://127.0.0.1:8090
```

Double-click `start-neutrino.bat` to launch the whole stack. Two Ubuntu windows will open — do not close them while working.

---

## Verification

| Check | Command | Expected |
|---|---|---|
| GPU visible | `vulkaninfo --summary \| grep deviceName` | `Microsoft Direct3D12 (AMD Radeon RX 6700 XT)` |
| Server alive | `curl -s http://127.0.0.1:8090/v1/models` | JSON with model |
| Health | `curl -s http://127.0.0.1:8090/health` | `{"status":"ok"}` |
| Web UI | open `http://127.0.0.1:8090/` | chat page |
| Speed | server log: `eval time = ... t/s` | 30–50 tok/s |

---

## Diagnostics (common pitfalls)

| Symptom | Cause | Fix |
|---|---|---|
| `vulkaninfo` shows `llvmpipe` | Dozen not installed or GPU not passed through | Check AMD driver 26.2.2+, kisak PPA, `render`/`video` groups, `wsl --shutdown` |
| `llama-server --list-devices` → `(none)` | Missing `LD_LIBRARY_PATH` / `VK_ICD_FILENAMES` | Use `env LD_LIBRARY_PATH=... VK_ICD_FILENAMES=...` (step 8) |
| Server crashes with `GGML_ASSERT(allow_misalign ...)` | Draft flags enabled (`-md`, `--spec-type`, etc.) | **Remove draft flags** — start without them |
| `no usable GPU found, --gpu-layers ignored` | GPU not passed through or Vulkan backend missing | `nix develop --command vulkaninfo --summary` must show GPU |
| `nix develop` does not open an interactive shell | WSL2 quirk | Use `nix develop --command <cmd>` |
| `externally-managed-environment` on `pip install` | Ubuntu system Python protection | Use a venv: `python3 -m venv ~/collider-env` |
| Collider cannot connect | Wrong URL / server not running | `curl http://127.0.0.1:8090/v1/models`; URL must end with `/v1` |
| `wsl -e ~/script.sh` fails | `~` not expanded in non-interactive shell | Use full path `/home/youruser/script.sh` |
| `nix: command not found` in `.bat` | Nix not in PATH of non-interactive WSL | Explicit: `export PATH=/nix/var/nix/profiles/default/bin:$PATH` |
| Slow first load | Vulkan shaders compiled under Dozen | First run is slower; subsequent runs are faster |

---

## ⚠️ Do NOT

- **Do not start `llama-server` with draft flags** (`-md`, `-ngld`, `--spec-type`, `--spec-draft-*`) — guaranteed `Aborted` with `GGML_ASSERT(allow_misalign || misalign_bytes == 0)`. Reason: Dozen does not support `allow_misalign`, and the Neutrino-2 vocabulary is not a multiple of 64.
- **Do not run the official `fermion` runtime** (`fermion serve`, `fermion studio`, `fermion bench`) — supports Apple Silicon and NVIDIA only. Does not work on AMD.
- **Do not remove the `kisak/kisak-mesa` PPA** — Dozen depends on it.
- **Do not downgrade the Windows AMD driver below 26.2.2** — GPU passthrough stops working.
- **Do not run two `llama-server` instances** on the same port. Before restart: `pkill -f llama-server`.
- Do not `pip install` system-wide without a venv (`--break-system-packages` is not recommended).
- **Do not close the Ubuntu windows opened by `.bat`** — the server and Collider live in them.

---

## Known limitations

- **Neutrino-2 is text-only**, not vision. It cannot "see" screenshots. Vision-based agents (OpenSky, DeskDive, Freefall) work with Neutrino-2 only in a limited text mode.
- **Draft head disabled** → ~47 tok/s instead of a potential ~70–80. Incompatible with Dozen (see above).
- **`dzn is not a conformant Vulkan implementation`** warning is normal and does not affect operation.
- **Port 8090** is non-standard (Collider/Fermion default is 8000), so `--base-url` / `OPENAI_BASE_URL` must be set explicitly.

---

## Roadmap

- [ ] Re-enable draft head: try `--no-spec-draft-backend-sampling` or llama.cpp PR #328 (aligned scratch for misaligned `top_k`).
- [ ] Open an Issue in `danslo/neutrino2-vulkan`: "WSL2 + RX 6700 XT works via Dozen (47 tok/s)".
- [ ] Test on other RDNA cards (RX 6xxx/7xxx).

---

## Links

- [`danslo/neutrino2-vulkan`](https://github.com/danslo/neutrino2-vulkan) — the Vulkan port (MIT, no weights)
- [`FermionResearch/Neutrino-2`](https://huggingface.co/FermionResearch/Neutrino-2) — weights (Fermion Community License 1.1)
- [`kisak/kisak-mesa` PPA](https://launchpad.net/~kisak/+archive/ubuntu/kisak-mesa) — Mesa 26.3 for Ubuntu
- [AMD Adrenalin 26.2.2 release notes](https://www.amd.com/en/support) — official WSL2 GPU support
- [Nix](https://nixos.org) — installation and flakes
- [`fermion-research` on PyPI](https://pypi.org/project/fermion-research/) — Collider and official runtime

---

## Version history

| Version | Date | Changes |
|---|---|---|
| 0.1.0 | 2026-12-27 | First working setup: GPU server, Collider, web chat, `.bat` autostart |

---

## Credits

This guide was created with assistance from **DeepSeek** (AI assistant) during hands-on testing and troubleshooting on real hardware. All commands and results were verified on the author's machine (RX 6700 XT, Windows 11 + WSL2).


