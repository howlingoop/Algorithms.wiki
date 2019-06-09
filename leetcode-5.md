第五题 最长回文子串

第一个想到的是递归的做法(findPalindrome(s, start, end))，对于字符串S，如果
1. s(start)==s(end), start<>end,
1）如果findPalindrome(s, start + 1, end - 1)的长度为end - start + 1的话，那么最长回文子串的长度是end - start + 1 + 2
2）如果findPalindrome(s, start + 1, end - 1)的长度不等于end - start + 1的话，说明从start+1到end-1这个子串不是一个完整的回文子串，所以需要在[start, end - 1]和[start + 1, end]这两个子串里面找到
2. s(start) <> s(end), start <> end,则需要在[start, end - 1]和[start + 1, end]这两个子串里面找到
当然还有一些边界条件需要处理。总之递归重复计算的太多，在遇到babaddtattarrattatddetartrateedredividerb这样的字符串的时候就已经超时了

第二种就是用动态规划
动态规划的思路还是比较好理解的，对于字符串S，P(i, j)（i<=j）表示子串S(i,j)是否为回文子串, 是回文子串当且仅当
1. i == j
2. i + 1 == j and S(i)==S(j)
3. i + 1 < j and S(i)==S(j) and P(i+1,j-1)为回文子串
由此需要一个二维数组来保存子串的状态，这样空间复杂度就需要O(n^2)(为什么markdown打不出平方的样式，气。。。)。AC之后的内存使用是19.4MB。其实二维数组只使用了一半，有另外一半是浪费的。所以我在创建数组的时候，只创建了一半的量，然而内存使用只减掉了2MB。在使用的时候为了索引方便，做了个对称。
```python
def findPalindrome_dynamic_programming(self, s):
        if s.strip() == '' or len(s) <= 1:
            return s  
        length = len(s)
        max_len = 1
        max_str = s[0]
        map = [0 for i in range(length)]
        for k in range(length):
            map[k] = [0 for j in range(1, k+2)]
        for l in range(1, length + 1):
            for start in range(0, length):
                tail = start + l - 1
                if tail >= length:
                    break
                map[tail][start] = (l == 1 or l ==2 or map[tail - 1][start + 1]) and s[start] == s[tail]
                if map[tail][start] == 1 and l > max_len:
                    max_str = s[start:tail + 1]
                    max_len = l
        return max_str
```

第三种动态规划升级版

当然就是把对使用的二维数组降到一位数组了。
```python
    def findPalindrome_dp_improve(self, s):
        length = len(s)
        if length <= 1:
            return s
        map = [0] * length
        start = 0
        maxlen = 1
        for i in range(length - 1, -1, -1):
            for j in range(length - 1, i - 1, -1):
                #map[i + 1][j - 1], map has only one dim, so map is the result in (i + 1) dim
                map[j] = (i == j or (i + 1) == j or map[j - 1]) and s[i] == s[j]
                if map[j] == 1 and (j - i + 1) > maxlen:
                    maxlen = j - i + 1
                    start = i
        return s[start:start + maxlen]
```
这个方法也是有点巧妙。在第二种方法中对l的遍历其实是对每一种长度的回文子串遍历，先计算长度为1的回文串，再到长度为2，一直到长度为len(S)。当计算完长度为3的子串时，长度为1的数据已经不需要了，计算长度为4时，长度为2的子串数据也不需要了，以此类推，就可以节省下一个维度的数组，然后隐式的迭代索引来代替。在第三种方法中，map[j-1]其实隐式代表的是外层循环索引为i-1时，map[j-1]的值，所以就节省了数组空间。