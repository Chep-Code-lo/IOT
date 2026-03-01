# 🏗️ Sơ Đồ Thiết Kế Web - IoT Smart Door

## 1. Kiến Trúc Tổng Quan Hệ Thống

```mermaid
graph LR
    subgraph USER_LAYER["👤 NGƯỜI DÙNG"]
        BROWSER["🌐 Trình duyệt Web"]
    end

    subgraph FRONTEND["🖥️ FRONTEND Layer"]
        direction TB
        subgraph UI_FILES["Giao diện"]
            HTML["📄 index.html<br/>Trang Login + Dashboard"]
            STYLES["🎨 styles.css<br/>Responsive UI"]
            IMAGES["🖼️ images/<br/>Logo, Avatar"]
        end
        subgraph JS_MODULES["Logic JavaScript - app.js"]
            AUTH_M["🔐 Auth Module<br/>Login / Logout"]
            GUARD_M["🛡️ AuthGuard<br/>JWT Session Monitor"]
            MQTT_CLIENT["📡 MQTT Client<br/>mqtt.js (WSS)"]
            CONTROL_M["🎮 Control<br/>Unlock / Lock / Ping / Buzz"]
            LOG_M["📝 Log & History<br/>Realtime Stream"]
            STATS_MOD["📈 Stats<br/>Chart.js Charts"]
            TOAST_M["🔔 Toast<br/>Notifications"]
        end
    end

    subgraph BACKEND_LAYER["⚙️ BACKEND Layer - Node.js Express :3000"]
        direction TB
        subgraph MIDDLEWARE["Middleware"]
            CORS_MW["🔀 CORS<br/>Multi-origin"]
            JWT_MW["🔑 JWT Auth<br/>Bearer Token"]
            LOGGER_MW["📋 Request Logger"]
        end
        subgraph ROUTES["API Routes - /api/*"]
            AUTH_RT["👤 /api/auth<br/>login ∙ verify ∙ logout"]
            HIST_RT["📋 /api/history<br/>CRUD hoạt động"]
            RFID_RT["💳 /api/rfid<br/>CRUD thẻ ∙ verify UID"]
            HEALTH_RT["💚 /api/health<br/>Health check"]
        end
        subgraph DB_CONFIG["Database Config"]
            POOL["🔌 MySQL Pool<br/>Connection Limit: 10<br/>Keep-alive enabled"]
        end
    end

    subgraph DATABASE["🗄️ MySQL DATABASE - iot_smart_door"]
        direction TB
        USERS_T["👥 users<br/>id ∙ username ∙ password_hash<br/>role ∙ is_active ∙ last_login"]
        HISTORY_T["📜 activity_history<br/>id ∙ type ∙ title ∙ description<br/>user_id (FK) ∙ metadata (JSON)"]
        RFID_T["💳 rfid_cards<br/>id ∙ uid ∙ owner_name<br/>status ∙ user_id (FK) ∙ last_used"]
        SYSLOG_T["📝 system_logs<br/>id ∙ log_type ∙ topic<br/>message ∙ payload (JSON)"]
        USERS_T --- HISTORY_T
        USERS_T --- RFID_T
    end

    subgraph MQTT_LAYER["📡 MQTT BROKER"]
        BROKER["☁️ hackerlo.online/mqtt<br/>Protocol: WSS (WebSocket Secure)<br/>Auth: username/password"]
        subgraph TOPICS["MQTT Topics"]
            T_CMD["📤 iot/rfid/iot_01/cmd<br/>Lệnh gửi đến ESP32"]
            T_LOG["📥 iot/rfid/iot_01/log<br/>Log từ ESP32"]
            T_ACK["📥 iot/rfid/iot_01/ack<br/>Phản hồi từ ESP32"]
            T_STATUS["📥 iot/rfid/iot_01/status<br/>Trạng thái thiết bị"]
        end
    end

    subgraph HARDWARE["🔌 PHẦN CỨNG IoT"]
        direction TB
        ESP32["🧠 ESP32<br/>Vi điều khiển chính<br/>WiFi + MQTT Client"]
        RFID_HW["💳 RFID RC522<br/>Đầu đọc thẻ NFC"]
        SERVO["⚙️ Servo Motor<br/>Điều khiển khóa cửa"]
        BUZZER["🔔 Buzzer<br/>Còi cảnh báo"]
        LED["💡 LED<br/>Đèn trạng thái"]
        ESP32 --- RFID_HW
        ESP32 --- SERVO
        ESP32 --- BUZZER
        ESP32 --- LED
    end

    %% Connections
    BROWSER -->|"User tương tác"| HTML
    HTML --> JS_MODULES

    AUTH_M -->|"HTTP REST<br/>POST/GET"| AUTH_RT
    LOG_M -->|"HTTP REST<br/>GET/POST/DELETE"| HIST_RT
    GUARD_M -->|"HTTP REST<br/>GET /auth/verify"| AUTH_RT
    STATS_MOD -->|"HTTP REST<br/>GET"| HIST_RT

    CORS_MW --> JWT_MW --> LOGGER_MW
    LOGGER_MW --> AUTH_RT & HIST_RT & RFID_RT & HEALTH_RT
    AUTH_RT & HIST_RT & RFID_RT --> POOL

    POOL -->|"TCP :3306"| USERS_T & HISTORY_T & RFID_T & SYSLOG_T

    MQTT_CLIENT <-->|"WSS<br/>Pub/Sub"| BROKER
    BROKER <--> T_CMD & T_LOG & T_ACK & T_STATUS

    ESP32 <-->|"MQTT<br/>WiFi"| BROKER

    %% Styles
    style USER_LAYER fill:#0f172a,stroke:#94a3b8,color:#f1f5f9
    style FRONTEND fill:#172554,stroke:#3b82f6,color:#dbeafe
    style BACKEND_LAYER fill:#2e1065,stroke:#a78bfa,color:#ede9fe
    style DATABASE fill:#052e16,stroke:#4ade80,color:#dcfce7
    style MQTT_LAYER fill:#431407,stroke:#fb923c,color:#ffedd5
    style HARDWARE fill:#450a0a,stroke:#f87171,color:#fee2e2
```

