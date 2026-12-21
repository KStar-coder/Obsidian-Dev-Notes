The **Greedy Exchange Argument Lemma** is a mathematical technique used to prove that a greedy algorithm produces an optimal solution.

The central idea is:

> If an optimal solution does not make the greedy choice, we can modify it to include the greedy choice without making the solution worse.

>In other words, we can exchange a decision made by an optimal solution with the greedy decision while preserving optimality.

Let's understand this step by step.

## The basic intuition

Suppose you have a problem where you need to make a sequence of choices.

- A greedy algorithm makes the locally best choice at every step.
- An optimal algorithm makes choices that produce the globally best answer.

The challenge is proving that the locally best choice is actually safe.

The exchange argument does exactly that.

We start with an optimal solution and gradually transform it into a solution that follows our greedy choices.

If we can do this without worsening the answer, our greedy algorithm must also be optimal.

1) <https://www.codechef.com/problems/TADELIVE?tab=statement>

### 2) #IBM OA

```cpp
/*Given an array of size N; and a target -> find the minimum number of operations needed to make all elements of array equal to target -> there are multiple targets in Q and each target is indivitual i.e once one target is completed, the array resets to it's original numbers before proceeding with the next number;
*/

#include <bits/stdc++.h>

using namespace std;

#define ll long long

void solve(vector<int> arr, const vector<int> &queries)
{
   int n = arr.size();

   sort(arr.begin(), arr.end());

   /*
       If target > all numbers in the array ->(target > max element of array)
       -> answer = target*n - sum; =>O(1)

       If target < all numbers in the array ->(target < min element of the array)
       -> answer = sum - target*n;
   */

   int sum = 0;

   vector<int> prefSum(n, 0);
   prefSum[0] = arr[0];
   for (int i = 1; i < n; i++)
   {
       prefSum[i] = prefSum[i - 1] + arr[i];
   }
   for (int i = 0; i < queries.size(); i++)
   {
       int ans = 0;
       int q = queries[i];

       // we can binary search to check for numbers < q and numbers > q in the array.
       // We also need prefix sum of the array to help us calculate the sum till ith index where till ith index, the elements are <q or > q

       int lessThenIndex = -1;
       int left = 0;
       int right = n - 1;
       while (left <= right)
       {
           int mid = left + (right - left) / 2;
           if (arr[mid] < q)
           {
               lessThenIndex = mid;
               left = mid + 1;
           }
           else
           {
               right = mid - 1;
           }
       }

       int greaterThenIndex = -1;
       left = 0;
       right = n - 1;
       while (left <= right)
       {
           int mid = left + (right - left) / 2;
           if (arr[mid] > q)
           {
               greaterThenIndex = mid;
               right = mid - 1;
           }
           else
           {
               left = mid + 1;
           }
       }

       int lessThenSum = (lessThenIndex != -1) ? prefSum[lessThenIndex] : 0;
       int greaterThenSum = (greaterThenIndex != -1) ? prefSum[n - 1] - prefSum[greaterThenIndex - 1] : 0;

       // less count and greater count will tell how many elements are less than and greater than q.
       // need this value to calculate the effect of q on elements smaller and larger than q.
       int lessCount = lessThenIndex + 1;
       int greaterCount = n - greaterThenIndex;

       ans += (q * lessCount) - lessThenSum;
       ans += greaterThenSum - (q * greaterCount);
       cout << ans << endl;
   }
}

int main()
{
   vector<int> arr = {1, 2, 3, 4, 5};
   vector<int> queries = {3, 2};

   solve(arr, queries);
   return 0;
}
```

3) <https://www.codechef.com/problems/SHOOT0>
### 3) #GoldmanSachs OA

