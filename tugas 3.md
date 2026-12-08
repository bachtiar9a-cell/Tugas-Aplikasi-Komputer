# EMT Untuk Aljabar
## Operasi Bentuk-Bentuk Aljabar 

Teori singkat: Dalam aljabar, ekspresi polinomial dan rasional dapat
dijabarkan (expand), difaktorkan (factor), dan disederhanakan (ratsimp
/ fullratsimp) secara eksak menggunakan Maxima di dalam EMT.


Menyederhanakan bentuk aljabar:


$$6x^{-3} y^5 \times -7x^2y^{-9}$$\>$&6\*x^(-3)\*y^5\*-7\*x^2\*y^(-9)


$$-\frac{42}{x\,y^4}$$Menjabarkan:


$$(6x^{-3} y^5)(-7x^2y^{-9})$$\>$&showev('expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))


$${\it expand}\left(\left(-\frac{1}{y^9}-7\,x^2\right)\,\left(y^5+  \frac{6}{x^3}\right)\right)=-7\,x^2\,y^5-\frac{1}{y^4}-\frac{6}{x^3  \,y^9}-\frac{42}{x}$$Memfaktorkan:


$$y^2 + 12y + 27$$\>$&factor(x^3-3\*x^2-4\*x+12)


$$\left(x-3\right)\,\left(x-2\right)\,\left(x+2\right)$$\>$&showev('expand(factor(x^(3)-3\*x^(2)-4\*x+12)))


$${\it expand}\left(\left(x-3\right)\,\left(x-2\right)\,\left(x+2  \right)\right)=x^3-3\,x^2-4\,x+12$$\>$&ratsimp((x^2-9)/(x-3))


$$x+3$$Hasil penyederhanaan bentuk pangkat negatif pada contoh pertama
memberikan


$$-\frac{42}{xy^4}$$

secara eksak, sedangkan penjabaran perkalian suku menghasilkan
polinomial/rasional yang terurai penuh.


## Berbagai Operasi dan Fungsi Matematika



Teori singkat: EMT menyediakan operator aritmetika (+, -, *, /, ^, !),
konstanta (pi, E, %i), serta fungsi matematika (sin, cos, tan, log,
ln, log10, sqrt, abs, floor, ceil, round, gamma, beta), dengan aturan
asosiatif kanan pada pangkat ($a^{b^c} = a^{(b^c)}$) dan sudut dalam
radian (kecuali diberi simbol derajat ° atau deg()).


\>E^2\*(1/(3+4\*log(0.6))+1/7), fraction %


    8.77908249441
    649696/74005

\>2^3^4, (2^3)^4, 2^(3^4)


    2.41785163923e+24
    4096
    2.41785163923e+24

\>sin(30°)+cos(pi/3), ln(E^3), log10(1000)


    1
    3
    3

\>$&44!/(34!\*10!)


$$2481256778$$Perhitungan numerik menghasilkan nilai floating point standar IEEE
(~16 digit internal, ditampilkan ~12 digit bawaan), sedangkan $&amp;
memungkinkan perhitungan faktorial/kombinatorial bilangan bulat besar
secara eksak dan tampilan LaTeX.   


Memplot fungsi eksponen/logaritma membantu membandingkan laju
pertumbuhan dan domain fungsi:


\>plot2d(["exp(x)","log(x)"],0.1,3,color=[blue,red],title="Perbandingan exp(x) dan log(x)"):


![images/tugas%203-011.png](images/tugas%203-011.png)

Grafik memperlihatkan bahwa


$$\ln(x)$$

tumbuh lambat pada domain


$$x > 0,$$

sedangkan


$$e^x$$

meningkat cepat dan keduanya saling simetris terhadap garis


$$y = x.$$## Bilangan Kompleks



Teori singkat: Bilangan kompleks berbentuk


$$z = a + bi$$

diwakili dengan I besar (ditampilkan sebagai i), dilengkapi fungsi
re(z), im(z), conj(z), abs(z), arg(z), complex(x), dan deg(...).
Karena EMT memperlakukan sqrt(-1) pada mode riil murni sebagai galat,
gunakan complex(-1) atau 1i untuk operasi kompleks


\>z := 3 + 4\*I; re(z), im(z), conj(z), abs(z), deg(arg(z))


    3
    4
    3-4i
    5
    53.1301023542

\>sqrt(complex(-1)), (1+I)^4


    0+1i
    -4+0i 

\>&$rectform((2+3\*%i)/(1-%i))


    
                                   5 I   1
                                   --- - -
                                    2    2
    

Untuk


$$z = 3 + 4i,$$

bagian riilnya


$$3$$

bagian imajinernya


$$4,$$

konjugatnya


$$3 - 4i,$$

modulusnya


$$\vert{}z\vert{} = 5,$$

dan sudut fasanya


$$\approx 53,13^\circ.$$

Pada bidang kompleks (diagram Argand),


$$z$$

berada di kuadran I berjarak


$$5$$

satuan dari titik asal; memplot lintasan pangkat kompleks


$$(0.9\cdot e^{0.3i})^k$$

memperlihatkan pola spiral menuju titik asal:


\>k=0:25; z=(0.9\*exp(0.3\*I))^k; plot2d(re(z),im(z),title="Lintasan spiral bilangan kompleks"):


![images/tugas%203-026.png](images/tugas%203-026.png)

Spiral mengecil karena modulusnya


$$(0,9 < 1)$$

menyusut setiap langkah sementara argumennya bertambah secara teratur.


## Fungsi-Fungsi Buatan Sendiri



Teori singkat: Fungsi di EMT didefinisikan dengan function: gunakan :=
untuk fungsi numerik, &amp;= untuk fungsi simbolik (berlaku di EMT dan
Maxima), &amp;:= untuk fungsi simbolik murni, serta tambahkan kata kunci
map agar fungsi skalar dapat dipetakan ke vektor/matriks.


\>function f(x, a=2) := a\*x^2 - 3\*x + 1; f(3), f(3, a=4)

\>function g(x) &= x^3 - 3\*x; &$diff(g(x),x), &$integrate(g(x),x)


    
                                      2
                                   3 x  - 3
    
    
                                   4      2
                                  x    3 x
                                  -- - ----
                                  4     2
    

\>function map luasling(r) := pi\*r^2; luasling(1:5)


Parameter bawaan (a=2) dapat ditimpa saat pemanggilan, sementara kata
kunci map memungkinkan evaluasi fungsi untuk seluruh elemen vektor 1:5
sekaligus.   


Fungsi simbolik g(x) dapat langsung divisualisasikan beserta titik
ekstremnya:


\>plot2d("[x^3 - 3x]",-2.5, 2.5,color=red,title= "Kurva fungsi simbolik g(x) = x^3 - 3x"):


![images/tugas%203-028.png](images/tugas%203-028.png)

Kurva memiliki titik balik lokal di


$$x = -1$$

(maksimum) dan


$$x = 1$$

(minimum) yang bertepatan dengan akar turunan pertamanya


$$3x^2 - 3 = 0.$$## Persamaan dan Sistem Persamaan



Teori singkat: Persamaan tunggal atau sistem persamaan dapat
diselesaikan secara simbolik menggunakan solve(...) pada Maxima, atau
secara numerik di EMT menggunakan solve(...) (metode secant dengan
nilai awal) maupun broyden(...) untuk sistem nonlinear.


\>&$solve(x^2 + x = 4, x)


    
                         - sqrt(17) - 1      sqrt(17) - 1
                    [x = --------------, x = ------------]
                               2                  2
    

\>solve("x^2+x", 1, y=4)


    1.56155281281

\>&$solve([x+y=3, x^2+y^2=5], [x,y])


    
                       [[x = 2, y = 1], [x = 1, y = 2]]
    

\>&$solve([x+y=2, x^3+2\*y+x=4], [x,y])


    
              [[x = - 1, y = 3], [x = 1, y = 1], [x = 0, y = 2]]
    

Untuk sistem linear-kuadrat 


$$\{x + y = 3,\; x^2 + y^2 = 5\}, $$

solusi simboliknya adalah pasangan titik potong 


$$(1,2) $$

dan 


$$(2,1).   $$

Memplot kedua kurva dalam satu bidang membantu memvisualisasikan titik
potong penyelesaian sistem:


\>plot2d(["3-x","sqrt(max(0,5-x^2))","-sqrt(max(0,5-x^2))"],-3,3,color=[blue,red,red],title="Titik potong garis dan lingkaran"):


![images/tugas%203-035.png](images/tugas%203-035.png)

Garis


$$y = 3 - x$$

memotong lingkaran


$$x^2 + y^2 = 5$$

tepat pada dua titik di kuadran I, yaitu


$$(1,2)$$

dan


$$(2,1).$$## Pertidaksamaan dan Sistem Pertidaksamaan



Teori singkat: Penyelesaian pertidaksamaan dan sistem pertidaksamaan
secara eksak dilakukan melalui Maxima dengan memuat paket fourier_elim
(&amp;load(fourier_elim)) lalu memanggil fourier_elim([...], [variabel]).


\>&load(fourier\_elim)


    
           C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/fo\
    urier_elim/fourier_elim.lisp
    

\>&$fourier\_elim([x^2 - 1 \> 0], [x])


    
                             [1 &lt; x] or [x &lt; - 1]
    

\>&$fourier\_elim([x^2 - 1 < 0], [x])


    
                               [- 1 &lt; x, x &lt; 1]
    

\>&$fourier\_elim([y - x < 5, x + y < 7, y \> 0], [x, y])


    
                     [y - 5 &lt; x, x &lt; 7 - y, 0 &lt; y, y &lt; 6]
    

Untuk 


$$x^2 - 1 > 0, $$

himpunan penyelesaiannya adalah 


$$[1 < x] \lor [x < -1], $$

sedangkan untuk 


$$x^2 - 1 < 0 $$

adalah 


$$[-1 < x,\; x < 1].   $$

Pada sistem pertidaksamaan dua variabel, daerah penyelesaian merupakan
irisan setengah-bidang yang dapat diilustrasikan dengan batas-batas
garisnya:


\>plot2d(["x+5","7-x","0"],-2,8,color=[blue,red,green],title="Batas-batas sistem pertidaksamaan linear"):


![images/tugas%203-044.png](images/tugas%203-044.png)

Daerah fisibel berada pada irisan wilayah di bawah


$$y = x + 5,$$

di bawah


$$y = 7 - x,$$

dan di atas sumbu-(x)


$$(y > 0).$$## Manipulasi dan Perhitungan Menggunakan Matriks dan Vektor



Teori singkat: Vektor dan matriks ditulis dengan [...] (koma
memisahkan elemen sebaris, titik koma memisahkan baris). Operator *
dan ^ bekerja elemen demi elemen, sedangkan . menyatakan perkalian
matriks/produk titik, \ menyelesaikan sistem linear $Ax = b$, inv(A)
mencari invers, det(A) menghitung determinan, dan eigenvalues(...)
mencari nilai eigen.


\>A := [1,2; 3,4]; b := [5; 6]; A\\b


               -4 
              4.5 

\>det(A), inv(A), A.inv(A)


    -2
               -2             1 
              1.5          -0.5 
                1             0 
                0             1 

\>v := [1,2,3]; v.v', v\*v'


    14
                1             2             3 
                2             4             6 
                3             6             9 

\>$eigenvalues([a,1; 1,a])


$$\left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right]  \right] $$Penyelesaian sistem linear


