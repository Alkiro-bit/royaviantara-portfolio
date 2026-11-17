# Project Rules

## Project

Portfolio personal berbasis Vue.js. Audiens utama: client atau siapa pun yang ingin mengenal pemilik portfolio. Tujuan: menyajikan portfolio dengan kemiripan tinggi terhadap desain Figma yang diberikan.

## Technology

- Gunakan Vue.js dalam project yang sudah ada.
- Pertahankan Vite, dependency, dan struktur project kecuali kebutuhan implementasi mengharuskan perubahan.
- Gunakan solusi native CSS/HTML terlebih dahulu sebelum menambah dependency.
- Hindari abstraksi, komponen, konfigurasi, atau dependency yang belum diperlukan.

## Design Source

- Figma menjadi sumber kebenaran visual utama.
- File Figma acuan: https://www.figma.com/design/vMEOxVT3iL5lHxsWQpQjnV/Untitled?node-id=1046-296
- Implementasi dilakukan page-per-page berdasarkan link/node Figma yang dikirim pengguna.
- Jangan mengganti layout, copy, warna, typography, imagery, atau interaction tanpa kebutuhan teknis atau instruksi pengguna.
- Jika detail Figma ambigu, pilih solusi paling sederhana yang mempertahankan hasil visual; minta klarifikasi jika pilihan memengaruhi behavior atau scope.

## Responsive Behavior

- Desktop menjadi prioritas utama.
- Website wajib responsive untuk tablet dan mobile.
- Pertahankan hierarchy, readability, navigation, dan accessibility pada viewport kecil.
- Gunakan CSS media queries dan layout fluid sebelum JavaScript untuk responsive behavior.
- Jangan menganggap ukuran desktop dapat diperkecil tanpa penyesuaian layout.

## Design Tokens

- Gunakan token dari [src/styles/tokens.css](src/styles/tokens.css) untuk warna, typography, letter spacing, spacing, dan radius.
- Jangan menambah nilai hardcoded berulang jika token yang sesuai sudah tersedia.
- Font utama: Inter.
- Letter spacing Figma untuk Inter: `-10%`.
- Tambahkan token baru hanya jika nilai tersebut benar-benar berasal dari desain atau kebutuhan implementasi yang jelas.

## Assets

- Foto dan background: simpan di `src/assets/images/` dengan format WebP quality 85%.
- Ikon dan logo: simpan di `src/assets/icons/` dengan format SVG.
- Reuse asset hasil export Figma sebelum membuat atau mengambil asset baru.
- Gunakan nama file yang stabil, deskriptif, dan collision-free.
- Jangan commit secrets, credential, atau asset yang tidak diperlukan.

## Component Rules

- Pecah UI berdasarkan kebutuhan reuse nyata, bukan demi membuat banyak file.
- Komponen tetap kecil, fokus, dan mudah dipetakan ke layer/section Figma.
- Props dan event harus memiliki nama yang jelas.
- Pertahankan semantic HTML.
- Jangan membuat design system baru di luar kebutuhan portfolio.

## Accessibility

- Gunakan semantic HTML dan heading hierarchy yang benar.
- Semua gambar bermakna memiliki `alt`; gambar dekoratif menggunakan `alt=""`.
- Kontrol interaktif harus keyboard-accessible dan memiliki focus state yang terlihat.
- Jangan menyampaikan informasi hanya melalui warna.
- Pastikan contrast, target interaksi, reduced motion, dan responsive text tetap layak.

## Workflow

1. Pengguna mengirim link page atau node Figma.
2. Inspect struktur, visual properties, typography, assets, dan behavior node tersebut.
3. Reuse token dan asset yang sudah ada.
4. Implementasikan page atau component terkait di Vue.
5. Validasi desktop terlebih dahulu, lalu viewport tablet/mobile.
6. Jalankan build atau test yang relevan.
7. Laporkan file yang berubah, validasi yang dijalankan, dan gap Figma yang belum dapat dipastikan.

## Validation

- Perubahan Vue/CSS wajib melewati `npm run build` minimal.
- Perubahan behavior wajib memiliki focused test atau self-check jika test runner belum tersedia.
- Perubahan dokumentasi saja tidak memerlukan build.
- Jangan memperbaiki issue lama yang tidak terkait.
- Bersihkan file temporary setelah export, conversion, atau inspection selesai.

## Scope Boundaries

- Deployment target: belum ditentukan.
- Backend, CMS, authentication, analytics, dan data persistence: di luar scope kecuali diminta.
- Jangan mengarang testimonial, client, metric, case study, atau klaim profesional.
- Jika kebutuhan baru bertentangan dengan aturan ini, instruksi pengguna terbaru menjadi prioritas.