```cpp
/*
In the icy realm of Antarctica, there is an annual gathering of penguins to celebrate the onset of winter. There are N male penguins and N female penguins attending the grand dance party this year.

In choosing their dance partners (partner is always from the opposite gender), penguins give the utmost importance to their partner's height.

Some penguins will only dance with a partner who is taller, while the other penguins will only dance with a partner who is shorter. No penguin will dance with a partner who is of the same height as themselves.

To indicate this preference, the height of a penguin is mentioned as a positive value if the penguin wishes to have a partner who is taller than themselves, and alternatively as a negative value if the penguin wishes to have a partner who is shorter than themselves.

To create harmony and joy at the grand dance, your task is to respect the wishes of each penguin and determine the maximum number of dancing pairs that can be formed. Each penguin can have, at most, one dancing partner.

Your goal is to pair as many of them as possible, in a way that fulfills their height preferenc
*/

#include <bits/stdc++.h>

using namespace std;

#define ll long long

int solve(vector<int> males, vector<int> females)
{
   int n = males.size();

   /*
   We can create a solution where we have 4 vectors, negative and positive male, negative and positive females.

   The negative male and positive female always have a chance to bond and vice versa giving us the maximum count
   */

   vector<int> posMale, negMale, posFemale, negFemale;

   for (int i = 0; i < n; i++)
   {
       if (males[i] < 0)
       {
           negMale.push_back(males[i]);
       }
       else
       {
           posMale.push_back(males[i]);
       }

       if (females[i] < 0)
       {
           negFemale.push_back(females[i]);
       }
       else
       {
           posFemale.push_back(females[i]);
       }
   }
   // sorting the negatives in descending and positives in ascending will give us the highest result here.

   sort(negMale.rbegin(), negMale.rend());
   sort(posMale.begin(), posMale.end());
   sort(negFemale.rbegin(), negFemale.rend());
   sort(posFemale.begin(), posFemale.end());

   int i = 0;
   int j = 0;
   int ans = 0;
   while (i < negMale.size() && j < posFemale.size())
   {
       if (abs(negMale[i]) > posFemale[j]) // its a jodi
       {
           ans++;
           i++;
           j++;
       }
       else
       {
           i++;
       }
   }

   i = 0;
   j = 0;

   while (i < posMale.size() && j < negFemale.size())
   {
       if (abs(negFemale[j]) > posMale[i]) // its a jodi
       {
           ans++;
           i++;
           j++;
       }
       else
       {
           j++;
       }
   }
   return ans;
}

int main()
{
   vector<int> males = {-1900, -2000, -2500, 1500, 1600, 2500, -2500};
   vector<int> females = {1800, -1550, 2200, -1550, 2100, -2500, -1700};
   cout << solve(males, females) << endl;
   return 0;
}
```

### 4) #Atlassian OA

```cpp
/*
You’re working on a simulation tool at Atlassian that manages a network of islands connected by bridges. Initially, every island is connected to every other island. Each island has an "importance value" associated with it.
A malicious agent, Alex (an Atlassian engineer), can destroy some bridges between islands, but only if the total destruction cost remains within a given budget. The cost to destroy the bridge between island i and island j is importance[i] * importance[j].
Your colleague Jordan (an Atlassian employee) lives on island 1 and enjoys visiting other islands. After Alex destroys some bridges optimally to disconnect the network, we want to determine how many islands Jordan can still access, including his own. Alex wants to minimize this number
🧩 Problem Statement: You are given:
An integer N — the number of islands.
An array A of length N, where A[i] is the importance of the i-th island (1-indexed).
A long integer C — the maximum total cost Alex can spend to destroy bridges.

Each island is initially connected to every other island. Your task is to compute the minimum number of islands (including island 1) that Jordan can access after Alex destroys bridges optimally (to minimize the size of the connected component that contains island 1).
🧾 Input:
First line: integer T — number of test cases.

For each test case:
Line 1: Two integers N and C.

Line 2: N integers A[1] A[2] ... A[N] — importance values.
📤 Output: For each test case, output the minimum number of islands (including island 1) Jordan can visit
*/

#include <bits/stdc++.h>

using namespace std;

#define ll long long

ll solve(vector<ll> arr, ll c)
{
   ll n = arr.size();

   // to remove an island i, we need to do the following calculation:
   /*
      ( arr[i]*arr[0] + i*arr[1] + ... + i*arr[n-1] ) - arr[i];

      => arr[i]* (arr[0] + arr[1] +...+arr[n-1] - arr[i];

      => arr[i]*(totalSum-arr[i]);
      so, we need the total sum of all the elements
   */
   ll totalSum = 0;
   for (auto it : arr)
   {
       totalSum += it;
   }

   // we do not need the first element so we are creating a new array without it.
   vector<ll> temp(arr.begin() + 1, arr.end());

   /*
       Now, for more than 1 island removal,
       formula for 2 islands -> (arr[i] + arr[j])*(sum-(arr[i]+arr[j])

       let arr[i]+...+arr[j] -> y where y is the sum of the nodes to be removed

       formula: y*(totalSum-y)

       -> This creates a parabola where TotalSum is constant. We need to find the minimum value
       for a parabola, we get the minimum value (0) when y = totalSum or y = 0;
       -> in this case, y has to be as close to totalSum as possible or as far away from totalSum as possible.
       -> To achieve this, we need to sort the array can calculate for every possible length of y where
       y-> smallest values from the beginning of size length and also y-> largest values from the end of size length
   */

   ll m = temp.size();
   sort(temp.begin(), temp.end());

   vector<ll> prefSum(m + 1, 0);

   for (ll i = 1; i <= m; i++)
   {
       prefSum[i] = prefSum[i - 1] + temp[i - 1];
   }
   ll ans = 0;
   for (ll length = 1; length <= m; length++)
   {
       // we will not remove node 1 so never take it into consideration. We start out j pointer from i = 1;
       ll partSum1 = prefSum[length];                  // sum of smallest values, first length number of values
       ll partSum2 = prefSum[m] - prefSum[m - length]; // sum of largest values, first length number of values.

       ll cost1 = partSum1 * (totalSum - partSum1); // general formula
       ll cost2 = partSum2 * (totalSum - partSum2); // general formula

       ll cost = min(cost1, cost2);

       if (cost <= c)
       {
           ans = length;
       }
   }
   return n - ans;
}

int main()
{
   int t;
   cin >> t;
   while (t--)
   {
       ll n, c;
       cin >> n >> c;

       vector<ll> arr(n, 0);

       for (ll i = 0; i < n; i++)
       {
           cin >> arr[i];
       }

       cout << solve(arr, c) << endl;
   }

   return 0;
}
```

