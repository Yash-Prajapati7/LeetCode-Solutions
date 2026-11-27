Leetcode Question : [Maximum Number of Items from Sale I](https://leetcode.com/problems/maximum-number-of-items-from-sale-i/)

### Java

```java
class Solution {
    public int maximumSaleItems(int[][] items, int budget) {
        int n = items.length;
        int minPrice = Integer.MAX_VALUE;
        int[] dp = new int[budget + 1];

        for (int i = 0; i < n; i++) {
            int price = items[i][1];
            minPrice = Math.min(minPrice, price);

            // Count freebies for item i on the fly
            int freebies = 0;
            for (int j = 0; j < n; j++) {
                if (i != j && items[j][0] % items[i][0] == 0) {
                    freebies++;
                }
            }

            // Immediately update 0/1 Knapsack DP
            int value = 1 + freebies;
            for (int c = budget; c >= price; c--) {
                dp[c] = Math.max(dp[c], dp[c - price] + value);
            }
        }

        // Spend any remaining budget on the cheapest item
        int maxItems = 0;
        for (int c = 0; c <= budget; c++) {
            maxItems = Math.max(maxItems, dp[c] + (budget - c) / minPrice);
        }

        return maxItems;
    }
}
```

### C++

```cpp
using namespace std;

class Solution {
public:
    int maximumSaleItems(vector<vector<int>>& items, int budget) {
        int n = items.size();
        int minPrice = INT_MAX;
        vector<int> dp(budget + 1, 0);

        for (int i = 0; i < n; i++) {
            int price = items[i][1];
            minPrice = min(minPrice, price);

            // Count freebies for item i on the fly
            int freebies = 0;
            for (int j = 0; j < n; j++) {
                if (i != j && items[j][0] % items[i][0] == 0) {
                    freebies++;
                }
            }

            // Immediately update 0/1 Knapsack DP
            int value = 1 + freebies;
            for (int c = budget; c >= price; c--) {
                dp[c] = max(dp[c], dp[c - price] + value);
            }
        }

        // Spend any remaining budget on the cheapest item
        int maxItems = 0;
        for (int c = 0; c <= budget; c++) {
            maxItems = max(maxItems, dp[c] + (budget - c) / minPrice);
        }

        return maxItems;
    }
};
```
