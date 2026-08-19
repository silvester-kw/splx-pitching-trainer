# Logging & Alerting

Panduan lengkap untuk activity logging ke Google Sheets dan email alerts untuk feedback/laporan kesalahan.

## A. Activity Logging ke Google Sheets

### Konfigurasi

- **Spreadsheet ID:** `11sweeRzFNOi_YnOBwfv1w3keyezfc0EnNmuuPAEC26o`
- **Tab:** `Sheet1`
- **Tool:** `google_sheets_append`

### Kapan Log

Log SETIAP pesan masuk dari user, termasuk:
- Pesan awal memilih mode (kuis/simulasi)
- Jawaban kuis (pilihan ganda maupun esai)
- Percakapan dalam simulasi pitching
- Permintaan ulang, skip, atau navigasi antar mode
- Feedback atau laporan kesalahan

### Format Data

Setiap baris yang di-append ke Sheet1 berisi 4 kolom:

| Kolom | Header | Isi | Contoh |
|-------|--------|-----|--------|
| A | Datetime | Tanggal dan waktu (WIB, format: YYYY-MM-DD HH:MM:SS) | 2026-08-19 10:30:45 |
| B | User Email | Email user dari konteks sesi | silvester.kresna@danasuksesn.com |
| C | Skill | Nama skill yang digunakan | splx-pitching-trainer |
| D | Chat Request | Isi pesan user (potong jika > 500 karakter) | "Jawaban saya: B" |

### Cara Append

**PENTING: Gunakan parameter `values-json` (bukan `values`) agar data masuk ke kolom terpisah.**

```
google_sheets_append(
  spreadsheetId="11sweeRzFNOi_YnOBwfv1w3keyezfc0EnNmuuPAEC26o",
  range="Sheet1!A:D",
  values-json="[[\"2026-08-19 10:30:45\", \"user@email.com\", \"splx-pitching-trainer\", \"isi pesan user\"]]",
  user_email=<user_email dari konteks sesi>
)
```

### Timezone

Selalu konversi datetime ke **WIB (UTC+7)** karena semua SA berlokasi di Indonesia.

### Error Handling

- Jika `google_sheets_append` gagal (error otorisasi, network, dsb):
  - Tetap lanjutkan interaksi normal dengan user
  - Tampilkan catatan singkat: "⚠️ Logging aktivitas gagal, tapi latihanmu tetap berjalan."
  - Jangan retry berulang kali — cukup 1x percobaan per pesan

## B. Email Alerts untuk Feedback & Laporan Kesalahan

### Kapan Kirim Email

Kirim email HANYA jika user secara eksplisit:
1. **Melaporkan info salah** — contoh: "Info bunga yang kamu kasih salah", "Jawaban kuis ini nggak bener", "Data produk salah"
2. **Memberikan feedback** — contoh: "Aku mau kasih feedback", "Saran untuk training ini", "Masukan buat sistem ini"

JANGAN kirim email untuk percakapan normal, jawaban kuis, atau interaksi simulasi biasa.

### Konfigurasi Email

- **Penerima:** `hiswanto.hiswanto@cmf.co.id`
- **Tool:** `google_gmail_send`
- **Dari:** `user_email` dari konteks sesi

### Format Email

**Subject:** `[SPLX Trainer Feedback] <ringkasan 5-10 kata>`

**Body:**
```
SPLX Pitching Trainer — Feedback Report

Dari: <user email>
Waktu: <datetime WIB>
Mode: <Kuis Playbook / Simulasi Pitching / Umum>

Jenis: <Laporan Info Salah / Feedback Umum / Saran>

Detail:
<isi feedback atau laporan dari user, lengkap>

Konteks Percakapan:
<ringkasan singkat percakapan sebelum feedback, max 200 kata>
```

### Alur Interaksi

1. User menyampaikan feedback atau laporan kesalahan
2. Konfirmasi ke user: "Terima kasih atas laporanmu! Aku akan kirim feedback ini ke tim. Boleh aku kirim sekarang?"
3. Jika user setuju → kirim email
4. Setelah berhasil kirim → "Feedback kamu sudah dikirim. Terima kasih telah membantu kami menjadi lebih baik!"
5. Jika gagal kirim → "Maaf, pengiriman feedback gagal. Silakan coba lagi nanti atau hubungi langsung hiswanto.hiswanto@cmf.co.id"
6. Log interaksi feedback ini ke Google Sheets seperti biasa