$$\begin{pmatrix}1 & 2\\ 3 & 4\end{pmatrix}\begin{pmatrix}x\\ y\end{pmatrix} = \begin{pmatrix}5\\ 6\end{pmatrix}$$

menghasilkan


$$x = -4$$

dan


$$y = 4,5.$$

Perhatikan perbedaan v.v' (hasil kali titik skalar = 14) dan v*v'
(matriks perkalian luar


$$3 \times 3.$$## Aplikasi Aljabar dalam Kehidupan Sehari-Hari, Matematika, dan

Bidang Lain


Teori singkat: Model aljabar banyak dipakai untuk bunga majemuk,
angsuran/pinjaman, laju pertumbuhan, dan optimisasi. Dengan modal awal
$K$, faktor pertumbuhan 


$$q = 1 + i, $$

dan cicilan/penarikan periodik 


$$R, $$

saldo setelah 


$$n $$

periode memenuhi iterasi 


$$K_{n+1} = q K_n + R $$

dengan rumus tertutup:


$$K_n = q^n K + \frac{q^n - 1}{q - 1} R \quad (q \neq 1)$$\>K := 5000; q := 1 + 3%; K\*q^(0:10)


    [5000,  5150,  5304.5,  5463.64,  5627.54,  5796.37,  5970.26,
    6149.37,  6333.85,  6523.87,  6719.58]

\>function onepay(x) := x\*(1.03) - 200;

\>{val, thn} := iterate("onepay", 5000, till="x<0"); val, thn


    -19.8250473465
    47

\>&$solve(K\*q^n + ((q^n-1)/(q-1))\*R = Kn, R)


    
                             n    n + 1
                           (q  - q     ) K + Kn q - Kn
                      [R = ---------------------------]
                                      n
                                     q  - 1
    

Tanpa penarikan, modal


$$5.000$$

dengan bunga


$$3$$

/tahun tumbuh menjadi


$$6.719,58$$

pada tahun ke-10.   Jika ditarik


$$200$$

/tahun, saldo berubah menjadi negatif pada iterasi ke-47 (sisa sekitar
-19,83), sehingga dana bertahan penuh selama 46 tahun.   Memplot
trayektori saldo memperjelas titik perpotongan dengan garis nol:


\>t=0:50; plot2d(t,5000\*1.03^t - 200\*(1.03^t-1)/0.03,title="Perkembangan saldo dengan penarikan tahunan"):


![images/tugas%203-062.png](images/tugas%203-062.png)

Grafik menunjukkan fase kenaikan awal sebelum penarikan tahunan
melampaui bunga yang dihasilkan dan menekan saldo hingga menembus
sumbu waktu.


