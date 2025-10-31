# Activity-8-BinarySearchTrees

Task 1: 
          1
           \
            5
           / \
          2   9
           \  / \
            4 6 10
           /   \
          3     8
Values smaller than a node go to the left.
Values greater than a node go to the right.

Task 2: In a well-balanced binary search tree with 1,000 values, the maximum number of steps to search for a value is approximately log₂(1000) ≈ 10 steps

Task 3:
Algorithm FindMax(root)
    while (root->right is not NULL)
        root = root->right
    return root->data
End Algorithm
Greatest value being in the rightmost node.

Task 4: 
#include <iostream>
using namespace std;

struct Node {
int data;
Node* left;
Node* right;
};

Node* createNode(int value) {
Node* newNode = new Node();
newNode->data = value;
newNode->left = newNode->right = nullptr;
return newNode;
}

Node* insert(Node* root, int value) {
if (root == nullptr) {
cout << "Inserting " << value << " as a new node." << endl;
return createNode(value);
}
if (value < root->data) {
cout << "Inserting " << value << " to the LEFT of " << root->data << endl;
root->left = insert(root->left, value);
}
else {
cout << "Inserting " << value << " to the RIGHT of " << root->data << endl;
root->right = insert(root->right, value);
}
return root;
}

void inorder(Node* root) {
if (root != nullptr) {
inorder(root->left);
cout << root->data << " ";
inorder(root->right);
}
}

int main() {
int arr[] = {1, 5, 9, 2, 4, 10, 6, 3, 8};
int n = sizeof(arr) / sizeof(arr[0]);
Node* root = nullptr;


cout << "Starting BST insertion process..." << endl;
for (int i = 0; i < n; i++)
    root = insert(root, arr[i]);

cout << "Inorder traversal of the Binary Search Tree: ";
inorder(root);
cout << endl;

return 0;


}

video: https://youtu.be/cnTDF9n8cRU

