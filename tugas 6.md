# EMT untuk Kalkulus


Teori: Fungsi


$$f: A \rightarrow B$$

memasangkan setiap x di A dengan tepat satu f(x) di B. Jenis fungsi
yang dibahas: aljabar, trigonometri, eksponensial, logaritma, dan
komposisi


$$(f \circ g)(x) = f(g(x)).$$

Tiga cara mendefinisikan fungsi di EMT:


:= untuk fungsi numerik.


&amp;= untuk fungsi simbolik yang tetap bisa dihitung numerik.


&amp;&amp;= untuk fungsi simbolik murni.


## Latihan: lima fungsi berbeda jenis

\>function f1(x) := x^3-3\*x+2

\>function f2(x) := sin(x)+cos(2\*x)

\>function f3(x) := exp(-x^2)

\>function f4(x) := log(x^2+1)

\>function f5(x) := (x^2-1)/(x+2) 

\>f1(2), f2(pi/2), f3(0), f4(1), f5(1)


    4
    0
    1
    0.69314718056
    0

\>f1(-2:2)  


    [0,  4,  2,  0,  4]

\>aspect(1.5); plot2d("f1(x)",-3,3):


![images/tugas%206-003.png](images/tugas%206-003.png)

\>plot2d("f2(x)",-2\*pi,2\*pi):


![images/tugas%206-004.png](images/tugas%206-004.png)

Hasil:


$$f1(2) = 4, f2(p/2) = 1 - 1 = 0, f3(0) = 1, f4(1) = log 2 \approx 0.693, f5(1) = 0.$$

Untuk f5, grafik memiliki asimtot tegak di


$$x = -2.$$## Komposisi.

\>function f(x) &= x^2+1; function g(x) &= sqrt(x);

\>function h(x) &= f(g(x)); $'h(x)=h(x)


$$h\left(x\right)=x+1$$\>function k(x) &= g(f(x)); $'k(x)=k(x)


$$k\left(x\right)=\sqrt{x^2+1}$$$$h(x) = x + 1$$

(untuk x = 0), sedangkan


$$k(x) = \sqrt{(x^2+1)}.$$

Jadi


$$f \circ g \neq g \circ f,$$

komposisi tidak komutatif.


## Fungsi dua variabel.

\>function F(x,y) := x^2-y^2    

\>function G(x,y) := sin(x)\*cos(y)

\>F(1,2), G(pi/2,0)


    -3
    1

\>plot3d("sin(x)\*cos(y)",-pi,pi,-pi,pi):


![images/tugas%206-012.png](images/tugas%206-012.png)

\>plot3d("sin(x)\*cos(y)",-pi,pi,-pi,pi):


![images/tugas%206-013.png](images/tugas%206-013.png)

Hasil:


$$F(1,2) = -3$$

dan


$$G(p/2, 0) = 1.$$# 2. Limit Fungsi

Teori.


$$lim_{x \rightarrow a} f(x) = L $$

berarti f(x) mendekati L bila x mendekati a. Limit ada jika limit kiri
dan limit kanan sama. Di EMT: limit(ekspresi, x, a), dengan opsi plus
(kanan) atau minus (kiri), dan inf/minf untuk tak hingga.


# Latihan: limit, nilai di tak hingga, dan grafik

