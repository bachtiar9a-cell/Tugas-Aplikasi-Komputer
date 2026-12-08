# Menggunakan EMT untuk Visualisasi dan Komputasi Geometri
Fungsi geometri disimpan dalam file geometry.e, sehingga harus
dipanggil dulu.


\>load geometry


    Numerical and symbolic geometry.

Semua objek digambar pada satu bidang koordinat sampai bidang
koordinat baru didefinisikan.


\>setPlotRange(-0.5,2.5,-0.5,2.5);

\>setPlotRange(5);    


Fungsi untuk menggambar


 plotPoint(P,"P"): menggambar titik P dan memberi label.  

 plotSegment(A,B,"AB",d): menggambar ruas garis AB, label berjarak d.  

 plotLine(g,"g",d): menggambar garis g.  

 plotCircle(c,"c"): menggambar lingkaran c.  

 plotLabel(label,P,V,d): menulis label pada posisi P.  

Fungsi geometri analitik


 lineThrough(A,B): garis melalui A dan B, hasilnya [a,b,c] untuk ax +  

by = c.


 perpendicular(A,g) dan parallel(A,g): garis melalui A yang tegak  

lurus atau sejajar g.


 lineIntersection(g,h): titik potong dua garis.  

 projectToLine(A,g): proyeksi titik A pada garis g.  

 distance(A,B), quadrance(A,B): jarak dan kuadrat jarak.  

 areaTriangle(A,B,C): luas segitiga (bertanda).  

 computeAngle(A,B,C): besar sudut ABC dalam radian.  

 angleBisector(A,B,C): garis bagi sudut ABC (sudut di titik B).  

 circleWithCenter(A,r), circleThrough(A,B,C): lingkaran dari pusat dan  

jari-jari, atau dari tiga titik.


 getCircleCenter(c), getCircleRadius(c): pusat dan jari-jari.  

 middlePerpendicular(A,B): garis sumbu ruas AB.  
 lineCircleIntersections(g,c) dan circleCircleIntersections(c1,c2):  

titik potong.


Untuk geometri simbolik (Maxima): getLineEquation(g,x,y),
getHesseForm(g,x,y,A), quad, spread, crosslaw, triplespread,
doublespread.


# 2. Contoh 1: Luas, lingkaran luar, dan lingkaran dalam segitiga

Tiga titik A(1,0), B(0,1), C(2,2) digambar, lalu sisi-sisinya.


\>setPlotRange(-0.5,2.5,-0.5,2.5);

\>A=[1,0]; plotPoint(A,"A"); B=[0,1]; plotPoint(B,"B"); C=[2,2]; plotPoint(C,"C");

\>plotSegment(A,B,"c"); plotSegment(B,C,"a"); plotSegment(A,C,"b");

\>lineThrough(B,C)


    [-1,  2,  2]

Format garis adalah [a,b,c] untuk persamaan ax + by = c. Garis h dari
A yang tegak lurus BC dan titik potongnya D dengan BC:


\>h=perpendicular(A,lineThrough(B,C)); D=lineIntersection(h,lineThrough(B,C));

\>plotPoint(D,value=1); aspect(1); plotSegment(A,D):


![images/tugas%207-001.png](images/tugas%207-001.png)

Luas segitiga dihitung dengan tiga cara dan hasilnya sama, yaitu 1.5:


\>norm(A-D)\*norm(B-C)/2


    1.5

\>areaTriangle(A,B,C) 


    1.5

\>distance(A,D)\*distance(B,C)/2


    1.5

\>degprint(computeAngle(B,C,A)) 


    36°52'11.63''

Lingkaran luar. Pusatnya adalah perpotongan garis-garis sumbu sisi,
dan jari-jarinya R.


\>c=circleThrough(A,B,C); R=getCircleRadius(c); O=getCircleCenter(c);

\>plotPoint(O,"O"); plotCircle(c,"Lingkaran luar segitiga ABC"):


![images/tugas%207-002.png](images/tugas%207-002.png)

\>O, R


    [1.16667,  1.16667]
    1.17851130198

