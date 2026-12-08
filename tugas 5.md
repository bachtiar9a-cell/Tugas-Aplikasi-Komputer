# tugas 5
## Menggambar Grafik Fungsi Dua Variabel dalam Bentuk Ekspresi

Langsung


Uraian materi (teori):


Dalam Kalkulus peubah banyak, grafik fungsi dua variabel


$$f : D \subseteq \mathbb{R}^2 \to \mathbb{R}$$

adalah permukaan


$$z = f(x,y)$$

di ruang


$$\mathbb{R}^3,$$

yaitu himpunan titik


$$\{(x,y,f(x,y)) : (x,y) \in D\}.$$

EMT memplot permukaan ini dengan proyeksi sentral dan algoritma
pengurutan bagian depan-belakang, dengan kisi bawaan n=40 persegi
panjang


$$(40 \times 40) $$

dan grid=10.


\>aspect(1.5); plot3d("x^2+sin(y)", r=pi):


![images/tugas%205-006.png](images/tugas%205-006.png)

\>plot3d("x^2+y^2"):


![images/tugas%205-007.png](images/tugas%205-007.png)

\>plot3d("x^2+y", distance=3, zoom=2, angle=0, height=0):


![images/tugas%205-008.png](images/tugas%205-008.png)

Ekspresi "x^2+sin(y)" pada r=pi menampilkan permukaan pelana/gelombang
kuadratik dengan nilai puncak sekitar 


$$10,87 (\approx \pi^2 + 1). $$

Pada "x^2+y^2", terlihat paraboloid eliptik terbuka ke atas dengan dua
sisi kisi berwarna berbeda untuk membedakan orientasi permukaan. 


## Menggambar Grafik Fungsi Dua Variabel yang Rumusnya Disimpan dalam

Variabel Ekspresi


Uraian materi (teori):


Menyimpan rumus fungsi dua variabel ke dalam variabel string atau
ekspresi simbolik memudahkan pemanggilan ulang pada beberapa tampilan,
pengaturan skala, atau pengolahan aljabar simbolik sebelum digambar.


\>expr &= "y^3-x^2";

\>plot3d(expr, r=1.2, \>hue, \>contour):


![images/tugas%205-010.png](images/tugas%205-010.png)

\>plot3d(expr, r=1.5, angle=35°, height=25°, \>spectral):


![images/tugas%205-011.png](images/tugas%205-011.png)

Variabel expr menyimpan permukaan pelana kubik


$$z = y^3 - x^2.$$

Dengan memanggil expr di plot3d(), kita dapat membandingkan tampilan
berarsir (&gt;hue) dengan garis kontur maupun pewarnaan spektral
(&gt;spectral) tanpa mengetik ulang rumus fungsinya.


## Menggambar Grafik Fungsi Dua Variabel yang Fungsinya Didefinisikan

sebagai Fungsi Numerik


Uraian materi (teori):


Untuk fungsi dua variabel yang memerlukan perhitungan numerik atau
parameter tambahan, fungsi dapat didefinisikan dengan function
nama(x,y) := ... dan nama fungsinya diberikan sebagai string ke
plot3d().


\>function f(r) := exp(-r/2)\*cos(r);

\>plot3d("f(x^2+y^2)", \>polar, scale=[1,1,0.4], r=2\*pi, frame=3, zoom=4):


![images/tugas%205-013.png](images/tugas%205-013.png)

\>function g(x,y,a) := exp(-(x^2+y^2)/a);

\>plot3d("g", -8, 8, -8, 8; 6, \>hue, zoom=3.5):


![images/tugas%205-014.png](images/tugas%205-014.png)

Fungsi radial


$$f(x^2+y^2) $$

pada modus kutub (&gt;polar) menghasilkan gelombang melingkar yang
meluruh eksponensial dari pusat ke arah luar dengan rasio tinggi yang
dikendalikan oleh scale=[1,1,0.4].


## Menggambar Grafik Fungsi Dua Variabel yang Fungsinya Didefinisikan

