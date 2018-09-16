We often encounter such kind of problems in our daily life: their process can be divided into a number of interrelated sub-stages according to the time sequence. In each sub stages, we can draw a conclusion which we call decisions academically. The decision of the whole process is influenced by these decisions of sub stages. This kind of process is called multi-stage decision-making process. 
   
Dynamic Programming is commonly used to solve the problems of multi-stage decision-making process. Though it is very difficult and also need lots of skills, it can reduce a lot of unnecessary computation in dealing with these multi-stage decision-making problems.   

The basic idea of the dynamic programming algorithm is to decompose the problem into several interconnected sub-problems. We solve the sub-problems at first and then use the answers of the sub-problems to get the answer of the very original problem. For the repeated sub-problems, we solve it at the first time and save the answer. When we meet the problems again, we refer to the answers saved to avoid calculating repeatedly. In the dynamic programming algorithm, the solution is viewed as the result of a series of decisions. In addition, we also need to figure out if there is an optimal decision sub-sequence in each optimal decision sequence, this is to find out whether this problem has the optimal sub-structure properties.

### The Requirement of Dynamic Programming  
Generally speaking, when we need to determine whether a problem needs to be solved by dynamic programming, we always observe and analyze whether the problem satisfies the following conditions.

### The Sub-problem overlapping     
Sub-problems here refer to the sub-stages in the whole process: assuming there are n members of an irregular data sequence, we need to find out the longest increasing subsequence and return the number of the members. For example, the given five data are 2, 6, 3, 9, 8. For the problem is easy to answer, here we use a table to show the optimal solution of sub-stages. Look at the table below, the first line represents the number of data, the second line is the given data and the number of the optimal solution in system- n is in the third line. When there are five data in this system, the largest number of members in increasing sub-systems member is 3, also we could call it S(5). Now look at the oval in the picture, if we call brown system, then the green, blue and other ovals is the sub-system. The problem of sub-system is the so-called sub-problems.
![](https://github.com/zql296560587/LeetCode/blob/master/1.PNG)

In this table, we can see that if we want to calculate the optimal solution of the brown system which covers five data, we should get the optimal solution of the dark blue system which has four data in it at first. And then use the maximum data of dark blue system to compare with the fifth data, so as to determine whether or not the fifth data can be placed in the maximum increasing subsequence; when we calculate the optimal solution of the dark blue system, we could start with the green system for the green is a sub-system of the dark blue. Now we can see that the optimal solution of the original system can be indirectly calculated from its sub-systems.

Sub-problem overlapping describes that when we are solving problems top-down, the sub-problem is not always a new problem, some of the sub-problems will be repeatedly computed many times. Dynamic programming algorithm uses the sub-problem overlapping property, it just calculate once for each sub-problem, and then the calculated results are stored in a table, when the sub-problems need to be calculated again, we just need to look up the results in the table. Comparing with simple recursive processing, dynamic programming gets a higher efficiency. This paper argues that the sub-problem overlapping property is the basis of dynamic programming, if there are no relevant links between sub-problems, dynamic programming is not suitable to use.

### The Optimization principle

Generally speaking, using dynamic programming to solve problems is to find out the optimal solutions. When the problems present sub-problem overlapping property, the optimal solution of the problem can be viewed as the weighting of sub-problems optimal solution. All the optimal solutions of sub-problems will lead to the global optimal, therefore we say this problem has the optimal sub-structure. In other words, the optimal solution of this problem only depends on its optimal solution of sub-problems, the non-optimal solution has no effect on problem solving.

### The Non-Aftereffect property

The so-called non-aftereffect property refers to such a nature: once the state of a phase is confirmed, the later process is no longer affected by the prefixes. It is to say, the future has nothing to do with the past, the current state is a complete conclusion of the history.

## Steps of Dynamic Programming

When we have determined that the problem needs to be solved by dynamic programming algorithm, we can usually design the dynamic programming algorithm according to the following steps.

1、	Analyze the optimal solution of the problem.   
2、	Define the optimal value recursively.    
3、	Calculate the optimal value of the problem bottom-up.    
4、	Construct the optimal solution according to the information obtained when calculating the optimal value.    

Step 1 ~ 3 are the basic steps of solving a dynamic programming problem. In those problems which are only need to compute the optimal value, we just need to accomplish these three basic steps. However, if the problems need to construct the optimal solution, we also need to perform step 4. The optimal solution here is a general expression of the optimal values, it can express the optimal value of any sub-problems. Therefore, we usually need to record more information in step 3 so that we can get enough information to construct optimal solution quickly in step 4.

## Illustration for Dynamic Programming

Let's illustrate the usage of this algorithm with an example from the Leetcode website. The title of this problem is ‘801.Minimum Swaps To Make Sequences Increasing’ and the source site is ‘https://leetcode.com/problems/minimum-swaps-to-make-sequences-increasing/description/’. The question is showed in the following.

We have two integer sequences A and B of the same non-zero length.We are allowed to swap elements A[i] and B[i].  Note that both elements are in the same index position in their respective sequences.At the end of some number of swaps, A and B are both strictly increasing.  (A sequence is strictly increasing if and only if A[0] < A[1] < A[2] < ... < A[A.length - 1].)

Given A and B, return the minimum number of swaps to make both sequences strictly increasing.  It is guaranteed that the given input always makes it possible.
Example:

Input: A = [1,3,5,4], B = [1,2,3,7]

Output: 1

Explanation: 

Swap A[3] and B[3].  Then the sequences are: A = [1, 3, 5, 7] and B = [1, 2, 3, 4]which are both strictly increasing.
First of all, we should analyze the problem to determine whether this problem can be solved by dynamic programming. Therefore, we need to judge whether this problem meets the three conditions of dynamic programming

**The Sub-problem overlapping**  
In this problem, it is required that the n member variable array is increasing after swapped. So, you should ensure that the first n - 1 data is strictly increasing, then the Nth data’s judgment would be much easier. In order to get out minimum swaps of n pieces of data we should find out the minimum swaps of (n – 1) pieces of data, then check the Nth data to determine whether it need to swap or not. In this way, we decompose the problem into several sub-problems to solve, and the states of the sub-problems could influence the states of the next level sub-problems. Now we can see that, this problem has sub-problem overlapping property.

**The Optimization principle**  
Since this problem requires the minimum swaps to make the array strictly increasing after data swaps, so it is also a problem to get the optimal value.

**The Non-Aftereffect property**  
In this problem, each state of subsystem (such as (n – 1) system) can influence the state of the next level subsystem (such as n system), but the state of level n system could not affect the result of the level (n - 1) system. So this problem meets the requirement of the non-aftereffect property.

Since the problem can be solved according to the idea of dynamic programming, we might as well follow the design steps mentioned before to carry out the answer step by step.

1、	At first we should determine the optimal solution of the problem. This question requests us to use the minimum swaps to let the two sequences become strictly increasing. Thus the optimal solution is the minimum swaps that meet the requirements.

2、	Through the analysis of the problem, we found that this problem has the property of sub-problem overlapping, so we need to find out the state of each sub-problem then determine the final state of this problem by these sub-problem states. Since we are required get the optimal value of n-system then we should call the optimal value of (n – 1)-system, so we should recursive define the optimal value of the subsystems.

3、	In the step 2 of the problem analysis, we adopt the sequence of top-down to analyze and recursive define the optimal value. But when we start to solve this problem, we have to change the order. If we want to determine the optimal solution of n-system, we will need to use the answer of (n – 1)-system. Therefore, when we are calculating the optimal value, we calculate the optimal value in a sequence of bottom-up.

4、	For multi-level systems to solve, we need to construct a general expression to indicate the optimal values of all sub- systems. So in this step, we should use the information got in step 3 to construct the optimal solution.

According to the question requirement, after the two sequences swap the corresponding data, the array can finally become strictly increasing. Upon this request, there are two conditions in which the data could swap: the first condition is when A [i-1] < A [i] and B[i-1] < B [i], since the array is increasing, so the arrays have the choice to swap. The second condition is when A[i]> B[i-1] and B[i]> A[i-1], now we have to swap some data to make the two arrays strictly increasing.
The first condition is easy to understand, when A [i-1] < A [i] and B[i-1] < B [i],the two arrays can choose to swap or not. But the second condition is relatively complex, look at the figure below, assuming that the two line segments represent array A and B. The length of the line segment represents the size of the array members. As the question requests, finally the two arrays are strictly increasing, so the two lines should reach the state that the line on the left is lower than the right line segment after swap. Therefore, to line segment A[i-1], when line segment A[i] on the right is not higher than line segment A[i-1], there must be a condition in which line segment B[i] is higher than line segment A[i-1].  
![](https://github.com/zql296560587/LeetCode/blob/master/2.PNG)  
Otherwise, when the line A [i] on the right is lower than the line segment A [i – 1], if the segment B [i] also lower than line A [i - 1], this could be seen in picture 2. Though the line segment A [i] is higher than B[i-1],the line segment B [i] in upper part is still lower than A [i - 1]. Thus, no matter how to exchange data, the sequences could not satisfy the requirement that two data arrays are strictly increasing.  
![](https://github.com/zql296560587/LeetCode/blob/master/3.PNG)  
Therefore, in the premise that two data arrays are strictly increasing after swapped, if A [i] is not greater than A [i-1], there must be a condition that B [i] is greater than A[i-1]. Similarly, in condition that B[i] is not greater than B[i- 1], there must be a condition that A [i] is greater than B [i- 1]. And when A [i] is greater than B [i- 1], B [i] should also bigger than A [i – 1]. This is the reason that we divide this problem into two cases. Now let’s describe the two conditions in details.

        When A[i-1]<A[i] and B[i-1]<B[i], both groups of data could choose to swap or not to swap.
        When A [i] > B] [i – 1] and B[i] > A [i - 1], in this condition, there is only one group can swap.

In these two conditions, we can give an expression of the optimal solution. Since the results of the dynamic programming process for all stages are called states, the expression here also has a high-end name which is called the state equation. We express the result of swaps in two kinds of states: the first state is that the data (i) does not swap and the two sequences become increasing sequence, the minimum swap count needed is nature[i]. Although the i_thdata does not swap, but the previous (i-1) data may have exchanged, so the nature[i] may not be 0. The other state is that the sequences are increasing after the i_th  data is swapped, here we call it swap[i].

According to the basic idea of dynamic programming, we need to treat this problem in the view sub-problem overlapping and find out the relationship between the i_th  state and the previous states. According to the above analysis, we got the state transition equation

condition 1:A[i-1]<A[i] and B[i-1]<B[i].

If the i_(th )data is not exchanged, then the 〖(i-1)〗_(th )data is not exchanged. In this condition, it’s state is equal to the state that the 〖(i-1)〗_(th )data is not exchanged. That is to say, the number of swaps is not increased, so

					NatureCnt[i]=NatureCnt[i-1]						formula 1

If the i_th  data is swapped, then the  〖(i-1)〗_(th )data must also be swapped. Thus its state is one more than the state of the〖 (i-1)〗_(th )data swapped, the equation of state is expressed as

					SwapCnt[i]=SwapCnt[i-1]  +1					formula 2

condition 2:A[i]>B[i-1] and B[i]>A[i-1].

The state in this condition is relatively complex, because the  i_th  data swaps or not is based on the previous state. If the i_th   data stays still and the 〖(i-1)〗_(th )data also stay in its original position, this condition is as same as condition 1, so the equation of state is also the same as formula 1. When the  〖(i-1)〗_(th )data is exchanged, its state transfer equation is written as

					NatureCnt[i]=SwapCnt[i-1]  						formula 3
Similarly, when the i_th data is swapped, there are two kinds of state equation: if the 〖 (i-1)〗_(th ) data is swapped, the state equation is the same as formula 2; if the 〖 (i-1)〗_(th ) data is not swapped, the state equation of swapping data i can be shown as:
					SwapCnt[i]=NatureCnt[i-1]  +1					formula 4

If some data sequences satisfy both condition 1 and condition 2. For example, array A[2]={1,5}, and B[2]= {2,4}, we will get two values of NatureCnt[i-1] using formula 1 and formula 3. Similarly, when we are applying the formula 2 and 4, we can also get two  SwapCnt[i]. As the question’s optimal solution is the minimum swap counts. So we should call the function min to get the minimum answer. NatureCnt[i] and SwapCnt[i] can be respectively expressed as:

				NatureCnt[i]=min(NatureCnt[i],SwapCnt[i])  		formula 5

				SwapCnt[i]=min(SwapCnt[i],NatureCnt[i-1]+1)	        formula 6

In most cases, arrays cannot satisfy both conditions. So, if we meet two arrays who are only satisfy condition 2, the NatureCnt[i] here is not initialized, so we need to give it the maximum as an initial value to ensure that the function min can run correctly.

According to the above analysis, we could accomplish program codding now. According to the design step 3, we should calculate the optimal value from bottom to up. So we can calculate the minimum swap counts from 0 to N. Since the array of 0 members does not need to swap a data, and the formula need the state (i-1) as input. So we assign initial values SwapCnt[0], NatureCnt[0] as 0 and the states of each level system are calculated from 1.  

  `for(i = 1; i < n; i++)`
	`{`
		`NatureCnt[i] = 9999999999;	//give the maxmum if AB don't reach condition 1, `
		`SwapCnt[i] = 99999999999;	//used in condition 2`
		`if(A[i] > A[i-1] && B[i]>B[i-1])//condition 1`
		`{`
			`NatureCnt[i] = NatureCnt[i-1];`
			`SwapCnt[i] = SwapCnt[i-1] + 1;`
		`}`
		`if(A[i] > B[i-1] && B[i]>A[i-1])//condition 2`
		`{`
			`NatureCnt[i] = min(NatureCnt[i],SwapCnt[i-1]);`
			`SwapCnt[i] = min(SwapCnt[i],NatureCnt[i-1]+1);`
		`}`
	`}`

Through the example above, we can see that using dynamic programming to solve problem is roughly split the problem into several interrelated sub problems. In this example, the swap counts required among n-data system is associated with the swap counts of (n – 1)-data system. Of course, not all the processes are easy to find the relationship between sub-problems. Therefore, it needs some skills to find out the optimal solution. But the effect of solving problems is obvious, though it will take up some space to record the states of sub-problems, the time complexity of processing is reduced roughly by calling the state of sub-problem.

The purpose of writing this essay is to summarize and share the experience of learning dynamic programming algorithm. During this period, I have transformed from an outdoor man into a person who knows well about dynamic programming and also can be able to use dynamic programming to solve the problem easily. I have read a lot of essays on the Internet and also try to solve the classic examples mentioned in them. Most time, I could not figure out the problem and then I turn to the answers. Since I have thought about the problem for long times, I could have a deep impression of the usage of the dynamic programming. Until One day when I suddenly understood the meaning of the state, I began to look through the door of dynamic programming. The state in dynamic programming refers to the optimal solution of a stage, such as the minimum number of swap counts in the previous example.

Among the essays that I read, the blogger who named ‘where hero comes out ’on CSDN website impressed me a lot. His serialized article ‘read algorithm at night’ is very useful to me and I strongly recommend it to you all. Of course, there are also many other posts are very good which give me a lot of tips, the links are all listed in the appendix. 
At last, I will show my sincere respect to the all the persons who share dynamic programming experience.

## Appendix
https://blog.csdn.net/whereisherofrom/article/details/78922215
https://www.cnblogs.com/Christal-R/p/Dynamic_programming.html
https://www.cnblogs.com/chuninggao/p/7295793.html
https://www.zhihu.com/question/39948290
http://blog.jobbole.com/83949/
https://www.sohu.com/a/153858619_466939
http://www.hawstein.com/posts/dp-novice-to-advanced.html
https://blog.csdn.net/yuxin6866/article/details/52507623
https://www.cnblogs.com/raichen/p/5772056.html