Lingkaran dalam. Pusatnya adalah perpotongan garis-garis bagi sudut,
dan jari-jarinya adalah jarak pusat ke salah satu sisi.


\>l=angleBisector(A,C,B); g=angleBisector(C,A,B);

\>P=lineIntersection(l,g)    


    [0.86038,  0.86038]

\>color(5); plotLine(l); plotLine(g); color(1); plotPoint(P,"P");

\>r=norm(P-projectToLine(P,lineThrough(A,B)))


    0.509653732104

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"):


![images/tugas%207-003.png](images/tugas%207-003.png)

Latihan 1: titik singgung lingkaran dalam


Titik singgung adalah proyeksi pusat P pada setiap sisi.


\>T1=projectToLine(P,lineThrough(A,B));

\>T2=projectToLine(P,lineThrough(B,C));

\>T3=projectToLine(P,lineThrough(A,C));

\>plotPoint(T1,"T1"); plotPoint(T2,"T2"); plotPoint(T3,"T3");

\>plotSegment(T1,T2,""); plotSegment(T2,T3,""); plotSegment(T3,T1,""); 

\>plotSegment(P,T1,"r"); plotSegment(P,T2,""); plotSegment(P,T3,""):


![images/tugas%207-004.png](images/tugas%207-004.png)

Untuk membuktikan bahwa garis bagi sudut ketiga juga melalui P, buat
garis bagi sudut di B lalu periksa jaraknya ke P.


\>m=angleBisector(A,B,C); plotLine(m);

\>norm(P-projectToLine(P,m)) 


    0

\>distance(P,T1), distance(P,T2), distance(P,T3)


    0.509653732104
    0.509653732104
    0.509653732104

Jarak P ke ketiga sisi sama, dan jarak ke garis bagi ketiga bernilai
nol (hingga galat pembulatan). Jadi ketiga garis bagi sudut bertemu di
satu titik, yaitu pusat lingkaran dalam.


## 3. Contoh 2: Geometri simbolik

Maxima memberi hasil eksak. Titik dan garis didefinisikan dengan &amp;=.


\>A &= [1,0]; B &= [0,1]; C &= [2,2];

\>c &= lineThrough(B,C)


    
                                 [- 1, 2, 2]
    

\>$getLineEquation(c,x,y), $solve(%,y) | expand


$$2\,y-x=2$$$$\left[ y=\frac{x}{2}+1 \right] $$\>h &= perpendicular(A,lineThrough(B,C))


    
                                  [2, 1, 2]
    

\>Q &= lineIntersection(c,h)


    
                                     2  6
                                    [-, -]
                                     5  5
    

\>$distance(A,Q)


$$\frac{3}{\sqrt{5}}$$\>cc &= circleThrough(A,B,C); $cc 


$$\left[ \frac{7}{6} , \frac{7}{6} , \frac{5}{3\,\sqrt{2}} \right] $$\>$computeAngle(A,C,B)


$$\arccos \left(\frac{4}{5}\right)$$\>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P


$$\left[ \frac{\sqrt{2}\,\sqrt{5}+2}{6} , \frac{\sqrt{2}\,\sqrt{5}+2
 }{6} \right] $$\>P() 


    [0.86038,  0.86038]

Penjelasan: P() mengubah ekspresi simbolik menjadi nilai numerik, dan
hasilnya sama dengan perhitungan numerik pada Contoh 1.


Perpotongan garis dan lingkaran


\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l);

\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]

Fungsi ini mengembalikan dua titik potong dan banyaknya titik potong
f. Secara simbolik, titik potongnya adalah


$$(2 + \sqrt7, 1 - \sqrt7)$$

dan


$$(2 - \sqrt7, 1 + \sqrt7).$$Sudut keliling. Sudut yang menghadap busur yang sama adalah sama
besar. Pilih titik C di lingkaran lalu hitung sudut P1-C-P2:


\>C=A+normalize([-2,-3])\*4; degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>C=A+normalize([-4,-3])\*4; degprint(computeAngle(P1,C,P2)) 


    69°17'42.68''

