# 🎥 Livestream Tiktok Management System

Hệ thống Backend quản lý bán hàng, đơn hàng, và kho vận dành cho mô hình kinh doanh Livestream trên TikTok Shop. Dự án được xây dựng theo kiến trúc **RESTful API** hiện đại, chuẩn MVC, sử dụng **Spring Boot** và **PostgreSQL** chạy trên Docker.

![Java](https://img.shields.io/badge/Java-17-orange) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2.5-green) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-blue) ![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)

---

## 🚀 Công nghệ sử dụng (Tech Stack)

* **Core:** Java 17, Spring Boot 3.2.5
* **Database:** PostgreSQL 15 (Containerized)
* **Build Tool:** Gradle
* **ORM:** Spring Data JPA (Hibernate)
* **Security:** Spring Security, OAuth2 Resource Server (JWT)
* **Utilities:** Lombok, MapStruct, Spring Dotenv
* **Architectural Pattern:** Layered Architecture (Controller - Service - Repository)

---

## 🛠 Yêu cầu hệ thống (Prerequisites)

Trước khi bắt đầu, hãy đảm bảo máy tính của bạn đã cài đặt:

1.  **Java Development Kit (JDK) 21** trở lên.
2.  **Docker Desktop** (Để chạy Database PostgreSQL).
3.  **Git**.

---

## ⚙️ Hướng dẫn cài đặt & Chạy (Installation)

### Bước 1: Clone dự án
```bash
git clone [https://github.com/haohero37/livestream_tiktok_management.git](https://github.com/haohero37/livestream_tiktok_management.git)
cd livestream_tiktok_management

```

### Bước 2: Cấu hình biến môi trường

Dự án tuân thủ nguyên tắc **12-Factor App**, không lưu mật khẩu trong code. Bạn cần tạo file `.env` từ file mẫu:

**Trên Windows (CMD):**

```cmd
copy .env.example .env

```

**Trên Linux/Mac/Git Bash:**

```bash
cp .env.example .env

```

> ⚠️ **Lưu ý:** Mở file `.env` vừa tạo và cập nhật `DB_PASSWORD` hoặc `JWT_SECRET` nếu cần thiết. File `.env` này đã được cấu hình trong `.gitignore` nên sẽ không bị đẩy lên Git.

### Bước 3: Khởi động Database

Không cần cài đặt PostgreSQL thủ công, chỉ cần chạy lệnh Docker Compose:

```bash
docker-compose up -d

```

* **Database Host:** `localhost`
* **Port:** `5432`
* **Username/Password mặc định:** `postgres` / `secret` (hoặc xem trong file `.env`)

### Bước 4: Chạy ứng dụng

Sử dụng Gradle Wrapper để chạy ứng dụng:

```bash
./gradlew bootRun

```

Ứng dụng sẽ khởi động tại: `http://localhost:8080`

---

## 📂 Cấu trúc dự án (Project Structure)

```text
src/main/java/io/github/haohero37/livestream_tiktok_management/
├── config/          # Cấu hình hệ thống (Security, Swagger, CORS...)
├── controller/      # API Layer: Tiếp nhận request (REST Controllers)
├── service/         # Business Layer: Xử lý nghiệp vụ chính
├── repository/      # Data Access Layer: Giao tiếp với DB (JPA)
├── entity/          # Database Entities: Ánh xạ bảng trong DB
├── dto/             # Data Transfer Objects: Đối tượng trao đổi dữ liệu
├── mapper/          # Chuyển đổi dữ liệu (Entity <-> DTO)
└── exception/       # Xử lý lỗi tập trung (Global Exception Handling)

```

---

## 🌍 Các môi trường (Profiles)

Dự án hỗ trợ đa môi trường thông qua Spring Profiles. Cấu hình nằm trong thư mục `src/main/resources/`.

| Profile | File Config | Mục đích | DDL Auto (Hibernate) |
| --- | --- | --- | --- |
| **dev** | `application-dev.yml` | **Mặc định**. Dùng cho code local. Tự động update bảng khi sửa Entity. | `update` |
| **test** | `application-test.yml` | Dùng khi chạy Unit Test (H2 Database). Tự động xóa sạch bảng sau khi test. | `create-drop` |
| **prod** | `application-prod.yml` | Dùng cho Server thật. Chỉ kiểm tra cấu trúc, không tự ý sửa bảng. | `validate` |

Để chạy với profile cụ thể (ví dụ prod):

```bash
./gradlew bootRun --args='--spring.profiles.active=prod'

```

---

## 🧪 Chạy Kiểm thử (Testing)

Để chạy toàn bộ Unit Test và Integration Test:

```bash
./gradlew test

```

---

## 📝 Quy chuẩn đóng góp (Contribution)

1. **Không commit file `.env**` lên repository.
2. Tạo nhánh mới cho mỗi tính năng (`git checkout -b feature/ten-tinh-nang`).
3. Commit message rõ ràng (Ví dụ: `feat: add product entity`, `fix: update db connection`).

---

## 👨‍💻 Tác giả

**HaoHero37**

```

```