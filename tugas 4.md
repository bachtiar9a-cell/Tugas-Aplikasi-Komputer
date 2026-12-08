# Visualisasi 2D dengan EMT
## Menggambar Grafik Fungsi Satu Variabel dalam Bentuk Ekspresi

Langsung


Teori singkat: Grafik fungsi


$$y = f(x)$$

atas domain


$$[a,b]$$

adalah himpunan titik


latex:(x, f(x))


di bidang Kartesius. Secara bawaan, plot2d() menggunakan rentang


$$x \in [-2, 2]$$

dan menyesuaikan rentang


$$y$$

secara otomatis atau adaptif.


\>plot2d("x^2"):


![images/tugas%204-005.png](images/tugas%204-005.png)

\>plot2d("x^3-x", -1, 2):


![images/tugas%204-006.png](images/tugas%204-006.png)

\>plot2d("sin(x)", -2\*pi, 2\*pi):


![images/tugas%204-007.png](images/tugas%204-007.png)

\>plot2d("x^x", r=1.2, cx=1, cy=1):


![images/tugas%204-008.png](images/tugas%204-008.png)

Grafik 


$$y = x^2 $$

menampilkan parabola terbuka ke atas dengan puncak di 


$$(0,0). $$

Membatasi domain ke 


$$[-1, 2] $$

memfokuskan kurva kubik 


$$y = x^3 - x $$

pada titik-titik potong sumbu-(x) di 


$${-1, 0, 1}, $$

sedangkan pada x^x EMT otomatis menangkap ketidakterdefinisan untuk 


$$x \le 0 $$

dan mulai menggambar saat fungsi terdefinisi.   


## Menggambar Grafik Fungsi Satu Variabel yang Rumusnya Disimpan dalam

Variabel Ekspresi


Teori singkat: Rumus fungsi dapat disimpan ke dalam variabel (string
atau ekspresi simbolik melalui &amp;=) sehingga mudah digunakan berulang
kali pada beberapa plot atau operasi turunan/integral.  


\>a := 5.6; expr &= exp(-a\*x^2)/a;

\>plot2d(expr, -2, 2):


![images/tugas%204-015.png](images/tugas%204-015.png)

\>plot2d(expr, r=1, thickness=2):


![images/tugas%204-016.png](images/tugas%204-016.png)

Variabel expr menyimpan fungsi Gaussian terukur


$$e^{-5.6x^2}/5.6$$

yang simetris terhadap sumbu-(y) dengan puncak maksimum di


$$x = 0.$$

Penggunaan r=1 memusatkan tampilan di


$$(0,0)$$

dengan radius 1, sedangkan thickness=2 mempertebal garis kurva.   


## Menggambar Grafik Fungsi Satu Variabel yang Fungsinya Didefinisikan

sebagai Fungsi Numerik


Teori singkat: Fungsi bernilai riil didefinisikan dengan function
nama(x) := ... (atau dengan parameter tambahan function f(x,a) :=
...), lalu dipanggil di plot2d() menggunakan nama fungsinya dalam
tanda kutip seperti "f".


\>function f(x) := x^3 - x;

\>plot2d("f", r=1):


![images/tugas%204-020.png](images/tugas%204-020.png)

\>function g(x,a) := 1/a\*exp(-x^2/a);

\>plot2d("g", -10, 10; 5, title="a=5"):


![images/tugas%204-021.png](images/tugas%204-021.png)

Fungsi numerik f(x) menghasilkan kurva kubik yang sama seperti
ekspresi langsungnya, sementara parameter tambahan a=5 pada g(x,a)
diteruskan melalui titik koma (;5) untuk mengatur lebar dan tinggi
puncak kurva lonceng.


## Menggambar Grafik Fungsi Satu Variabel yang Fungsinya Didefinisikan

sebagai Fungsi Simbolik


Teori singkat: Fungsi simbolik didefinisikan menggunakan function f(x)
&amp;= ... sehingga terhubung dengan mesin simbolik Maxima (dapat
diturunkan dengan &amp;diff(...), diintegralkan, dan dipanggil baik dengan
nama f maupun "f").


\>function f(x) &= diff(x^x, x);

\>plot2d(f, 0, 2):


![images/tugas%204-022.png](images/tugas%204-022.png)

\>plot2d(&diff(f(x), x), -2, 2):


![images/tugas%204-023.png](images/tugas%204-023.png)