### 5) #Atlassian OA String value sum

```cpp
/*
Atlassian has a text collaborative tool called Confluence. Let's assume the text editor gets an array of strings. Each string should be considered as a zero-indexed array of characters.

All characters within the strings will fall within the ASCII range of lowercase letters (a-z), with decimal values ranging from 97 to 122. These decimal values are known as ordinal values and will be denoted as ord[a] - 97, for instance.

Given an array of strings s = [s[0], s[1], ..., s[n-1]] and an integer m, we calculate a value of each s[i] of length len(s[i]) as:
[
value[i] = ord[s[i][0]]^m * ord[s[i][1]]^m
* ....... times ord[s[i][len(s[i])-1]]^m
]

Perform the calculation on each string, sum them up, and determine whether their sum is EVEN or ODD.
*/

#include <bits/stdc++.h>

using namespace std;

#define ll long long

void solve(vector<string> s)
{
   int n = s.size();

   int oddCount = 0;

   /*
       When m = 10^9; integer overflow and time complexity will explode; hence calculating actual value of vl is not good;

   -> only check if vl will be even or odd.

   -> (odd)^m ; m>=2 -> is always odd.
   -> odd*odd = odd;

   -> if even a single character is even; it means vl is even;

   -> for each string in an instant we know if vl is even or odd.

   -> How to know what will be the result of their final sum.

   -> even + even = even.

   -> odd + odd = even.

   ->even + odd. = odd.

   -> If you have vl coming odd -> odd number of times; then final sum will always be odd only

   */

   for (int i = 0; i < n; i++)
   {
       bool allOdd = true;

       for (int j = 0; j < s[i].size(); j++)
       {
           int num = (int)s[i][j]; // converting the character to int

           if (num % 2 == 0)
           {
               allOdd = false;
               break;
           }
       }
       if (allOdd)
       {
           oddCount++;
       }
   }

   if (oddCount % 2 != 0)
   {
       cout << "odd" << endl;
   }
   else
   {
       cout << "even" << endl;
   }
}

int main()
{
   int n;
   cin >> n;
   int m;
   cin >> m;
   vector<string> s(n);

   for (int i = 0; i < n; i++)
   {
       cin >> s[i];
   }

   // we do not need the value of m LOL!
   solve(s);
   return 0;
}
```

### 6) #Salesforce OA

