# 2016左程云 算法讲解  Chapter1-Q1   俄国沙皇问题

标签（空格分隔）： 算法 dp 俄国沙皇 最长递增子序列

> 1. 给定一个 N*2 的二维数组， 看作是一个个二元组， 例如[[a1,b1],[a2,b2],[a3,b3]]，
规定： 一个如果想把二元组甲放在二元组乙上， 甲中的 a 值必须大于乙中的 a 值， 甲中的 b
值必须大于乙中的 b 值。 如果在二维数组中随意选择二元组， 请问二元组最多可以往上摞
几个？
例如： [[5,4],[6,4],[6,7],[2,3]], 最大数量可以摞 3 个， [2,3] => [5,4] => [6,7]
要求： 实现时间复杂度 O(N*logN)的解法

**算法原型：最长递增子序列**

 1. O(N<sup>2</sup>)
 建立备用数组h,h记录遍历到i时，以arr[i]的最长递增子序列的个数
```
public static int getResult(int[] arr,int n){
        int[] h = new int[n];//准备备用数组
        for(int i=0;i<n;i++)//遍历arr[i]
        {
        	int len=1;
        	for(int j=0;j<i;j++)
        	{
        		//遍历arr[i]之前的所有数，选取以arr[j]为基础的最大值作为h[i]
        		if(arr[j]<arr[i])
        			len = Math.max(h[j]+1,len);
        	}
        	h[i] =len;
        }
        
        //求h中的最大值即最大序列长度的最大值
        int max = 1;
        for(int i=0;i<n;i++)
        	if(max<h[i])
        		max = h[i];
        
        return max;
        
    }
```
----------


 2. O(N*logN)
 建立备用数组h[j],h[j]记录遍历到i时，长度为j的子序列的最小结尾数
具体步骤：
遍历arr[i],找出h中第一个大于arr[i]的值h[j]  ***二分查找*** ，并替换h[j]，则j+1即为以arr[i]结尾最长序列的个数
如果h中所有有效数均小于arr[i],则h向后扩展一位，值为arr[i]

```
public static int getResult(int[] arr,int n){
        int[] h = new int[n];//准备备用数组
        h[0]=arr[0];
        int max = 1;
        int right = 0;//h的有效位
        for(int i=1;i<n;i++)//遍历arr[i],用二分法查找第一个小于arr[i]的h[j]
        {
        	int l=0;
        	int r=right;
        	while(l<=r){
        		int m = (l+r)/2;
        		if(h[m]<arr[i])
        			l = m+1;
        		else
        			r = m-1;
        	}
        	right = Math.max(right,l);//跳出循环则必有l>r
        	h[l]=arr[i];
        	max = Math.max(max,l+1);
        }
        
       
        return max;
        
    }
```

> **回归原题->基本思路**：先将二维数组按a进行升序排列，当a相等时，将b进行降序排列，以保证b<sub>j+1</sub>>b<sub>j</sub>时一定有a<sub>j+1</sub>>a<sub>j</sub>,如果b也按升序排列,则有可能出现a<sub>j+1</sub>=a<sub>j</sub>的情况

```
public static int getResult(int[][] arr){
        //根据a进行升序排序,b进行降序排序
        int n = arr.length;
        for(int i=0;i<n;i++)
        {
        	for(int j=0;j<n-1-i;j++)
        	{
        		if(arr[j][0]>arr[j+1][0]||(arr[j][0]==arr[j+1][0]&&arr[j][1]<arr[j+1][1]))
        		{
        			int temp0 = arr[j][0];
        			arr[j][0] = arr[j+1][0];
        			arr[j+1][0] = temp0;
        			int temp1 = arr[j][1];
        			arr[j][1] = arr[j+1][1];
        			arr[j+1][1] = temp1;
        			
        		}
        	}
        }
    //排序后问题可转换成求最长递增子序列
        int[] h = new int[n];//准备备用数组
        h[0]=arr[0][0];
        int max = 1;
        int right = 0;//h的有效位
        for(int i=1;i<n;i++)//遍历arr[i],用二分法查找第一个小于arr[i]的h[j]
        {
        	int l=0;
        	int r=right;
        	while(l<=r){
        		int m = (l+r)/2;
        		if(h[m]<arr[i][1])
        			l = m+1;
        		else
        			r = m-1;
        	}
        	right = Math.max(right,l);//跳出循环则必有l>r
        	h[l]=arr[i][1];
        	max = Math.max(max,l+1);
        }
        return max;
        
    }
```