Maxima menurunkan 


$$x^x $$

menjadi 


$$x^x(\ln(x)+1), $$

lalu plot2d(f, 0, 2) menampilkan kurva turunannya untuk 


$$x > 0. $$

Menambahkan &amp;diff(f(x), x) menunjukkan kelengkungan turunan keduanya
di sekitar titik belok.   


## Menggambar Beberapa Kurva Sekaligus



Teori singkat: Untuk menggambar banyak kurva sekaligus, kita dapat
menggunakan vektor ekspresi string ["ekspresi1", "ekspresi2"], matriks
nilai $y$ terhadap $x$, atau perulangan (for) dengan parameter &gt;add


\>plot2d(["sin(x)", "cos(x)"], 0, 2\*pi, color=4:5):


![images/tugas%204-027.png](images/tugas%204-027.png)

\>x = linspace(0, 200, 1); y = x^(1:1);

\>plot2d(x, y, color=1:1):


![images/tugas%204-028.png](images/tugas%204-028.png)

Memasukkan vektor fungsi ["sin(x)", "cos(x)"] memplot kedua fungsi
gelombang dalam satu panggilan dengan warna berbeda. Pada contoh
kedua, matriks y = x^(1:1) menampilkan kurva pangkat


$$x^1$$

pada


$$[0,1]$$

yang semuanya bertemu di


$$(0,0)$$

dan


$$(1,1).$$## Menggambar Beberapa Kurva dalam Satu Bidang Koordinat



Teori singkat: Selain lewat vektor fungsi, beberapa kurva dapat
digabungkan ke bidang koordinat yang sama menggunakan beberapa
pemanggilan plot2d() dengan opsi &gt;add pada pemanggilan kedua dan
seterusnya.


\>plot2d("cos(x)", r=2, grid=6)

\>plot2d("x", style=".", \>add):


![images/tugas%204-033.png](images/tugas%204-033.png)

\>x0 = solve("cos(x)-x", 1);

\>plot2d(x0, x0, \>points, \>add, color=red):


![images/tugas%204-034.png](images/tugas%204-034.png)

Kurva 


$$y = \cos(x) $$

dan garis 


$$y = x $$

digambar pada rentang yang seragam karena opsi &gt;add mempertahankan
skala sumbu plot pertama. Titik potong numeriknya muncul di 


$$x_0 \approx 0,739085, $$

yang secara geometris merupakan titik temu kedua kurva di kuadran I.


## Menuliskan Label Sumbu Koordinat, Label Kurva, dan Keterangan Kurva

(Legend)Teori singkat: Judul grafik diatur dengan title="..." atau
title(...), label sumbu-(x) dan sumbu-(y) dengan xl="...", yl="..."
(atau xlabel(...), ylabel(...)), anotasi titik dengan label("...", x,
y, pos="..."), serta legenda dengan labelbox(...) atau textbox(...). 


\>plot2d("x^3-x", -1, 2, title="Grafik y = x^3 - x", xl="x", yl="y");

\>label("Titik potong (1,0)", 1, 0, pos="lc"):


![images/tugas%204-038.png](images/tugas%204-038.png)

\>plot2d(&x^2\*exp(-x^2), -3, 3, -1, 1);

\>plot2d(&diff(x^2\*exp(-x^2), x), \>add, color=blue, style="--");

\>labelbox(["f(x)", "f'(x)"], ["-", "--"], [black, blue]):


![images/tugas%204-039.png](images/tugas%204-039.png)

Judul, label sumbu, dan teks label() membantu membaca posisi titik
penting langsung pada koordinat plot, sedangkan labelbox() menampilkan
kotak legenda di sudut kanan atas untuk membedakan fungsi asli dan
turunannya.    


## Mengatur Ukuran Gambar, Format (Style), dan Warna Kurva



Teori singkat: Proporsi bidang plot diatur dengan aspect(rasio) atau
&gt;square, ukuran sisipan/jendela dengan window(...) atau figure(...),
gaya garis dengan style ("-", "--", "-.", "."), ketebalan dengan
thickness, dan warna dengan nama warna, indeks 0..15, atau rgb(r,g,b).


\>aspect(1.5);

\>plot2d("exp(-x^2)", r=2, color=red, thickness=3, style="--"):


![images/tugas%204-040.png](images/tugas%204-040.png)

\>aspect();