```cpp
/*
In Salesforce's annual hackathon, employees from a team are ranked based on their efficiency scores. These scores are represented as an array. The team lead wants to analyze subgroups of employees to identify groups with specific characteristics.

Given:
- n employees in a team standing in a line.
- An array efficiency representing each employee's efficiency.
- An integer k (1 ≤ k ≤ n), representing the reference employee in the array.
Find the number of subarrays of odd lengths with a median equal to efficiency[k].
Note:
- A subarray is a sequence of consecutive elements of the array.
- The median of an array of odd length, say n, is the $(n+1)/2$th element of the array if sorted in non-decreasing order.
For example, the median of [2, 5, 4, 1, 1, 1, 6] of length 7 is 2, since upon sorting, the array becomes [1, 1, 1, 2, 4, 5, 6] and the $(7+1)/2=4$th element is 2.
Example
Input:
efficiency = [5, 3, 1, 4, 7, 7]
k = 4

efficiency[4] = 4

There are 4 odd-length subarrays with 4 as their median:
1. [4]
2. [1, 4, 7]
3. [5, 3, 1, 4, 7]
4. [3, 1, 4, 7, 7]
Output:
4
*/

#include <bits/stdc++.h>

using namespace std;

#define ll long long

int solve(vector<int> &arr, int k)
{
   int n = arr.size();

   int target = arr[k - 1]; // k is 1 based indexing here

   // arr[k-1] -> 0. elements lesser than arr[k-1] -> -1 and elements greater than arr[k-1] -> 1.
   // we are taking k-1 because k given in question is 1 based indexing
   /*
       We do not care about the elements. We only care about whether they are strictly smaller or strictly greater than arr[k-1].
       now, we calculate how many subarrays have the current prefix sum. we store the prefix sum in a hashmap and iterate the temp array.
       This algorithm also count the even length subarrays whose sum is 0

       -> We should only count odd length subarrays whose sum is 0

       General Algorithm. -> we travel from start till i -> prefix_sum = b[1] + b[2] + ………… + b[i]

       -> count = count + frequency(prefix_sum);
       frequency(prefix_sum)++;

       -> Changes to be done in this algorithm for it :-> If you are at odd index; and your prefix_sum==g
       -> then you need to search in past which even indices had their prefix_sum as g and vice versa.
       -> only they will contribute to 0-sum subarrays of odd-length;

   */
   vector<int> temp(n);

   for (int i = 0; i < n; i++)
   {
       if (arr[i] < target)
       {
           temp[i] = -1;
       }
       else if (arr[i] > target)
       {
           temp[i] = 1;
       }
       else
       {
           temp[i] = 0;
       }
   }

   unordered_map<int, int> oddIndexPrefixSum;
   unordered_map<int, int> evenIndexPrefixSum;

   evenIndexPrefixSum[0] = 1;

   int ans = 0;
   int prefixSum = 0;
   for (int i = 0; i < n; i++)
   {
       prefixSum += temp[i];
       if (i % 2 == 0)
       {
           if (oddIndexPrefixSum.find(prefixSum) != oddIndexPrefixSum.end())
           {
               ans += oddIndexPrefixSum[prefixSum];
           }
           evenIndexPrefixSum[prefixSum]++;
       }
       else
       {
           if (evenIndexPrefixSum.find(prefixSum) != evenIndexPrefixSum.end())
           {
               ans += evenIndexPrefixSum[prefixSum];
           }
           oddIndexPrefixSum[prefixSum]++;
       }
   }
   return ans;
}

int main()
{
   vector<int> arr = {5, 3, 1, 4, 7, 7};
   int k = 4;
   cout << solve(arr, k) << endl;
   return 0;
}
```


