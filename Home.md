Welcome to the Leetcode- wiki!

Best Time to Buy Stock 总结
Best Time to Buy Stock I: O(n*n)的算法就是 2个for循环，之后记录一下相差最大的那个。还有一个O(n)的算法就是，一个for循环，就可以解决
                          for(int i=0;i<prices.length;i++){
                               min = Math.min(prices[i],min);
                               maxProfit = Math.max(prices[i]-min,maxProfit)
                          }

Best Time to Buy Stock II:刚开始，我还在想用动态规划做，这道题用动态规划，是可以解的，但是这种一般可以交易无限次的，都是用贪心算法每次交易只要获利就抛售(让我联想到了Trapping Raining Water,每次多一个空格盛水的时候，都加上去)

Best Time to Buy Stock III:只能进行2次交易，找到最大利润的那个,第一次从前面往后面遍历，第二次从后面往前面遍历，在一个数组里面的第i个位置 从0到i 记录最大利润，从i到prices.length记录一下最大利润,到最后加起来,比较一下。注意 第一个数组的


2016 0619 和Joshua discuss! same tree 首先讨论的是DFS模板的问题
            DFS(){
            if(满足条件)
               处理结果
            DFS(n+1....)进入下一层函数调用
            }
          2.对于same tree的问题 首先明确几个特殊条件：假设存在2棵树pq, 如果p,q都为空的话,那么返回的结果是true. 如果任意一个为null，剩下一个不为null的话 ，就是返回false，最后再递归调用函数，判断p和q的左孩子和右孩子.
             

LeetCode: Recover tree 当我在定义节点的时候,在TreeNode的构造函数当中，多添加了一个left和right的节点的构造，但是leetcode1中就没有这样定义

`public class TreeNode {`
    `int val;`
    `TreeNode left;`
    `TreeNode right;`
    `public TreeNode(int val,TreeNode left,TreeNode right){`
        `this.val = val;`
        `this.left = left;`
        `this.right = right;`
    `}`
`} ` 
Leetcode中是这样定义的
public class TreeNode {
      int val;
      TreeNode left;
      TreeNode right;
      TreeNode(int x) { val = x; }
  }


二 链表的reverse
   
   无论是用python还是java或者说是用任意一种语言去实现链表的转置,都是新建一个current节点，把当前的current节点赋给head节点，之后不断的去移动head节点。包括双向链表的转置,要注意prev和next的设置。和单向链表的转置

2.1 对一个链表进行排序 Leetcode148
    第一次做到这个题目的时候,知道这个题目的基本思路就是，发现链表的中点,在中间切开，之后继续发现链表的中点，继续切开，是一个递归的过程，直到递归到最小的单元，只有2个元素，再去比较这2个元素的大小，所以写程序的时候要想，这里的递归出口是什么？比较大小的时候是在递归到最小单元的时候在比较吗？如果刚开始就比较，比较的标准又是什么。

    看完答案之后，我就有了清晰的答案，之前还在想写递归的程序 是第一次递归就比较了吗？这个和数组不一样，如果是第一次就拿一个元素出来比较实际上是不能确定谁在前，谁在后的，所以对于链表来说是不一样的？（其实我这个想法是错我的），说明 我对递归程序其实还不太理解，实际的程序应该是这样的。其中right在往下走的时候，就就已经走到最小的单元，最小的单元比较了之后，继续向上回溯

    ListNode mid;
    mid = findMiddle(head);
    ListNode right = sortList(mid.next);
    mid.next = null;
    ListNode left = sortList(head);
  
   这里的递归出口很好想,要进行排序的时候，至少是要有2个元素，所以说，这个程序的递归出口就是 if(head!=null&&head.next!=null)

   链表的sort和我自己想的又不一样,记住了,链表的排序就是创建一个dummyNode,创建另外一个结点tail等于这个dummyNode，比较链表1和链表2的第一个值，将小的那一个接在tail的后面

