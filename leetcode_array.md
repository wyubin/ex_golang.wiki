# ref
依 [leetcode Array](https://leetcode.com/explore/interview/card/top-interview-questions-easy/92/array) 去解問題

# Remove Duplicates from Sorted Array
- int array 已經先 sort 過，需要把int非重複排序搬到前幾個
- 須注意當 ind 還在第一個的時候就應該先加第一個

# Best Time to Buy and Sell Stock II
- 在一個 ordered array 裡面可以進出多次，來產生收益，但賣出之後，只能買進下一個價錢
- think
  - 有兩種要賣掉 1.明天會跌 2.最後一天，當有買進時就獲利了結
  - 其他狀況如果沒買就要買進

# rotate array
- 將 array nums 中的 items 往後推 k 個 ind，並把後面的items 補到前面
- 先將 k / len(nums) 的餘數，利用餘數去操作
- 另一種不用找另一塊記憶體的方法是使用三次 reverse
    - 先整個 reverse
    - 前 k 個 reverse
    - 後面其他的 reverse

# Contains Duplicate
- 如果 array 裡面有重複的 element 就 return true，不然就 false
- 單純的問題

# Single Number
- 在 array 裡面找到單一的items，除了他以外，其他items都出現兩次
- 很直接的用 hash 去處理應該還好

# Intersection of Two Arrays II
- 輸出兩個 array 重複的 item，需要注意如果兩個 array 都有複數以上的重複，就要輸出複數的 item
- 比較好的方式是都 sort 過之後，用兩層 for loop 伴隨持續增加的 index 去做重複搜尋

# Plus One
- input 是一個都是個位整數的 array，輸出一個這個 array 組成的 int 再加一的 個位數array
- 注意最大位數的數字如果 == 10 要多加一位

# Move Zeroes
- 把 array 裡面的 0 移到 array 的最後，其他順序不變
- 最後一個如果是 0 就不用移
- golang 的 range 是 generator，會去 access 原來 array 的相對 index 的位置，因此如果會改到 array 則會拿到修改後的 value

# Two Sum
- 會給一個 target int，輸出在 array 中那兩個 index 的 sum == target 就可以
- 可以用一個 hash 來做暫存，key 存 target - array[ind] 作為 key，就可以在之後搜尋 hash 裡面有沒有相對解答

# Valid Sudoku
- 可以用空間換取時間