---

## 2. Cấu Trúc Thư Mục Dự Án

```
IOT/
├── 📄 index.html                  ← Trang chính (Login + Dashboard)
├── 📁 frontend/
│   └── 📁 assets/
│       ├── 📁 css/
│       │   └── styles.css         ← Stylesheet chính
│       ├── 📁 js/
│       │   └── app.js             ← Logic frontend (1395 dòng)
│       └── 📁 images/
│           ├── logo-door.png
│           ├── logo-hcmute.png
│           └── avatar.png
├── 📁 backend/
│   ├── 📄 server.js               ← Express server chính
│   ├── 📄 .env                    ← Biến môi trường
│   ├── 📄 database.sql            ← Schema database
│   ├── 📄 package.json
│   ├── 📁 config/
│   │   └── database.js            ← Kết nối MySQL pool
│   ├── 📁 middleware/
│   │   └── auth.js                ← JWT authentication
│   └── 📁 routes/
│       ├── auth.js                ← API xác thực
│       ├── history.js             ← API lịch sử
│       └── rfid.js                ← API thẻ RFID
└── 📄 database_structure.md
```

---

## 3. Luồng Giao Diện Người Dùng (UI Flow)

```mermaid
flowchart TD
    START(("🚀 Truy cập Web")) --> CHECK{"Token JWT<br/>tồn tại?"}
    CHECK -->|Không| LOGIN["📱 Trang Đăng Nhập<br/>• Username<br/>• Password"]
    CHECK -->|Có| VERIFY{"Verify Token<br/>GET /api/auth/verify"}
    VERIFY -->|Thất bại| LOGIN
    VERIFY -->|Thành công| DASH

    LOGIN -->|"POST /api/auth/login"| AUTH_OK{"Đăng nhập<br/>thành công?"}
    AUTH_OK -->|Không| ERR["❌ Hiện thông báo lỗi"]
    ERR --> LOGIN
    AUTH_OK -->|Có| DASH["📊 Dashboard Chính"]

    DASH --> STATUS["📌 Status Cards<br/>• MQTT Broker<br/>• ESP32 Device<br/>• Door Status"]
    DASH --> CTRL["🎮 Bảng Điều Khiển<br/>• Kết nối MQTT<br/>• Mở khóa / Khóa cửa<br/>• Ping / Buzz<br/>• Thống kê"]
    DASH --> STREAM["📡 Realtime Stream<br/>Log trực tiếp từ MQTT"]
    DASH --> HISTORY["📋 Lịch sử Hoạt động<br/>• Filter: All/Unlock/Lock/RFID/System<br/>• Xóa lịch sử"]
    DASH --> STATS["📈 Modal Thống Kê<br/>• Biểu đồ hoạt động theo thời gian<br/>• Phân phối sự kiện (Pie)<br/>• Hoạt động theo giờ (Bar)"]
    DASH --> LOGOUT["🚪 Đăng xuất"]
    LOGOUT --> LOGIN

    style LOGIN fill:#3b82f6,stroke:#1d4ed8,color:#fff
    style DASH fill:#8b5cf6,stroke:#6d28d9,color:#fff
    style CTRL fill:#10b981,stroke:#059669,color:#fff
    style STATS fill:#f59e0b,stroke:#d97706,color:#fff
```