sebagai Fungsi Simbolik


Uraian materi (teori):


Fungsi simbolik didefinisikan menggunakan function f(x,y) &amp;= ...
sehingga terhubung dengan mesin simbolik Maxima—berguna untuk
menurunkannya secara parsial (diff), menyederhanakan ekspresi, atau
mengevaluasi turunan/normal permukaan.


\>function f(x,y) &= x^2\*exp(-x^2-y^2);

\>plot3d(f, r=2, n=80, \>hue, \>contour, zoom=3.5):


![images/tugas%205-016.png](images/tugas%205-016.png)

\>function dfx(x,y) &= diff(f(x,y), x);

\>plot3d(dfx, r=2, n=80, \>spectral, zoom=3.5):


![images/tugas%205-017.png](images/tugas%205-017.png)

Grafik f memperlihatkan puncak simetris di sekitar titik asal yang
meluruh menuju 0 saat menjauh, sedangkan dfx memperlihatkan gradien
perubahan ketinggian sepanjang sumbu-(x) dengan lembah negatif dan
bukit positif di kiri-kanan sumbu-(y).


## Menggambar Data x, y, z pada Ruang Tiga Dimensi (3D)



Uraian materi (teori):


Selain ekspresi atau nama fungsi, plot3d(x,y,z, ...) menerima matriks
koordinat x, y, dan z yang menyatakan citra kisi persegi panjang 


$$(t,s) $$

di ruang 


$$\mathbb{R}^3, $$

sehingga kita dapat memplot permukaan parametrik, lembar fungsi yang
dibalik sumbunya, atau data hasil pengukuran. 


\>t = -1:0.1:1; s = (-1:0.1:1)';

\>plot3d(t, s, t\*s, grid=10):


![images/tugas%205-020.png](images/tugas%205-020.png)

\>plot3d(t\*s, t, s, angle=180°, grid=10):


![images/tugas%205-021.png](images/tugas%205-021.png)

\>t = linspace(0, 2\*pi, 180); s = linspace(-pi/2, pi/2, 90)';

\>x = cos(s)\*cos(t); y = cos(s)\*sin(t); z = sin(s);

\>plot3d(x, y, z, \>hue, color=blue, <frame, grid=[10,20], scale=1.4, height=50°):


![images/tugas%205-022.png](images/tugas%205-022.png)

Pasangan t, s, t*s membentuk permukaan pelana hiperbolik 


$$z = xy, $$

sedangkan menukar urutan argumen menjadi t*s, t, s memandang relasi
yang sama sebagai 


$$x = yz $$

dari sudut pandang berbeda. Matriks x, y, z dari t dan s membentuk
bola satuan berarsir biru dengan jaring meridian dan paralel.   


## Membuat Gambar Grafik Tiga Dimensi (3D) yang Bersifat Interaktif

dan Animasi Grafik 3D


Uraian materi (teori):


Interaksi langsung diaktifkan dengan parameter &gt;user (tombol panah
memutar sudut pandang, +/- memperbesar/memperkecil, a mengaktifkan
anaglif, 1 mengubah arah cahaya, Spasi me-reset, dan Enter
mengakhiri). Untuk animasi, EMT menyediakan rotate("nama_fungsi") yang
menyusun bingkai menggunakan addpage() lalu menganimasikannya.   


\>plot3d("exp(-x^2+y^2)", \>user, title="Putar dengan tombol panah (Enter untuk selesai)"):


![images/tugas%205-025.png](images/tugas%205-025.png)

\>function testplot () := plot3d("x^2+y^3");

\>rotate("testplot"); testplot():


![images/tugas%205-026.png](images/tugas%205-026.png)

Mode &gt;user memungkinkan pemeriksaan detail bentuk permukaan
eksponensial 


$$e^{-x^2+y^2} $$

secara interaktif langsung di jendela grafik. Pemanggilan
rotate("testplot") membuat serangkaian tampilan berputar dari
permukaan 


$$z = x^2 + y^3 $$

dan memutarnya sebagai animasi.   


