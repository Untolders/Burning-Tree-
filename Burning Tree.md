Given the root of a binary tree and a target node, determine the minimum time required to burn the entire tree if the target node is set on fire. In one second, the fire spreads from a node to its left child, right child, and parent.

Note: The tree contains unique values.

Examples : 
```
Input: root = [1, 2, 3, 4, 5, 6, 7], target = 2
  
Output: 3
Explanation: Initially 2 is set to fire at 0 sec 
At 1 sec: Nodes 4, 5, 1 catches fire.
At 2 sec: Node 3 catches fire.
At 3 sec: Nodes 6, 7 catches fire.
It takes 3s to burn the complete tree.
```
```
Input: root = [1, 2, 3, 4, 5, N, 7, 8, N, N, 10], target = 10

Output: 5
Explanation: Initially 10 is set to fire at 0 sec 
At 1 sec: Node 5 catches fire.
At 2 sec: Node 2 catches fire.
At 3 sec: Nodes 1 and 4 catches fire.
At 4 sec: Node 3 and 8 catches fire.
At 5 sec: Node 7 catches fire.
It takes 5s to burn the complete tree.
```
Constraints:
1 ≤ number of nodes ≤ 105
1 ≤ node->data ≤ 105

```cpp
/*
class Node {
  public:
    int data;
    Node *left;
    Node *right;

    Node(int val) {
        data = val;
        left = right = NULL;
    }
};
*/

class Solution {
   int mx = 0;
    pair<int, bool> dfs(Node* root, int target){
        if(!root) return {0, false};
        auto [d, t] = dfs(root->left, target);
        auto [d2,t2] = dfs(root->right, target);
        if(root->data == target) {
            mx = max(d, d2);
            return{1, true};
        }
        if(!t && !t2){
            return {1+max(d, d2), false};
        }
        if(!t && t2){
            mx = max(mx, d+d2);
            return {d2+1, true};
        }
        if(t && !t2){
            mx = max(mx, d+d2);
            return {d+1, true};
        }
        throw "Kuch bhi";
    }
  public:
    int minTime(Node* root, int target) {
        // code here
        dfs(root, target);
        return mx;
    }
};
```