Mengubah aspect(1.5) memperlebar rasio lebar terhadap tinggi grafik,
sementara color=red, thickness=3, dan style="--" menghasilkan garis
putus-putus merah tebal. Mengembalikan aspect() (atau reset()) menjaga
agar plot berikutnya tidak ikut melebar.    


## Menggambar Sekumpulan Kurva dengan satu Perintah plot2d



Teori singkat: Satu perintah plot2d() dapat memplot sekumpulan kurva
sekaligus bila diberikan matriks $y$ berbaris banyak, vektor parameter
kolom (n = (1:10)'), atau daftar ekspresi hasil Maxima yang dikonversi
lewat mxm2str(...).   


\>n = (1:10)';

\>plot2d("x^n", 0, 1, color=1:10):


![images/tugas%204-041.png](images/tugas%204-041.png)

\>x = -10:0.01:10; a = (1:10)';

\>function g(x,a) := 1/a\*exp(-x^2/a);

\>plot2d(x, g(x,a), color=getspectral(a/10)):


![images/tugas%204-042.png](images/tugas%204-042.png)

Vektor kolom n = (1:10)' membuat 


$$x^n $$

menghasilkan 10 baris fungsi sekaligus dalam satu pemanggilan
plot2d(), dan getspectral(a/10) memberi gradasi warna spektral yang
rapi pada tiap anggota keluarga fungsi.  ** Membuat Gambar Kurva yang
Bersifat InteraktifTeori singkat: EMT menyediakan interaksi langsung
melalui opsi &gt;user (zoom dengan +/-, geser dengan tombol panah, pilih
area dengan mouse, reset dengan Spasi, keluar dengan Enter),
dragpoints(...) untuk menyeret titik interpolasi, serta
dragvalues(...) untuk mengubah parameter secara real-time dengan
penggeser.


\>plot2d("exp(x)\*sin(x)", \>user, title="+/- atau panah (Enter untuk keluar)"):


![images/tugas%204-044.png](images/tugas%204-044.png)

\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2\*pi\*b\*x)", 0, 2\*pi; a, b);

\>dragvalues("plotf", ["a", "b"], [-1, 2], [[-2, 2]; [1, 10]], heading="Geser nilai:"):


![images/tugas%204-045.png](images/tugas%204-045.png)

Opsi &gt;user memungkinkan eksplorasi lokal kurva osilasi eksponensial


$$e^x\sin(x) $$

tanpa menulis ulang kode. Sementara itu, dragvalues() memperlihatkan
perubahan frekuensi dan peluruhan/penguatan gelombang secara langsung
saat parameter 


$$a $$

dan 


$$b $$

digeser.   


## Menggambar Kurva Fungsi ParametrikTeori singkat: Kurva parametrik

di bidang dinyatakan sebagai pasangan fungsi parameter 


$$(x(t), y(t)) $$

untuk 


$$t \in [t_{\min}, t_{\max}]. $$

Di plot2d(), kurva ini dapat digambar menggunakan dua vektor koordinat
(x,y) atau dua ekspresi string dengan xmin dan xmax. 


\>t = linspace(0, 1, 1000);

\>plot2d(t\*cos(2\*pi\*t), t\*sin(2\*pi\*t), r=1):


![images/tugas%204-051.png](images/tugas%204-051.png)

\>t = linspace(0, 2\*pi, 1000); r = 1 + sin(3\*t)/2;

\>plot2d(r\*cos(t), r\*sin(t), \>filled, fillcolor=red, style="/", r=1.5):


![images/tugas%204-052.png](images/tugas%204-052.png)

Pasangan


$$(t\cos(2\pi t), t\sin(2\pi t))$$

menghasilkan spiral Archimedes yang berputar satu putaran penuh dari
titik asal hingga radius 1. Pada kurva bunga/kelopak


$$r(t) = 1 + \frac{1}{2}\sin(3t),$$

radius berosilasi antara


$$0,5 dan$$$$1,5 sehingga membentuk tiga lobus simetris terarsir.   ** Menggambar Kurva Fungsi Implisit$$

Teori singkat: Grafik implisit menyelesaikan persamaan atau himpunan
tingkat


$$f(x,y) = c$$

atau rentang


$$(a \le f(x,y) \le b)$$

di bidang menggunakan parameter level=..., contour, &gt;hue, dan
&gt;spectral.


\>aspect(1.5);

\>plot2d("x^2+y^2-x\*y-x", r=1.5, level=0, contourcolor=red):


