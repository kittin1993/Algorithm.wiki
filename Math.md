### Super Pow:
a^b % x = (a % x) ^ b % x 

### mySqrt:
平方根不会大于 （n/2 ＋ 1）
所以利用BS在 0 ～ （n/2 ＋ 1）之间搜索就行

### Water and Jug Problem:
if mx + ny = z, there is a solution
Using Greatest common divisor
https://en.wikipedia.org/wiki/Greatest_common_divisor

gcd(a,0)= a

gcd(a,b)= gcd(b, a mod b)

### Integer to Roman:
记住Roman numeral 的那些symbol

https://en.wikipedia.org/wiki/Roman_numerals

### Ugly Number Series:
Super Ugly Number:
Given an array **_primes_**    
所有的 ugly number 都是 **_primes_** 里面的number 和已经得到的ugly number 乘积的结果

https://discuss.leetcode.com/topic/34841/java-three-methods-23ms-36-ms-58ms-with-heap-performance-explained

Ugly Number II