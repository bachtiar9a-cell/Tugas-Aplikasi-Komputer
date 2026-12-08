# tugas 8
## 1. Statistika deskriptif



Teori. Rata-rata sampel adalah jumlah data dibagi banyak data.
Simpangan baku sampel dev memakai pembagi n - 1. Median adalah nilai
tengah data terurut. Kuartil membagi data terurut menjadi empat bagian
sama banyak. Diagram kotak-garis (box plot) menampilkan median,
kuartil Q1 dan Q3, nilai minimum dan maksimum, serta pencilan.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997];

\>mean(M), dev(M)


    999.9
    2.72641400622

\>aspect(1.75); boxplot(M): 


![images/tugas%208-001.png](images/tugas%208-001.png)

Peluang dari distribusi normal. Semua fungsi distribusi di Euler
berakhiran ...dis dan menghitung fungsi distribusi kumulatif (peluang
sampai nilai x):


$$normaldis(x,m,d)=\int_{-\infty}^{x}\frac{1}{d \sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2}dt$$

Peluang nilai lebih besar dari 1005, dengan anggapan data
berdistribusi normal:


\>(1-normaldis(1005,mean(M),dev(M)))\*100 


    3.07010364841

\>print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")


          3.07 %

Distribusi frekuensi


Untuk data berkelompok (banyak pria menurut rentang tinggi badan),
tabel disusun dari batas bawah (BB), batas atas (BA), dan frekuensi.
Tanda | memisahkan kolom, dan writetable dengan opsi labc menulis
tabel dengan judul kolom.


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];

\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


![images/tugas%208-003.png](images/tugas%208-003.png)

\>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])


            BB        BA      Frek
         155.5     159.5        22
         159.5     163.5        71
         163.5     167.5       136
         167.5     171.5       169
         171.5     175.5       139
         175.5     179.5        71
         179.5     183.5        32
         183.5     187.5         8

\>(T[,1]+T[,2])/2 


            157.5 
            161.5 
            165.5 
            169.5 
            173.5 
            177.5 
            181.5 
            185.5 

\>M=fold(r,[0.5,0.5])


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

\>{m,d}=meandev(M,v); m, d 


    169.901234568
    5.98912964449

meandev(M,v) menghitung rata-rata dan simpangan baku dengan frekuensi
v sebagai bobot. Kurva normal dengan rata-rata m dan simpangan baku d
dapat ditambahkan di atas diagram batang. Kerapatannya bernilai antara
0 dan 1, sehingga dikalikan 4 kali banyak data (4 adalah lebar kelas).


\>plot2d("qnormal(x,m,d)\*sum(v)\*4",xmin=min(r),xmax=max(r),thickness=3,add=1):


![images/tugas%208-004.png](images/tugas%208-004.png)

## 2. Distribusi dan simulasi

Sampel normal. Dengan plot2d mudah menggambar distribusi data hasil
simulasi lalu membandingkannya dengan kurva sebenarnya.


\>p=normal(1,1000);  

\>plot2d(p,distribution=20,style="\\/"); 

\>plot2d("qnormal(x,0,1)",add=1):


![images/tugas%208-005.png](images/tugas%208-005.png)

Perhatikan perbedaan antara histogram (sampel) dan kurva (distribusi
sebenarnya). Jalankan ulang ketiga perintah untuk melihat sampel lain.
Sepuluh simulasi 1000 data dapat dibandingkan sekaligus dengan diagram
kotak-garis:


\>p=normal(10,1000); boxplot(p):


![images/tugas%208-006.png](images/tugas%208-006.png)

Bilangan bulat acak. Simulasi pelemparan dadu:


\>k=intrandom(1,6000,6);

\>columnsplot(getmultiplicities(1:6,k)); ygrid(1000,color=red):


![images/tugas%208-007.png](images/tugas%208-007.png)

intrandom(n,m,k) menghasilkan bilangan bulat acak seragam dari 1
sampai k. Untuk distribusi diskrit lain gunakan randpint, misalnya
peluang 1, 2, 3 berturut-turut 0.4, 0.1, 0.5:


\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [378,  102,  520]

Distribusi eksponensial. Peubah acak kontinu X berdistribusi
eksponensial jika fungsi kerapatannya:


$$f_X(x)=\lambda e^{-\lambda x},\quad x>0,\ \lambda>0,\qquad \lambda=\frac{1}{\mu}$$

Di sini µ adalah rata-rata, dan ditulis X ~ Eksponensial


$$(\lambda).$$\>plot2d(randexponential(1,1000,2),\>distribution):


![images/tugas%208-010.png](images/tugas%208-010.png)

Fungsi distribusi dan kuantil.


\>plot2d("normaldis",-4,4): 


![images/tugas%208-011.png](images/tugas%208-011.png)

\>plot2d("qnormal(x,1,1.5)",-4,6);

\>plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):


![images/tugas%208-012.png](images/tugas%208-012.png)

\>normaldis(5,1,1.5)-normaldis(2,1,1.5) 


    0.248662156979

\>gauss("qnormal(x,1,1.5)",2,5) 


    0.248662156979

Peluang X berada antara 2 dan 5 sama dengan F(5) - F(2), dan sama
dengan luas di bawah kurva kerapatan pada selang itu.


inomial dan hampiran normal. Untuk n = 1000 dan p = 0.5, rata-rata 500
dan simpangan baku 0.5v1000. Kuantil 95% kedua distribusi hampir sama:


\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))  


    525.516721219
    526.007419394

Khi-kuadrat. Penamaan fungsi konsisten: chidis (distribusi kumulatif),
invchidis (kebalikannya), qchidis (kerapatan), dan chicdis (ekor
atas). Kerapatan untuk derajat bebas 5 sampai 50 digambar sekaligus
karena Euler memetakan vektor ke fungsi:


\>plot2d("qchidis(x,(5:5:50)')",0,50):


![images/tugas%208-013.png](images/tugas%208-013.png)

\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5) 


    0.527633447259
    0.527633447259

Distribusi diskrit buatan sendiri. Fungsi distribusi wd memberi
peluang wd[i+1] - wd[i] untuk nilai i. Contoh di bawah hampir seragam
(dadu yang "curang" sedikit) dan kesalahannya baru terlihat pada
jumlah simulasi yang sangat banyak:


\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

\>function wrongdice (n,m) := find(wd,random(n,m))

\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


![images/tugas%208-014.png](images/tugas%208-014.png)

Fungsi berikut menguji keseragaman nilai 1..K pada vektor v. Hasil
diterima jika untuk semua frekuensi relatif


$$f_i berlaku |f_i - 1/K| < d/vn.$$\>function checkrandom (v, delta=1)


    endfunction
</pre>
\>checkrandom(wrongdice(1,1000000))

\>checkrandom(intrandom(1,1000000,6)) 


Binomial dan hipergeometrik.


\>bindis(410,1000,0.4) 


    0.751401349654

\>clopperpearson(410,1000) 


    [0.37932,  0.441212]

\>invbindis(0.75,1000,0.4) 


    409.932733047

\>2\*hypergeomsum(1,5,13,26)   


    0.321739130435

\>randmultinomial(10,1000,[0.4,0.1,0.5])


              420           102           478 
              387           103           510 
              402            94           504 
              394           102           504 
              424            93           483 
              416            95           489 
              388           100           512 
              407           101           492 
              410            93           497 
              410           107           483 

Selang Clopper-Pearson berarti: jika p berada di luar selang itu,
hasil 410 dari 1000 termasuk langka. Contoh kartu bridge: peluang lima
kartu sisa terbagi lebih buruk daripada 3:2 pada dua tangan 26 kartu
adalah 0.3217.


## 3. Grafik statistik



Data kursi parlemen Jerman sejak 1990 dipakai untuk memperagakan
berbagai grafik. Setiap baris berisi: tahun, total kursi, lalu kursi
tiap partai.


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];

\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];

\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';

\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)    


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2009      38    23    15    11    12
      2013      49    31     0    10    10

\>BT1:=(BT.[1;1;0;0;0])'\*100 


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  61.8971,
    79.8732]

\>statplot(YT,BT1,"b"): 


![images/tugas%208-016.png](images/tugas%208-016.png)