![images/tugas%204-059.png](images/tugas%204-059.png)

\>plot2d("2\*x^2+x\*y+3\*y^4+y", level=0:0.5:20, \>hue, contourcolor=white, n=200):


![images/tugas%204-060.png](images/tugas%204-060.png)

Kurva level=0 untuk 


$$x^2 + y^2 - xy - x = 0 $$

menggambarkan himpunan titik di bidang yang memenuhi persamaan
implisit tersebut secara tepat. Penambahan &gt;hue dan n=200 mewarnai
gradasi nilai 


$$f(x,y) $$

sekaligus memperhalus garis kontur.   


## Menggambar Kurva Fungsi Kompleks



Teori singkat: Vektor bilangan kompleks 


$$z = x + iy $$

digambar sebagai kurva di bidang kompleks (sumbu horizontal sebagai
bagian riil 


$$\operatorname{Re}(z) $$

dan sumbu vertikal sebagai bagian imajiner 


$$\operatorname{Im}(z)), $$

sedangkan matriks bilangan kompleks membentuk jaring koordinat yang
dapat diatur kerapatan garisnya lewat cgrid.  


\>t = linspace(0, 2\*pi, 1000);

\>plot2d(exp(I\*t) + exp(4\*I\*t), r=2):


![images/tugas%204-066.png](images/tugas%204-066.png)

\>aspect(1.25); r = linspace(0, 1, 50); a = linspace(0, 2\*pi, 200)';

\>z = r\*exp(I\*a);

\>plot2d(exp(z), cgrid=[40, 10]):


![images/tugas%204-067.png](images/tugas%204-067.png)

Penjumlahan dua gelombang kompleks 


$$e^{it} + e^{4it} $$

menghasilkan kurva tertutup berpola simetri empat lobus di bidang
kompleks. Pemetaan 


$$w = \exp(z) $$

pada cakram satuan memperlihatkan bagaimana lingkaran konsentris dan
jari-jari sudut dipetakan ke bidang kompleks dengan cgrid=[40, 10]
menyaring jumlah garis jaring agar tidak terlalu padat.   


## Menggambar Daerah yang Dibatasi oleh Beberapa Kurva



Teori singkat: Daerah di antara kurva, selang nilai, atau rentang
tingkat 


$$a \le f(x,y) \le b $$

dapat diarsir dengan &gt;filled, fillcolor=..., pola arsiran style ("/",
"\\", "\/", "#"), atau matriks level berukuran 


$$2 \times n$$

(baris pertama batas bawah, baris kedua batas atas). 


\>plot2d("(x^2+y^2)^2-x^2+y^2", r=1.2, level=[-1; 0], style="/"):


![images/tugas%204-072.png](images/tugas%204-072.png)

\>t = 0:0.1:1;

\>plot2d(t, interval(t - random(size(t)), t + random(size(t))), style="|");

\>plot2d(t, t, add=true):


![images/tugas%204-073.png](images/tugas%204-073.png)

Matriks level=[-1; 0] mengarsir seluruh titik


$$(x,y)$$

yang memenuhi ketidaksamaan


$$-1 \le (x^2+y^2)^2 - x^2 + y^2 \le 0.$$

Penggunaan interval(...) memvisualisasikan pita ketidakpastian/selang
di sekitar garis


$$y = x.$$## Menggambar Segi Banyak



Teori singkat: Poligon atau segi banyak tertutup digambar dari
titik-titik sudut berurutan menggunakan plot2d(x, y, &gt;filled, ...)
(misalnya n+1 titik pada lingkaran satuan untuk segi-$n$ beraturan)
atau fungsi polygon(...) pada koordinat plot.


\>t = linspace(0, 2\*pi, 6);

\>plot2d(cos(t), sin(t), \>filled, style="/", fillcolor=red, r=1.2):


![images/tugas%204-077.png](images/tugas%204-077.png)

\>t = linspace(0, 2\*pi, 7);

\>plot2d(cos(t), sin(t), r=1, \>filled, style="/", fillcolor=red):


![images/tugas%204-078.png](images/tugas%204-078.png)

Membagi


$$2\pi$$

menjadi 6 titik sudut (linspace(0,2*pi,6)) menghasilkan segi enam
terarsir merah, sedangkan 7 titik sudut menghasilkan segi tujuh
(septagon) di dalam lingkaran berjari-jari 1.


