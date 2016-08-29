The difference between String and StringBuilder:
String is immutable( cannot be changed), every time add a new word to string is actually create a new object.
StringBuilder is mutable.
So StringBuilder to append is more effective.

http://www.techtamasha.com/difference-between-string-and-stringbufferstringbuilder-in-java/28

### Ransom Note:
其实就是需要知道两个字符串中字符的个数，因此建立一个array对个数进行统计，这是一个非常常见的做法。
int[] arr = new int[26];

### Reverse Words in a String:
s.split("\\s") string split by space;
if s is " ", result is "", length is 0;
if s is something without space like "word", result is s itself, length is 1;

判断是不是digit -> Character.isDigit(char);