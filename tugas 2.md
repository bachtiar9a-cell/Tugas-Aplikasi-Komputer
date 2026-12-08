# Pengenalan dan Latihan Menggunakan EMT


Perangkat lunak komputasi membantu pelajar, mahasiswa, dan pengajar
menyelesaikan persoalan matematika yang rumit serta memvisualisasikan
konsep abstrak secara interaktif. Berdasarkan panduan
EMT00-FisrtSteps_2.pdf, pengenalan awal ke Euler Math Toolbox
disajikan dalam format notebook EMT (berekstensi .en) yang memuat
uraian teks, baris perintah (&gt;), keluaran hasil perhitungan (numerik,
simbolik, atau grafik), serta gambar pendukung. Melalui notebook
pengantar ini, pengguna dapat mempelajari cara kerja lingkungan
perintah, pengaturan tampilan, hingga pemanfaatan mesin komputasi
simbolik untuk berbagai keperluan pembelajaran dan perhitungan
matematika.


## Pengertian EMT



Euler Math Toolbox (disingkat EMT atau Euler) adalah sistem perangkat
lunak matematika terintegrasi yang memadukan kernel numerik Euler
dengan program komputer aljabar Maxima. Bagian kernel numerik,
antarmuka grafis (GUI), dan komunikasi dengan Maxima dikembangkan oleh
R. Grothmann, seorang profesor matematika di Universitas Eichstätt,
Jerman, dengan memanfaatkan berbagai algoritma numerik serta pustaka
open source. Sementara itu, Maxima adalah program open source yang
matang untuk komputasi simbolik (eksak) dan aritmetika bilangan bulat
tak terbatas yang dikelola oleh komunitas pengembang di internet.


Fitur yang Dimiliki EMT


Berdasarkan panduan EMT00-FisrtSteps_2.pdf, berikut adalah fitur-fitur
utama EMT:


Perpaduan Komputasi Numerik dan Simbolik: Menggabungkan kernel numerik
presisi ganda IEEE (~16 digit internal) dengan Maxima untuk
perhitungan simbolik dan eksak.


Antarmuka Notebook (.en) dan Pengelolaan Jendela: Menyimpan teks
komentar, baris perintah (&gt;), hasil keluaran, dan gambar dalam satu
berkas notebook, dilengkapi pintasan seperti F11 (tata letak/grafik),
Ctrl+G (sembunyikan/tampilkan jendela grafik), TAB (beralih antara
teks dan grafik), F5 atau klik kanan untuk mengedit komentar, serta
Shift+Ctrl+Enter untuk menyisipkan baris perintah baru.


Markup Komentar dan Penyisipan Gambar: Mendukung penulisan judul,
subjudul, ekspresi latex:, mathjax:, maxima:, tautan web/See:, serta
penyisipan gambar lokal (image:) dari folder images di lokasi berkas
notebook.


