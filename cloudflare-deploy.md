# Hướng dẫn Deploy lên Cloudflare

## Frontend (Cloudflare Pages)

1. **Cài đặt Wrangler CLI:**
```bash
npm install -g wrangler
```

2. **Login vào Cloudflare:**
```bash
wrangler login
```

3. **Build frontend:**
```bash
cd frontend
npm install
npm run build
```

4. **Deploy lên Cloudflare Pages:**
   - Vào https://dash.cloudflare.com
   - Chọn Pages > Create a project
   - Connect Git repository hoặc upload thư mục `frontend/dist`
   - Build command: `npm run build`
   - Build output directory: `dist`

Hoặc sử dụng Wrangler:
```bash
cd frontend
wrangler pages deploy dist
```

## Backend (Cloudflare Workers)

**Lưu ý:** Backend hiện tại sử dụng Express và Socket.io, không tương thích trực tiếp với Cloudflare Workers. Có 2 lựa chọn:

### Option 1: Deploy backend lên service khác (Khuyến nghị)
- **Railway:** https://railway.app
- **Render:** https://render.com
- **Heroku:** https://heroku.com
- **Vercel:** https://vercel.com

Sau đó cập nhật URL backend trong frontend:
- File: `frontend/src/context/SocketContext.jsx`
- File: `frontend/src/components/Login.jsx`
- File: `frontend/src/components/ChatWindow.jsx`
- File: `frontend/src/components/FriendsPanel.jsx`
- File: `frontend/src/components/GroupsPanel.jsx`
- File: `frontend/src/components/Chat.jsx`

Thay `http://localhost:3001` bằng URL backend của bạn.

### Option 2: Chuyển đổi sang Cloudflare Workers + Durable Objects
Cần viết lại backend để sử dụng Cloudflare Workers API và Durable Objects cho WebSocket.

## Environment Variables

Nếu deploy backend lên service khác, cần set:
- `PORT`: Port để chạy server (thường tự động)
- `NODE_ENV`: `production`

## CORS Configuration

Đảm bảo backend cho phép CORS từ domain Cloudflare Pages của bạn.

