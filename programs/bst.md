---
title: Program bst.cpp
---

[Súbor na stiahnutie](./bst.cpp)

```cpp
#include <iostream>
#include <cassert>

typedef int dataType;

struct treeNode {
    /* uzol binárneho vyhľadávacieho stromu  */
    dataType data;      /* hodnota uložená v uzle */
    treeNode *parent;   /* rodič uzla, NULL v koreni */
    treeNode *left;     /* ľavé dieťa, NULL ak neexistuje */
    treeNode *right;    /* pravé dieťa, NULL ak neexistuje */
};

/* Samotná dynamická množina (obal pre používateľa). */
struct set {
    treeNode *root;  /* koreň stromu, NULL pre prázdny strom */
};

/* Funkcia inicializuje prázdny binárny vyhľadávací strom */
void init(set &s) {
    s.root = NULL;
}

/* Uvoľní pamäť pre strom s koreňom root */
void destroy(treeNode *root) {
    if (root != NULL) {
        destroy(root->left);
        destroy(root->right);
        delete root;
    }
}

/* Zlikviduje množinu s (uvoľní pamäť) */
void destroy(set &s) {
    destroy(s.root);
}

/* Ak v strome s koreňom root existuje uzol s kľúčom x,
 * vráti ho. Inak vráti NULL. */
treeNode *findNode(treeNode *root, dataType x) {
    treeNode *v = root;
    while (v != NULL && v->data != x) {
        if (x < v->data) {
            v = v->left;
        } else {
            v = v->right;
        }
    }
    return v;
}

/* Rekurzívna verzia */
treeNode *findNodeR(treeNode *root, dataType x) {
    if (root == NULL || x == root->data) {
        return root;
    } else if (x < root->data) {
        return findNodeR(root->left, x);
    } else {  // x > root->data
        return findNodeR(root->right, x);
    }
}

/* Zistí, či strom reprezentujúci množinu s
 * obsahuje uzol s kľúčom x. */
bool contains(set &s, dataType x) {
    return findNode(s.root, x) != NULL;
}

/* Funkcia vytvorí uzol s daným kľúčom
 * a rodičom, deti nastaví na NULL. */
treeNode *createBSTNode(dataType data, treeNode *parent) {
    treeNode *v = new treeNode;
    v->data = data;
    v->left = NULL;
    v->right = NULL;
    v->parent = parent;
    return v;
}

/* Vloží nový uzol s hodnotou x
 * na správne miesto podstromu zakoreneného v root */
void insertNode(treeNode *root, dataType x) {
    assert(root != NULL);
    if (x < root->data) {
        if (root->left == NULL) {
            root->left = createBSTNode(x, root);
        } else {
            insertNode(root->left, x);
        }
    } else {
        if (root->right == NULL) {
            root->right = createBSTNode(x, root);
        } else {
            insertNode(root->right, x);
        }
    }
}

/* Vloží do stromu pre množinu s nový uzol s kľúčom x */
void add(set &s, dataType x) {
    if (s.root == NULL) {
        // špeciálny prípad, keď vkladáme prvý uzol
        s.root = createBSTNode(x, NULL);
    } else {
        insertNode(s.root, x);
    }
}

/* Vráti uzol s minimálnym kľúčom v strome s koreňom v */
treeNode *minNode(treeNode *v) {
    assert(v != NULL);
    while (v->left != NULL) {
        v = v->left;
    }
    return v;
}

/* Vráti minimálnu hodnotu v množine s */
dataType min(set &s) {
    assert(s.root != NULL);
    return minNode(s.root)->data;
}

/* Vráti uzol, ktorý vo vzostupnom poradí uzlov
 * podľa kľúčov nasleduje za v.
 * Ak taký uzol neexistuje, vráti NULL. */
treeNode *successorNode(treeNode *v) {
    assert(v != NULL);
    if (v->right != NULL) {
        return minNode(v->right);
    }
    while (v->parent != NULL
            && v == v->parent->right) {
        v = v->parent;
    }
    return v->parent;
}


/* Zmaže zo stromu pre množinu s uzol s kľúčom x */
void remove(set &s, dataType x) {
    // Nájde uzol s hodnotou, ktorú treba vymazať.
    treeNode *v = findNode(s.root, x);
    // Skontrolujme, že požadovaný uzol existuje
    assert(v != NULL);

    // Nájde uzol *rm, ktorý sa reálne zmaže
    treeNode *rm;
    if (v->left == NULL || v->right == NULL) {
        rm = v;
    } else  {
        rm = successorNode(v);
        // Presunie kľúč uzla *rm do uzla *v
        v->data = rm->data;
    }
    // parent je rodič uzla rm (môže byť NULL)
    treeNode *parent = rm->parent;

    // ak má uzol rm dieťa, jeho rodičom bude rodič rm
    treeNode *child;
    if (rm->left != NULL) {
        child = rm->left;
    } else {
        child = rm->right;
    }
    if (child != NULL) {
        child->parent = parent;
    }

    // dieťa rm zavesíme pod rodiča rm
    if (parent == NULL) {
        s.root = child;
    } else if (rm == parent->left) {
        parent->left = child;
    } else if (rm == parent->right) {
        parent->right = child;
    }

    // rm už nie je v strome, uvoľníme jeho pamäť
    delete rm;
}

/* Vypíše podstrom s koreňom * root v poradí inorder */
void printInorder(treeNode *root) {
    if (root != NULL) {
        printInorder(root->left);
        std::cout << " " << root->data;
        printInorder(root->right);
    }
}

int main() {

    set s;
    init(s);

    std::cout << "Vkladame 2,5,3,10,7 do s." << std::endl;
    add(s, 2);
    add(s, 5);
    add(s, 3);
    add(s, 10);
    add(s, 7);

    std::cout << "Obsahuje s cisla 2 a 4?" << std::endl;
    std::cout << contains(s, 2) << std::endl;
    std::cout << contains(s, 4) << std::endl;

    std::cout << "Minimum s: " << min(s) << std::endl;;

    std::cout << "Vypis v inorder poradi" << std::endl;
    printInorder(s.root);
    std::cout << std::endl;

    std::cout << "Mazeme 2,5,10 z s." << std::endl;
    remove(s, 5);
    remove(s, 2);
    remove(s, 10);

    std::cout << "Vypis v inorder poradi" << std::endl;
    printInorder(s.root);
    std::cout << std::endl;

    destroy(s);
}
```
