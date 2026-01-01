# 🚀 Hướng dẫn Deploy nhanh lên Vercel

## ⚠️ LƯU Ý QUAN TRỌNG

**Backend hiện tại KHÔNG thể deploy lên Vercel** vì:
- ❌ Vercel chỉ hỗ trợ Serverless Functions
- ❌ Socket.io (WebSocket) cần persistent connection
- ❌ Express server cần chạy liên tục

## ✅ GIẢI PHÁP

### Frontend → Vercel (✅ Tốt!)
### Backend → Railway/Render (✅ Tốt hơn!)

---

## 🎨 Deploy Frontend lên Vercel

### Cách 1: Deploy qua GitHub (Khuyến nghị)

1. **Push code lên GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourusername/your-repo.git
   git push -u origin main
   ```

2. **Deploy trên Vercel**
   - Vào https://vercel.com
   - Click **Add New** → **Project**
   - Import GitHub repository
   - Cấu hình:
     - **Root Directory**: `frontend`
     - **Framework Preset**: Vite
     - **Build Command**: `npm run build`
     - **Output Directory**: `dist`
   - Thêm Environment Variables:
     ```
     VITE_API_URL=https://your-backend.railway.app
     VITE_SOCKET_URL=https://your-backend.railway.app
     ```
   - Click **Deploy**

3. **Auto-deploy**
   - Mỗi lần push code, Vercel tự động deploy
   - Preview deployment cho mỗi PR

### Cách 2: Deploy qua Vercel CLI

```bash
# Cài đặt Vercel CLI
npm i -g vercel

# Login
vercel login

# Deploy
cd frontend
vercel

# Production deploy
vercel --prod
```

---

## 🖥️ Deploy Backend lên Railway

### Bước 1: Chuẩn bị
1. Đăng ký tại https://railway.app (dùng GitHub)
2. Tạo MongoDB Atlas database (xem MONGODB_SETUP.md)

### Bước 2: Deploy
1. Vào Railway Dashboard
2. **New Project** → **Deploy from GitHub repo**
3. Chọn repository
4. Railway auto-detect Node.js

### Bước 3: Cấu hình
- **Root Directory**: `backend`
- **Build Command**: (để trống, Railway tự động)
- **Start Command**: `npm start`
- **Environment Variables**:
  ```
  PORT=3001
  MONGODB_URI=mongodb+srv://...
  NODE_ENV=production
  CORS_ORIGIN=https://your-frontend.vercel.app
  ```

### Bước 4: Lấy URL
- Railway tự động generate URL
- Copy URL và update vào Vercel env vars

---

## 📋 Tổng kết Architecture

```
┌─────────────────────┐
│   GitHub Repo       │
│   (Source Code)     │
└──────┬──────┬───────┘
       │      │
       │      │
  ┌────▼──┐ ┌─▼──────┐
  │Vercel │ │Railway │
  │Frontend│ │Backend │
  └───┬───┘ └───┬────┘
      │         │
      │ API     │ DB
      └─────────┼─────┐
                │     │
           ┌────▼─────▼──┐
           │ MongoDB     │
           │ Atlas       │
           └─────────────┘
```

---

## 🔐 Environment Variables Checklist

### Vercel (Frontend)
- `VITE_API_URL`
- `VITE_SOCKET_URL`

### Railway (Backend)
- `PORT`
- `MONGODB_URI`
- `NODE_ENV`
- `CORS_ORIGIN`

---

## ✅ Sau khi deploy

1. Test frontend: https://your-app.vercel.app
2. Test backend: https://your-backend.railway.app/api/health
3. Test WebSocket connection
4. Test đăng ký/đăng nhập
5. Test chat real-time

---

## 🆘 Troubleshooting

### Frontend không kết nối được backend
- ✅ Kiểm tra CORS settings trong backend
- ✅ Kiểm tra environment variables
- ✅ Kiểm tra backend URL đúng chưa

### WebSocket không hoạt động
- ✅ Railway hỗ trợ WebSocket
- ✅ Kiểm tra Socket.io CORS config
- ✅ Test với browser console

### MongoDB connection failed
- ✅ Kiểm tra Network Access trong Atlas
- ✅ Kiểm tra connection string
- ✅ Kiểm tra username/password

---

## 💡 Tips

1. Sử dụng **custom domain** cho production
2. Enable **auto-deploy** từ GitHub
3. Setup **monitoring** (Railway có sẵn)
4. Backup database định kỳ
5. Sử dụng **environment variables** cho mọi config