Perkalian matriks BT.[1;1;0;0;0] menjumlahkan kolom dua partai besar.
Hasilnya menunjukkan partai kecil menguat sampai 2009 (jumlah dua
partai besar turun dari 84.29% menjadi 61.90%).


## 4. Regresi dan korelasi

Teori. Garis regresi linear y = a + bx meminimumkan jumlah kuadrat
selisih antara data dan garis. Koefisien korelasi Pearson r bernilai
antara -1 dan 1 dan mengukur kekuatan hubungan linear. Korelasi
peringkat (rankcorrel) mengukur kesamaan urutan


\>x=1:10; y=[2,3,1,5,6,3,7,8,9,8];

\>p=polyfit(x,y,1) 


    [0.733333,  0.812121]

polyfit mengembalikan koefisien mulai dari suku konstan, sehingga
garis regresinya y = 0.7333 + 0.8121 x. Regresi berbobot dapat
menekankan data terakhir:


\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

\>figure(2,1); ...  
\>   figure(1); statplot(x,y,"b",xl="Regresi"); ...  
\>   plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>   plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w); ...  
\>   figure(0):


![images/tugas%208-017.png](images/tugas%208-017.png)

## 5. Simulasi Monte Carlo

Tiga dadu. Simulasi 1000 kali pelemparan tiga dadu dan distribusi
jumlahnya:


\>ds:=sum(intrandom(1000,3,6))'; fs=getmultiplicities(3:18,ds)


    [3,  15,  32,  44,  58,  101,  113,  136,  130,  128,  82,  68,  43,
    31,  15,  1]

\>columnsplot(fs,lab=3:18):


![images/tugas%208-018.png](images/tugas%208-018.png)

Distribusi teoretisnya dihitung dengan fungsi rekursif yang mencacah
cara menulis k sebagai jumlah n bilangan dalam rentang 1..m:


\>function map countways (k; n, m) ...  
\>   cw=countways(3:18,3,6)     

\>plot2d(cw/6^3\*1000,\>add); 


Simpangan baku rata-rata sampel. Rata-rata n peubah normal baku
memiliki simpangan baku


$$\frac{1}{\sqrt n}.$$\>longformat; 1/sqrt(10) 

\>M=normal(10000,10); dev(mean(M)') 

\>plot2d(mean(M)',\>distribution):

\>dev(median(M)')  


Proses Wiener. Jalan acak dengan 1000 langkah dan 1000 proses
disimulasikan. Rata-rata langkah ke-n mendekati 0, dan simpangan
bakunya mendekati


$$\sqrt t $$

(garis merah).


\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); t=(1:n)/n; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


## 6. Uji statistik

ara membaca hasil. Semua uji di Euler mengembalikan peluang galat
(p-value) bila hipotesis nol ditolak. Jika nilainya lebih kecil dari
taraf signifikansi a (biasanya 0.05), hipotesis nol ditolak. Jika
tidak, hipotesis nol tidak dapat ditolak. Ini bukan bukti bahwa
hipotesis nol benar.


ji khi-kuadrat kecocokan (dadu seragam). Dari 600 lemparan diperoleh
frekuensi 90, 103, 114, 101, 103, 89:


\>chitest([90,103,114,101,103,89],dup(100,6)') 

\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo) 


Nilai 0.4988 jauh di atas 0.05, sehingga hipotesis dadu seragam tidak
dapat ditolak. Hasil ini sama dengan perhitungan di luar EMT.
Pengujian 1000 lemparan dari pembangkit acak EMT juga tidak menolak
(sekitar 0.47):


\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


Uji t satu sampel. 


ttest(rata-rata, simpangan baku, banyak data, nilai yang diuji):


\>s=200+normal([1,100])\*10;


    

\>ttest(mean(s),dev(s),100,200)


Khi-kuadrat untuk binomial. 


Dua puluh dadu dilempar 100 kali, lalu dihitung banyak angka satu.
Rata-ratanya harus mendekati 20/6 = 3.33.


\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)

\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):

\>t=count(R,21); n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;

\>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);

\>chitest(t1,b1)   


Kategori digabung supaya frekuensi harapan tiap kategori tidak terlalu
kecil.


<pre class="udf">    
</pre>
