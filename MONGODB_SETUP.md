# 🗄️ Hướng dẫn Setup MongoDB cho Backend

## Tại sao cần MongoDB?

- ✅ Dữ liệu persistent (không mất khi restart)
- ✅ Scale tốt
- ✅ Query linh hoạt
- ✅ Phù hợp production
- ✅ Free tier từ MongoDB Atlas

---

## 📦 Cài đặt Mongoose

```bash
cd backend
npm install mongoose
```

---

## 🔧 Cấu hình MongoDB Connection

Tạo file `backend/config/database.js`:

```javascript
import mongoose from 'mongoose';

const MONGODB_URI = process.env.MONGODB_URI || 'mongodb://localhost:27017/chatdb';

export const connectDB = async () => {
  try {
    await mongoose.connect(MONGODB_URI, {
      useNewUrlParser: true,
      useUnifiedTopology: true,
    });
    console.log('✅ MongoDB connected successfully');
  } catch (error) {
    console.error('❌ MongoDB connection error:', error);
    process.exit(1);
  }
};

mongoose.connection.on('disconnected', () => {
  console.log('⚠️ MongoDB disconnected');
});

mongoose.connection.on('error', (err) => {
  console.error('❌ MongoDB error:', err);
});
```

---

## 📝 Tạo Mongoose Models

Tạo folder `backend/models/` và các file:

### `backend/models/User.js`
```javascript
import mongoose from 'mongoose';

const userSchema = new mongoose.Schema({
  phone: {
    type: String,
    required: true,
    unique: true,
    trim: true
  },
  name: {
    type: String,
    required: true,
    trim: true
  },
  createdAt: {
    type: Date,
    default: Date.now
  }
}, {
  timestamps: true
});

export default mongoose.model('User', userSchema);
```

### `backend/models/Chat.js`
```javascript
import mongoose from 'mongoose';

const messageSchema = new mongoose.Schema({
  type: {
    type: String,
    enum: ['text', 'image', 'audio'],
    default: 'text'
  },
  text: String,
  data: String, // base64 cho image/audio
  senderId: {
    type: String,
    required: true
  },
  timestamp: {
    type: Date,
    default: Date.now
  }
});

const chatSchema = new mongoose.Schema({
  type: {
    type: String,
    enum: ['direct', 'group'],
    required: true
  },
  groupId: String, // chỉ có nếu type = 'group'
  participants: [String], // array of user IDs
  messages: [messageSchema],
  createdAt: {
    type: Date,
    default: Date.now
  }
}, {
  timestamps: true
});

export default mongoose.model('Chat', chatSchema);
```

### `backend/models/Group.js`
```javascript
import mongoose from 'mongoose';

const groupSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true,
    trim: true
  },
  creatorId: {
    type: String,
    required: true
  },
  members: [String], // array of user IDs
  createdAt: {
    type: Date,
    default: Date.now
  }
}, {
  timestamps: true
});

export default mongoose.model('Group', groupSchema);
```

---

## 🔄 Refactor server.js

Thay thế các hàm `readJSON` và `writeJSON` bằng MongoDB queries:

```javascript
import User from './models/User.js';
import Chat from './models/Chat.js';
import Group from './models/Group.js';
import { connectDB } from './config/database.js';

// Kết nối database khi server start
connectDB();

// Ví dụ: Tạo user mới
app.post('/api/auth/register', async (req, res) => {
  try {
    const { phone, name } = req.body;
    
    // Kiểm tra user đã tồn tại
    const existingUser = await User.findOne({ phone: phone.trim() });
    if (existingUser) {
      return res.status(400).json({ error: 'Số điện thoại này đã được đăng ký' });
    }

    // Tạo user mới
    const user = await User.create({
      phone: phone.trim(),
      name: name.trim()
    });

    res.json({ 
      user: { id: user._id.toString(), phone: user.phone, name: user.name },
      message: 'Đăng ký thành công'
    });
  } catch (error) {
    console.error('Error in register:', error);
    res.status(500).json({ error: 'Lỗi server khi đăng ký' });
  }
});
```

---

## 🔐 Environment Variables

Tạo file `.env` trong `backend/`:

```env
MONGODB_URI=mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/chatdb?retryWrites=true&w=majority
PORT=3001
NODE_ENV=development
```

**Lưu ý:** Thêm `.env` vào `.gitignore` để không commit sensitive data!

---

## 📋 Migration từ JSON sang MongoDB

Tạo script `backend/migrate.js` để migrate dữ liệu:

```javascript
import fs from 'fs';
import path from 'path';
import { fileURLToPath } from 'url';
import { connectDB } from './config/database.js';
import User from './models/User.js';
import Chat from './models/Chat.js';
import Group from './models/Group.js';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

const dataDir = path.join(__dirname, 'data');
const usersFile = path.join(dataDir, 'users.json');
const chatsFile = path.join(dataDir, 'chats.json');
const groupsFile = path.join(dataDir, 'groups.json');

async function migrate() {
  try {
    await connectDB();
    
    // Migrate Users
    if (fs.existsSync(usersFile)) {
      const usersData = JSON.parse(fs.readFileSync(usersFile, 'utf8'));
      const users = Object.values(usersData);
      
      for (const user of users) {
        await User.findOneAndUpdate(
          { phone: user.phone },
          { phone: user.phone, name: user.name },
          { upsert: true, new: true }
        );
      }
      console.log(`✅ Migrated ${users.length} users`);
    }
    
    // Migrate Groups
    if (fs.existsSync(groupsFile)) {
      const groupsData = JSON.parse(fs.readFileSync(groupsFile, 'utf8'));
      const groups = Object.values(groupsData);
      
      for (const group of groups) {
        await Group.findOneAndUpdate(
          { _id: group.id },
          {
            name: group.name,
            creatorId: group.creatorId,
            members: group.members
          },
          { upsert: true, new: true }
        );
      }
      console.log(`✅ Migrated ${groups.length} groups`);
    }
    
    // Migrate Chats
    if (fs.existsSync(chatsFile)) {
      const chatsData = JSON.parse(fs.readFileSync(chatsFile, 'utf8'));
      const chats = Object.values(chatsData);
      
      for (const chat of chats) {
        await Chat.findOneAndUpdate(
          { _id: chat.id },
          {
            type: chat.type,
            groupId: chat.groupId,
            participants: chat.participants,
            messages: chat.messages || []
          },
          { upsert: true, new: true }
        );
      }
      console.log(`✅ Migrated ${chats.length} chats`);
    }
    
    console.log('✅ Migration completed!');
    process.exit(0);
  } catch (error) {
    console.error('❌ Migration error:', error);
    process.exit(1);
  }
}

migrate();
```

Chạy migration:
```bash
node migrate.js
```

---

## ✅ Checklist

- [ ] Cài đặt Mongoose
- [ ] Tạo MongoDB Atlas account
- [ ] Setup MongoDB connection
- [ ] Tạo Models (User, Chat, Group)
- [ ] Refactor API endpoints
- [ ] Refactor Socket.io handlers
- [ ] Test với MongoDB
- [ ] Deploy lên Railway
- [ ] Cấu hình MongoDB URI trên Railway

---

## 🎯 Lợi ích khi dùng MongoDB

1. ✅ Dữ liệu persistent
2. ✅ Query linh hoạt với Mongoose
3. ✅ Indexing để tăng tốc query
4. ✅ Scalability
5. ✅ Production-ready
6. ✅ Free tier đủ cho ứng dụng nhỏ

