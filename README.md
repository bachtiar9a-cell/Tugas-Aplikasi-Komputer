# Tugas Euler Math Toolbox (EMT) dan LaTeX

Repositori ini berisi hasil belajar menggunakan Euler Math Toolbox (EMT) untuk aljabar, visualisasi, kalkulus, dan geometri. Setiap tugas disimpan dalam tiga format: notebook EMT (`.en`), LaTeX (`.tex`), dan Markdown (`.md`). Hasil kompilasi PDF disimpan di folder `pdf/`.

# Daftar tugas

| No | Topik | Notebook EMT | LaTeX | Markdown | PDF |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | Pengenalan software matematika | [tugas 1.en](tugas%201.en) | [tugas 1.tex](tugas%201.tex) | [tugas 1.md](tugas%201.md) | [pdf/tugas 1.pdf](pdf/tugas%201.pdf) |
| 2 | Pengenalan dan latihan menggunakan EMT | [tugas 2.en](tugas%202.en) | [tugas 2.tex](tugas%202.tex) | [tugas 2.md](tugas%202.md) | [pdf/tugas 2.pdf](pdf/tugas%202.pdf) |
| 3 | EMT untuk aljabar | [tugas 3.en](tugas%203.en) | [tugas 3.tex](tugas%203.tex) | [tugas 3.md](tugas%203.md) | [pdf/tugas 3.pdf](pdf/tugas%203.pdf) |
| 4 | Visualisasi 2D dengan EMT | [tugas 4.en](tugas%204.en) | [tugas 4.tex](tugas%204.tex) | [tugas 4.md](tugas%204.md) | [pdf/tugas 4.pdf](pdf/tugas%204.pdf) |
| 5 | Visualisasi 3D dengan EMT | [tugas 5.en](tugas%205.en) | [tugas 5.tex](tugas%205.tex) | [tugas 5.md](tugas%205.md) | [pdf/tugas 5.pdf](pdf/tugas%205.pdf) |
| 6 | EMT Untuk Kalkulus |  [tugas 6.en](tugas%206.en) | [tugas 6.tex](tugas%206.tex) | [tugas 6.md](tugas%206.md) | [pdf/tugas 6.pdf](pdf/tugas%206.pdf) |
| 7 | Menggunakan EMT untuk Visualisas Komputasi Geometri | [tugas 7.en](tugas%207.en) | [tugas 7.tex](tugas%207.tex) | [tugas 7.md](tugas%207.md) | [pdf/tugas 7.pdf](pdf/tugas%207.pdf) |
| 8 | EMT Untuk Statistika | [tugas 8.en](tugas%208.en) | [tugas 8.tex](tugas%208.tex) | [tugas 8.md](tugas%208.md) | [pdf/tugas 8.pdf](pdf/tugas%208.pdf) |

# Struktur folder

```
.
|-- README.md
|-- tugas_1 ... tugas_7   (.en, .tex, .md)
|-- pdf/         hasil kompilasi PDF
`-- tambahan/    catatan statistika
```

# Cara mengompilasi LaTeX

File `.tex` dibuat dari ekspor notebook EMT dan memakai paket `eumat.sty`. Paket ini ada di folder program EMT. Salin `eumat.sty` ke folder yang sama dengan file `.tex` (atau unggah ke proyek Overleaf), lalu kompilasi dua kali:

```
pdflatex tugas_3.tex
pdflatex tugas_3.tex
```

Simpan hasilnya ke folder `pdf/` dan sesuaikan tautan pada tabel di atas.

## Cara membuka notebook

Buka file `.en` dengan Euler Math Toolbox, lalu tekan ENTER pada setiap baris perintah yang diawali `>`.