## Menggambar Fungsi Parametrik Tiga Dimensi (3D)



Uraian materi (teori):


Dalam Kalkulus vektor, kurva ruang parametrik dinyatakan sebagai 


$$\mathbf{r}(t) = (x(t), y(t), z(t)) $$

dan permukaan parametrik sebagai 


$$\boldsymbol{\gamma}(t,s) = (x(t,s), y(t,s), z(t,s)). $$

Kurva ruang diplot dengan &gt;wire (dan opsional linewidth, wirecolor),
sedangkan permukaan parametrik diplot dengan tiga matriks koordinat. 


\>t = linspace(0, 8\*pi, 500);

\>plot3d(sin(t), cos(t), t/10, \>wire, zoom=3):


![images/tugas%205-031.png](images/tugas%205-031.png)

\>t = linspace(0, 4\*pi, 1000);

\>plot3d(cos(t), sin(t), t/(2\*pi), \>wire, linewidth=3, wirecolor=blue):


![images/tugas%205-032.png](images/tugas%205-032.png)

\>t = linspace(0, 2\*pi, 320); s = linspace(-pi/2, pi/2, 160)';

\>d = 1 + 0.2\*(cos(4\*t) + cos(8\*s));

\>plot3d(cos(t)\*cos(s)\*d, sin(t)\*cos(s)\*d, sin(s)\*d, hue=1, light=[1,0,1], frame=0, zoom=5):


![images/tugas%205-033.png](images/tugas%205-033.png)

Dua perintah pertama menggambarkan kurva heliks (spiral ruang)
melingkari silinder radius 1 sambil menaik sepanjang sumbu-(z).
Perintah ketiga menghasilkan bola terdistorsi bergelombang (d) yang
berarsir halus tanpa bingkai (frame=0).   


## Menggambar Fungsi Implisit Tiga Dimensi (3D)



Uraian materi (teori):


Permukaan implisit di 


$$\mathbb{R}^3 $$

didefinisikan sebagai himpunan nol 


$$f(x,y,z) = 0. $$

EMT memvisualisasikannya melalui irisan bidang sejajar bidang
koordinat: implicit=1 (sejajar bidang y-z), implicit=2 (sejajar bidang
x-z), dan implicit=4 (sejajar bidang x-y), atau penjumlahan
nilai-nilai tersebut (misalnya implicit=3 atau &gt;implicit).  


\>plot3d("x^2+y^3+z\*y-1", r=5, implicit=3):


![images/tugas%205-036.png](images/tugas%205-036.png)

\>plot3d("x^2+y^2+4\*x\*z+z^3", \>implicit, r=2, zoom=2.5):


![images/tugas%205-037.png](images/tugas%205-037.png)

Himpunan solusi 


$$x^2 + y^3 + zy - 1 = 0 $$

terlihat melalui irisan-irisan penampang yang memperlihatkan
kelengkungan permukaan implisitnya di dalam kubus 


$$[-5,5]^3.   $$## Menggambar Titik pada Ruang Tiga Dimensi (3D)



Uraian materi (teori):


Awan titik atau himpunan titik diskret di 


$$\mathbb{R}^3 $$

digambar menggunakan plot3d(vx, vy, vz, points=true, style="...")
dengan tiga vektor koordinat berpanjang sama.  


\>plot3d("x^2+y^3+z\*y-1", r=5, implicit=3):


![images/tugas%205-041.png](images/tugas%205-041.png)

\>plot3d("x^2+y^2+4\*x\*z+z^3", \>implicit, r=2, zoom=2.5):


![images/tugas%205-042.png](images/tugas%205-042.png)

Himpunan solusi 


$$x^2 + y^3 + zy - 1 = 0 $$

terlihat melalui irisan-irisan penampang yang memperlihatkan
kelengkungan permukaan implisitnya di dalam kubus 


$$[-5,5]^3.   $$## Menggambar Titik pada Ruang Tiga Dimensi (3D)



Uraian materi (teori):


Awan titik atau himpunan titik diskret di 


