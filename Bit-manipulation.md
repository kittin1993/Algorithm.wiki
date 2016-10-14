XOR 可以用来消除都存在的东西，然后剩下不相同的东西

### Find the Difference    
利用XOR来消除同时存在的char

### Single Number  －》 中心思想就是消除重复的
I 两个一样的 用XOR消除   
  二进制的不进位加法就是XOR
   
II 三个一样的 将每一个bit加起来 sum = sum%3, 多余的那个就属于多的那一个
   三进制的不进位加法
   
III 利用不一样的bit 区分两个数，需要两轮
    用一个方法把他分成两拨 一拨为2n + a 另一拨为2n + b
    因为a != b 因此亦或后必然有一位不等于0，可以用这一位把a 与 b 区分开来


### Maximum Product of Word Lengths
### Repeated DNA Sequences
### rangeBitwiseAnd
How to use bit manipulation?

### find the lowest bit 1
x & (x-1) xor x

100100
100011 &
----------   当 x 与 x-1 &之后，只有最低位的1改变了～其他位置都不改变
100000
100100 xor
----------
000100


### Convert a Number to Hexadecimal
zero left shift ">>>"