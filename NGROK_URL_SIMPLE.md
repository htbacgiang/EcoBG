# 🚀 NGROK URL - HƯỚNG DẪN ĐƠN GIẢN

## 📍 CÁCH LẤY NGROK URL

### **Bước 1: Mở Terminal/Command Prompt**
- Nhấn `Win + R`, gõ `cmd`, nhấn Enter
- Hoặc tìm "Command Prompt" trong Start Menu

### **Bước 2: Chạy Ngrok**
```cmd
ngrok http 3000
```

### **Bước 3: Copy URL**
Khi ngrok chạy, bạn sẽ thấy:
```
Forwarding    https://a1b2c3d4.ngrok.io -> http://localhost:3000
```

**NGROK URL CỦA BẠN LÀ:** `https://a1b2c3d4.ngrok.io`

### **Bước 4: Sử dụng URL**
- Thay thế `https://8bc966d6b66a.ngrok-free.app` trong code bằng URL thật của bạn
- Ví dụ: `https://a1b2c3d4.ngrok.io`

## ⚡ CÁCH NHANH NHẤT

### **1. Chạy lệnh này:**
```cmd
ngrok http 3000
```

### **2. Copy dòng này:**
```
Forwarding    https://[your-random-code].ngrok.io -> ...
```

### **3. URL cần dùng:**
```
https://[your-random-code].ngrok.io
```

## 📋 VÍ DỤ THỰC TẾ

Nếu ngrok hiển thị:
```
Forwarding    https://8bc966d6b66a.ngrok-free.app -> http://localhost:3000
```

**Thì NGROK URL của bạn là:** `https://8bc966d6b66a.ngrok-free.app`

## 🎯 TÓM TẮT

- **Chạy:** `ngrok http 3000`
- **Tìm:** Dòng `Forwarding https://xxx.ngrok.io`
- **Copy:** URL HTTPS đó
- **Dùng:** Thay vào code thay vì `https://8bc966d6b66a.ngrok-free.app`

**Đơn giản vậy thôi!** 🚀
