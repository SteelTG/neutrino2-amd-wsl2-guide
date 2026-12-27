# Neutrino-2 на AMD (WSL2)

Локальный запуск [Neutrino-2 от Fermion Research](https://huggingface.co/FermionResearch/Neutrino-2) (26B, ~5.2 ГБ в сжатом виде) на **AMD Radeon RX 6700 XT** под **Windows 11 + WSL2**.

**Версия:** 0.1.0 · **Дата:** 2026-12-27

[English](README.md) | Русский

> **Про плейсхолдеры:** в инструкции используется `youruser` как имя пользователя WSL. Замените его на своё реальное имя по всему тексту (например, через Find & Replace). В `.bat`-файлах `~` не раскрывается в неинтерактивной оболочке, поэтому полные пути вида `/home/youruser/...` используются намеренно.

---

## Проверено на

| Компонент | Значение |
|---|---|
| GPU | AMD Radeon RX 6700 XT (RDNA2, 12 ГБ VRAM) |
| ОС | Windows 11 + WSL2 (Ubuntu 26.04 LTS) |
| Драйвер Windows | AMD Adrenalin **26.2.2+** (обязательно для GPU в WSL2) |
| llama.cpp | **v1.1.1** (build `1579b02`) — не обновлять |
| neutrino2-vulkan | коммит `f1681f63` (24 дек 2026) |
| Mesa | 26.3.3 (PPA kisak/kisak-mesa) |
| Nix | 2.36.1 (flakes включены) |
| fermion-research (Collider) | 0.3.40 |

> ⚠️ Проверено только на RX 6700 XT. Другие карты RDNA2/RDNA3 (RX 6xxx/7xxx), скорее всего, заработают, но не тестировались. **NVIDIA этим путём НЕ поддерживается** (используйте официальный runtime `fermion`).

---

## Что вы получите

- **Neutrino-2** работает на GPU через Vulkan → Dozen (слой трансляции D3D12 в WSL2)
- **OpenAI-совместимый API** на `http://127.0.0.1:8090/v1`
- **Веб-чат** на `http://127.0.0.1:8090/`
- **Fermion Collider** — CLI-агент (файлы, терминал, поиск)
- **Автозапуск одним кликом** через `.bat`-файл Windows
- Скорость: **~47 ток/с** на пустом контексте, ~34 ток/с на контексте 4K

---

## Требования

- AMD Radeon RX 6700 XT (или другая карта RDNA2/RDNA3 — не тестировалось)
- Windows 10/11 с WSL2
- ~15 ГБ свободного места (Nix store + веса + GGUF)
- Интернет для первоначальной установки

---

## Сборка — пошагово

### 1. WSL2 + Ubuntu

В PowerShell (от администратора):

```powershell
wsl --install -d Ubuntu
```

Перезагрузить, запустить Ubuntu, создать пользователя (`youruser` в примерах ниже).

Проверить `systemd` (нужен для Nix daemon):

```bash
systemctl --user status
```

Ожидается: `active (running)`. Если нет — добавить `systemd=true` под `[boot]` в `/etc/wsl.conf`, затем в PowerShell:

```powershell
wsl --shutdown
```

…и снова войти в Ubuntu.

### 2. Драйвер AMD в Windows

Скачать и установить **AMD Software: Adrenalin Edition 26.2.2 или новее** с сайта AMD. Перезагрузить.

Проверка: `AMD Software: Adrenalin Edition` → System → Driver Version.

### 3. Vulkan в WSL2 (Dozen)

В Ubuntu:

```bash
sudo apt update
sudo apt install -y vulkan-tools mesa-vulkan-drivers
sudo usermod -aG render youruser
sudo usermod -aG video youruser
```

Перезапустить WSL (в PowerShell):

```powershell
wsl --shutdown
```

…затем снова войти в Ubuntu и установить Dozen через PPA:

```bash
sudo add-apt-repository -y ppa:kisak/kisak-mesa
sudo apt install -y mesa-vulkan-drivers
```

Проверка:

```bash
vulkaninfo --summary | grep deviceName
```

Ожидается: `deviceName = Microsoft Direct3D12 (AMD Radeon RX 6700 XT)`.

Если видите `llvmpipe` — Dozen не подхватился. Проверьте PPA, версию драйвера Windows и членство в группах.

### 4. Nix

```bash
curl --proto '=https' --tlsv1.2 -L https://nixos.org/nix/install | sh -s -- --daemon
```

Закрыть и открыть терминал. Включить flakes:

```bash
mkdir -p ~/.config/nix && echo "experimental-features = nix-command flakes" >> ~/.config/nix/nix.conf
```

Проверка:

```bash
nix --version
nix show-config | grep experimental-features
```

### 5. Клонировать `neutrino2-vulkan`

```bash
git clone https://github.com/danslo/neutrino2-vulkan.git
cd /mnt/c/Windows/system32/neutrino2-vulkan   # пример пути
```

### 6. Скачать веса

```bash
nix develop --command just download
```

Скачает `neutrino-2-server.weights` (4.8 ГБ) и draft (0.13 ГБ) в `~/.fermion/models/`, проверит SHA-256.

### 7. Конвертация в GGUF

```bash
nix develop --command just convert
```

Создаст:

- `~/.fermion/models/neutrino-2-packed.gguf` (~5.22 ГБ)
- `~/.fermion/models/neutrino-2-draft.gguf` (~0.24 ГБ)

### 8. Запуск сервера на GPU

> **Важно:** сервер и агент Collider должны работать в **двух отдельных окнах терминала Ubuntu**. Окно сервера занято, пока он работает — не закрывайте его. Для Collider откройте второе окно Ubuntu.

**Критично:** Nix-среда изолирована и не видит системные `libvulkan_dzn.so` / `libd3d12.so`. Пути нужно указать явно:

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

Ждать строку `listening on http://127.0.0.1:8090`.

Проверка из **второго** окна Ubuntu:

```bash
curl -s http://127.0.0.1:8090/v1/models
```

### 9. Collider (агент)

В **новом окне терминала Ubuntu** (сервер из шага 8 продолжает работать в своём окне):

```bash
sudo apt install -y python3-pip python3-venv
python3 -m venv ~/collider-env
source ~/collider-env/bin/activate && pip install -U fermion-research
```

Запуск:

```bash
source ~/collider-env/bin/activate
collider --no-autostart --base-url http://127.0.0.1:8090/v1
```

Инструменты: `list_dir`, `read_file`, `edit_file`, `terminal`, `search_files`, `write_file`.

Выход: `/exit` или `Ctrl+C`.

### 10. Веб-чат

Встроен в `llama-server`. Открыть в браузере Windows:

```
http://127.0.0.1:8090/
```

### 11. Автозапуск (один клик)

`.bat` запускает два окна Ubuntu: одно крутит сервер, второе — Collider. `.bat` опрашивает `/health`, пока сервер не ответит (без фиксированной задержки), поэтому работает и на более медленных машинах. На тестовой машине сервер готов примерно через ~13 с.

#### 11.1. `~/start-neutrino.sh`

Создать файл в Ubuntu:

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

#### 11.3. `start-neutrino.bat` (рабочий стол Windows)

1. Открыть **Блокнот**.
2. Вставить строки ниже.
3. **Файл → Сохранить как**, в поле **Тип файла** выбрать **Все файлы (\*.\*)**.
4. Назвать файл `start-neutrino.bat` и сохранить на **Рабочий стол**.
5. Не дать Блокноту добавить `.txt` в конец.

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

Двойной клик по `start-neutrino.bat` запускает весь стек. Откроются два окна Ubuntu — не закрывайте их во время работы.

---

## Проверка

| Что | Команда | Ожидание |
|---|---|---|
| GPU виден | `vulkaninfo --summary \| grep deviceName` | `Microsoft Direct3D12 (AMD Radeon RX 6700 XT)` |
| Сервер жив | `curl -s http://127.0.0.1:8090/v1/models` | JSON с моделью |
| Health | `curl -s http://127.0.0.1:8090/health` | `{"status":"ok"}` |
| Веб-чат | открыть `http://127.0.0.1:8090/` | страница чата |
| Скорость | лог сервера: `eval time = ... t/s` | 30–50 ток/с |

---

## Диагностика (частые грабли)

| Симптом | Причина | Решение |
|---|---|---|
| `vulkaninfo` показывает `llvmpipe` | Dozen не установлен или GPU не проброшен | Проверить драйвер AMD 26.2.2+, PPA kisak, группы `render`/`video`, `wsl --shutdown` |
| `llama-server --list-devices` → `(none)` | Нет `LD_LIBRARY_PATH` / `VK_ICD_FILENAMES` | Запускать с `env LD_LIBRARY_PATH=... VK_ICD_FILENAMES=...` (шаг 8) |
| Сервер падает с `GGML_ASSERT(allow_misalign ...)` | Включены draft-флаги (`-md`, `--spec-type` и т.п.) | **Убрать draft-флаги** — запускать без них |
| `no usable GPU found, --gpu-layers ignored` | GPU не проброшен или Vulkan-бэкенд отсутствует | `nix develop --command vulkaninfo --summary` должен показывать GPU |
| `nix develop` не открывает интерактивную оболочку | Особенность WSL2 | Использовать `nix develop --command <cmd>` |
| `externally-managed-environment` при `pip install` | Защита системного Python в Ubuntu | Использовать venv: `python3 -m venv ~/collider-env` |
| Collider не подключается | Неверный URL / сервер не запущен | `curl http://127.0.0.1:8090/v1/models`; URL должен заканчиваться на `/v1` |
| `wsl -e ~/script.sh` падает | `~` не раскрывается в неинтерактивной оболочке | Использовать полный путь `/home/youruser/script.sh` |
| `nix: command not found` в `.bat` | Nix не в PATH неинтерактивной WSL | Явно: `export PATH=/nix/var/nix/profiles/default/bin:$PATH` |
| Долгая загрузка модели | Компиляция Vulkan-шейдеров под Dozen | Первый запуск дольше; последующие быстрее |

---

## ⚠️ ЧЕГО НЕ ДЕЛАТЬ

- **Не запускать `llama-server` с draft-флагами** (`-md`, `-ngld`, `--spec-type`, `--spec-draft-*`) — гарантированный `Aborted` с `GGML_ASSERT(allow_misalign || misalign_bytes == 0)`. Причина: Dozen не поддерживает `allow_misalign`, а словарь Neutrino-2 не кратен 64.
- **Не запускать официальный runtime `fermion`** (`fermion serve`, `fermion studio`, `fermion bench`) — поддерживает только Apple Silicon и NVIDIA. На AMD не работает.
- **Не удалять PPA `kisak/kisak-mesa`** — на нём держится Dozen.
- **Не опускать драйвер AMD в Windows ниже 26.2.2** — GPU перестанет пробрасываться.
- **Не запускать два `llama-server`** на одном порту. Перед перезапуском: `pkill -f llama-server`.
- Не пытаться ставить пакеты системным `pip` без venv (`--break-system-packages` не рекомендуется).
- **Не закрывать окна Ubuntu, открытые `.bat`** — сервер и Collider живут в них.

---

## Известные ограничения

- **Neutrino-2 — текстовая модель**, не vision. Скриншоты не понимает. Все «Skydive-подобные» агенты (OpenSky, DeskDive, Freefall), рассчитанные на vision-модель, с одной только Neutrino-2 работают ограниченно.
- **Draft-голова отключена** → ~47 ток/с вместо потенциальных ~70–80. Причина — несовместимость с Dozen (см. выше).
- **`dzn is not a conformant Vulkan implementation`** — предупреждение нормально и на работу не влияет.
- **Порт 8090** — не стандартный (стандарт у Collider/Fermion — 8000), поэтому `--base-url` / `OPENAI_BASE_URL` нужно задавать явно.

---

## Roadmap

- [ ] Вернуть draft-голову: попробовать `--no-spec-draft-backend-sampling` или патч PR #328 от `llama.cpp` (aligned scratch для misaligned `top_k`).
- [ ] Оформить Issue в `danslo/neutrino2-vulkan`: «WSL2 + RX 6700 XT works via Dozen (47 tok/s)».
- [ ] Проверить работу на других картах RDNA (RX 6xxx/7xxx).

---

## Ссылки

- [`danslo/neutrino2-vulkan`](https://github.com/danslo/neutrino2-vulkan) — Vulkan-порт (MIT, без весов)
- [`FermionResearch/Neutrino-2`](https://huggingface.co/FermionResearch/Neutrino-2) — веса (Fermion Community License 1.1)
- [`kisak/kisak-mesa` PPA](https://launchpad.net/~kisak/+archive/ubuntu/kisak-mesa) — Mesa 26.3 для Ubuntu
- [AMD Adrenalin 26.2.2 release notes](https://www.amd.com/en/support) — официальная поддержка GPU в WSL2
- [Nix](https://nixos.org) — установка и flakes
- [`fermion-research` на PyPI](https://pypi.org/project/fermion-research/) — Collider и официальный runtime

---

## История версий

| Версия | Дата | Что изменилось |
|---|---|---|
| 0.1.0 | 2026-12-27 | Первый рабочий запуск: сервер на GPU, Collider, веб-чат, автозапуск через `.bat` |

---

## Благодарности

Эта инструкция создана с помощью **DeepSeek** (ИИ-ассистент) в процессе реального тестирования и отладки на железе автора. Все команды и результаты проверены на машине автора (RX 6700 XT, Windows 11 + WSL2).
