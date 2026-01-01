# 🚀 Hướng dẫn Deploy lên Vercel + Database

## ⚠️ Lưu ý quan trọng về Vercel

**Vercel KHÔNG hỗ trợ tốt backend hiện tại vì:**
- Backend sử dụng Socket.io (WebSocket) - cần persistent connection
- Vercel chỉ hỗ trợ Serverless Functions (không hỗ trợ WebSocket tốt)
- Express server cần chạy liên tục, không phải serverless

## ✅ Giải pháp khuyến nghị

### 🎨 Frontend → Vercel (Rất tốt!)
### 🖥️ Backend → Railway hoặc Render (Tốt hơn Vercel)
### 🗄️ Database → MongoDB Atlas (Free tier)

---

## 📋 Hướng dẫn Deploy

### 1. Frontend lên Vercel

#### Bước 1: Chuẩn bị
```bash
cd frontend
npm run build
```

#### Bước 2: Deploy lên Vercel
1. Đăng ký/đăng nhập tại https://vercel.com
2. Click **Add New** → **Project**
3. Import Git repository hoặc upload folder `frontend`
4. Cấu hình:
   - **Framework Preset**: Vite
   - **Root Directory**: `frontend`
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`

#### Bước 3: Environment Variables
Thêm các biến môi trường trong Vercel:
```
VITE_API_URL=https://your-backend-url.railway.app
VITE_SOCKET_URL=https://your-backend-url.railway.app
```

#### Bước 4: Deploy
Click **Deploy** và chờ hoàn thành!

---

### 2. Backend lên Railway (Khuyến nghị)

#### Bước 1: Chuẩn bị
1. Đăng ký tại https://railway.app (miễn phí với GitHub)
2. Tạo MongoDB database (sẽ hướng dẫn ở dưới)

#### Bước 2: Deploy Backend
1. Vào Railway Dashboard
2. Click **New Project** → **Deploy from GitHub repo**
3. Chọn repository của bạn
4. Railway sẽ tự động detect Node.js project

#### Bước 3: Cấu hình
- **Root Directory**: `backend`
- **Start Command**: `npm start`
- **Environment Variables**:
  ```
  PORT=3001
  MONGODB_URI=mongodb+srv://...
  NODE_ENV=production
  ```

#### Bước 4: Deploy
Railway sẽ tự động build và deploy!

---

### 3. Database - MongoDB Atlas (Free)

#### Bước 1: Tạo MongoDB Atlas
1. Đăng ký tại https://www.mongodb.com/cloud/atlas
2. Tạo **Free Cluster** (M0 - Free Forever)
3. Chọn Cloud Provider và Region (chọn gần nhất)

#### Bước 2: Cấu hình Database Access
1. Vào **Database Access** → **Add New Database User**
2. Username: `admin` (hoặc tên bạn muốn)
3. Password: Tạo password mạnh
4. **Database User Privileges**: Atlas admin
5. Click **Add User**

#### Bước 3: Network Access
1. Vào **Network Access** → **Add IP Address**
2. Chọn **Allow Access from Anywhere** (0.0.0.0/0)
   - Hoặc thêm IP của Railway server

#### Bước 4: Lấy Connection String
1. Vào **Database** → **Connect**
2. Chọn **Connect your application**
3. Copy connection string, ví dụ:
   ```
   mongodb+srv://admin:<password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
   ```
4. Thay `<password>` bằng password bạn đã tạo

#### Bước 5: Tạo Database và Collection
1. Click **Browse Collections**
2. Tạo Database: `chatdb`
3. Tạo Collections: `users`, `chats`, `groups`

---

## 🔄 Chuyển đổi sang MongoDB

Hiện tại backend đang dùng JSON files. Để sử dụng MongoDB, cần:

### Option 1: Sử dụng MongoDB (Khuyến nghị cho production)

Cần cài đặt Mongoose:
```bash
cd backend
npm install mongoose
```

Sau đó refactor code để sử dụng MongoDB thay vì JSON files.

### Option 2: Giữ nguyên JSON files (Chỉ cho development/test)

Với Railway, bạn có thể giữ nguyên JSON files nhưng:
- Dữ liệu sẽ bị mất khi container restart
- Không scale tốt
- Không phù hợp production

---

## 📝 Cấu trúc Deploy cuối cùng

```
┌─────────────────┐
│   Vercel        │  Frontend (React + Vite)
│   (Frontend)    │  https://your-app.vercel.app
└────────┬────────┘
         │
         │ API Calls + WebSocket
         │
┌────────▼────────┐
│   Railway       │  Backend (Express + Socket.io)
│   (Backend)     │  https://your-backend.railway.app
└────────┬────────┘
         │
         │ Database Queries
         │
┌────────▼────────┐
│ MongoDB Atlas   │  Database (Cloud)
│   (Free Tier)   │  mongodb+srv://...
└─────────────────┘
```

---

## 🔧 Các Platform thay thế

### Backend Alternatives:
1. **Railway** (Khuyến nghị) - https://railway.app
   - Free tier: $5 credit/tháng
   - Hỗ trợ WebSocket tốt
   - Auto-deploy từ GitHub

2. **Render** - https://render.com
   - Free tier với limitations
   - Hỗ trợ WebSocket
   - Auto-deploy từ GitHub

3. **Fly.io** - https://fly.io
   - Free tier
   - Hỗ trợ WebSocket tốt

4. **Heroku** - https://heroku.com
   - Có phí (không còn free tier)

### Database Alternatives:
1. **MongoDB Atlas** (Khuyến nghị) - Free tier 512MB
2. **PostgreSQL** trên Railway/Render - Free tier
3. **Supabase** - https://supabase.com - Free tier
4. **PlanetScale** - MySQL - Free tier

---

## 🎯 Next Steps

1. ✅ Deploy frontend lên Vercel
2. ✅ Tạo MongoDB Atlas database
3. ✅ Deploy backend lên Railway
4. ✅ Kết nối backend với MongoDB
5. ✅ Cập nhật environment variables
6. ✅ Test ứng dụng

---

## 📞 Troubleshooting

### Backend không chạy trên Railway:
- Kiểm tra PORT environment variable
- Đảm bảo `package.json` có script `start`
- Check logs trong Railway dashboard

### WebSocket không hoạt động:
- Đảm bảo Railway hỗ trợ WebSocket
- Kiểm tra CORS settings
- Test với wscat hoặc Socket.io client

### MongoDB connection failed:
- Kiểm tra Network Access (IP whitelist)
- Kiểm tra username/password
- Kiểm tra connection string format

---

## 💡 Tips

1. Sử dụng **Railway** cho backend vì hỗ trợ WebSocket tốt nhất
2. **MongoDB Atlas** free tier đủ cho ứng dụng nhỏ
3. Luôn sử dụng **environment variables** cho sensitive data
4. Enable **auto-deploy** từ GitHub để tự động update
5. Setup **custom domain** cho production (optional)

