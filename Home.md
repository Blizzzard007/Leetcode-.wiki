Welcome to the Leetcode- wiki!

Best Time to Buy Stock 总结
Best Time to Buy Stock I: O(n*n)的算法就是 2个for循环，之后记录一下相差最大的那个。还有一个O(n)的算法就是，一个for循环，就可以解决
                          for(int i=0;i<prices.length;i++){
                               min = Math.min(prices[i],min);
                               maxProfit = Math.max(prices[i]-min,maxProfit)
                          }

Best Time to Buy Stock II:刚开始，我还在想用动态规划做，这道题用动态规划，是可以解的，但是这种一般可以交易无限次的，都是用贪心算法每次交易只要获利就抛售(让我联想到了Trapping Raining Water,每次多一个空格盛水的时候，都加上去)

Best Time to Buy Stock III:只能进行2次交易，找到最大利润的那个,第一次从前面往后面遍历，第二次从后面往前面遍历，在一个数组里面的第i个位置 从0到i 记录最大利润，从i到prices.length记录一下最大利润,到最后加起来,比较一下。注意 第一个数组的
            