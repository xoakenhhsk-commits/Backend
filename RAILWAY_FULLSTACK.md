# 🚂 Deploy Fullstack trên Railway (Frontend + Backend + Database)

## ✅ Railway - Giải pháp All-in-One

**Railway là lựa chọn tốt nhất** để deploy cả frontend, backend và database cùng một nơi:

- ✅ Deploy frontend + backend cùng project
- ✅ Tích hợp database (PostgreSQL hoặc MongoDB)
- ✅ Quản lý tất cả trong một dashboard
- ✅ Auto-deploy từ GitHub
- ✅ Free tier: $5 credit/tháng
- ✅ Hỗ trợ WebSocket/Socket.io tốt

---

## 📋 Hướng dẫn Deploy

### Bước 1: Chuẩn bị GitHub Repository

1. Push code lên GitHub:
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/yourusername/your-repo.git
git push -u origin main
```

### Bước 2: Tạo Railway Account

1. Vào https://railway.app
2. Đăng nhập bằng GitHub
3. Authorize Railway truy cập repositories

### Bước 3: Tạo Project mới

1. Click **New Project**
2. Chọn **Deploy from GitHub repo**
3. Chọn repository của bạn

### Bước 4: Deploy Backend

1. Railway sẽ tự động detect Node.js
2. Click vào service vừa tạo
3. Cấu hình:
   - **Root Directory**: `backend`
   - **Start Command**: `npm start`
   - **Build Command**: (để trống hoặc `npm install`)

4. **Environment Variables**:
   ```
   PORT=3001
   NODE_ENV=production
   ```

5. Railway sẽ tự động build và deploy
6. Click **Settings** → **Generate Domain** để lấy URL backend

### Bước 5: Thêm Database (PostgreSQL)

1. Trong cùng project, click **+ New**
2. Chọn **Database** → **Add PostgreSQL**
3. Railway sẽ tự động tạo PostgreSQL database
4. Copy **DATABASE_URL** từ Variables

### Bước 6: Deploy Frontend

1. Trong cùng project, click **+ New**
2. Chọn **GitHub Repo** (chọn lại repo của bạn)
3. Cấu hình:
   - **Root Directory**: `frontend`
   - **Build Command**: `npm install && npm run build`
   - **Start Command**: `npx serve -s dist -l 3000`

4. **Environment Variables**:
   ```
   VITE_API_URL=https://your-backend-url.railway.app
   VITE_SOCKET_URL=https://your-backend-url.railway.app
   PORT=3000
   NODE_ENV=production
   ```

5. Railway sẽ tự động deploy frontend
6. Generate domain cho frontend

### Bước 7: Cập nhật Backend với Database

Thêm PostgreSQL URL vào backend environment variables:
```
DATABASE_URL=${{Postgres.DATABASE_URL}}
PORT=3001
NODE_ENV=production
CORS_ORIGIN=https://your-frontend-url.railway.app
```

---

## 🗄️ Option 2: Sử dụng MongoDB (External)

Nếu muốn dùng MongoDB thay vì PostgreSQL:

1. Tạo MongoDB Atlas account (free): https://www.mongodb.com/cloud/atlas
2. Tạo cluster (M0 Free)
3. Lấy connection string
4. Thêm vào Railway backend environment variables:
   ```
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/chatdb
   ```

---

## 📊 Cấu trúc trên Railway

```
Railway Project
├── Backend Service
│   ├── Express + Socket.io
│   ├── Environment Variables
│   └── Domain: backend.railway.app
│
├── Frontend Service
│   ├── React + Vite
│   ├── Environment Variables
│   └── Domain: frontend.railway.app
│
└── PostgreSQL Database
    ├── Database Service
    └── Connection String (tự động)
