---
title: Program vyrazy-strom.cpp
---

[Súbor na stiahnutie](./vyrazy-strom.cpp)

```cpp
/** Program s aritmetickými výrazmi a stromami z prednášky 21.
 *
 * Program načíta z konzoly výraz v postfixovom tvare,
 * konvertuje ho na binárny strom, vypočíta jeho hodnotu
 * a vypíše ho v inorder, preorder a postorder poradí.
 */
#include <cstdio>
#include <cctype>
#include <cassert>
#include <cstring>
#include <stack>
#include <vector>

struct token {
    char op;      // operátor alebo medzera
    double val;   // hodnota ak op je medzera
};
// typ pre dáta uložené v uzloch stromu
typedef token dataType;

// uzol binárneho stromu
struct treeNode {
    // data uložené v uzle
    dataType data;

    // smerníky na podstromy
    treeNode *left, * right;
};

/** Funkcia vráti nový uzol pre operátor */
treeNode *createOp(char op, treeNode *left, treeNode *right) {
    treeNode *v = new treeNode;
    v->left = left;
    v->right = right;
    v->data.op = op;
    return v;
}

/** Funkcia vráti nový uzol pre číslo */
treeNode *createNum(double val) {
    treeNode *v = new treeNode;
    v->left = NULL;
    v->right = NULL;
    v->data.op = ' ';
    v->data.val = val;
    return v;
}

/** Funkcia konvertuje výraz z reťazca na postupnosť tokenov. */
void tokenize(char *str, std::vector<token> &tokens) {
    tokens.clear();  // inicializujeme prázdnu postupnosť

    int strPos = 0;  // pozícia v rámci reťazca
    while (str[strPos] != 0) {  // kým nie sme na konci str
        if (std::isspace(str[strPos])) {  // preskakujeme biele znaky
            strPos++;
        } else if (std::isdigit(str[strPos]) || str[strPos] == '.') {
            // keď nájdeme cifru alebo bodku (začiatok čísla)
            double val;
            int skip;
            // načítame toto číslo pomocou sscanf,
            // do skip uložíme počet znakov čísla
            std::sscanf(&(str[strPos]), "%lf%n", &val, &skip);
            // vytvoríme a uložíme token
            token newToken = {' ', val};
            tokens.push_back(newToken);
            // preskočíme všetky znaky čísla
            strPos += skip;
        } else {
            // spracovanie zátvoriek alebo operátora
            assert(std::strchr("+-/*()~", str[strPos]) != NULL);
            // vytvoríme a uložíme token
            token newToken = {str[strPos], 0};
            tokens.push_back(newToken);
            strPos++;
        }
    }
}

/** Funkcia konvertuje výraz v postfixovom tvare na strom */
treeNode *postfixToTree(const std::vector<token> &tokens) {
    // zásobník, do ktorého ukladáme korene podstromov
    std::stack<treeNode *> treeStack;

    for (int i = 0; i < (int)tokens.size(); i++) {
        // aktuálny token zo vstupu
        token curToken = tokens[i];

        if (curToken.op == ' ') {
            // ak máme číslo: vytvoríme list a uložíme na zásobník
            treeStack.push(createNum(curToken.val));
        } else {
            // spracovanie operátora
            // najskôr vyberieme 2 podstromy zo zásobníka
            treeNode *right = treeStack.top();
            treeStack.pop();
            treeNode *left = treeStack.top();
            treeStack.pop();
            // vytvoríme nový koreň,
            // ktorý bude ich rodičom a vložíme na zásobník
            treeStack.push(createOp(curToken.op, left, right));
        }
    }

    // zo zásobníka vyberieme výsledný strom
    treeNode *result = treeStack.top();
    treeStack.pop();

    // skontrolujeme, že zásobník je prázdny
    assert(treeStack.empty());

    return result;
}

/** Funkcia spočíta hodnotu výrazu reprezentovaného stromom */
double evaluateTree(treeNode *root) {
    assert(root != NULL);
    if (root->data.op == ' ') {
        return root->data.val;
    } else {
        double valLeft = evaluateTree(root->left);
        double valRight = evaluateTree(root->right);
        switch (root->data.op) {
        case '+':
            return valLeft + valRight;
        case '-':
            return valLeft - valRight;
        case '*':
            return valLeft * valRight;
        case '/':
            return valLeft / valRight;
        default:
            assert(false);
        }
    }
    return 0; // nedosiahnuteľný príkaz
}

/** Funkcia uvoľní pamäť daného stromu */
void destroyTree(treeNode *root) {
    if (root != NULL) {
        destroyTree(root->left);
        destroyTree(root->right);
        delete root;
    }
}

/** Funkcia vypíše aritmetický výraz v inorder poradí */
void printInorder(treeNode *root) {
    if (root->data.op == ' ') {
        std::printf("%g", root->data.val);
    } else {
        std::printf("(");
        printInorder(root->left);
        std::printf(" %c ", root->data.op);
        printInorder(root->right);
        std::printf(")");
    }
}

/** Funkcia vypíše aritmetický výraz v preorder poradí */
void printPreorder(treeNode *root) {
    if (root->data.op == ' ') {
        std::printf("%g ", root->data.val);
    } else {
        std::printf("%c ", root->data.op);
        printPreorder(root->left);
        printPreorder(root->right);
    }
}

/** Funkcia vypíše aritmetický výraz v postorder poradí */
void printPostorder(treeNode *root) {
    if (root->data.op == ' ') {
        std::printf("%g ", root->data.val);
    } else {
        printPostorder(root->left);
        printPostorder(root->right);
        std::printf("%c ", root->data.op);
    }
}


int main() {
    // načítame postfixový výraz do reťazca
    const int maxLine = 100;
    char expression[maxLine];
    std::fgets(expression, maxLine, stdin);
    // tokenizujeme výraz
    std::vector<token> postfix;
    tokenize(expression, postfix);
    // výraz konvertujeme na strom
    treeNode *root = postfixToTree(postfix);
    // spočítame hodnotu výrazu
    double value = evaluateTree(root);
    std::printf(" value: %g\n", value);
    // vypíšeme vo všetkých troch notáciách
    std::printf(" inorder: ");
    printInorder(root);
    std::printf("\n preorder: ");
    printPreorder(root);
    std::printf("\n postorder: ");
    printPostorder(root);
    std::printf("\n");
    // uvoľníme pamäť
    destroyTree(root);
}
```
