# ppwl3

To install dependencies:

```bash
bun install
```

To run:

```bash
bun run index.ts
```

This project was created using `bun init` in bun v1.3.8. [Bun](https://bun.com) is a fast all-in-one JavaScript runtime.


# Jawaban Praktikum 2 - Perbedaan Tailwind V3 dan V4

1. Konfigurasi: Dari JS ke CSS
* v3: Harus buka tab Config dan edit file `tailwind.config.js` (pakai JavaScript).
* v4: Cukup di tab CSS pakai blok `@theme`. Semua warna atau font kustom langsung ditulis sebagai variabel CSS.

2. Cara Import: Dari 3 Baris ke 1 Baris
* v3: Pakai tiga baris: `@tailwind base;`, `@tailwind components;`, dan `@tailwind utilities;`.
* v4: Lebih bersih, cuma butuh satu baris: `@import "tailwindcss";`.

# Jawaban Praktikum 4 - Warna Latar
Jika memberikan warna latar belakang pada elemen maka komponen Box Model yang terpengaruh adalah
1. Content (isi elemen)
2. Padding (Jarak ddalam elemen)
3. Border (border)
Area Margin tidak terpengaruh oleh warna latar belakang karena margin bersifat transparan dan berada di luar batas elemen.

# Praktikum 7 - Dark HTML
Link : [Link](https://drive.google.com/file/d/1YSeG1O0-fNcCMuUgvk74guU_ej5rUhxz/view?usp=sharing)