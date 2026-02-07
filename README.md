file .env
# =========================
# MYSQL (Docker)
# =========================
MYSQL_ROOT_PASSWORD=root
MYSQL_DATABASE=netprog
MYSQL_USER=netuser
MYSQL_PASSWORD=netpass

# =========================
# APP DATABASE CONNECTION
# (server.js dùng các biến này)
# =========================
DB_HOST=mysql
DB_PORT=3306
DB_NAME=netprog
DB_USER=netuser
DB_PASSWORD=netpass

# =========================
# JWT AUTH
# =========================
JWT_SECRET=secret123

# =========================
# SERVER
# =========================
PORT=8080
NODE_ENV=development

# =========================
# GEMINI AI 
# =========================
# 🔑 API Key Gemini
GEMINI_API_KEY= thay key gemini vào
# (model nhẹ, free tier ổn)
GEMINI_MODEL=gemini-flash-latest
# System prompt cho AI (bạn chỉnh tuỳ ý)
GEMINI_SYSTEM=Bạn là trợ lý AI tên là twelve. thân thiện trong ứng dụng chat. Trả lời ngắn gọn, rõ ràng, tiếng Việt. Hỗ trợ mọi vấn đề của người dùng một cách tốt nhất.

JWT_SECRET=secret123
