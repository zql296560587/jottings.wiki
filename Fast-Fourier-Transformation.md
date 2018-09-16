FFT is short for Fast Fourier Transformation which is a convenient method to accomplish the Fourier Transformation. It is developed for optimizing Discrete Fourier Transform (DFT) algorithm. And it is based on the characters of DFT algorithm such as odd-even, virtual reality properties. Though it has no new discovery for DFT theory, it has made a great contribution to engineering and computation where the DFT is used. We can try to understand FFT in this way: it is a kind of fast algorithm to calculate DFT and IDFT (Inverse Discrete Fourier Transform). This algorithm greatly simplified the time complexity from O(n^2 ) to O(n log⁡n ).    
How could FFT work out so quickly? Firstly, let’s look at the formula of the DFT. Since the discrete signal is made up by so many points, so the formula can be expressed by Formula 1. While in the case of continuous signals, the operation here is replaced by integration. It is showed in Formula 2. So, we can see that, the integral operation in continuous domain has been replaced with accumulation in the discrete domain. Though the accumulation is relatively simple in complexity of computation, it is still a big job. Thus, DFT is still not commonly used in actual engineering projects. As a result, the predecessors have thought out a new kind of calculation called FFT which is based on the properties of odd even and virtual reality to optimize DFT. In these two formulas ‘k’ and ‘t’ are all the input parameters in time domain while X(k) and F[f(t)] are the FFT result based on ‘k’ and ‘t’.    
   ![](https://github.com/zql296560587/Picture/blob/master/1%202.PNG)   
First of all, we need to deduce the formula of the DFT as Formula 3.   
   ![](https://github.com/zql296560587/Picture/blob/master/3.PNG)   
Now, we try to change the expression in another way, then the DFT expression is shown by Formula 4.   
   ![](https://github.com/zql296560587/Picture/blob/master/4.PNG)   
Now we are going to introduce a method to analyze and deduce by FFT. Firstly we will divide the polynomial into two types, the odd terms and the even terms. In order to describe this process more clearly, now we give the polynomial the highest time with 7. So, there will be 8 polynomials to be accumulated, and here is the polynomial after recombination.   
   ![](https://github.com/zql296560587/Picture/blob/master/5.PNG)   
To express more clearly, we'll give the odd and even terms a new name, f(x) and g(x) respectively represent the odd and even terms, then the two polynomials can be showed by Formula 6 and Formula 7.    
   ![](https://github.com/zql296560587/Picture/blob/master/6%207.PNG)   
If we want to restore this formula, here is the new way to express the polynomial.    
   ![](https://github.com/zql296560587/Picture/blob/master/8.PNG)   
Since our thoughts are always trapped in the category of real numbers, now we will introduce a concept of complex domain. Here we call it complex root, which is represented by ω(omega). If there is an equation ω^k=1, then we call ω as ‘k’ times complex root for 1, which is showed by ω_k^n. This is the meaning of unit complex root, while n is an index number. Then all the negative roots are showed according to the angle in counterclockwise order in complex domain. Here is a picture which showed the quadruplicate root in complex domain.    
   ![](https://github.com/zql296560587/Picture/blob/master/11111111.PNG)   
According to the picture we can get the conclusion that the k times complex root actually equals to dividing the circumference into ‘k’ arcs, and the endpoints between arcs represent k times of complex root. On the other hand, we can get the relationship that ω_4^2=-1=i^2=〖〖(ω〗_4^1)〗^2 from the picture. ω_4^0 is the start point of this circle and also is the intersection of Real axis and the circle. So, no matter how much the k is, ω_k^0 is always means 1. If we want to calculate the〖 ω〗_k^n, we just need to know ω_k^1. Thus, the ω_(k )^1  is usually called units complex root.       
When we are using the complex root, we often use ω_k to represent the unit complex root, and  ω_k^1 represents 1 power of itself, others such as ω_k^n are called ‘n’ times of the unit complex root.   
There are also some features about the unit complex root:   
1、	The value of n times unit complex root cycles with the exponent, such as ω_k^(n+k)= 〖ω_k^k ω〗_k^n= ω_k^n.   
2、	Binary lemma: ω_k^n= ω_(k/2)^(n/2). This lemma will be used in the process of deducing FFT. Look at figure 1, if we divide the circle into two half, then the position of ω_2^1 is just the same as the position ω_4^2. This is what the lemma says.   
3、	Elimination theorem:  ω_k^(n+k/2)= 〖-ω〗_k^n. Look at the figure 1 again, when the point has cycled half a circle, it get to the position of -1.   
Now let's substitute the unit complex root for the value of x in the formulas above, the original formula can be expressed by Formula 9.   
   ![](https://github.com/zql296560587/Picture/blob/master/9.PNG)    
Then we need to discuss the formula by different values of n for it involves the operation of odd-even items. When 0 <n <k/2 -1, according to the binary lemma, the formula can be transformed into Formula 10.   
   ![](https://github.com/zql296560587/Picture/blob/master/10.PNG)     
And while k/2<n +k/2<k -1, the formula is showed by Formula 11.   
   ![](https://github.com/zql296560587/Picture/blob/master/11.PNG)     
While using binary lemma and elimination theorem in Formula 11, this formula can be optimized into Formula 12.   
   ![](https://github.com/zql296560587/Picture/blob/master/12.PNG)   
Therefore, the formula of FFT can be divided into two sections, which are the areas from 0 to (k/2-1) and k/2 to (k-1). In these two sections, we can get all the values of F(x). In addition, we can get the conclusion that F(x)  is consisted of f(x) and g(x). Thus, f(x) and g(x) can be viewed as the sub-problems of F(x).   
The following is the FFT code designed according to Formula 11 and Formula 12. The functions in the code are all calculated based on complex number.   
`void fft(complex *a,int n,int dft)//n is the number of points`   
`{`   
      	`int  i = 0, j = 0, k = 0;`   
      	`int step = 0;`   
   	`for(i=0;i<n;i++) if(i<rev[i]) Swap(a[i],a[rev[i]]);`   
   	`for(step=1;step<n;step<<=1) `   
   	`{`   
       		`complex wn;`   
       		`Wn_i(n,1,&wn,dft); //calculate the unit complex root`   
       		`for(j=0;j<n;j+=step<<1)`   
       		`{`   
       			`complex wnk;`   
       			`Wn_i(n,1,&wnk,dft);//calculate the unit complex root`   
       			`for(k=j;k<j+step;k++)`   
       			`{// The butterfly operation`   
       				`complex x=a[k];`   
	       			`complex y;`   
       				`c_mul(a[k+step],wnk,&y);`   
       				`c_plus(x,y,&a[k]);`   
       				`c_sub(x,y,&a[k+step]);`   
       				`c_mul(wnk,wn,&wnk);`   
       			`}`   
       		`}`   
    	`}`   
`}`     
In order to get the serial number for butterfly calculation, we need to rearrange the parameters before FFT computation. This operation is to reverse every binary bit of the number. If we reverse it one bit by one, it would cost lots of time. Then we have thought out an operation according to dynamic programming. Here is the code.   
`void get_rev(int n)//n is the bit count of binary number`   
`{  `   
       `for(int i=0;i<(1<<n);i++) `   
           `rev[i]=(rev[i>>1]>>1)|((i&1)<<(n-1));`   
`}`      
According to the idea of the dynamic programming, every problem can be the solved by the solution of its sub-problem. So we can view a binary number as two parts, the last binary bit of the number is one part and the other bits is the other part. Now the solution of the whole number is the problem, and the solution of former (n -1) bits is the sub-problem. So if we want to get the answer of the problem, we can use the result of the former (n-1) bits. Thus, if we want to reverse a n bits number, we can directly take the last bit to the first position, and then add the reversed (n-1) number, that is the answer.    
Actually, the reversal of (i >>1) number is a bit different from the reversal of former (i-1) bit. It is because that the binary inversion is based on the bit number. Therefore, the reversal of (i >>1 )number would get an extra ‘0’ compared with the reversal of former (i-1)bit. We need to cut off the extra ‘0’ after reversing and here we apply for the operation right shift to make it.    
To learn the FFT algorithm, I have experienced a bumpy time. I learned it during my college life, but I didn’t get a comprehensive understanding about it. Recently, I met the concept again, I was confused by the formulas. So, I started to learn it again as it has some benefits for my work. As a engineering method, FFT is a convenient way to simplify and reconstruct the formula. It greatly improves the speed of polynomial multiplication and the DFT. I have read so many blogs on the Internet during the time of learning FFT. The blogs are listed in the reference part below. At last, I will express my sincere thanks to the seniors who have shared their learning experience.   
## Reference Literature
https://blog.csdn.net/WADuan2/article/details/79529900
https://blog.csdn.net/tf18269639242/article/details/53024276
https://blog.csdn.net/f_zyj/article/details/76037583
https://wenku.baidu.com/view/5cacb2b8bd64783e09122b9a.html
https://blog.csdn.net/chenyujing1234/article/details/7419863
https://www.cnblogs.com/luoqingyu/p/5930181.html
https://blog.csdn.net/ggn_2015/article/details/68922404
https://blog.csdn.net/egean/article/details/53039248
https://blog.csdn.net/ggn_2015/article/details/68922404
https://blog.csdn.net/linwanglian1/article/details/56020221
https://www.cnblogs.com/RabbitHu/p/FFT.html
https://www.cnblogs.com/Lyush/articles/3219196.html
https://blog.csdn.net/zhaopeizhaopeipei/article/details/53908238
https://blog.csdn.net/shenziheng1/article/details/52891807






