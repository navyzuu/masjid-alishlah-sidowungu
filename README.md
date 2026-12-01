<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme-banner-dark.svg"><img src="docs/readme-banner-light.svg" width="100%" alt="masjid-alishlah-sidowungu: website for a local mosque"></picture></p>

Website profil dan informasi untuk masjid lingkungan: jadwal sholat yang diperbarui otomatis, agenda kajian, fasilitas, transparansi kas, dan alur donasi ZISWAF (zakat, infaq, sedekah, wakaf).

> **Status:** prototipe portofolio. Data kas, agenda, takmir, dan nomor WhatsApp masih **data contoh** (lihat `src/data/mockData.ts`), belum data resmi masjid.

## Fitur

- **Jadwal sholat otomatis** dari API [Aladhan](https://aladhan.com/prayer-times-api) untuk lokasi Sidowungu (`src/utils/prayerApi.ts`).
- **Agenda kajian rutin** dan **fasilitas** masjid.
- **Transparansi kas**: pemasukan dan pengeluaran dengan filter.
- **Donasi ZISWAF** lewat modal yang mengarah ke WhatsApp pengurus.
- **Kontrol ukuran font** untuk jamaah lansia (`SeniorFontControl`).
- Motif dan ornamen islami, animasi GSAP, dan elemen 3D ringan (Three.js).

## Teknologi

React, TypeScript, Vite, Tailwind CSS, GSAP, Three.js, lucide-react.

## Menjalankan

Butuh Node.js 18 atau lebih baru.

```bash
npm install
npm run dev        # pengembangan, http://localhost:5173
npm run build      # cek tipe (tsc -b) lalu build ke dist/
npm run preview    # coba hasil build
```

## Struktur

```
src/
  App.tsx            susunan halaman
  components/        Hero, About, Agenda, Facilities, PrayerTimes, Transparency, ZiswafModal, ...
  data/mockData.ts   data contoh (kas, agenda, takmir)
  utils/prayerApi.ts pengambilan jadwal sholat
```

## Sebelum dipakai sungguhan

- Ganti data di `src/data/mockData.ts` dengan data resmi dari pengurus.
- Ganti nomor WhatsApp contoh (`6281234567890`) di komponen Agenda, Facilities, LocationContact, dan ZiswafModal.
- Konfirmasi koordinat dan metode perhitungan jadwal sholat dengan takmir setempat.