Baris Perintah Fleksibel &amp; Perintah Multibaris: Mendukung banyak
perintah dalam satu baris dengan koma (,) untuk mencetak hasil, titik
koma (;) untuk menyembunyikan hasil, % untuk merujuk hasil sebelumnya
dalam baris yang sama, komentar sebaris (//), serta perintah
multibaris yang disambung ... menggunakan Ctrl+Enter (dan digabung
dengan Ctrl+Backspace).


Konversi Satuan (SI &amp; Non-SI): Mendukung konversi satuan ke standar
internasional (SI) maupun antar-satuan menggunakan akhiran satuan
(seperti miles, km$, inch$, mm$) dan operator -&gt;.


Pengaturan Format Tampilan Angka: Menyediakan format dan operator
tampilan seperti longest, long, short, shortest, fraction, serta
defformat atau reset untuk mengembalikan format bawaan.


Manajemen Variabel &amp; Bantuan Terintegrasi: Menyediakan listvar
(termasuk pencarian pola seperti listvar m$) untuk melihat
variabel/satuan, remvalue untuk menghapus variabel, serta F1 atau klik
dua kali pada fungsi untuk membuka jendela panduan.


Bahasa Matriks dan Vektor: Mendukung pendefinisian vektor dan matriks
dengan tanda kurung siku [...] (koma memisahkan kolom/elemen sebaris,
titik koma memisahkan baris) serta rentang nilai dengan titik dua (:).


Bilangan Kompleks: Mendukung unit imajiner I (ditampilkan sebagai i)
serta fungsi re(x), im(x), complex(x), conj(x), arg(x), real(x), dan
deg(...).


Integrasi Maxima &amp; Tampilan LaTeX: Mendukung ekspresi simbolik diawali
&amp;, mode kompatibilitas Maxima diawali ::, mode sintaks asli Maxima
diawali :::, penyimpanan ekspresi simbolik dengan &amp;=, substitusi
dengan with, serta keluaran rumus berformat LaTeX dengan $&amp;
(memerlukan perangkat lunak LaTeX terpasang).


Dukungan Program Eksternal: Dapat dihubungkan dengan program lain
seperti LaTeX, Povray, Tiny C Compiler, dan Python untuk mempercepat
perhitungan atau meningkatkan kualitas tampilan dan grafik.


## Pengerjaan Soal Latihan



1. Latihan Menyisipkan Baris Perintah &amp; Melakukan Perhitungan Sendiri
(Hlm. 3)Berikut contoh baris perintah EMT untuk menghitung luas dan
keliling persegi panjang dengan panjang


$$p = 12,5$$

dan lebar


$$l = 8,4$$

, serta menguji operasi pangkat dan akar:


\>p=12.5; l=8.4; luas=p\*l, keliling=2\*(p+l)


    105
    41.8

\>2^(2^3), sqrt(144)+3\*4


    256
    24

2. Latihan Membuka Reference &amp; Menggunakan Fungsi Matematika EMT (Hlm.
4)


Berikut contoh baris perintah EMT untuk menguji fungsi trigonometri,
eksponen, logaritma, dan konversi satuan:


\>sin(30°), cos(60°), tan(deg(45))


    0.5
    0.5
    -1.36204487626

\>exp(1), log(E), log10(1000)


    2.71828182846
    1
    3

\>5miles, 10km -\> miles, 6inch -\> "cm"


    8046.72
    6.21371192237
    15.24cm

3. Latihan Soal Matematika dari Buku Teks di EMT (Hlm. 14)


Soal 1: Aljabar, Pemfaktoran, dan Penyelesaian Persamaan
KuadratSelesaikan dan sederhanakan bentuk aljabar berikut menggunakan
EMT dan Maxima:Faktorkan ekspresi


$$x^2 - 7x + 12$$

Sederhanakan bentuk rasional


$$\frac{x^2 - 4}{x - 2}$$

.Cari akar-akar persamaan kuadrat


$$x^2 - 5x + 6 = 0$$

secara simbolik dan periksa nilainya secara numerik.


\>&factor(x^2-7\*x+12)


    
                               (x - 4) (x - 3)
    

\>&solve(x^2-5\*x+6=0, x)


    
                                [x = 3, x = 2]
    

\>x1=2; x2=3; x1^2-5\*x1+6, x2^2-5\*x2+6


    0
    0

Soal 2: Turunan dan Integral Simbolik Fungsi PolinomialTentukan
turunan pertama dan integral tak tentu dari fungsi 


$$ f(x) = x^4 - 3x^2 + 2x$$

, lalu substitusikan nilai 


$$x = 2$$

ke hasil turunannya:  


\>f &= x^4-3\*x^2+2\*x


    
                                4      2
                               x  - 3 x  + 2 x
    

\>&diff(f, x)


    
                                   3
                                4 x  - 6 x + 2
    

\>&integrate(f, x)


    
                                  5
                                 x     3    2
                                 -- - x  + x
                                 5
    

## Kesimpulan

Euler Math Toolbox (EMT) merupakan lingkungan komputasi matematika
terpadu yang menggabungkan kecepatan perhitungan numerik berbasis
matriks dengan kekuatan komputasi simbolik Maxima dalam satu notebook
interaktif. Dengan dukungan pengaturan format angka, konversi satuan,
bilangan kompleks, komentar ber-markup, integrasi LaTeX, serta
keterhubungan dengan pustaka dan program pendukung seperti Python,
Tiny C Compiler, dan Povray, EMT sangat membantu dalam mempercepat
perhitungan sekaligus memperjelas pemahaman konsep matematika melalui
praktik langsung.


