# Cara Build & Aktifkan Auto-Reply WhatsApp — Robot Iwan

Project ini sudah dilengkapi **`WhatsAppAutoReplyService`** (menggunakan `NotificationListenerService` resmi Android) sehingga **Robot Iwan** bisa membaca pesan WhatsApp masuk dari notifikasi dan membalasnya otomatis via `RemoteInput`.

## 1. Cara Build Menjadi `.apk`
1. Ekstrak `Robot Iwan_Android_Project.zip`.
2. Buka folder `Robot Iwan_Android` di **Android Studio**.
3. Tunggu proses *Gradle Sync* selesai.
4. Pilih menu **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Pasang file `app/build/outputs/apk/debug/app-debug.apk` ke HP Android kamu.

## 2. Cara Mengaktifkan Balas Chat WA Otomatis
1. Di HP Android, buka **Pengaturan > Aplikasi > Akses khusus aplikasi > Akses notifikasi** (nama menu bisa sedikit berbeda tiap merek HP).
2. Aktifkan izin **Robot Iwan WA Auto-Reply**.
3. Di dalam aplikasi Robot Iwan, nyalakan toggle **Auto-Reply WhatsApp** (jembatan JavaScript `AndroidAutoReply.setEnabled(true)` sudah siap dipanggil dari UI, serta mendukung pengaturan balasan AI Gemini jika kamu mengisi API Key).
4. Pastikan notifikasi WhatsApp aktif dan jangan buka ruang chat yang sama saat menguji (karena Android hanya menampilkan notifikasi yang bisa dibalas saat chat tidak sedang terbuka di layar).

## 3. Catatan Penting
- Mendukung **WhatsApp** (`com.whatsapp`) dan **WhatsApp Business** (`com.whatsapp.w4b`).
- Secara bawaan, pesan **grup** tidak dibalas otomatis dan ada jeda *cooldown* 5 detik per pengirim agar tidak terjadi spam/loop.
- Jika kamu mengisi API Key Gemini, balasan dibuat secara cerdas oleh Gemini; jika kosong atau offline, otomatis memakai balasan lokal Robot Iwan.
