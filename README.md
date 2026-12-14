<p align="center">
  <img src="assets/logo.png" alt="FornixCode" width="128" />
</p>

# FornixCode

Telegram: https://t.me/fornixdapt

[Русский](#fornixcode-ru) · [English](#fornixcode-en)

---

<a id="fornixcode-ru"></a>

## 🇷🇺 Русский

**FornixCode** — приложение для macOS для удобного управления контейнерами OpenCode через Docker без работы в терминале. Каждый контейнер получает собственный порт, отдельную рабочую сессию и свой выходной IP-адрес. Это удобно, когда бесплатные модели считают дневную квоту по IP: разные выходные IP дают разные квоты.

> **Важно:** В разделе **Releases** доступны сборки **только для macOS**.  
> Для работы приложения **обязательно нужно установить и запустить Docker Desktop**.

---

### Требования перед началом

1. **macOS** (сборки в **Releases** выпускаются только для macOS).
2. **Docker Desktop для macOS** — **обязательный компонент**, без него контейнеры не запустятся.
   - Скачайте и установите [Docker Desktop](https://www.docker.com/products/docker-desktop/).
   - Перед запуском контейнеров в FornixCode убедитесь, что Docker Desktop запущен (иконка кита в строке меню macOS активна).
3. **CLI `fornixcode` или `opencode`** — нужен, если вы открываете подключение к контейнеру через кнопку терминала на карточке.

---

### Установка и первый запуск

1. Установите и запустите **Docker Desktop**.
2. Перейдите в раздел **Releases** и скачайте `.dmg`-образ для macOS.
3. Откройте скачанный `.dmg` и перетащите **FornixCode.app** в папку **«Программы»** (`Applications`).
4. При первом запуске macOS может заблокировать приложение (сборка не нотаризована):
   - Нажмите правой кнопкой мыши по `FornixCode.app` → **«Открыть»** → подтвердите запуск.
   - Либо откройте **Системные настройки → Конфиденциальность и безопасность** и разрешите запуск приложения.

---

### Быстрый старт

1. Убедитесь, что **Docker Desktop** уже запущен.
2. Откройте **FornixCode**.
3. В верхней панели нажмите **«Открыть проект в OpenCode»** и выберите рабочую папку вашего проекта.
   - Выбранная папка автоматически применяется ко всем контейнерам.
   - Если изменить папку позже, запущенные контейнеры автоматически перезапустятся с новым путём.
4. Нажмите **«Добавить контейнер»** и заполните параметры:
   - **Имя** — короткое название контейнера (например, `px6`).
   - **Порт** — свободный порт на вашем Mac (например, `4102`).
   - **Бэкенд** — способ выхода в сеть (HTTP(S)-прокси, VLESS, SOCKS5, WireGuard или напрямую).
   - Заполните поля выбранного бэкенда.
   - Оставьте галочку **«Запустить сразу»**, если хотите стартануть контейнер сразу после создания, и нажмите **«Создать контейнер»**.
5. Если контейнер не был запущен при создании, нажмите **«Запустить»** на его карточке.
6. Нажмите кнопку **Терминала** на карточке — откроется окно Terminal сразу в папке проекта и подключится к выбранному контейнеру.

---

### Типы подключений (бэкенды)

При добавлении контейнера можно выбрать один из пяти режимов:

| Бэкенд | Что указать | Как работает |
|---|---|---|
| **HTTP(S) прокси** | `HTTPS_PROXY` (например, `http://user:pass@host:8080`) | Трафик контейнера идёт через указанный HTTP/HTTPS-прокси |
| **VLESS (`vless://`)** | `VLESS ссылка` (`vless://uuid@host:443?...`) | Подключается через VLESS-ссылку |
| **SOCKS5** | `SOCKS_HOST`, `SOCKS_PORT`, `SOCKS_USER`, `SOCKS_PASS` | Трафик контейнера идёт через SOCKS5-прокси |
| **WireGuard** | После создания нажмите **⚙** на карточке и заполните `WIREGUARD_*` / `SERVER_COUNTRIES` | Контейнер выходит в сеть через WireGuard-туннель |
| **Напрямую (IP хоста)** | Дополнительные поля не требуются | Прямой выход через текущий IP вашего Mac (без прокси) |

> **Совет по квотам:** Для разделения квот каждому контейнеру нужен **отдельный** выходной IP. Два разных порта одного и того же прокси-сервера с одним выходным IP квоту не разделяют.

---

### Интерфейс и управление

#### Верхняя панель
- **Выбор папки проекта** (**«Открыть проект в OpenCode»**) — задаёт общую рабочую директорию для всех контейнеров.
- **Переключатель темы** (иконка луны/солнца) — переключение между светлой и тёмной темой.
- **«Добавить контейнер»** — открывает форму создания нового инстанса.
- **«Обновить»** — обновляет список и актуальный статус контейнеров из Docker.

#### Карточка контейнера
На каждой карточке отображаются имя инстанса, тип бэкенда, порт и имя Docker-контейнера (`oc-<имя>-opencode`), а также кнопки управления:
- **Запустить / Стоп** — запуск или остановка контейнера.
- **Терминал** — открывает Terminal в рабочей папке проекта и подключается к контейнеру.
- **Настройки (⚙)** — открывает файл конфигурации конкретного инстанса для ручного редактирования (например, пароля, порта или параметров WireGuard).
- **Удалить** — удаляет инстанс (с окном подтверждения; действие необратимо).

#### Панель «Вывод»
В нижней части окна отображается журнал действий и ошибок с временем выполнения. Кнопка **«Очистить»** очищает лог.

---

### Конфиденциальность и безопасность

- Все настройки, профили контейнеров и пароли хранятся локально на вашем Mac с ограниченными правами доступа.
- Секреты (пароли от прокси и контейнеров) не отображаются в интерфейсе и не попадают в лог.
- Не передавайте файлы конфигураций и резервные копии с паролями третьим лицам.

---

### Решение частых проблем

- **Контейнер не запускается или появляется ошибка Docker:** проверьте, установлен ли **Docker Desktop** и запущен ли он в данный момент.
- **macOS не даёт открыть приложение:** кликните по `FornixCode.app` правой кнопкой мыши и выберите **«Открыть»**.
- **Порт уже занят:** укажите другой свободный порт при создании контейнера или измените его в настройках (**⚙**).
- **Квота заканчивается сразу после запуска:** некоторые датацентровые подсети блокируются бесплатными моделями. Попробуйте другой регион, другой прокси-сервер или резидентный прокси.

---

<a id="fornixcode-en"></a>

## 🇬🇧 English

**FornixCode** is a macOS application for managing OpenCode Docker containers without using the terminal. Each container gets its own port, an isolated session, and its own outbound IP address. This is useful when free models enforce daily IP-based quotas: different outbound IPs provide separate quotas.

> **Important:** **Releases** provide builds **for macOS only**.  
> **Docker Desktop must be installed and running** for the application to work.

---

### Prerequisites

1. **macOS** (only macOS builds are available in **Releases**).
2. **Docker Desktop for macOS** — **required**. Containers cannot start without it.
   - Download and install [Docker Desktop](https://www.docker.com/products/docker-desktop/).
   - Make sure Docker Desktop is running before starting any containers in FornixCode.
3. **`fornixcode` or `opencode` CLI** — required if you connect to a container using the Terminal button on a container card.

---

### Installation & First Launch

1. Install and start **Docker Desktop**.
2. Go to **Releases** and download the macOS `.dmg` installer.
3. Open the `.dmg` file and drag **FornixCode.app** into **Applications**.
4. On first launch, macOS may show a warning because the build is not notarized:
   - Right-click **FornixCode.app** → **Open** → confirm opening.
   - Alternatively, allow it in **System Settings → Privacy & Security**.

---

### Quick Start

1. Make sure **Docker Desktop** is running.
2. Launch **FornixCode**. *(Note: the app UI is in Russian.)*
3. In the top bar, click **«Открыть проект в OpenCode»** (*Open Project in OpenCode*) and select your project folder.
   - This folder is shared across all containers.
   - If you change the project folder later, running containers will automatically restart with the new path.
4. Click **«Добавить контейнер»** (*Add Container*) and fill in:
   - **Имя** (*Name*) — a short identifier (e.g., `px6`).
   - **Порт** (*Port*) — an available local port on your Mac (e.g., `4102`).
   - **Бэкенд** (*Backend*) — connection type (HTTP(S) proxy, VLESS, SOCKS5, WireGuard, or Direct).
   - Fill in the fields for the selected backend.
   - Keep **«Запустить сразу»** (*Start immediately*) checked if you want it to start right away, then click **«Создать контейнер»** (*Create Container*).
5. If the container was not started automatically, click **«Запустить»** (*Start*) on its card.
6. Click the **Terminal** icon on the card to open macOS Terminal directly inside your project folder and connect to that container.

---

### Connection Backends

When creating a container, you can choose one of five backends:

| Backend | Fields to configure | How it works |
|---|---|---|
| **HTTP(S) proxy** (`HTTP(S) прокси`) | `HTTPS_PROXY` (e.g. `http://user:pass@host:8080`) | Routes container traffic through the specified HTTP/HTTPS proxy |
| **VLESS (`vless://`)** | `VLESS ссылка` (`vless://uuid@host:443?...`) | Routes traffic using a VLESS URI |
| **SOCKS5** | `SOCKS_HOST`, `SOCKS_PORT`, `SOCKS_USER`, `SOCKS_PASS` | Routes container traffic through a SOCKS5 proxy |
| **WireGuard** | After creation, click **⚙** on the card and fill in `WIREGUARD_*` / `SERVER_COUNTRIES` | Routes container traffic through a WireGuard tunnel |
| **Direct** (`Напрямую (IP хоста)`) | No extra fields required | Connects directly using your Mac's current IP (no proxy) |

> **Quota tip:** Each container needs a **distinct** outbound IP to separate quotas. Two different ports on the same proxy server sharing one outbound IP will not separate quotas.

---

### Interface & Container Controls

#### Top Bar
- **Project Folder Picker** (**«Открыть проект в OpenCode»**) — selects the shared working directory for all containers.
- **Theme Toggle** (moon/sun icon) — switches between light and dark themes.
- **Add Container** (**«Добавить контейнер»**) — opens the new instance creation dialog.
- **Refresh** (**«Обновить»**) — refreshes container list and live Docker statuses.

#### Container Card
Each card shows the instance name, backend badge, port, and Docker container name (`oc-<name>-opencode`), along with action buttons:
- **Start / Stop** (**«Запустить» / «Стоп»**) — starts or stops the container.
- **Terminal** — opens Terminal in your project folder and connects to the container.
- **Settings (⚙)** — opens the instance configuration file in your default editor (for editing passwords, ports, or WireGuard settings).
- **Delete** — removes the instance (with a confirmation dialog; this action cannot be undone).

#### Output Panel («Вывод»)
Displays timestamped status messages and errors at the bottom of the window. Click **«Очистить»** (*Clear*) to clear the log.

---

### Privacy & Security

- All container configurations and credentials are stored locally on your Mac with restricted file permissions.
- Secrets (proxy and container passwords) are never shown in the UI or written to the output log.
- Do not share your configuration files or backups containing passwords with others.

---

### Troubleshooting

- **Container fails to start / Docker error:** Verify that **Docker Desktop** is installed and currently running.
- **macOS blocks the app on launch:** Right-click `FornixCode.app` and select **Open**.
- **Port already in use:** Choose another free port when creating the container or update it in the instance settings (**⚙**).
- **Quota runs out immediately:** Some datacenter IP ranges are blocked by free models. Try a different region, another proxy provider, or a residential proxy.
