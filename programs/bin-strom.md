---
title: Program bin-strom.cpp
---

[Súbor na stiahnutie](./bin-strom.cpp)

```cpp
/* Program na vytvorenie úplného binárneho stromu zadanej výšky
 * a jeho vypísanie v troch poradiach.
 */
#include <iostream>
#include <cassert>

/* Typ prvkov ukladaných v uzloch binárneho stromu */
typedef int dataType;

/* Uzol binárneho stromu */
struct treeNode {
    // hodnota uložená v uzle
    dataType data;

    // smerníky na deti
    treeNode *left, *right;
};

/* Vytvorí uzol binárneho stromu */
treeNode *createNode(dataType data,
                     treeNode *left, treeNode *right) {
    treeNode *v = new treeNode;
    v->data = data;
    v->left = left;
    v->right = right;
    return v;
}

/* Funkcia pre výpis hodnoty typu dataType */
void printDataType(dataType data) {
    std::cout << data << " ";
}

/* Vypíše podstrom s koreňom *root v poradí preorder */
void printPreorder(treeNode *root) {
    if (root != NULL) {
        printDataType(root->data);
        printPreorder(root->left);
        printPreorder(root->right);
    }
}

/* Vypíše podstrom s koreňom *root v poradí inorder */
void printInorder(treeNode *root) {
    if (root != NULL) {
        printInorder(root->left);
        printDataType(root->data);
        printInorder(root->right);
    }
}

/* Vypíše podstrom s koreňom *root v poradí postorder */
void printPostorder(treeNode *root) {
    if (root != NULL) {
        printPostorder(root->left);
        printPostorder(root->right);
        printDataType(root->data);
    }
}

/* Zlikviduje podstrom s koreňom *root (uvoľní pamäť) */
void destroyTree(treeNode *root) {
    if (root != NULL) {
        destroyTree(root->left);
        destroyTree(root->right);
        delete root;
    }
}

/* Spočíta výšku podstromu s koreňom * root.
 * Pre root == NULL vráti -1. */
int height(treeNode * root) {
    if (root == NULL) {
        return -1;
    }
    // rekurzívne spočíta výšku ľavého a pravého podstromu
    int hLeft = height(root->left);
    int hRight = height(root->right);
    // vráti max(hLeft, hRight) + 1
    if (hLeft >= hRight) {
        return hLeft + 1;
    } else {
        return hRight + 1;
    }
}

/* Vytvorí plný binárny strom výšky height
 * s dátami uzlov count, count + 1, ... */
treeNode *createFullTree(int height, int &count) {
    if (height == -1) {
        return NULL;
    }
    treeNode *v = createNode(count, NULL, NULL);
    count++;
    v->left = createFullTree(height - 1, count);
    v->right = createFullTree(height - 1, count);
    return v;
}

int main() {
    int treeHeight;
    std::cout << "Zadajte vysku stromu: ";
    std::cin >> treeHeight;

    int count = 1;
    treeNode *root = createFullTree(treeHeight, count);

    std::cout << "Vyska vytvoreneho stromu: " << height(root) << std::endl;
    std::cout << "Inorder: ";
    printInorder(root);
    std::cout << std::endl;
    std::cout << "Preorder: ";
    printPreorder(root);
    std::cout << std::endl;
    std::cout << "Postorder: ";
    printPostorder(root);
    std::cout << std::endl;

    destroyTree(root);
}
```