# Greedy Algorithm Important Article: 
Here is a very important greedy algorithm article [link](https://www.hackerearth.com/practice/algorithms/greedy/basics-of-greedy-algorithms/tutorial/)


### 6) #Google OA 

Given binary string = "011100001" we can flip 1 to 0 and 0 to 1 any number of times.

Apply the above operation such that the string does not contain "10" as a substring.

Return minimum number of such operations required.

Solution description: 

we require the string to be of the format: `"00000...111111"` So that no "10" is present

Here, we are using the prefix suffix concept of  [[Hashing]]  

- `pref[i]` = number of `1`s from index `0` to `i`. These must be flipped to `0`.
    
- `suff[i]` = number of `0`s from index `n-1` to `0`. These must be flipped to `1`.


We initialise the ans as `min(pref[n-1], suff[0])`.  It is the minimum cost to convert the entire string to 0 or 1.

`pref[n-1]`: Number of 1s that should be converted to 0 till the n-1th index to get the entire string as "111111111".
`suff[0]`: Number of 0s that should be converted to 1s till the 0th index starting from the end to get the entire string as "00000000".

```cpp

#include <bits/stdc++.h>

using namespace std;

int solve(string s)
{

	int n = s.size();
	
	vector<int> pref(n, 0), suff(n, 0);

	if (s[0] == '1')
	{
	
		pref[0] = 1;
	
	}
  

	for (int i = 1; i < n; i++)
	{
		pref[i] = pref[i - 1] + (s[i] == '1' ? 1 : 0);
	}
	
	if (s[n - 1] == '0')
	{
	
		suff[n - 1] = 1;
	
	}

for (int i = n - 2; i >= 0; i--)

	{
	
		suff[i] = suff[i + 1] + (s[i] == '0' ? 1 : 0);
	
	}

	int ans = min(pref[n - 1], suff[0]);
	
	for (int i = 0; i + 1 < n; i++)
	
	{
	
		ans = min(ans, pref[i] + suff[i + 1]);
	
	}
	
	return ans;

}

int main()
{
	string s = "111000101000";
	
	cout << solve(s) << endl;
	
	return 0;

}

```


### 7) #Intuit OA 

A salesperson must sell `n` items in a bag with random IDs. The salesperson can remove as many as `m` items from the bag. Determine the minimum number of different IDs the final bag can contain after performing, at most, `m` deletions.

### **Example**

```
n = 6
ids = [1, 1, 1, 2, 3, 2]
m = 2
```

Two possible actions that give the minimum 2 different IDs:

1. Remove 2 items with ID = 2, and the final bag will contain item `ids' = [1, 1, 1, 3]`.
    
2. Remove 1 item with ID = 2 and 1 item with ID = 3, and the final bag will contain item `ids' = [1, 1, 1, 2]`.
    

The minimum number of distinct IDs is **2**.

``` CPP
#include <bits/stdc++.h>

using namespace std;

int solve(vector<int> &arr, int m)
{
	int n = arr.size();
	  
	sort(arr.begin(), arr.end());
	
	int cnt = 1;
	
	vector<int> freq;
	
	for (int i = 0; i + 1 < n; i++)
	{
		if (arr[i] == arr[i + 1])
		{
			cnt++;
		}
		else
		{
			freq.push_back(cnt);
			cnt = 1;
		}	
	}
	sort(freq.begin(), freq.end());
	
	int i = 0;
	
	while (m - freq[i] > 0 && i < n)
	{
		m = m - freq[i];
		i++;
	}
	
	return freq.size() - i;
}

int main()
{

	vector<int> arr = {1, 1, 1, 2, 3, 2};
	int m = 2;
	cout << solve(arr, m) << endl;
	return 0;
}

```


### 8)  #Intuit OA Harry Potter 

## **Harry Potter and the Goblet of Fire**

A wizard tournament is being held at Hogwarts, and N wizards are auditioning for it. The Goblet of Fire will choose the wizards according to their primary and secondary spell skills. A wizard will advance to the tournament if there is no other wizard with strictly both higher primary and secondary skills at the same time than this one.

Your task is to calculate the number of wizards that will advance in the tournament.

**Input format:** The first line contains n-> number of wizards followed by 2 arrays of size n containing the skill of spell 1 and spell 2.

## **Example #1**

**Input**

```
2
1 2
2 3
```

**Output**

```
1
```


## **Example #2**

**Input**

```
3
1 2 3
3 2 1
```

**Output**

```
3
```

**Explanation**: All 3 wizards will advance in the tournament since there isn't a single wizard who's primary and secondary skills are strictly greater than the other 


```cpp
#include <bits/stdc++.h>

using namespace std;

int solve(vector<int> a, vector<int> b)
{
    int n = a.size();

    vector<pair<int, int>> p;

    for (int i = 0; i < n; i++)
    {
        p.push_back({a[i], b[i]});
    }

    // sorting on the basis of a in descending order
    sort(p.begin(), p.end(), greater<pair<int, int>>());

    // now, a is sorted in descending order
    // we need to traverse the pairs

    int ans = 0;
    int i = 0;
    int maxB = 0;
    while (i < n)
    {
        int j = i;

        // moving the j pointer till the first spells are not same
        while (j < n && p[j].first == p[i].first)
        {
            j++;
        }

        // now, j points to a[j] where a[j] < a[i] since we sorted in decreasing order

        // calculating the ans based on spell b from i to j-1
        // here from i to j-1, spell a is equal so the only wizard to qualify should have spell b larger than
        for (int k = i; k < j; k++)
        {
            if (maxB <= p[k].second)
            {
                ans++;
            }
        }

        // updating the maxB from i to j-1

        for (int k = i; k < j; k++)
        {
            if (maxB < p[k].second)
            {
                maxB = p[k].second;
            }
        }

        // updating the ith pointer
        i = j;
    }
    return ans;
}
int main()
{
    vector<int> a{1600, 4, 4, 4, 1, 2, 3, 0};
    vector<int> b{0, 5, 0, 0, 3, 2, 5, 1600};
    cout << solve(a, b) << endl;
    return 0;
}
```


### 9) Leetcode Mice 

There are two mice and `n` different types of cheese, each type of cheese should be eaten by exactly one mouse.

A point of the cheese with index `i` (**0-indexed**) is:

- `reward1[i]` if the first mouse eats it.
- `reward2[i]` if the second mouse eats it.

You are given a positive integer array `reward1`, a positive integer array `reward2`, and a non-negative integer `k`.

Return _**the maximum** points the mice can achieve if the first mouse eats exactly_ `k` _types of cheese._

**Example 1:**

**Input:** reward1 = [1,1,3,4], reward2 = [4,4,1,1], k = 2
**Output:** 15
**Explanation:** In this example, the first mouse eats the 2nd (0-indexed) and the 3rd types of cheese, and the second mouse eats the 0th and the 1st types of cheese.
The total points are 4 + 4 + 3 + 4 = 15.
It can be proven that 15 is the maximum total points that the mice can achieve.

**Example 2:**

**Input:** reward1 = [1,1], reward2 = [1,1], k = 2
**Output:** 2
**Explanation:** In this example, the first mouse eats the 0th (0-indexed) and 1st types of cheese, and the second mouse does not eat any cheese.
The total points are 1 + 1 = 2.
It can be proven that 2 is the maximum total points that the mice can achieve.



**Solution Description:** Here, we will create a vector<pair<int,int>>diff to store the difference between reward1 and reward2 along with their index i;
We then sort it in descending order which will give us the largest reward1-reward2 value at the first index. Since the pair also contains the index, we will get the first k indices of largest reward1 value!!!!!
now, from 0 to k-1, we iterate diff to calculate the reward1 values and from k to n-1 to calculate the reward2 values

```CPP
#include <bits/stdc++.h>

using namespace std;

int solve(vector<int> &a, vector<int> &b)
{
    int n = a.size();
    int m = b.size();
    unordered_map<int, int> mp;
    int cnt = 1;
    for (int i = 0; i < n; i++)
    {
        mp[a[i]] = cnt;
        cnt++;
    }
    vector<int> bb;
    for (int i = 0; i < m; i++)
    {
        if (mp.find(b[i]) != mp.end())
        {
            bb.push_back(mp[b[i]]);
        }
    }

    // now we find the LIS of B using binary search method of Striver
    vector<int> temp;
    temp.push_back(bb[0]);
    for (int i = 1; i < bb.size(); i++)
    {
        if (bb[i] > temp.back())
        {
            temp.push_back(bb[i]);
        }
        else
        {
            int index = lower_bound(temp.begin(), temp.end(), bb[i]) - temp.begin();
            temp[index] = bb[i];
        }
    }
    return a.size() - temp.size();
}

int main()
{
    vector<int> a = {1, 2, 3, 4, 5};
    vector<int> b = {2, 5, 6, 4, 9, 12};

    cout << solve(a, b) << endl;
    return 0;
}
```


### 10) #Paypal OA

One of the shops in HackerMall is offering discount coupons based on a puzzling problem. There are \(n\) tags where each tag has a value denoted by \(val[i]\).

A customer needs to choose the tags in such a way that the sum of values is even.

The goal is to find the maximum possible even sum of values of tags that can be chosen.

**Note:**

- It is guaranteed that there is at least one tag with an even value.
    
- The tags can have positive or negative values.
    
- It can be possible to choose no tags at all.


Solution description: 
- here, we choose all the even numbers and add them 
- We keep a track of all the odd number's count and it's sum as well.
- After iterating the loop, if we have more than one odd number in the array, then if the oddNumberCount is even, we add it to the even sum else we subtract the smallest odd number and from the oddSum and then add oddSum to evenSum.

> If it was multiplication instead of addition, we could not have solved it geedily and would have to use Dynamic Programming

```CPP
#include <bits/stdc++.h>
using namespace std;

int solve(const vector<int>&arr)
{
    int n = arr.size();
    
    int evenSum = 0;
    int oddSum  = 0;
    int oddCount = 0;
    int minOdd = INT_MAX;
    
    for(int i = 0; i<n; i++)
    {
        if(arr[i]>0)
        {
            if(arr[i]%2 == 0)
            {
                evenSum += arr[i];
            }
            else 
            {
                oddCount++;
                minOdd = min (minOdd, arr[i]);
                oddSum += arr[i];
            }
        }
    }
    
    if(oddCount%2 == 0)
    {
        evenSum += oddSum;
    }
    else
    {
        if(oddCount > 1)
        {
            oddSum -= minOdd;
            evenSum += oddSum;
        }
    }
    
    return evenSum;
}

int main()
{
   vector<int>arr = {2,3,6,-5,10,1,1};
   cout<<solve(arr)<<endl;

    return 0;
}
```


### 11) #Amazon  Leetcode medium

link: https://leetcode.com/problems/gas-station/
Analze the solution it is self explanatory  code


### 12) #Amazon OA 

Given two arrays “A” and “R” - pick a subset of elements from both the arrays such that min(A[i])*Sum(R[i]) is maximized.

Sum(R[i]) means the sum of the subset of R elements if more than 1 pair is chosen

Eg if a1 and a3 are chosen then subsequently r1 and r3 are chosen

ans => min(a1, a3) * (r1+r3) . . . .


**Solution Description: 
Here, we create a vector of pair<int,int> to keep the a[i] elements and the b[i] elements together because we need to calculate them together. 
After that, we  sort the vector \<pair> elements in ascending order so that while calculating for each index, we get the minimum a[i] directly. 
Suffix Positive R[i] -> sum of positive R elements from i to n-1
Suffix Negative R[i] -> sum of negative R elements from i to n-1.
These will help us instantly calculate the best R sum contributing to the current a[i]

Code: 
```cpp
#include <bits/stdc++.h>

using namespace std;

int solve(vector<int> &a, vector<int> &r)
{
    int n = a.size();

    vector<pair<int, int>> p;

    for (int i = 0; i < n; i++)
    {
        p.push_back({a[i], r[i]});
    }

    sort(p.begin(), p.end());

    vector<int> suffPositiveR(n, 0);
    vector<int> suffNegativeR(n, 0);

    suffPositiveR[n - 1] = r[n - 1] < 0 ? 0 : r[n - 1];
    suffNegativeR[n - 1] = r[n - 1] > 0 ? 0 : r[n - 1];

    for (int i = n - 2; i >= 0; i--)
    {
        if (r[i] >= 0)
        {
            suffPositiveR[i] = suffPositiveR[i + 1] + r[i];
            suffNegativeR[i] = suffNegativeR[i + 1];
        }
        else
        {
            suffNegativeR[i] = suffNegativeR[i + 1] + r[i];
            suffPositiveR[i] = suffPositiveR[i + 1];
        }
    }
    int ans = INT_MIN;
    for (int i = 0; i < n; i++)
    {
        if (a[i] < 0)
        {
            ans = max(ans, a[i] * suffNegativeR[i]);
        }
        else
        {
            ans = max(ans, a[i] * suffPositiveR[i]);
        }
    }
    return ans;
}

int main()
{

    vector<int> a = {1, 2, 4, 3, 5};
    vector<int> r = {5, -1, 10, -5, 15};

    cout << solve(a, r) << endl;

    return 0;
}
```


### 13) #Amazon OA

Amazon Shopping has `n` items in inventory. Each item has a rating that may be negative. The team wants to work on an algorithm that will suggest combinations of these items that customers might buy, or, _combos_ for short.

A combo is defined as a subset of the given `n` items. The total popularity of a combo is the sum of the popularities of the individual items in the combo.

Design an algorithm that can find the `k` combos with the highest popularities.

Two combos are considered different if they have a different subset of items.

Return an array of `k` integers where the `i`th denotes the popularity of the `i`th best combo. Combos should be returned arranged best to worst.

**Note:** You can have an empty subset as a combo as well. The popularity for such a subset is `0`.

## **Example**

**Input:**

```
n = 3
popularity = [3, 5, -2]
k = 3
```

**Output:**

```
[8, 6, 5]
```

**Explanation:**

All possible popularities of combos are:

`0, 3, 5, -2, 8, 3, 1, 6`

The best three combos have popularities `8, 6, and 5`.

The answer is `[8, 6, 5]`.

*Solution Description: 

Understanding :-> We are giving you an array B -> Find k subsets from this array such that their sum is maximum! 


Observation 1 :-> The subset with maximum sum is the sum of all positive elements of the array ; this way we easily find the 1st  ranker

Observation 2 :-> But we need the top K rankers -> How to find the second ranker -> Either add the smallest negative number(non-positive-> <=0) to your subset OR remove the smallest positive number from your subset ; subset ->1st ranker 

Observation 3 :-> Let's separate the positive and negative elements. Left bucket -> negative elements ; right bucket -> positive elements ; 1st ranker = max_sum = sum of all positive elements; all you can do is select a guy from right bucket and remove or select a guy from left bucket and add it 

Observation 4: ->  No matter from where you pick up ; sum will only decrease-> so take the absolute value of all the numbers given to you and whoever is the smallest in them:-> 2nd ranker =  you do 1st ranker - smallest number with absolute value; 

Question is now :-> Given an array of all >=0 numbers ; find the k smallest subsets. 

We will subtract these k smallest subsets one by one with our largest possible sum from the given array i.e sum of all positive numbers. 

> K smallest Subsets can be found by using min priority queue.-> g<int,int> <sum of subset,last index of subset>

We will also sort the given array first, to get the k smallest subsets 


Code: 

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<int> solve(const vector<int> &arr, int k)
{
    int n = arr.size();

    // taking the abs value of the arr elements for our algo to work
    vector<int> arrAbsolute;
    for (int i = 0; i < n; i++)
    {
        arrAbsolute.push_back(abs(arr[i]));
    }

    sort(arrAbsolute.begin(), arrAbsolute.end());

    // finding the k smallest subsets
    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> minheap;

    minheap.push({arrAbsolute[0], 0});
    vector<int> smallestSubsetsK;
    for (int i = 1; i <= k; i++)
    {
        int sum = minheap.top().first;
        int index = minheap.top().second;
        smallestSubsetsK.push_back(sum);
        minheap.pop();

        minheap.push({sum + arrAbsolute[index + 1], index + 1});                      // adding to the current sum
        minheap.push({sum - arrAbsolute[index] + arrAbsolute[index + 1], index + 1}); // removing the prev element
    }
    // now minHeap contains the k smallest subsets

    // first element will be the sum of all the positive elements
    int maxi = 0;
    for (int i = 0; i < n; i++)
    {
        maxi = max(maxi, maxi + arr[i]);
    }

    vector<int> ans;
    ans.push_back(maxi); // first element pushed. k-1 element remains

    for (int i = 0; i < k - 1; i++)
    {
        maxi -= smallestSubsetsK[i];
        ans.push_back(maxi);
    }

    return ans;
}

int main()
{
    vector<int> arr = {-10, -1, 1, 3, 5, 7};
    int k = 5;
    vector<int> ans = solve(arr, k);

    for (auto it : ans)
    {
        cout << it << " ";
    }
    cout << endl;

    return 0;
}
```



### 14) #Zscaler OA 

## **Problem Statement**

A financial services company is uploading documents to a compliance system for analysis. They use a chunking mechanism as below.

- Each document is divided into equal-sized packets.
    
- Documents are then divided and uploaded in "chunks" of packets. A chunk is defined as a contiguous collection of \(2^n\) packets, where \(n\) is any integer \(\geq 0\).
    
- After the document is divided into chunks, randomly selected chunks are uploaded until the entire document is completely uploaded.
    

There is one document that is partially uploaded, described in `uploadedChunks`. Determine the minimum number of chunks that are yet to be uploaded.

### **Example**

**Input:**

```
n = 2
uploadedChunks = [[1, 2]]
```

**Explanation:**

- The document has 5 packets and 1 chunk of \(2^1 = 2\) packets `[1, 2]` is already uploaded.
    
- The remaining 3 packets are uploaded in 2 chunks.
    
- The length of chunk 1 is \(2^1 = 2\) packets `[3, 4]`, and the length of chunk 2 is \(2^0 = 1\) packet `[5]`.
    

**Illustration:**

```
+---+---+---+---+---+
| 1 | 2 | 3 | 4 | 5 |
+---+---+---+---+---+
|Uploaded||Chunk 1||Chunk 2|
```

**Output:**

```
2
```


Solution description: Here, we are given ranges, in the above example , out of 5 packets , 2 packets are already uploaded. 3 remains. 

Question: Given an array of ranges. Find the range that is not included and calculate the cost. Cost:( number of elements in that range) * (Number of 1's in it's binary representation)

code : 
``` CPP
#include <bits/stdc++.h>
using namespace std;

int countSetBits(int n)
{
    int cnt = 0;

    while (n > 0)
    {
        if (n & 1)
            cnt++;

        n = n >> 1;
    }
    return cnt;
}

int solve(int chunks, vector<vector<int>> arr)
{
    int n = arr.size();

    vector<pair<int, int>> ranges;
    for (int i = 0; i < n; i++)
    {
        ranges.push_back({arr[i][0], arr[i][1]});
    }

    sort(ranges.begin(), ranges.end());

    int ans = 0;

    for (int i = 0; i < ranges.size(); i++)
    {
        if (i == 0)
        {
            int start = 1;
            int end = ranges[i].first - 1;

            if (start <= end)
            {
                int range = end - start + 1;
                ans += countSetBits(range);
            }
        }
        else if (i == ranges.size() - 1)
        {
            int start = ranges[i - 1].second + 1;
            int end = ranges[i].first - 1;

            if (start <= end)
            {
                int range = end - start + 1;
                ans += countSetBits(range);
            }

            start = ranges[i].second + 1;
            end = chunks;

            if (start <= end)
            {
                int range = end - start + 1;
                ans += countSetBits(range);
            }
        }
        else
        {
            int start = ranges[i - 1].second + 1;
            int end = ranges[i].first - 1;

            int range = end - start + 1;

            ans += countSetBits(range);
        }
    }
    return ans;
}

int main()
{
    int chunks = 10;
    vector<vector<int>> uploadedChunks = {{1, 2}, {9, 10}};

    cout << solve(chunks, uploadedChunks) << endl;

    return 0;
}
```

### 15) 