```

---

## 🔧 Cấu hình chi tiết

### Backend Service

**railway.json** (tạo trong `backend/` folder):
```json
{
  "$schema": "https://railway.app/railway.schema.json",
  "build": {
    "builder": "NIXPACKS",
    "buildCommand": "npm install"
  },
  "deploy": {
    "startCommand": "npm start",
    "restartPolicyType": "ON_FAILURE",
    "restartPolicyMaxRetries": 10
  }
}
```

**package.json** (backend):
```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "node --watch server.js"
  }
}
```

### Frontend Service

Tạo file `frontend/railway.json`:
```json
{
  "$schema": "https://railway.app/railway.schema.json",
  "build": {
    "builder": "NIXPACKS",
    "buildCommand": "npm install && npm run build"
  },
  "deploy": {
    "startCommand": "npx serve -s dist -l $PORT",
    "restartPolicyType": "ON_FAILURE",
    "restartPolicyMaxRetries": 10
  }
}
```

Cài đặt serve:
```bash
cd frontend
npm install --save-dev serve
```

Hoặc dùng **Vercel** cho frontend (tốt hơn) và chỉ deploy backend + database trên Railway.

---

## 💰 Chi phí

### Railway Free Tier:
- $5 credit/tháng
- Đủ cho:
  - 1 backend service
  - 1 frontend service (hoặc dùng Vercel free)
  - PostgreSQL database nhỏ

### Nếu hết free tier:
- Railway: ~$5-10/tháng
- Hoặc: Frontend (Vercel free) + Backend (Railway) + Database (MongoDB Atlas free)

---

## ✅ Checklist Deploy

- [ ] Push code lên GitHub
- [ ] Tạo Railway account
- [ ] Tạo project mới
- [ ] Deploy backend service
- [ ] Add PostgreSQL database
- [ ] Cấu hình backend với database
- [ ] Deploy frontend service
- [ ] Cấu hình environment variables
- [ ] Test ứng dụng
- [ ] Setup custom domain (optional)

---

## 🎯 Recommended Architecture

### Option 1: All-in-One Railway (Đơn giản)
```
Railway Project
├── Backend
├── Frontend  
└── PostgreSQL
```

### Option 2: Hybrid (Tối ưu nhất)
```
Vercel (Frontend - Free)
    ↓
Railway (Backend)
    ↓
MongoDB Atlas (Database - Free)
```

**Option 2 khuyến nghị hơn** vì:
- ✅ Vercel free và nhanh hơn cho frontend
- ✅ MongoDB Atlas free tier tốt
- ✅ Railway chỉ cần cho backend ($5/tháng hoặc free nếu ít traffic)

---

## 📝 Environment Variables Summary

### Backend (Railway)
```
PORT=3001
DATABASE_URL=${{Postgres.DATABASE_URL}}
# HOẶC nếu dùng MongoDB:
MONGODB_URI=mongodb+srv://...
NODE_ENV=production
CORS_ORIGIN=https://your-frontend.railway.app
```

### Frontend (Railway hoặc Vercel)
```
VITE_API_URL=https://your-backend.railway.app
VITE_SOCKET_URL=https://your-backend.railway.app
PORT=3000
NODE_ENV=production
```

---

## 🆘 Troubleshooting

### Backend không start
- Kiểm tra PORT environment variable
- Check logs trong Railway dashboard
- Đảm bảo `npm start` script có trong package.json

### Database connection failed
- Kiểm tra DATABASE_URL format
- Kiểm tra database service đã running
- Check network settings

### Frontend không build
- Kiểm tra build command
- Check node version compatibility
- Xem build logs

### WebSocket không hoạt động
- Railway hỗ trợ WebSocket tốt
- Kiểm tra CORS settings
- Test với browser console

---

## 🚀 Quick Start Commands

```bash
# 1. Install Railway CLI (optional)
npm i -g @railway/cli

# 2. Login
railway login

# 3. Link project
railway link

# 4. Deploy
railway up
```

---

## 💡 Tips

1. **Dùng Railway cho backend + database**
2. **Dùng Vercel cho frontend** (free và nhanh hơn)
3. **MongoDB Atlas free tier** đủ cho ứng dụng nhỏ
4. **Monitor usage** trong Railway dashboard
5. **Setup alerts** khi gần hết credit
6. **Backup database** định kỳ

---

## 📞 Support

- Railway Docs: https://docs.railway.app
- Railway Discord: https://discord.gg/railway
- Railway Status: https://status.railway.app