$$\mathbb{R}^3 $$

digambar menggunakan plot3d(vx, vy, vz, points=true, style="...")
dengan tiga vektor koordinat berpanjang sama.  


\>n = 500;

\>plot3d(normal(1,n), normal(1,n), normal(1,n), points=true, style="."):


![images/tugas%205-046.png](images/tugas%205-046.png)

Sebanyak 500 titik acak berdistribusi normal standar pada
masing-masing sumbu 


$$x, y, dan z $$

membentuk awan titik tiga dimensi yang paling rapat di sekitar titik
asal 


$$(0,0,0) $$

dan makin menyebar ke arah luar.   


## Mengatur Tampilan, Warna dan Sudut Pandang Gambar Permukaan Tiga

Dimensi (3D) 


Uraian materi (teori): Tampilan permukaan 3D dikendalikan melalui
sudut pandang (view() mengembalikan [distance, zoom, angle, height],
dengan angle terhadap sumbu-(y) negatif dan height sudut elevasi dalam
radian atau derajat), pusat pandang (center), penskalaan (scale,
fscale, &gt;zscale), pencahayaan (light, amb), transparansi
(&gt;transparent), dan skema warna (&gt;hue, &gt;spectral, spectral=1:9,
color=..., wirecolor=...).   


\>view


    [5,  2.6,  2,  0.4]

\>plot3d("x^4+y^2", a=0, b=1, c=-1, d=1, angle=-20°, height=20°, center=[0.4,0,0], zoom=5):


![images/tugas%205-049.png](images/tugas%205-049.png)

\>plot3d("x^2/(x^2+y^2+1)", color=0, \>hue, grid=10):


![images/tugas%205-050.png](images/tugas%205-050.png)

\>plot3d("x^2+y^2", \>transparent, grid=10, wirecolor=red):


![images/tugas%205-051.png](images/tugas%205-051.png)

Pengaturan angle, height, dan center menggeser serta memutar arah
kamera menuju bagian permukaan yang diamati. Parameter color=0
menghasilkan efek warna pelangi khusus, sedangkan &gt;transparent dengan
wirecolor=red membuat kisi merah terlihat menembus permukaan.   


## Menampilkan Kontur dan Bidang Kontur Permukaan Tiga Dimensi (3D)



Uraian materi (teori):


Kurva ketinggian (level curve) menyatakan himpunan titik $(x,y)$ yang
memenuhi 


$$f(x,y) = c $$

atau pita ketinggian 


$$(a \le f(x,y) \le b). $$

Di EMT, garis kontur diaktifkan dengan &gt;contour dan level=... (seperti
"auto", "thin", vektor nilai, atau matriks batas interval), sedangkan
bidang kontur di bawah permukaan ditampilkan dengan &gt;cp, cpcolor=...,
dan cpdelta=....   


\>plot3d("exp(-x^2-y^2)", r=2, n=100, level="thin", \>contour, \>spectral, fscale=1, scale=1.1, angle=45°, height=20°):


![images/tugas%205-054.png](images/tugas%205-054.png)

\>plot3d("x^2+y^4", \>cp, cpcolor=green, cpdelta=0.2):


![images/tugas%205-055.png](images/tugas%205-055.png)

\>figure(2,2); expr="y^3-x^2";

\>figure(1); plot3d(expr, <frame, \>cp, cpcolor=spectral);

\>figure(2); plot3d(expr, <frame, \>spectral, grid=10, cp=2);

\>figure(3); plot3d(expr, <frame, \>contour, color=gray, nc=5, cp=3, cpcolor=greenred);

\>figure(0):


![images/tugas%205-056.png](images/tugas%205-056.png)

Garis kontur menunjukkan kurva ketinggian konstan pada permukaan,
sementara bidang kontur (&gt;cp) memproyeksikan pola kontur ke bidang di
bawah grafik sehingga memudahkan membaca bentuk puncak, pelana, maupun
lembah.   


## Menggambar Grafik Tiga Dimensi dalam Modus Anaglif



