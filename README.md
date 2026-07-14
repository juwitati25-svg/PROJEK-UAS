# TIKETIN — Aplikasi Tiket Konser Digital Terintegrasi

Aplikasi tiket konser digital: Aman, Cepat, dan Transparan.
Menghilangkan praktik calo dengan e-ticket QR Code unik yang hanya bisa dipakai satu kali.

## Tech Stack
- **Frontend:** React.js + Tailwind CSS
- **Backend:** Python (Flask)
- **Database:** MySQL
- **Auth:** JWT (JSON Web Token) dengan PyJWT + bcrypt
- **QR Code:** library `qrcode`

## Struktur Folder
```
tiketin/
├── backend/
│   ├── db.py                  # koneksi & helper query MySQL
│   ├── auth_utils.py          # generate & verifikasi JWT (decorator)
│   ├── routes/
│   │   ├── auth_routes.py         # register & login
│   │   ├── event_routes.py        # discovery, detail, buat event, dashboard
│   │   ├── transaction_routes.py  # payment / checkout + generate QR, dompet tiket
│   │   └── scanner_routes.py      # validasi QR check-in
│   ├── database.sql           # schema database
│   ├── app.py                 # entry point Flask
│   ├── requirements.txt
│   └── .env.example
└── frontend/
    ├── src/
    │   ├── pages/             # Discovery, EventDetail, Login, Register,
    │   │                       MyTickets, AdminDashboard, AdminScanner
    │   ├── components/        # Navbar, ProtectedRoute
    │   ├── context/AuthContext.js
    │   └── api/axios.js
    └── tailwind.config.js
```

## Cara Menjalankan

### 1. Setup Database
```bash
mysql -u root -p < backend/database.sql
```

### 2. Setup Backend (Python/Flask)
```bash
cd backend
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
# edit .env sesuai kredensial MySQL kamu
python app.py
```
Server berjalan di `http://localhost:5000`

### 3. Setup Frontend
```bash
cd frontend
npm install
npm start
```
Aplikasi berjalan di `http://localhost:3000`

## Alur Penggunaan (User Journey)
1. **Register** — Otentikasi data diri & aktivasi akun.
2. **Eksplorasi** — Pilih event & kategori kursi (Discovery).
3. **Bayar** — Checkout via payment gateway (simulasi multi-channel).
4. **E-Ticket** — QR Code unik dikirim secara instan ke dompet tiket digital.
5. **Check-in** — Admin/promotor scan QR di venue; tiket otomatis terkunci setelah dipakai (anti-fraud).

## Akun Admin Default (contoh seed)
Untuk membuat akun admin/promotor, registrasi lewat endpoint dengan `role: "admin"`, atau ubah langsung kolom `role` user di database menjadi `admin`.

## Catatan Pengembangan Lanjutan
- Payment gateway saat ini disimulasikan (status langsung `paid`). Untuk produksi, integrasikan dengan Midtrans/Xendit dan gunakan webhook untuk update status pembayaran.
- QR Code di-generate dengan `qrcode` di backend saat checkout, dan ditampilkan ulang di dompet tiket menggunakan QR image service.