## 4. Garis sumbu

Langkah menggambar garis sumbu ruas AB:


.  Gambar lingkaran dengan pusat A yang melalui B.


.  Gambar lingkaran dengan pusat B yang melalui A.


.  Tarik garis melalui kedua titik potong lingkaran itu. Garis ini
adalah garis sumbu (melalui titik tengah dan tegak lurus AB).


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B)); c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


![images/tugas%207-013.png](images/tugas%207-013.png)

Bukti dengan koordinat umum. Misalkan A(a1,a2) dan B(b1,b2). Garis
lewat kedua titik potong lingkaran dan garis middlePerpendicular(A,B)
menghasilkan persamaan yang sama.


\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B)); c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];

\>g &= getLineEquation(lineThrough(P1,P2),x,y); $solve(g,y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$\>h &= getLineEquation(lineThrough(A,B),x,y); $solve(h,y)


$$\left[ y=\frac{\left({\it b_2}-{\it a_2}\right)\,x-{\it a_1}\,
 {\it b_2}+{\it a_2}\,{\it b_1}}{{\it b_1}-{\it a_1}} \right] $$Gradien garis sumbu adalah


$$-(b1 - a1)/(b2 - a2),$$

sedangkan gradien AB adalah


$$(b2 - a2)/(b1 - a1).$$

Hasil kalinya -1, sehingga kedua garis tegak lurus.


## Contoh 3: Rumus Heron



Luas segitiga dengan panjang sisi a, b, c:


$$L=\sqrt{s(s-a)(s-b)(s-c)}, s=\frac{a+b+c}{2}$$

Pembuktian. Misalkan C(0,0), B(a,0), A(x,y), b = AC, c = AB. Luas =
(1/2) ay. Nilai y diperoleh dari sistem


$$x^2 + y^2 = b^2 dan (x - a)^2 + y^2 = c^2.$$\>&remvalue(all); &assume(a\>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])


    
                     2    2    2
                  - c  + b  + a
            [[x = --------------, y = 
                       2 a
              4      2  2      2  2    4      2  2    4
      sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
    - --------------------------------------------------], 
                             2 a
            2    2    2
         - c  + b  + a
    [x = --------------, y = 
              2 a
            4      2  2      2  2    4      2  2    4
    sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
    --------------------------------------------------]]
                           2 a
    

\>ysol &= y with sol[2][2]; $'y=sqrt(factor(ysol^2))


$$y=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a
 \right)\,\left(c+b+a\right)}}{2\,a}$$\>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)


$$H\left(a , b , c\right)=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+
 a\right)\,\left(c+b-a\right)\,\left(c+b+a\right)}}{4}$$\>$'Luas=H(2,5,6)


$${\it Luas}=\frac{3\,\sqrt{39}}{4}$$\>aspect(1.5); plot2d(&H(3,4,x),1,7):


![images/tugas%207-024.png](images/tugas%207-024.png)

Kurva luas bernilai maksimum 6 saat x = 5 (segitiga siku-siku 3-4-5,
sisi 3 dan 4 saling tegak lurus). Untuk keliling tetap d, luas
maksimum dicapai saat a = b = c = d/3, yaitu segitiga sama sisi.
Himpunan titik dengan b + c = d (a tetap) adalah ellips dengan fokus
di dua ujung sisi a.


Jari-jari lingkaran luar. Dengan garis sumbu dua sisi, Maxima
menghasilkan


$$R = \frac{abc}{\sqrt{((a+b+c)(b+c-a)(a+c-b)(a+b-c))}}.$$

Rumus ini setara dengan


$$\frac{a} { sin(a) }= 2R.$$## 6. Contoh 4: Garis Euler dan parabola



Garis Euler dimiliki setiap segitiga yang tidak sama sisi. Garis ini
memuat ortosentrum H, pusat lingkaran luar O, dan titik berat M.


\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];

\>setPlotRange(3); plotPoint(A,"A"); 

\>plotPoint(B,"B"); plotPoint(C,"C");

\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