---

## 4. Sơ Đồ Database (ERD)

```mermaid
erDiagram
    users ||--o{ activity_history : "user_id"
    users ||--o{ rfid_cards : "user_id"

    users {
        INT id PK
        VARCHAR username UK
        VARCHAR password_hash
        VARCHAR full_name
        ENUM role "admin | user"
        TIMESTAMP created_at
        TIMESTAMP updated_at
        TIMESTAMP last_login
        BOOLEAN is_active
    }

    activity_history {
        INT id PK
        ENUM type "system | unlock | lock | rfid | ping | buzz | door | motion | bell"
        VARCHAR title
        TEXT description
        VARCHAR icon
        INT user_id FK
        TIMESTAMP created_at
        JSON metadata
        BOOLEAN is_deleted
    }

    rfid_cards {
        INT id PK
        VARCHAR uid UK
        VARCHAR owner_name
        TEXT description
        ENUM status "active | inactive | blocked"
        TIMESTAMP created_at
        TIMESTAMP updated_at
        TIMESTAMP last_used
        INT user_id FK
    }

    system_logs {
        INT id PK
        ENUM log_type "mqtt | system | error | info | warning"
        VARCHAR topic
        TEXT message
        JSON payload
        TIMESTAMP created_at
    }
```

---

## 5. API Endpoints

| Nhóm | Method | Endpoint | Mô tả |
|------|--------|----------|--------|
| **Auth** | `POST` | `/api/auth/login` | Đăng nhập, trả JWT token |
| | `GET` | `/api/auth/verify` | Xác thực token hiện tại |
| | `POST` | `/api/auth/logout` | Đăng xuất |
| **History** | `GET` | `/api/history` | Lấy lịch sử hoạt động |
| | `POST` | `/api/history` | Thêm sự kiện mới |
| | `DELETE` | `/api/history` | Xóa toàn bộ lịch sử |
| | `DELETE` | `/api/history/:id` | Xóa một sự kiện |
| **RFID** | `GET` | `/api/rfid/cards` | Danh sách thẻ RFID |
| | `POST` | `/api/rfid/cards` | Thêm thẻ mới |
| | `PUT` | `/api/rfid/cards/:id` | Cập nhật thẻ |
| | `DELETE` | `/api/rfid/cards/:id` | Xóa thẻ |
| | `POST` | `/api/rfid/verify` | Xác thực UID thẻ |
| **System** | `GET` | `/api/health` | Health check |

