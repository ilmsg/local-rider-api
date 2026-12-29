# local-rider-api

### 1. โครงสร้างโปรเจกต์ Backend (Go)

```text
local-rider-api/
├── cmd/
│   └── api/
│       └── main.go              # Entry point, ต่อ DB, ตั้งค่า Router (Gin)
├── internal/
│   ├── config/
│   │   └── config.go            # โหลดค่า Env (DB URL, JWT Secret, เรทค่าส่งเริ่มต้น)
│   ├── domain/                  # Structs และ Interfaces หลัก (ไม่ผูกติดกับ DB/Framework)
│   │   ├── order.go
│   │   ├── rider.go
│   │   └── pricing.go
│   ├── repository/              # ชั้นคุยกับ PostgreSQL (pgxpool)
│   │   └── order_repo.go        # Atomic Claim, Create Order, Update Status
│   ├── service/                 # Business Logic
│   │   ├── pricing_service.go   # คำนวณระยะทาง, ค่าส่ง, GP, ส่วนแบ่ง
│   │   └── order_service.go     # ตรวจสอบวงเงิน COD, ประสานงาน Repo
│   └── handler/                 # HTTP Handlers (Gin Controllers)
│       ├── order_handler.go
│       └── rider_handler.go
├── pkg/
│   └── geo/
│       └── haversine.go         # สูตรคำนวณระยะทางจาก Lat/Lng (ไม่เสียค่า API Google Maps)
├── docker-compose.yml           # PostgreSQL + API
├── go.mod
└── .env
```