![images/tugas%207-027.png](images/tugas%207-027.png)

\>$areaTriangle(A,B,C) 


$$-\frac{7}{2}$$\>c &= lineThrough(A,B); $getLineEquation(c,x,y)


$$3\,y-x=-2$$\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])  


$$\frac{3\,y-x+2}{\sqrt{10}}$$$$\frac{7}{\sqrt{10}}$$\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)


$$\left(y-\frac{5}{14}\right)^2+\left(x-\frac{3}{14}\right)^2=\frac{
 325}{98}$$\>O &= getCircleCenter(LL); $O 


$$\left[ \frac{3}{14} , \frac{5}{14} \right] $$\>plotCircle(LL()); plotPoint(O(),"O"):


![images/tugas%207-034.png](images/tugas%207-034.png)

\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),perpendicular(B,lineThrough(A,C))); $H   


$$\left[ \frac{11}{7} , \frac{2}{7} \right] $$\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


$$-\frac{19\,y}{14}-\frac{x}{14}=-\frac{1}{2}$$\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


![images/tugas%207-037.png](images/tugas%207-037.png)

\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]


$$-\frac{1}{2}=-\frac{1}{2}$$\>$distance(M,H)/distance(M,O) | radcan 


$$2$$Jadi titik berat M, pusat lingkaran luar O, dan ortosentrum H segaris,
dengan MH = 2 MO.


Lingkaran dalam. Pusat Q adalah perpotongan dua garis bagi sudut, dan
jari-jarinya adalah jarak Q ke salah satu sisi.


\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)) | radcan;

\>r &= distance(Q,projectToLine(Q,lineThrough(A,B))) | ratsimp;

\>LD &= circleWithCenter(Q,r); color(5); plotCircle(LD()):


![images/tugas%207-040.png](images/tugas%207-040.png)

Parabola. Parabola adalah tempat kedudukan titik yang berjarak sama ke
titik fokus C dan garis arah AB.


\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0


$$\frac{3\,y-x+2}{\sqrt{10}}-\sqrt{\left(2-y\right)^2+\left(1-x
 \right)^2}=0$$\>plot2d(p,level=0,add=1,contourcolor=6):


![images/tugas%207-042.png](images/tugas%207-042.png)

\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)


    
            [y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26, 
                                  y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26]
    

\>function g(x) &= rhs(akar[1]); $'g(x)=g(x)


$$g\left(x\right)=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$\>T &= [-1,g(-1)];

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%)


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$$$2.135605779339061$$\>U &= projectToLine(T,lineThrough(A,B)); dU &= distance(T,U); $float(dU)


$$2.135605779339048$$Maxima hanya dapat menyelesaikan persamaan setelah dikuadratkan.
Akibatnya muncul solusi palsu, dan hanya satu akar yang merupakan
kurva yang dicari. Jarak T ke C sama dengan jarak T ke AB, sehingga T
memang terletak pada parabola. Coba beberapa titik T yang lain.


## 7. Contoh 5: Trigonometri rasional

Terinspirasi dari N.J. Wildberger (buku Divine Proportions). Jarak dan
sudut klasik diganti quadrance dan spread, sehingga banyak perhitungan
tetap rasional dan tidak memakai fungsi trigonometri.


 Quadrance adalah kuadrat jarak. Teorema Pythagoras menjadi a + b = c.


 Spread mengukur bukaan antara dua garis. Nilainya 0 bila sejajar, 1
bila tegak lurus, dan sama dengan sin² dari sudutnya.


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3];

\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c 


    
                                   25 = 25
    

\>sa &= a/c; $sa


$$\frac{9}{25}$$\>wa := arcsin(3/5); degprint(wa)


    36°52'11.63''

Hukum silang (cross law), padanan dari hukum kosinus:


$$(c+b-a)^2 = 4bc(1-s_a)$$\>$crosslaw(a,b,c,sa)   


$$1024=1024$$\>$crosslaw(a,b,c,x), $solve(%,x)


$$1024=1600\,\left(1-x\right)$$$$\left[ x=\frac{9}{25} \right] $$\>$spread(a,b,c)


