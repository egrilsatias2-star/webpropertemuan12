# React Blog Post — Modul 12

Aplikasi frontend React untuk menampilkan blog post, diintegrasikan dengan REST API CodeIgniter 3 dari Modul 9.

## Teknologi

- **React 18** + **Vite 5**
- **React Router DOM v6** — routing & navigasi
- **Axios** — HTTP client + interceptor token
- **Tailwind CSS v3** — styling UI
- **React Context API** — state management autentikasi

## Struktur Folder

```
src/
├── assets/
├── components/
│   ├── DefaultAvatar.jsx
│   ├── Footer.jsx
│   ├── Navbar.jsx
│   ├── PostCard.jsx
│   └── ProtectedRoute.jsx
├── context/
│   └── AuthContext.jsx
├── pages/
│   ├── Login.jsx
│   ├── PostDetail.jsx
│   └── PostList.jsx
├── services/
│   └── api.js
├── App.jsx
└── main.jsx
```

## Cara Menjalankan

### 1. Jalankan Backend (REST API Modul 9)
Pastikan XAMPP aktif dan folder `ci3_project` sudah ada di `htdocs`.

### 2. Install dependencies
```bash
npm install
```

### 3. Sesuaikan konfigurasi API
Buka `src/services/api.js` dan sesuaikan `API_URL` jika nama folder berbeda:
```js
const API_URL = "/ci3_project/api"; // sesuaikan dengan nama folder kamu
```

Buka `vite.config.js` dan sesuaikan target proxy:
```js
'/ci3_project': {
  target: 'http://localhost',
  changeOrigin: true,
}
```

### 4. Jalankan development server
```bash
npm run dev
```
Buka browser di `http://localhost:5173`

### 5. Build untuk production
```bash
npm run build
```
Pindahkan folder `dist` ke `htdocs` XAMPP.

## Login
Gunakan akun yang sudah didaftarkan pada praktikum Modul 10.