---

## 6. Giao Tiếp MQTT

```mermaid
sequenceDiagram
    participant WEB as 🖥️ Web Dashboard
    participant MQTT as 📡 MQTT Broker
    participant ESP as 🔌 ESP32

    WEB->>MQTT: Connect (WSS)
    MQTT-->>WEB: Connected ✅

    WEB->>MQTT: Subscribe topics
    Note right of WEB: • iot/rfid/iot_01/log<br/>• iot/rfid/iot_01/ack<br/>• iot/rfid/iot_01/status

    rect rgb(30, 58, 95)
        Note over WEB,ESP: 🔓 Lệnh Mở Khóa
        WEB->>MQTT: Publish cmd<br/>{"cmd":"UNLOCK","durationMs":2000}
        MQTT->>ESP: Forward command
        ESP->>MQTT: Publish ack<br/>{"ok":true,"doorStatus":"UNLOCKED"}
        MQTT->>WEB: Forward ack
    end

    rect rgb(60, 30, 80)
        Note over WEB,ESP: 🪪 Quét Thẻ RFID
        ESP->>MQTT: Publish log<br/>{"uid":"A1B2C3D4","status":"VALID"}
        MQTT->>WEB: Forward log
        WEB->>WEB: Cập nhật UI & lịch sử
    end

    rect rgb(80, 50, 20)
        Note over WEB,ESP: 💓 Status Heartbeat
        ESP->>MQTT: Publish status<br/>{"status":"ONLINE"}
        MQTT->>WEB: Forward status
        WEB->>WEB: Reset device timeout (30s)
    end
```

---

## 7. Frontend Modules (app.js)

```mermaid
graph LR
    subgraph MODULES["📦 Frontend Modules"]
        CONFIG["⚙️ CONFIG<br/>API URL, MQTT, Storage"]
        API["🔗 API<br/>REST HTTP Client"]
        AUTH["🔐 Auth<br/>Login/Logout/ShowDashboard"]
        GUARD["🛡️ AuthGuard<br/>Session Monitoring"]
        MQTT_M["📡 MQTT<br/>Connect/Subscribe/Publish"]
        CTRL["🎮 Control<br/>Unlock/Lock/Ping/Buzz"]
        LOG["📝 Log<br/>Realtime Stream"]
        HIST["📋 History<br/>Load/Add/Filter/Clear"]
        STATS_M["📈 Stats<br/>Charts (Chart.js)"]
        TOAST["🔔 Toast<br/>Notifications"]
        CLOCK["⏰ Clock<br/>Realtime Clock"]
        DEVMON["📶 DeviceMonitor<br/>Online/Offline Detection"]
    end

    CONFIG --> API
    CONFIG --> MQTT_M
    API --> AUTH
    AUTH --> GUARD
    MQTT_M --> CTRL
    MQTT_M --> LOG
    MQTT_M --> DEVMON
    CTRL --> HIST
    HIST --> STATS_M
    AUTH --> CLOCK

    style MODULES fill:#0f172a,stroke:#6366f1,color:#e2e8f0
```

---

## 8. Công Nghệ Sử Dụng

| Layer | Công nghệ | Phiên bản |
|-------|-----------|-----------|
| **Frontend** | HTML5, CSS3, JavaScript (ES6+) | — |
| **UI Library** | Font Awesome 6.5.1 | CDN |
| **Charts** | Chart.js 4.4.0 | CDN |
| **MQTT Client** | mqtt.js | CDN |
| **Font** | Inter (Google Fonts) | — |
| **Backend** | Node.js + Express | — |
| **Database** | MySQL (InnoDB) | — |
| **Auth** | JWT (jsonwebtoken) | — |
| **Password** | bcrypt | — |
| **MQTT Broker** | External (hackerlo.online) | WSS |
| **Hardware** | ESP32 + RFID RC522 | — |
