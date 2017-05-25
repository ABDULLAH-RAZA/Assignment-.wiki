Welcome to the Assignment- wiki!

Homework 1
(Sorting, divide & conquer, Greedy)

1	The number of cars produced by Toyota company in the past n years are stored in an array A[1], A[2], …, A[n]. We wish to find  if there is a period of consecutive years such that the total number of cars produced in this period is exactly equal to M. That is, we wish to find if there exist i and j, 1  i  j  n, such that   = M. Please design an O(n) time greedy algorithm to solve this problem. You need to give a pseudo code.
2	In a given sequence, A[1], A[2], …, A[n], a number may occur a multiple number of times. A number is called the dominating number if it occurs strictly more than n/2 times. For example, in the sequence, 2, 4, 5, 2, 2, 6, 2, the number 2 which occurs 4 (> 7/2) times is the dominating number. A sequence may have no dominating number. You may compare two numbers, A[i] and A[j], 1 ≤ i < j ≤ n, to see if A[i] = A[j]. However, we assume this comparison does not tell which one is smaller in case they are not identical. （序列中数的比较只告诉相等与否，不告诉大小。）Please use this kind of comparisons among the numbers in array A and counting to determine if array A has a dominating number. You can expect to know which number is smaller or larger if the two numbers in comparison are not both from array A. （不是序列中俩数字的比较可知大小。）Your algorithm must use divide and conquer method and has O(nlgn) complexity. 
3*	设计一个复杂度为O(n) 的贪心算法来解第2题。
4	Given a sequence of n real numbers stored in a array, A[1], A[2], …, A[n]. We wish to find two numbers A[i] and A[j], where i < j, such that A[i] ≤ A[j] and their sum is the largest. That is,
	A[i] + A[j] = Max {A[u] + A[v] | 1 ≤ u < v ≤.n, A[u] ≤ A[v]}
Please design a divide-and-conquer algorithm to solve the above problem. Please analyze the complexity of your algorithm. The complexity of your algorithm must be O(nlgn) or better. 
5	Design an O(n) greedy algorithm to solve problem 4.

6	Given a sequence of n (n > 2) real numbers in a array, A[1], A[2], …, A[n], we wish to find two numbers A[i] and A[j], where i < j, such that A[i]  ≤  A[j] and their distance is the largest. That is,
	j - i = max {v - u | 1 ≤ u < v ≤ n, A[u] ≤ A[v]}.
If no such pair, report - ∞. Please design a O(nlgn) algorithm to solve this problem. You can use any method, including divide & conquer, greedy, or dynamic programming. 
7*	A sequence of 2k numbers, a1, a2, …, a2k, have k different values with each value occurs exactly twice. Now, we wish to find the k pairs such that the two numbers in each pair have the same value. For example, a sequence of 6 numbers are a1 = 5, a2 = 7.5, a3 = 7.5, a4 = 10, a5 = 5, a6 = 10. Then the answer should be (a1, a5), (a2, a3), (a4, a6). Prove that, in the worst case, any algorithm needs at least (klgk) comparisons to find the k pairs. We assume there are 3 possible outcomes by comparing two numbers a and b, that is, a = b, a < b, and a > b.

Problem# 01
Algo
def greedy_equal(A, M):
pre, post = 0, 0
s = A[0]
while post < len(A)-1:
if s < M:
post += 1
s += A[post]
else if s > M:
s -= A[pre]
pre += 1
else:
return pre, post
return None
A = [2, 3, 2, 9, 4, 8, 6, 10, 13, 6, 3, 9]
M = 20
print(greedy_equal(A,M))
Problem# 02
There are two dominating right and left
There are many possible solutions
I. The dominating number is not found on both sides, and the algorithm returns nothing
II. Right side to find the dominating number, the left half no dominating number. Since the
number of occurrences of dominating number is greater than n / 2 times and the number of
elements in the right half is n / 2 times (in order to simplify the problem without taking the
rounding, assuming that n is even), the number of dominating number in the right half Greater
than n / 4 .. So the need to join the left half of the number, followed by the domination number and
record the number of equal, if greater than n / 2, then return to the number, and vice versa Back
None.
III. The left half found dominating number, the right half there is no dominating number. And 2
the same, then the left and right sides of the opposite operation.
IV. Both sides have found dominating number. The number of dominating numbers is calculated.
If the conditions are met, they are returned. Otherwise, it returns nothing
The time complexity is calculated as: T (n) = 2T (n / 2) + 2n
According to the main theorem, the complexity is: O (nlogn)Problem# 03
def get_most(A):
candidate=A[0]
count = 1
for item in A[1:]:
if item == candidate:
count +=1
else:
count -=1
if count == 0:
candidate = item
count = 1
return candidate
def get_count(A):
most = get_most(A)
count = 0
for item in A:
if most == item:
count += 1
if count > len(A)/2:
return most, count
else:
return NoneProblem# 04
There are many solutions to solve this
Let suppose we carry two sides of array, that are left and right sides
According to divide and conquer rules we divide our problem into sub problem, we can say that
sub array
1. I must reach at approach A [i] and A [j] these are the two dimension of array and another way
two sides of array, individually. In this case, we first find the maximum of the right half A [j] with
O (n / 2)
And then use the time of O (n / 2) to find the maximum number A [i] of the left half of A [j], and
then return � [�] + � [�].
2. � [�], � [�] Are in the left half. At this point back to the left half of the results.
3. A [i], A [j] are in the right half. At this point back to the right half of the results.
Complexity analysis: � (�) = �� (� / �) + �
According to the main theorem can know that the complexity of � (� ��� �)
Problem# 05
If we use complexity o(n) , then it will be following
In fact, if (i, j) is the solution, then A [i] must be the largest of A [1: i], otherwise the maximum
value of A [1: i] is A [v] (V, j) for better solution, contradiction.
Similarly, A [j] must be the largest of A [j: n].
Therefore, we use the double cursor method, with O (n) time from the right to the left and from
the left to the right to find the maximum and the second largest value.
max j = n
for (j = n - 1 down to 1):
if (a[j] > a[maxj]) then:
max j = j
else:
check if (j, maxj) is a better solutionProblem# 06
In fact, for the solution, (i, j), we can know that A [i] must be the smallest of A [1: i], and A [j]
must be the largest number in A [j: n].
Constructs two arrays left and right, where left [i] represents the minimum value in A [1: i], and
right [j] represents the maximum of A [j: n].
def maxdist(A):
left=[]
right = []
left.append(A[0])
right.append(A[-1])
for i in range(1,len(A)):
left.append(min(A[i], left[-1]))
for i in range(0,len(A)-1,-1):
right.append(max(A[i],right[-1]))
right = right.reverse()
i = 0
j = len(A)-1
dist = -1
while j > 0 and i < len(A):
if left[i] < right[j]:
dist = max(dist , j-i)
j -= 1
else:
i += 1
return dist
Problem# 07
For the worst case, we can use the sorting algorithm to sort, the minimum complexity of the
sorting algorithm is O (klgk), and then it is necessary to sort O (k) and total O (klgk)