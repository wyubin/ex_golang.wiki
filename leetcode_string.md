# ref
依 [leetcode String](https://leetcode.com/explore/interview/card/top-interview-questions-easy/127/strings/879/) 去解問題

# Reverse String
- 基本演算法是用 swap 的方式從前面交換

# reverse int
- 先換成 []int 再乘回去

# First Unique Character in a String
## version 1
- 找字串中第一個unique chr
- 用兩個 map 來過濾，
  - 第一個存single最早index ，如果重複就塞到第二個
  - 第二個用來過濾兩個以上的重複
- 再來用 
- 第二步驟則是把剩下指出現一次的拿出來看有沒有在 indFirst

## version 2
- 直覺只要拿 byte2time 存 hash，再用第二次去搜尋次數是一的

# Valid Anagram
檢查兩個字串是相似的(字母的出現次數均一致)
- 簡單想就是chr2time 一致就好
- 實際上只要用一個 hash ，把第一個出現的次數記好，for loop 第二個去減掉，剩下1就 delete，相似的話最後 hash 會是 len 0
- 另外可以注意，第二個字串如果出現超過或是不存在 hash 的字母，就直接 return

# Valid Palindrome
檢查字串中，英文字都是前後對稱的(忽略大小寫)
- 檢查 byte 是不是 alphanumeric 可以用 range
- 如果只有符號，就算是對稱

# Longest Common Prefix
看起來只能暴力解
- 可以先依據字串長短把短的放前面，比的時候比較快
- 中間不同就直接吐出，全部比過就把ind +1
- 如果只有單字串，就直接吐出