# Hướng dẫn nhanh

## Bước 1: Cài đặt

```bash
# Cài đặt dependencies cho cả project
npm install

# Cài đặt backend
cd backend
npm install

# Cài đặt frontend
cd ../frontend
npm install
```

## Bước 2: Chạy ứng dụng

Từ thư mục gốc:
```bash
npm run dev
```

Hoặc chạy riêng:

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```

## Bước 3: Sử dụng

1. Mở trình duyệt: http://localhost:5173
2. Nhập số điện thoại và tên để đăng nhập
3. Click "Tìm bạn" để thêm bạn bè
4. Click "Tạo nhóm" để tạo nhóm chat
5. Chọn cuộc trò chuyện để bắt đầu chat

## Lưu ý

- Backend tự động tạo thư mục `backend/data/` để lưu dữ liệu
- Dữ liệu được lưu dưới dạng JSON files
- Mỗi lần restart server, dữ liệu vẫn được giữ lại

