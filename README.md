# 🔐 IoT Smart Door System

![ESP32](https://img.shields.io/badge/Hardware-ESP32-red)
![MQTT](https://img.shields.io/badge/Protocol-MQTT-660066)
![Node.js](https://img.shields.io/badge/Backend-Node.js-339933?logo=nodedotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/Frontend-JavaScript-F7DF1E?logo=javascript&logoColor=black)

## 📖 Giới thiệu

**IoT Smart Door** là hệ thống quản lý, giám sát và điều khiển cửa thông minh từ xa, kết hợp công nghệ Internet of Things (IoT), ESP32, RFID và giao thức MQTT.

Hệ thống cung cấp Web Dashboard cho phép người dùng điều khiển khóa cửa, theo dõi trạng thái thiết bị theo thời gian thực, quản lý lịch sử hoạt động và thống kê dữ liệu thông qua giao diện trực quan.

## ✨ Chức năng chính

- Điều khiển mở khóa, khóa cửa và còi báo từ xa.
- Giám sát trạng thái thiết bị theo thời gian thực.
- Giao tiếp với thiết bị IoT thông qua MQTT.
- Xác thực người dùng bằng JWT và bcrypt.
- Quản lý và xác thực thẻ RFID thông qua REST API.
- Lưu trữ, tra cứu và lọc lịch sử hoạt động.
- Thống kê và trực quan hóa dữ liệu bằng biểu đồ.

## 🛠️ Công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| Hardware | ESP32, RFID |
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js, Express.js |
| Database | MySQL |
| Communication | MQTT, WebSocket, REST API |
| Authentication | JWT, bcrypt |
| Data Visualization | Chart.js |

## 🏗️ Kiến trúc hệ thống

```mermaid
flowchart LR
    U[User] <--> F[Web Dashboard]
    F <-->|REST API| B[Backend Server]
    B <--> D[(MySQL)]
    F <-->|WebSocket| M[MQTT Broker]
    M <-->|MQTT| E[ESP32]
    E <--> R[RFID & Door Lock]
```

## 📂 Cấu trúc dự án

```text
IOT/
├── backend/
│   ├── config/
│   ├── middleware/
│   ├── routes/
│   ├── database.sql
│   ├── package.json
│   └── server.js
├── frontend/
│   └── assets/
│       ├── css/
│       ├── images/
│       └── js/
├── database_structure.md
└── index.html
```

## 🚀 Cài đặt và khởi chạy

### Clone repository

```bash
git clone https://github.com/Chep-Code-lo/IOT.git
cd IOT
```

### Backend

```bash
cd backend
npm ci
npm start
```

Cấu hình biến môi trường trong `backend/.env` và khởi tạo cơ sở dữ liệu từ file `backend/database.sql` trước khi chạy.

### Frontend

Tại thư mục gốc của dự án:

```bash
python -m http.server 5500
```

Truy cập: `http://localhost:5500`

Cấu hình địa chỉ Backend API và MQTT Broker trong `frontend/assets/js/app.js`.

## 🗄️ Cơ sở dữ liệu

Hệ thống sử dụng MySQL với bốn bảng chính:

- `users` – Quản lý tài khoản người dùng.
- `activity_history` – Lưu trữ lịch sử hoạt động.
- `rfid_cards` – Quản lý thẻ RFID.
- `system_logs` – Cấu trúc lưu trữ nhật ký hệ thống.

Chi tiết: [Database Structure](./database_structure.md)

## 🔒 Bảo mật

- Băm mật khẩu bằng bcrypt.
- Xác thực API bằng JWT.
- Sử dụng Parameterized Queries.
- Hỗ trợ cấu hình CORS.

## 📌 Phạm vi dự án

Repository tập trung vào Web Dashboard, Backend API và cơ sở dữ liệu phục vụ hệ thống cửa thông minh. Mã nguồn firmware ESP32 chưa được tích hợp vào repository.

Dự án được xây dựng phục vụ mục đích học tập, nghiên cứu và phát triển các ứng dụng IoT.

---

**IoT Smart Door — Smart Access Control & Real-time Monitoring**
