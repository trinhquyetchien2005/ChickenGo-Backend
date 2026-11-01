# ChickenGoo Backend Service

RESTful API Server cho hệ thống đặt món và quản lý ChickenGoo.

## 🛠 Công nghệ sử dụng
- **Runtime**: Node.js
- **Framework**: Express.js
- **ORM / Database**: Prisma ORM, PostgreSQL / MySQL
- **Xác thực**: JWT (JSON Web Token), bcrypt
- **Tải tệp tin**: Multer (`/uploads`)

## ⚙️ Cài đặt & Chạy
1. Cài đặt các gói phụ thuộc:
```bash
npm install
```
2. Thiết lập biến môi trường trong file `.env` (DATABASE_URL, JWT_SECRET, PORT,...).
3. Đẩy migration cơ sở dữ liệu:
```bash
npx prisma db push
```
4. Khởi chạy ở chế độ phát triển:
```bash
npm run dev
```
