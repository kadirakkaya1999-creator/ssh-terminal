# 🔐 SSH Terminal - Full Stack Web Application

## 🎯 Teknik Görev Tamamlandı

Bu proje, tarayıcı üzerinden SSH bağlantıları yönetmek ve gerçek zamanlı terminal erişimi sağlamak için geliştirilmiş full-stack bir web uygulamasıdır.

## ✨ Özellikler

### ✅ Tamamlananlar:
- **Kullanıcı Yönetimi:** Kayıt olma, giriş yapma, JWT token authentication
- **Google OAuth:** OAuth2 endpoint'leri hazır (config gerektirir)
- **SSH Bağlantı Yönetimi:** Ekleme, listeleme, silme işlemleri
- **Gerçek Zamanlı Terminal:** WebSocket üzerinden terminal erişimi
- **Tam Ekran Deneyimi:** Responsive ve modern Material-UI tasarım
- **Güvenlik:** Token-based authentication, şifre hash'leme, SQLite veritabanı

## 🏗️ Teknoloji Stack

### Backend:
- **Dil:** Go (Gin framework)
- **Veritabanı:** SQLite (file-based)
- **Kimlik Doğrulama:** JWT + Google OAuth (ready)
- **Terminal İletişimi:** WebSocket
- **API:** RESTful endpoints

### Frontend:
- **Framework:** React
- **UI Kütüphanesi:** Material-UI
- **Terminal Emülatörü:** xterm.js
- **İletişim:** Axios + WebSocket
- **Routing:** React Router DOM

## 🚀 Kurulum ve Çalıştırma

### 1. Backend :
```bash
cd ssh-terminal-backend
go run main.go

Frontend 

cd ssh-terminal-frontend
npm install
npm run dev