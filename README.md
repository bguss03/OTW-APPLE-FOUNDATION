# OTW — Personal Schedule & Reminder App

![Platform](https://img.shields.io/badge/Platform-iOS%2017%2B-orange?style=flat-square&logo=apple)
![Swift](https://img.shields.io/badge/Swift-5-F05138?style=flat-square&logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/UI-SwiftUI-007AFF?style=flat-square)
![SwiftData](https://img.shields.io/badge/Database-SwiftData-34C759?style=flat-square)

**OTW** adalah aplikasi manajemen jadwal dan pengingat harian berbasis **iOS (SwiftUI & SwiftData)** yang dikembangkan dalam program **Apple Foundation**. Aplikasi ini dirancang untuk membantu pengguna mengatur **Event** dan **Reminders** dalam satu tempat dengan antarmuka yang bersih, responsif, serta ditemani oleh **maskot interaktif** yang bereaksi terhadap progres jadwal harian pengguna.

---

## Fitur Utama

### 1. Dashboard Harian (`HomeView`)
- **Infinite Date Strip (`DateStripView`)**: Pemilih tanggal horizontal dengan *view-aligned snapping* yang dapat digulir secara mulus, dilengkapi indikator titik (*dot*) untuk hari yang memiliki Event atau Reminder serta umpan balik haptik & suara tik.
- **Segmented Mode Switcher**: Berpindah cepat antara daftar **Event** dan **Reminders** pada tanggal terpilih, lengkap dengan penghitung jumlah agenda aktif atau tersisa.
- **Smart Reminder Sorting**: Pengingat diurutkan secara otomatis berdasarkan status penyelesaian, tingkat prioritas (`High`, `Medium`, `Low`), dan waktu tenggat (*due date*).

### 2. Maskot Interaktif & Adaptif (`LiveMascotView` & `PetTipOverlay`)
- **Animasi Vektor Berbasis Keyframe**: Maskot digambar menggunakan *path* vektor SVG (`SVGPathParser`) dengan animasi hidup (bernapas, berkedip, mengedipkan mata, menggerakkan telinga, melompat, dan bergetar).
- **Mood Adaptif (`PetMood`)**: Ekspresi dan pesan tips maskot berubah secara dinamis mengikuti kondisi agenda hari ini:
  - **Nervous**: Muncul ketika ada pengingat prioritas *High* yang melewati tenggat.
  - **Love**: Muncul ketika seluruh pengingat hari ini telah diselesaikan.
  - **Normal**: Menampilkan ringkasan agenda dan dorongan motivasi harian.
- **Aksesibilitas**: Mendukung pengaturan sistem `Reduce Motion` (`accessibilityReduceMotion`).

### 3. Kalender Bulanan (`CalendarView`)
- **Horizontal Month Pager**: Navigasi kalender bulanan hingga ±24 bulan dari bulan berjalan dengan pratinjau jadwal langsung pada tiap tanggal.
- **Jump to Today**: Ketuk judul bulan untuk kembali cepat ke tanggal hari ini.
- **Ringkasan Harian Terintegrasi**: Menampilkan gabungan daftar Event dan Reminder pada tanggal yang dipilih langsung di bawah grid kalender.

### 4. Editor Rencana & Konfirmasi Simpan (`PlanEditorView` & `SaveConfirmationView`)
- **Event**: Judul, kategori (`Organization`, `Work`, `Study`, `Personal`), 7 pilihan warna tag, waktu mulai & selesai, lokasi fisik atau URL rapat (dengan deteksi otomatis nama layanan seperti *Google Meet*, *Zoom*, dan *Microsoft Teams*), pengingat sebelum acara, aturan pengulangan, serta catatan.
- **Reminder**: Judul, kategori, tanggal & waktu tenggat, tingkat prioritas (`High`, `Medium`, `Low`), pengingat, aturan pengulangan, serta catatan.
- **Selebrasi Penyimpanan**: Transisi animasi *Saving → Saved* dengan lompatan maskot, efek ledakan konfeti (`ConfettiBurstView`), suara kustom (`save_sound.caf`), dan haptik sukses.

### 5. Halaman Detail (`EventDetailView` & `ReminderDetailView`)
- Mendukung transisi **Zoom Navigation** pada iOS 18+ (`navigationTransition(.zoom)`) dan gestur *edge back swipe*.
- Membuka tautan rapat secara langsung di Safari, menandai pengingat selesai/belum selesai, menyunting ulang jadwal, serta menghapus item dengan dialog konfirmasi.

### 6. Notifikasi Lokal Interaktif (`NotificationManager`)
- **Penjadwalan Fleksibel**: Mendukung berbagai waktu pengingat (`At time of event`, `5 min`, `15 min`, `30 min`, `1 hour`, `1 day before`) dan aturan pengulangan (`Never`, `Every day`, `Every weekday`, `Every week`, `Every month`).
- **Rich Notification**: Dilengkapi suara notifikasi kustom (`notification_sound.caf`) dan lampiran ilustrasi maskot (`notification_wink.png` & `notification_happy.png`).
- **Aksi Langsung dari Notifikasi**:
  - `Join` — Membuka tautan rapat langsung dari banner notifikasi Event.
  - `Mark as Done` — Menandai Reminder selesai tanpa membuka aplikasi.
  - `Snooze 10 min` — Menunda notifikasi selama 10 menit.
  - *Tap notification* — Membuka langsung halaman detail Event atau Reminder terkait.

---

## Teknologi yang Digunakan

| Komponen | Teknologi |
| :--- | :--- |
| **Bahasa Pemrograman** | Swift 5 |
| **UI Framework** | SwiftUI (iOS 17+, peningkatan transisi iOS 18+) |
| **Persistensi Data** | SwiftData (`Event`, `Reminder`) |
| **State Management** | Observation (`@Observable` pada `AppModel`) |
| **Notifikasi** | `UserNotifications` (`UNUserNotificationCenter`) |
| **Audio & Haptik** | `AVFoundation`, `AudioToolbox`, `UIKit` Feedback Generators |

---

## Struktur Proyek

```text
OTW---APPLE-FOUNDATION-/
├── otw code.xcodeproj/              # Konfigurasi proyek & skema Xcode
└── OTW/
    ├── App/
    │   ├── OTWApp.swift             # Entry point aplikasi, setup SwiftData & RootView
    │   └── AppModel.swift           # State navigasi (AppRoute) & aksi global (PlanActions)
    ├── Models/
    │   ├── Event.swift              # Model SwiftData Event & enum pendukung
    │   ├── Reminder.swift           # Model SwiftData Reminder & enum Priority
    │   └── PlanDrafts.swift         # Draft form & validasi untuk tambah/edit rencana
    ├── Pages/
    │   ├── Dashboard/               # HomeView, HomeHeaderView, DateStripView, PetTipOverlay
    │   ├── Calendar/                # CalendarView, MonthGridView, MonthLayout
    │   ├── AddEvent/                # PlanEditorView, PlanFormComponents, SaveConfirmationView
    │   └── Detail/                  # EventDetailView, ReminderDetailView, DetailComponents
    ├── Components/
    │   ├── Cards/                   # EventCardView, ReminderCardView
    │   ├── Common/                  # HeaderActionsView, SegmentedToggle, EmptyStateView
    │   └── Mascot/                  # LiveMascotView, PetMascotView, ConfettiBurstView
    ├── Services/
    │   ├── NotificationManager.swift # Penjadwalan, lampiran & aksi notifikasi lokal
    │   ├── SoundEffects.swift        # Pemutar efek suara aplikasi
    │   └── TickFeedback.swift        # Umpan balik haptik & suara tik gulir
    ├── Utilities/
    │   ├── Theme.swift              # Design tokens (warna, tipografi, radius, spasi, animasi)
    │   ├── SampleData.swift         # Seeder data contoh otomatis saat pertama kali dibuka
    │   ├── Interaction.swift        # ButtonStyle kustom & helper Zoom Transition
    │   ├── OTWFormat.swift          # Formatter tanggal & waktu
    │   └── BackSwipeEnabler.swift   # Dukungan gestur swipe-back kustom
    └── Assets/
        ├── Assets.xcassets/         # AppIcon, AccentColor, dan aset ilustrasi maskot
        ├── NotificationArt/         # Gambar lampiran notifikasi (PNG)
        └── Sound/                   # Aset audio (.caf) untuk notifikasi & simpan rencana
```

---

## Cara Menjalankan Proyek

### Prasyarat
- **macOS** dengan **Xcode** terbaru (mendukung iOS 17.0 SDK atau lebih baru).
- Simulator iPhone atau perangkat iOS fisik.

### Langkah Instalasi
1. **Clone repositori ini:**
   ```bash
   git clone https://github.com/bguss03/OTW---APPLE-FOUNDATION-.git
   cd OTW---APPLE-FOUNDATION-
   ```
2. **Buka proyek di Xcode:**
   ```bash
   open "otw code.xcodeproj"
   ```
3. Pilih skema **`MyApp`** (target **`OTW`**) dan tentukan simulator iPhone (disarankan iOS 18+ untuk menikmati *Zoom Transition*).
4. Tekan **`Cmd + R`** untuk membangun dan menjalankan aplikasi.

> **Catatan:**
> - Saat pertama kali dijalankan, `SampleData` akan mengisi beberapa contoh Event dan Reminder relatif terhadap hari ini agar aplikasi langsung dapat dicoba.
> - Pada build **`DEBUG`**, Anda dapat menekan lama (*long press*) ikon maskot di halaman utama untuk memicu notifikasi uji coba dalam 5 detik.

---

## Kontributor

Dikembangkan untuk **Apple Foundation Program** oleh:
- **Bagus**
- **Theo**