$$\frac{9}{25}$$\>$spread(a,a,4\*a/7) 


$$\frac{6}{7}$$\>degprint(arcsin(sqrt(6/7)))


    67°47'32.44''

Contoh lain. 


$$A(1,2), B(4,3), C(0,4):$$\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4];

\>c &= quad(A,B); b &= quad(A,C); a &= quad(B,C);

\>wb &= computeAngle(A,B,C); $(wb/pi\*180)()


    32.4711922908

\>$crosslaw(a,b,c,x), $solve(%,x)


$$4=200\,\left(1-x\right)$$$$\left[ x=\frac{49}{50} \right] $$\>sb &= spread(b,a,c); $sb 


$$\frac{49}{170}$$\>ha &= c\*sb; $ha


$$\frac{49}{17}$$\>$sqrt(ha)\*sqrt(a)/2


$$\frac{7}{2}$$\>$areaTriangle(B,A,C)


$$\frac{7}{2}$$Rumus Heron lewat spread. Dengan $spread(b^2,c^2,a^2) lalu
mengalikannya dengan


$$\frac {c^2a^2}{4}$$

dan memfaktorkan, diperoleh rumus Heron:


$$\frac{(-c+b+a)(c-b+a)(c+b-a)(c+b+a)}{16}$$

sebagai kuadrat luas.


Aturan triple spread. Untuk tiga sudut yang jumlahnya 180 derajat:


$$(s_a+s_b+s_c)^2 = 2(s_a^2+s_b^2+s_c^2) + 4s_a s_b s_c$$\>$solve(triplespread(x,x,x),x)


$$\left[ x=\frac{3}{4} , x=0 \right] $$\>$triplespread(x,y,1), $solve(%,x) 


$$\left(y+x+1\right)^2=2\,\left(y^2+x^2+1\right)+4\,x\,y$$$$\left[ x=1-y \right] $$\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1])) 


$$\left[ x=-1088 , x=0 \right] $$    
                                    - 1088
    

Jika dua sudut berjumlah 90 derajat, spread keduanya berjumlah 1.
Spread sudut rangkap adalah 4a(1 - a).


Garis bagi sudut. Untuk segitiga siku-siku 3-4-5, spread sudut yang
dibagi dua di A adalah 1/10, sehingga sudutnya 18 derajat 26' 5.82''.
Garis bagi memotong sumbu y di P = (0, 4/3), dan panjang AP = 4.21637.
Rumus kuadrat panjang garis bagi adalah


$$\frac {2b(b+a)}{( \sqrt{b} \sqrt{(b+a)} + b + a)}.$$

Nilai ini sama dengan hasil trigonometri biasa.


Teorema sudut keliling (chord angle). Pada lingkaran dengan jari-jari
r, spread sudut keliling yang menghadap tali busur b adalah b/(4r).
Jadi sudut keliling sama dengan setengah sudut pusat yang menghadap
busur yang sama. doublespread(b/(4*r)) - spread(b,r,r) memberi 0.


## 8. Contoh 6: Jarak minimal pada bidang

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1):


![images/tugas%207-069.png](images/tugas%207-069.png)

\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):


![images/tugas%207-070.png](images/tugas%207-070.png)

Nilai minimum 0 dicapai di A.


 Dua titik. MA + MB memiliki garis ketinggian berupa ellips dengan  

fokus A dan B. Nilai minimumnya adalah AB, dicapai di seluruh ruas AB.


 Tiga titik. MA + MB + MC mencapai minimum di satu titik. Jika salah  

satu sudut segitiga lebih dari 120 derajat (misalnya di A), minimum
dicapai di titik sudut itu. Jika semua sudutnya kurang dari 120
derajat, minimum dicapai di titik F di dalam segitiga yang melihat
setiap sisi dengan sudut 120 derajat. Titik F disebut titik Fermat
(atau titik Torricelli).


 Empat titik. Minimum MA + MB + MC + MD tidak berada di titik sudut.  

Untuk mencarinya digunakan minimisasi numerik:


\>A=[-1,-1]; B=[1,-1]; C=[1,1]; D=[-1,2];

\>function d4(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)+sqrt((x-B[1])^2+(y-B[2])^2)+sqrt((x-C[1])^2+(y-C[2])^2)+sqrt((x-D[1])^2+(y-D[2])^2)

\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2])


    [0.2,  0.2]

Jika ABCD berbentuk persegi, titik optimalnya adalah pusat persegi.


## 9. Contoh 7: Bola Dandelin

Contoh ini memerlukan POV-Ray (pvengine.exe pada path program). Dua
bola Dandelin menyinggung kerucut dan bidang yang memotongnya. Titik
singgung bola pada bidang adalah fokus ellips irisan.


1.  Hitung jari-jari bola dengan geometry.e. Dua garis g1 dan g2
membentuk kerucut, dan g adalah garis bidang pemotong.


2.  Titik pusat bola berada pada sumbu y, yaitu P = (0,u). Samakan
jarak P ke g1 dan jarak P ke g, lalu selesaikan untuk u. Hasilnya dua
nilai u, yaitu dua pusat bola.


3.  Gambar kedua lingkaran, lalu gambar adegan tiga dimensi dengan
perintah povsphere, povcone, povplane, povpoint, dan povsegment.


4.  Jalankan povend(). Untuk tampilan anaglif (kacamata merah-cyan),
bungkus semua perintah dalam fungsi scene() dan panggil
povanaglyph("scene",...).


\>load geometry;

\>g1 &= lineThrough([0,0],[1,a]); g2 &= lineThrough([0,0],[-1,a]);

\>g &= lineThrough([-1,0],[1,1]);

\>a:=2; setPlotRange(-1,1,0,2); color(blue); plotLine(g1()); plotLine(g2());

\>P &= [0,u]; d1 &= distance(P,projectToLine(P,g1)); d &= distance(P,projectToLine(P,g));

\>sol &= solve(d1^2=d^2,u); u := sol();

\>dd := d(); 


Jumlah jarak dari sebarang titik pada ellips ke kedua titik singgung
(fokus) bernilai tetap, yaitu panjang ruas pada kerucut di antara dua
lingkaran singgung. Inilah bukti geometris bahwa irisan kerucut
tersebut adalah ellips.


## 10. Contoh 8: Geometri bumi

Fungsi bola ada pada file spherical.e. Posisi dinyatakan sebagai
vektor (lintang, bujur) dalam radian, dengan nilai negatif untuk
selatan dan barat.


\>load "spherical.e";

\>FMIPA=[rad(-7,-46.467),rad(110,23.05)]; sposprint(FMIPA)


    S 7°46.467' E 110°23.050'

\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7°)-\>km  


    65°20'26.60''
    53.8945384608

\>esdist(FMIPA,Semarang)-\>" km"


    88.0114026318 km

\>sdegprint(esdir(FMIPA,Solo))


         65.34°

Jumlah sudut segitiga pada bola melebihi 180 derajat. Selisihnya,
dikalikan kuadrat jari-jari bumi, memberi luas segitiga:


\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo);

\>(asum-pi)\*rearth(48°)^2-\>" km^2" 

\>esarea(Solo,FMIPA,Semarang)-\>" km^2"


    2123.64310526 km^2

Tugu Jogja ke Monas Jakarta:


\>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];

\>esdist(Tugu,Monas)-\>" km"


    431.565659488 km

\>degprint(esdir(Tugu,Monas))


    294°17'2.85''

Lintasan terpendek di bola adalah busur lingkaran besar, yang arahnya
tidak konstan. Jika bergerak dengan arah awal yang sama tanpa koreksi,
tujuan akan terlewat. Dengan koreksi arah tiap 


$$\frac{1}{100} $$

jarak total, galatnya menjadi 0.000 km. Fungsi navigate(Tugu,Monas,10)
memberi barisan posisi GPS sepanjang lingkaran besar, dan
plot3d("testplot",...) menggambarnya pada bola bumi.


<pre class="udf">    
</pre>