\>$showev('limit((x^2-4)/(x-2),x,2))  


$$\lim_{x\rightarrow 2}{\frac{x^2-4}{x-2}}=4$$\>$showev('limit((1-cos(x))/x^2,x,0)) 


$$\lim_{x\rightarrow 0}{\frac{1-\cos x}{x^2}}=\frac{1}{2}$$\>$showev('limit(sin(3\*x)/x,x,0))           


$$\lim_{x\rightarrow 0}{\frac{\sin \left(3\,x\right)}{x}}=3$$\>$showev('limit((1+2/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{2}{x}+1\right)^{x}}=e^2$$\>$showev('limit((3\*x^2+1)/(x^2-5),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{3\,x^2+1}{x^2-5}}=3$$\>$showev('limit(1/x,x,0,plus))  


$$\lim_{x\downarrow 0}{\frac{1}{x}}=\infty $$\>$showev('limit(1/x,x,0,minus)) 


$$\lim_{x\uparrow 0}{\frac{1}{x}}= -\infty $$\>plot2d("(x^2-4)/(x-2)",0,4); plot2d(2,4,\>points,style="ow",\>add):


![images/tugas%206-024.png](images/tugas%206-024.png)

\>plot2d("(1-cos(x))/x^2",-pi,pi); plot2d(0,1/2,\>points,style="ow",\>add):


![images/tugas%206-025.png](images/tugas%206-025.png)

Penjelasan: Limit pertama berbentuk 0/0. Setelah pemfaktoran,
(x-2)(x+2)/(x-2) = x+2 sehingga limitnya 4. Grafiknya berupa garis y =
x+2 dengan satu lubang di (2, 4), yang ditandai lingkaran. Pada limit
1/x, limit kiri dan kanan berbeda


$$(+\infty dan -\infty),$$

sehingga limit dua sisi di x = 0 tidak ada.


## 3. Turunan Fungsi



Teori:


$$f'(x) = lim_{h \rightarrow 0} (f(x+h) - f(x))/h.$$

Berikut penjelasan tiga hasil limit.


a) Turunan


$$x^n.$$

Dengan teorema binomial,


$$(x+h)^n = x^n + n x^{n-1} h + C(n,2) x^{n-2} h^2 + \dots + h^n$$

Maka


$$\frac{(x+h)^n - x^n}{h} = n x^{n-1} + C(n,2) x^{n-2} h + \dots + h^{n-1}$$

. Saat 


$$h \rightarrow 0, $$

semua suku yang memuat h hilang, sehingga hasilnya n x^{n-1}


b) Turunan


$$sin x.$$$$sin(x+h) = sin x cos h + cos x sin h.$$

Maka


$$(sin(x+h) - sin x)/h = sin x  (cos h - 1)/h + cos x  (sin h)/h.$$

Karena


$$lim (sin h)/h = 1$$

dan


$$lim (cos h - 1)/h = 0,$$

hasilnya


$$cos x.$$

c) Turunan


$$log x.$$$$(log(x+h) - log x)/h = (1/h) log(1 + h/x) = (1/x)  log((1+h/x)^(x/h)).$$

Saat


$$h \rightarrow 0, (1+h/x)^(x/h) \rightarrow e$$

(dari limit


$$(1+1/u)^u = e),$$

sehingga hasilnya


$$(1/x) log e = 1/x.$$

Latihan: lima fungsi, turunan lewat limit, dan grafik


\>$showev('limit(((x+h)^3-x^3)/h,h,0))    


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^3-x^3}{h}}=3\,x^2$$\>$showev('limit((cos(x+h)-cos(x))/h,h,0))  


$$\lim_{h\rightarrow 0}{\frac{\cos \left(x+h\right)-\cos x}{h}}=-
 \sin x$$\>$showev('limit((sqrt(x+h)-sqrt(x))/h,h,0))       


$$\lim_{h\rightarrow 0}{\frac{\sqrt{x+h}-\sqrt{x}}{h}}=\frac{1}{2\,
 \sqrt{x}}$$\>$showev('limit((1/(x+h)^2-1/x^2)/h,h,0)) 


$$\lim_{h\rightarrow 0}{\frac{\frac{1}{\left(x+h\right)^2}-\frac{1}{x
 ^2}}{h}}=-\frac{2}{x^3}$$\>function f(x) &= x\*exp(x); function df(x) &= diff(f(x),x); $'df(x)=df(x)


$${\it df}\left(x\right)=x\,e^{x}+e^{x}$$\>plot2d(["f(x)","df(x)"],-3,1,color=[blue,red]):


![images/tugas%206-048.png](images/tugas%206-048.png)

Untuk


$$f(x) = x e^x, f'(x) = (x+1) e^x.$$

Titik


$$f'(x) = 0 $$

di 


late: x = -1


adalah titik minimum f, yang terlihat pada grafik: kurva merah
memotong sumbu x tepat di titik terendah kurva biru.


erbedaan diff dan diffc. Pada notebook, diff(f,3) dan diffc(f,3)
memberi hasil 1198.329 dan 1198.729. Keduanya numerik. diffc memakai
selisih terpusat


$$(f(x+h) - f(x-h))/(2h),$$

yang galatnya lebih kecil, sedangkan diff memakai selisih satu sisi.
Nilai eksak 1198.7286 lebih dekat ke diffc.


Aplikasi: titik ekstrem. Selesaikan


$$f'(x) = 0$$

dengan solve.


\>function f(x) &= x^3-3\*x; function df(x) &= diff(f(x),x);

\>solve("df(x)",1,2,0) 


    1

## 4. Integral Tak Tentu

eori. F adalah antiturunan f bila


$$F' = f,$$

dan


$$\int f dx = F(x) + C.$$

Rumus dasar:


$$\int x^n dx = x^{n+1}/(n+1) + C (n \neq -1), \int 1/x dx = log|x| + C, \int e^x dx = e^x + C, \int sin x dx = -cos x + C.$$## Latihan: lima fungsi dan fungsi tanpa antiturunan elementer

\>$showev('integrate(3\*x^2+2\*x,x))


$$\int {3\,x^2+2\,x}{\;dx}=x^3+x^2$$\>$showev('integrate(cos(2\*x),x)) 


$$\int {\cos \left(2\,x\right)}{\;dx}=\frac{\sin \left(2\,x\right)}{2
 }$$\>$showev('integrate(x\*exp(x),x)) 


$$\int {x\,e^{x}}{\;dx}=\left(x-1\right)\,e^{x}$$\>$showev('integrate(1/(x^2+4),x))  


$$\int {\frac{1}{x^2+4}}{\;dx}=\frac{\arctan \left(\frac{x}{2}\right)
 }{2}$$\>$showev('integrate(log(x),x))    


$$\int {\log x}{\;dx}=x\,\log x-x$$\>$showev('integrate(exp(-x^2),x))  


$$\int {e^ {- x^2 }}{\;dx}=\frac{\sqrt{\pi}\,\mathrm{erf}\left(x
 \right)}{2}$$\>$showev('integrate(sin(x)/x,x)) 


$$\int {\frac{\sin x}{x}}{\;dx}=\frac{i\,{\it gamma\_\_incomplete}
 \left(0 , -i\,x\right)-i\,{\it gamma\_\_incomplete}\left(0 , i\,x
 \right)}{2}$$Tiga fungsi tanpa antiturunan elementer:


$$e^(-x^2), sin(x)/x, dan x^x.$$

Untuk fungsi pertama, Maxima memakai fungsi galat erf. Untuk dua
lainnya, integral tentunya hanya dapat dihampiri secara numerik (lihat
bagian 5).


Grafik antiturunan: untuk


$$f(x) = cos(2x),$$

gambarkan f dan F bersama-sama.


\>plot2d(["cos(2\*x)","sin(2\*x)/2"],-pi,pi,color=[blue,red]):


![images/tugas%206-065.png](images/tugas%206-065.png)

## 5. Integral Tentu dan Aplikasinya



Teori. Teorema Dasar Kalkulus: 


$$\int_{a}^{b} f(x) dx = F(b) - F(a).$$

Secara geometri, integral tentu adalah luas bertanda di bawah kurva.
Jumlah Riemann dengan lebar subinterval


$$\Delta x $$

mendekati integral saat 


$$\Delta x \rightarrow 0.$$## Latihan: integral tentu eksak dan numerik

\>$showev('integrate(x^2\*exp(x),x,0,1)) 


$$\int_{0}^{1}{x^2\,e^{x}\;dx}=e-2$$\>$showev('integrate(1/(1+x^2),x,0,1))


$$\int_{0}^{1}{\frac{1}{x^2+1}\;dx}=\frac{\pi}{4}$$\>integrate("exp(-x^2)",0,1)


    0.746824132812

\>integrate("sin(x)/x",0,pi) 


    1.85193705198

\>integrate("x^x",0,1)


    0.783430510712

Integral yang tidak punya antiturunan elementer dihitung dengan
kuadratur numerik. Hasil jumlah Riemann pada notebook (0.78349 untuk


$$x^x$$

dengan


$$\Delta x = 0.01)$$

cukup dekat dengan nilai kuadratur 0.783431. Memperkecil


$$\Delta x$$

menurunkan selisihnya.


uas daerah antara dua kurva. Kurva


$$y = x^2$$

dan


$$y = x + 2$$

berpotongan di 


$$x = -1 $$

dan 


$$x = 2.$$\>plot2d("x^2",-2,3); plot2d("x+2",\>add);

\>$showev('integrate((x+2)-x^2,x,-1,2)) 


$$\int_{-1}^{2}{-x^2+x+2\;dx}=\frac{9}{2}$$\>integrate("(x+2)-x^2",-1,2)


    4.5

Penyelesaian:


$$x^2 = x + 2$$

memberi


$$x^2 - x - 2 = 0,$$

yaitu


$$(x-2)(x+1) = 0.$$

Di antara kedua titik, garis berada di atas parabola, sehingga luas =


$$\int_{-1}^{2}(x + 2 - x^2) dx = 9/2.$$

Untuk mengarsir daerah, gunakan pola plot2d(x|xi, ..., &gt;filled, ...)
seperti pada notebook.


Volume benda putar.


$$V = \int_{a}^{b}\pi f(x)^2 dx.$$

Untuk


$$f(x) = \sqrt x, 0 \le x \le 4:$$\>$showev('integrate(%pi\*(sqrt(x))^2,x,0,4)) 


$$\pi\,\int_{0}^{4}{x\;dx}=8\,\pi$$\>plot2d("sqrt(x)",0,4); plot2d("-sqrt(x)",\>add):


![images/tugas%206-086.png](images/tugas%206-086.png)

Hasilnya


$$V = \pi \int_{0}^{4} x dx = 8\pi\approx 25.13.$$

Untuk menggambar bendanya, gunakan plot3d dengan permukaan parametrik,
misalnya


$$x = t, y = \sqrt t cos \theta, z = \sqrt t sin \theta.$$Panjang kurva.


$$S = \int_{a}^{b} \sqrt(1 + f'(x)^2) dx.$$

Untuk


$$y = x^(3/2), 0 = x = 4:$$\>$showev('integrate(sqrt(1+diff(x^(3/2),x)^2),x,0,4))


$$\int_{0}^{4}{\sqrt{\frac{9\,x}{4}+1}\;dx}=\frac{8\,10^{\frac{3}{2}}
 }{27}-\frac{8}{27}$$\>integrate("sqrt(1+9\*x/4)",0,4)


    9.07341528939

Hasil eksaknya


$$(8/27)(10^(3/2) - 1) \approx 9.0734.$$Kurvatur. Untuk


$$y = f(x), K = f"/(1+f^{12})^(3/2).$$

Untuk


$$y = x^3$$

di x = 1: f' = 3, f" = 6, sehingga


$$K= 6/10^(3/2) \approx 0.1897.$$\>function f(x) &= x^3;

\>function k(x) &= diff(f(x),x,2)/(1+diff(f(x),x)^2)^(3/2);

\>k(1)  


    0.18973665961

Satu kurva yang sama dapat dinyatakan dalam empat bentuk: kartesius y
= f(x), kutub


$$r = r(\theta),$$

parametrik (x(t), y(t)), dan implisit F(x,y) = 0. Hitung


$$K$$

dengan rumus masing-masing bentuk di notebook. Hasilnya harus sama.


# 6. Barisan dan Deret

Teori. Barisan


$${a_n}$$

konvergen ke L bila


$$a_n \rightarrow L$$

saat


$$n \rightarrow \infty.$$

Deret


$$\sum {a_n}$$

konvergen bila barisan jumlah parsial


$$S_n$$

konvergen. Deret geometri


$$\sum {ar}^k$$

konvergen ke a/(1-r) bila |r| &lt; 1. Deret harmonik


$$\sum1/k$$

divergen, sedangkan


$$\sum1/k^2 = \pi^2/6.$$\>n=1:10; a=1/n; a  


    [1,  0.5,  0.333333,  0.25,  0.2,  0.166667,  0.142857,  0.125,
    0.111111,  0.1]

\>$showev('limit(n/(n+1),n,inf))    


$$\lim_{n\rightarrow \infty }{\frac{n}{n+1}}=1$$\>sequence("x[n-1]/2+1",[1],12)   


    [1,  1,  1.5,  1.75,  1.875,  1.9375,  1.96875,  1.98438,  1.99219,
    1.99609,  1.99805,  1.99902]

\>cumsum(1/(1:10)^2)  


    [1,  1.25,  1.36111,  1.42361,  1.46361,  1.49139,  1.5118,  1.52742,
    1.53977,  1.54977]

\>$showev('sum(1/2^k,k,0,inf))


$$\sum_{k=0}^{\infty }{\frac{1}{2^{k}}}=\sum_{k=0}^{\infty }{\frac{1
 }{2^{k}}}$$\>$showev('sum(1/k^2,k,1,inf))


$$\sum_{k=1}^{\infty }{\frac{1}{k^2}}=\sum_{k=1}^{\infty }{\frac{1}{k
 ^2}}$$\>$showev('sum(k^2,k,1,n))   


$$\sum_{k=1}^{n}{k^2}=\sum_{k=1}^{n}{k^2}$$\>plot2d(cumsum(1/(1:50)^2)):


![images/tugas%206-110.png](images/tugas%206-110.png)

Catatan: beberapa deret di notebook (misalnya


$$\sum{1/n!}$$

dan deret ganti tanda) tidak dihitung otomatis oleh sum Maxima.Untuk


$$\sum{1/n!}$$

hasil yang benar adalah e. Dalam kasus ini cukup tulis jumlah parsial
secara numerik: sum(1/(0:15)!), yang menghasilkan 2.71828182846.


Deret Taylor.


$$f(x) = \sum{f^{(k)}(a)(x-a)^k/k!}$$\>$'sin(x)=taylor(sin(x),x,0,7)


$$\sin x=-\frac{x^7}{5040}+\frac{x^5}{120}-\frac{x^3}{6}+x$$\>plot2d(["sin(x)",&taylor(sin(x),x,0,3),&taylor(sin(x),x,0,7)],-4,4,color=1:3):


![images/tugas%206-115.png](images/tugas%206-115.png)

Polinom Taylor derajat 7 sangat dekat dengan sin x di sekitar 0, dan
menjauh bila |x| membesar. Ini memperlihatkan bahwa hampiran Taylor
bersifat lokal.


## 7. Fungsi Multivariabel

Teori. Fungsi f(x,y) memiliki turunan parsial


$$f_n$$

(turunkan terhadap x, y dianggap konstan) dan f_y. Gradien


$$\Delta f = (f_n, f_y).$$

Titik kritis diperoleh dari


$$\Delta f = 0.$$

Integral lipat dua


$$\int \int f dA$$

dihitung sebagai integral berulang.


\>function f(x,y) &= x^2-y^2+x\*y


    
                                  2          2
                               - y  + x y + x
    

\>fx &= diff(f(x,y),x), fy &= diff(f(x,y),y) 


    
                                   y + 2 x
    
    
                                   x - 2 y
    

\>plot3d("x^2-y^2+x\*y",-2,2,-2,2):


![images/tugas%206-120.png](images/tugas%206-120.png)

\>plot2d("x^2-y^2+x\*y",-2,2,-2,2,level="auto"): 


![images/tugas%206-121.png](images/tugas%206-121.png)

Solusi sistem 2x + y = 0 dan x - 2y = 0 hanya (0,0). Hessian:


$$f_{xx} = 2, f_{yy} = -2, f_{x}y = 1,$$

sehingga


$$D = (2)(-2) - 1^2 = -5 < 0.$$

Jadi (0,0) adalah titik pelana.


Integral lipat dua.


$$\int_{0}^{1} \int_{0}^{2} xy dy dx:$$\>$showev('integrate(integrate(x\*y,y,0,2),x,0,1))     


$$2\,\int_{0}^{1}{x\;dx}=1$$Integral dalam: 


$$\int_{0}^{2} xy dy = 2x. $$

Lalu 


$$\int_{0}^{1} 2x dx = 1.$$olume di bawah permukaan. Volume di bawah 


$$z = x^2 + y^2 $$

di atas persegi [0,1]×[0,1]:


ntegral lipat dua.


$$\int_{0}^{1} \int_{0}^{2} xy dy dx:$$\>$showev('integrate(integrate(x^2+y^2,y,0,1),x,0,1))  


$$\frac{\int_{0}^{1}{3\,x^2+1\;dx}}{3}=\frac{2}{3}$$