Uraian materi (teori):


Modus anaglif (&gt;anaglyph) merender dua sudut pandang stereo dalam
saluran merah dan sian sehingga kedalaman ruang 3D dapat diamati
menggunakan kacamata merah/sian.  


\>X = cumsum(normal(3,100));

\>plot3d(X[1], X[2], X[3], \>anaglyph, \>wire):


![images/tugas%205-057.png](images/tugas%205-057.png)

\>plot3d("x^2+y^3", \>anaglyph, \>contour, angle=30°):


![images/tugas%205-058.png](images/tugas%205-058.png)

\>u = linspace(-1,1,10); v = linspace(0,2\*pi,50)';

\>X = (3+u\*cos(v/2))\*cos(v); Y = (3+u\*cos(v/2))\*sin(v); Z = u\*sin(v/2);

\>plot3d(X, Y, Z, \>anaglyph, <frame, \>wire, scale=2.3):


![images/tugas%205-059.png](images/tugas%205-059.png)

Perintah pertama membuat jalan acak 3D (X) dalam modus anaglif,
perintah kedua menampilkan permukaan kubik berkontur dalam anaglif,
dan perintah ketiga memvisualisasikan pita Möbius 3D dengan efek
kedalaman stereo. 


## Menggambar Diagram Batang Tiga DimensiUraian materi (teori):



Diagram batang atau kolom 3D digunakan untuk menyajikan nilai matriks
atau frekuensi multivariat di ruang 3D menggunakan plot3d(xa, ya, z,
bar=true) atau columnsplot3d(...).   


\>x = -1:0.1:1; y = x'; z = x^2+y^2;

\>xa = (x|1.1)-0.05; ya = (y\_1.1)-0.05;

\>plot3d(xa, ya, z, bar=true):


![images/tugas%205-060.png](images/tugas%205-060.png)

\>Z = intrandom(5,100,6); v = zeros(5,6);

\>loop 1 to 5; v[#] = getmultiplicities(1:6, Z[#]); end;

\>columnsplot3d(v', scols=1:6, ccols=[1:5]):


![images/tugas%205-061.png](images/tugas%205-061.png)

Pada bar=true, setiap sel matriks z digambarkan sebagai balok tegak
setinggi nilai fungsinya pada interval batas xa dan ya, sedangkan
columnsplot3d menampilkan kolom frekuensi kategori (1..6) untuk tiap
baris (1..5) dengan warna yang terbedakan.   


## Menggambar Permukaan Benda Putar



Uraian materi (teori):


Dalam Kalkulus, permukaan benda putar diperoleh dengan memutar suatu
kurva di bidang terhadap sumbu tertentu. Di EMT, pemutaran dapat
dilakukan langsung dengan rotate=true (1 untuk sumbu-x, 2 untuk
sumbu-z) pada fungsi satu peubah, atau melalui koordinat
parametrik/implisit 3D.  


\>plot3d("x^2+1", a=-1, b=1, rotate=true, grid=5):


![images/tugas%205-062.png](images/tugas%205-062.png)

\>ekspresi &= (x^2+y^2-1)^3 - x^2\*y^3;

\>function fr(r,a) &= ekspresi with [x=r\*cos(a), y=r\*sin(a)] | trigreduce;

\>function map f(a) := bisect("fr", 0, 2; a);

\>t = linspace(-pi/2, pi/2, 100); r = f(t); s = linspace(pi, 2\*pi, 100)';

\>plot3d(r\*cos(t)\*sin(s), r\*cos(t)\*cos(s), r\*sin(t), \>hue, <frame, color=red, zoom=4, amb=0, grid=12, height=50°):


![images/tugas%205-063.png](images/tugas%205-063.png)

Memutar parabola


$$y = x^2 + 1$$

pada [-1,1] menghasilkan permukaan putar simetris, sedangkan pemutaran
kurva jantung


$$(x^2+y^2-1)^3 - x^2y^3 = 0$$

menghasilkan permukaan tiga dimensi berbentuk hati.