2.2 Next Permutation
    这道题的主要思路就是首先要明白，对于n个数，总共有n！可能，举个例子，如果这个string总共有4个数，所以组合总共有4!，所以对于一个组合，如果第一数固定的话，那么剩下的数,总共有(n-1)!种可能,所以如果有个permutation的数列，我们想求第九个数列是什么，我们就可以拿9和
(n-1)!进行运算, 9/(n-1)!  如果只有4个数，那么n=4,(n-1)!就是等于6
    9/6 = 1 所以说，第九个permutation是以2开头的,计算完了第一位的时候，我们现在要计算第二位了，这个时候，我们知道第一位是2，那么第二位是什么，这个时候 我们就需要做取模运算了，还是上面一个例子，我们对4个数的permutation，要计算出来第二位是什么,就可以这样来计算，9%6 =3，3除以2就是1，这个时候在我们的list里面以及remove了2，所以我们就取list里面index是1的元素.以此类推!

   总结:按照上面的方法，每次找到一位的时候用StringBuilder来append这样一个数,最后返回一个这样的String.

2.3 Combination Sum
    这道题的需要重点理解和运用的就是，如何处理含有target的参数,抽象出此类问题的描述就是:给你一个target,你如何找到一个关于list的集合，使得他们的和为target,这类问题，我原来的直接思路就是，先求出来list的集合，再把list中的元素一个一个加起来.但是这样的话过于繁琐,所以这类问题，一般都是递归问题，target直接在递归的过程中去减去某一个数。最后target等于0,就是递归出口。

2.4 Kth Largest Element in an Array
    这道题最简单的做法就是先排序，然后取第k大的一个数，但是还有很多种做法，比如使用堆排序，注意java中定义堆是怎么做的
    PriorityQueue<Integer> p = new PriorityQueue<Integer>();
    for(int i = 0 ; i < nums.length; i++){
            p.add(nums[i]);
            if(p.size()>k) p.poll();
        }
        return p.poll();//这样的时间复杂度是nO(logk)因为堆的高度是logk,当一个元素移出去的时候，还要比较堆中的2个元素，再去移动着2个元素，这样的话时间复杂度就是2nO(logk),time complexity的问题，需要仔细考虑。
之前想复杂了，我再想堆的操作到底应该是怎么操作，只要创建一个PriorityQueue的话，直接往里面加num[i]就可以了，然后poll出去。这道题当然还可以用快速排序来做，时间复杂度就变成了O(n)

2.5 LeetCode 329. Longest Increasing Path in a Matrix 这道题的思路非常明显就是上下左右 总共4个DFS函数，时间复杂度是n的squre乘以4的mn次方，因为最长的Increasing Path只有可能是m*n每次都是向下遍历了这么多



2.6 ugly number:判断一个数是的factor是有多个，比如2,3,5我原来是只放在一个while循环里面去处理,肯定会出问题，索性就换一下，换成while循环,while循环里面的条件一般都是% 因为这样可以判断是否被整除
    
public boolean isUgly(int num) {
        while(num!=0){
            if(num/2==0){
                num = num/2;
            }
            if(num/3==0){
                num = num/3;
            }
            if(num/5==0){
                num = num/5;
            }
        }
    }

 public boolean isUgly(int num) {
        if(num<=0)
        return false;
        
        
        while(num%2==0)
        num=num/2;
        while(num%3==0)
        num=num/3;
        while(num%5==0)
        num=num/5;
        if(num==0||num==1)
        return true;
        else 
        return false;
        }
   
2.7 Comparator的用法

int compare(Object obj1, Object obj2)
obj1 and obj2 are the objects to be compared. This method returns zero if the objects are equal. It returns a positive value if obj1 is greater than obj2. Otherwise, a negative value is returned.

By overriding compare(), you can alter the way that objects are ordered. For example, to sort in reverse order, you can create a comparator that reverses the outcome of a comparison.

    public int compare(Dog d, Dog d1){
      return d.age - d1.age;
   }
这样就是从小到大排序的，如果是是d1.age-d.age就是从大到小排序的

