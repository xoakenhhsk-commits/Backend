# Web Chat Application 💬

Ứng dụng chat fullstack với các tính năng:
- ✅ Đăng nhập bằng số điện thoại + tên
- ✅ Kết bạn và trò chuyện 1-1
- ✅ Tạo nhóm chat
- ✅ Real-time messaging với Socket.io
- ✅ UI/UX hiện đại, responsive

## 🚀 Cài đặt

### Yêu cầu
- Node.js 18+ 
- npm hoặc yarn

### Cài đặt và chạy

1. **Cài đặt dependencies:**
```bash
npm install
cd backend && npm install
cd ../frontend && npm install
```

2. **Chạy cả backend và frontend:**
```bash
# Từ thư mục gốc
npm run dev
```

Hoặc chạy riêng:

**Backend (port 3001):**
```bash
cd backend
npm run dev
```

**Frontend (port 5173):**
```bash
cd frontend
npm run dev
```

3. **Truy cập ứng dụng:**
- Mở trình duyệt: http://localhost:5173

4. **Tạo tài khoản test (tùy chọn):**
```bash
cd backend
npm run seed
```

Sau khi chạy lệnh trên, bạn sẽ có 4 tài khoản test sẵn sàng sử dụng:

| Số điện thoại | Tên |
|--------------|-----|
| 0901234567 | Nguyễn Văn An |
| 0907654321 | Trần Thị Bình |
| 0912345678 | Lê Văn Cường |
| 0987654321 | Phạm Thị Dung |

**Lưu ý:** Bạn cũng có thể tự nhập bất kỳ số điện thoại và tên nào để tạo tài khoản mới (không cần mật khẩu).

## 🚀 Deploy (Quick Start)

### ⚡ Giải pháp All-in-One: Railway

**Railway cho phép deploy cả frontend, backend và database cùng một nơi!**

Xem hướng dẫn chi tiết:
- **`QUICK_DEPLOY.md`** - Deploy nhanh trong 5 bước
- **`RAILWAY_FULLSTACK.md`** - Hướng dẫn đầy đủ
- **`DEPLOY.md`** - So sánh các platform

**Hoặc xem các file khác:**
- `MONGODB_SETUP.md` - Setup MongoDB database
- `VERCEL_DEPLOY.md` - Deploy frontend lên Vercel

---

## 📦 Deploy lên Cloudflare (Legacy)

### Frontend (Cloudflare Pages)

1. **Build frontend:**
```bash
cd frontend
npm run build
```

2. **Deploy:**
   - Vào https://dash.cloudflare.com
   - Chọn **Pages** > **Create a project**
   - Upload thư mục `frontend/dist`
   - Hoặc connect Git repository

3. **Cấu hình Environment Variables:**
   - `VITE_API_URL`: URL của backend API
   - `VITE_SOCKET_URL`: URL của Socket.io server

### Backend

Backend sử dụng Express + Socket.io, không tương thích trực tiếp với Cloudflare Workers. Khuyến nghị deploy lên:

- **Railway** (https://railway.app) - Miễn phí
- **Render** (https://render.com) - Miễn phí
- **Vercel** (https://vercel.com) - Miễn phí
- **Heroku** (https://heroku.com)

Sau khi deploy backend, cập nhật environment variables trong Cloudflare Pages:
- `VITE_API_URL`: URL backend của bạn
- `VITE_SOCKET_URL`: URL backend của bạn (cùng URL)

## 📁 Cấu trúc dự án

```
├── backend/
│   ├── server.js          # Express server + Socket.io
│   ├── data/              # JSON files (users, chats, groups)
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── context/       # Auth & Socket contexts
│   │   └── config.js      # API configuration
│   └── package.json
└── README.md
```

## 🎨 Tính năng

- **Đăng nhập:** Số điện thoại + Tên (không cần mật khẩu)
- **Tìm bạn:** Tìm kiếm và thêm bạn bè
- **Chat 1-1:** Trò chuyện trực tiếp với bạn bè
- **Nhóm chat:** Tạo và quản lý nhóm chat
- **Real-time:** Tin nhắn hiển thị ngay lập tức
- **UI/UX:** Giao diện hiện đại, responsive

## 🔧 Cấu hình

Tạo file `.env` trong thư mục `frontend`:
```
VITE_API_URL=http://localhost:3001
VITE_SOCKET_URL=http://localhost:3001
```

Khi deploy, thay đổi các giá trị này thành URL production của bạn.

## 📝 Lưu ý

- Dữ liệu được lưu trong file JSON (backend/data/)
- Để production, nên chuyển sang database (MongoDB, PostgreSQL, etc.)
- Backend cần hỗ trợ WebSocket cho Socket.io

