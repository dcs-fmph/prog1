---
title: Program vyrazy.cpp
---

[Súbor na stiahnutie](./vyrazy.cpp)

```cpp
#include <cstdio>
#include <cctype>
#include <cassert>
#include <cstring>
#include <stack>
#include <vector>

/** Štruktúra pre jednu súčasť výrazu: znamienko alebo číslo */
struct token {
    char op;     // znamienko alebo medzera, ak ide o číslo
    double val;  // číselná hodnota, ak je op medzera
};

/** Funkcia vypíše postupnosť tokenov, každý v hranatých zátvorkách. */
void printTokens(const std::vector<token> & tokens) {
    for (int i = 0; i < (int)tokens.size(); i++) {
        if (tokens[i].op == ' ') {
            std::printf(" [val %g]", tokens[i].val);
        } else {
            std::printf(" [op %c]", tokens[i].op);
        }
    }
    std::printf("\n");
}

/** Funkcia vypíše postupnosť tokenov ako aritmetický výraz. */
void printTokenExpression(const std::vector<token> & tokens) {
    for (int i = 0; i < (int)tokens.size(); i++) {
        if (tokens[i].op == ' ') {
            std::printf(" %g", tokens[i].val);
        } else {
            std::printf(" %c", tokens[i].op);
        }
    }
    std::printf("\n");
}

/** Funkcia konvertuje výraz z reťazca na postupnosť tokenov. */
void tokenize(char * str, std::vector<token> & tokens) {
    tokens.clear();  // inicializujeme prázdnu postupnosť

    int strPos = 0;  // pozícia v rámci reťazca
    while (str[strPos] != 0) {  // kým nie sme na konci str
        if (isspace(str[strPos])) {  // preskakujeme biele znaky
            strPos++;
        } else if (isdigit(str[strPos]) || str[strPos] == '.') {
            // keď nájdeme cifru alebo bodku (začiatok čísla)
            double val;
            int skip;
            // načítame toto číslo pomocou sscanf, do skip uložíme počet znakov čísla
            sscanf(&(str[strPos]), "%lf%n", &val, &skip);
            // vytvoríme a uložíme token
            token newToken = {' ', val};
            tokens.push_back(newToken);
            // preskočíme všetky znaky čísla
            strPos += skip;
        } else {
            // spracovanie zátvoriek alebo operátora
            assert(strchr("+-/*()~", str[strPos]) != NULL);
            // vytvoríme a uložíme token
            token newToken = {str[strPos], 0};
            tokens.push_back(newToken);
            strPos++;
        }
    }
}

/** Funkcia aplikuje operátor uložený v opToken na čísla
* uložené v num1 a num2, výsledok uloží ako číslo do result.
* Unárny operátor sa aplikuje iba na num1. */
double applyOp(char op, double num1, double num2) {
    switch (op) {
    case '~':
        return -num1;
    case '+':
        return num1 + num2;
    case '-':
        return num1 - num2;
    case '*':
        return num1 * num2;
    case '/':
        return num1 / num2;
    default: // iné operátory nepovoľujeme.
        assert(false);
    }
}

/** Funkcia vyhodnotí a vráti hodnotou výrazu v postfixovom tvare. */
double evaluatePostfix(const std::vector<token> & tokens) {
    // zásobník, do ktorého ukladáme čísla
    std::stack<double> numberStack;
    
    for (int i = 0; i < (int)tokens.size(); i++) {
        // aktuálny token zo vstupu
        token curToken = tokens[i];
        if (curToken.op == ' ') {
            // čísla rovno ukladáme na zásobník
            numberStack.push(curToken.val);
        } else {
            // spracovanie operátora
            double num1, num2;
            // najskôr vyberieme 1 alebo 2 čísla zo zásobníka
            if (curToken.op == '~') {
                num1 = numberStack.top();
                numberStack.pop();
            } else {
                num2 = numberStack.top();
                numberStack.pop();
                num1 = numberStack.top();
                numberStack.pop();
            }
            // na operandy aplikujeme operátor
            double result = applyOp(curToken.op, num1, num2);
            // výsledné číslo uložíme na zásobník
            numberStack.push(result);
        }
    }
    // zo zásobníka vyberieme výsledné číslo
    double result = numberStack.top();
    numberStack.pop();
    // skontrolujeme, že zásobník je prázdny
    assert(numberStack.empty());
    return result;
}

/** Pomocná funkcia, ktorá vráti prioritu operátora.
* Argument right určuje, či ide o pravý z dvoch porovnávaných operátorov */
int priority(char op, bool right) {
    if (op == '#' || op == '(') return 0;
    if (op == '-' || op == '+') return 1;
    if (op == '*' || op == '/') return 2;
    if (op == '~' && !right) return 3;
    if (op == '~' && right) return 4;
    assert(false); // sem by sme sa nemali dostať
}

/** Skonvertuje infixový výraz infix do postfixovej formy */
void infixToPostfix(const std::vector<token> & infix, std::vector<token> & postfix) {
    // inicializuje výslednú postupnosť tokenov
    postfix.clear();

    // vytvoríme zásobník operátorov a na spodok dáme #
    std::stack<char> opStack;
    token curToken = {'#', 0};
    opStack.push(curToken.op);

    for (int i = 0; i < (int)infix.size(); i++) {
        // aktuálny token zo vstupu
        curToken = infix[i];
        if (curToken.op == ' ') {
            // čísla rovno skopírujeme do výstupu
            postfix.push_back(curToken);
        } else if (curToken.op == '(') {
            // začiatok zátvorky uložíme na zásobník
            opStack.push(curToken.op);
        } else if (curToken.op == ')') {
            // koniec zátvorky:
            // na výstup pridáme zo zásobníka operátory,
            // ktoré boli v zátvorke
            while (opStack.top() != '(') {
                token popped = {opStack.top(), 0};
                postfix.push_back(popped);
                opStack.pop();
            }
            opStack.pop();  // odstránime ľavú zátvorku
        } else {
            // spracovanie operátora:
            // na výstup pridáme zo zásobníka operátory s vyššou prioritou
            int p = priority(curToken.op, true);
            while (priority(opStack.top(), false) >= p) {
                token popped = {opStack.top(), 0};
                postfix.push_back(popped);
                opStack.pop();
            }
            // aktuálny operátor dáme na zásobník
            opStack.push(curToken.op);
        }
    }

    // zvyšné operátory presunieme zo zásobníka na výstup
    while (opStack.top() != '#') {
        token popped = {opStack.top(), 0};
        postfix.push_back(popped);
        opStack.pop();
    }
}

/** Pomocná funkcia, ktorá zo zásobníka vyberie
* jedno alebo dve čísla, aplikuje na nich operátor a výsledok uloží na zásobník. */
void processOp(std::stack<double> & numberStack, char op) {
    double num1, num2, result;
    // najskôr vyberieme 1 alebo 2 čísla zo zásobníka
    if (op == '~') {
        num1 = numberStack.top();
        numberStack.pop();
    } else {
        num2 = numberStack.top();
        numberStack.pop();
        num1 = numberStack.top();
        numberStack.pop();
    }
    // na operandy aplikujeme operátor
    result = applyOp(op, num1, num2);
    // výsledné číslo uložíme na zásobník
    numberStack.push(result);
}

/** Spočíta hodnotu výrau v infixovej forme,
 * kombinuje infixToPostfix a evaluatePostfix */
double evaluateInfix(const std::vector<token> & infix) {
    // zásobník, do ktorého ukladáme čísla
    std::stack<double> numberStack;

    // vytvoríme zásobník operátorov a na spodok dáme #
    std::stack<char> opStack;
    token curToken = {'#', 0};
    opStack.push(curToken.op);

    for (int i = 0; i < (int)infix.size(); i++) {
        // aktuálny token zo vstupu
        curToken = infix[i];
        if (curToken.op == ' ') {
            // čísla ukladáme na zásobník
            numberStack.push(curToken.val);
        } else if (curToken.op == '(') {
            // začiatok zátvorky uložíme na zásobník
            opStack.push(curToken.op);
        } else if (curToken.op == ')') {
            // koniec zátvorky:
            // spracujeme zo zásobníka operátory,
            // ktoré boli v zátvorke
            while (opStack.top() != '(') {
                processOp(numberStack, opStack.top());
                opStack.pop();
            }
            opStack.pop();  // odstránime ľavú zátvorku
        } else {
            // spracovanie operátora:
            // spracujeme zo zásobníka operátory s vyššou prioritou
            int p = priority(curToken.op, true);
            while (priority(opStack.top(), false) >= p) {
                processOp(numberStack, opStack.top());
                opStack.pop();
            }
            // aktuálny operátor dáme na zásobník
            opStack.push(curToken.op);
        }
    }

    // spracujeme zvyšné operátory zo zásobníka
    while (opStack.top() != '#') {
        processOp(numberStack, opStack.top());
        opStack.pop();
    }
    assert(opStack.top() == '#');
    opStack.pop();  // odstránime #
    assert(opStack.empty());  // zásobník operátorov musí byť prázdny
    
    // zo zásobníka vyberieme výsledné číslo
    double result = numberStack.top();
    numberStack.pop();
    // skontrolujeme, že zásobník je prázdny
    assert(numberStack.empty());
    // uvoľníme pamäť zásobníka čísel
    return result;
}

/** Pomocná funkcia, ktorá vráti, či token je koncom operandu v infixovej notácii */
bool isOperand(token curToken) {
    return curToken.op == ' ' || curToken.op == ')';
}

/** Funkcia, ktorá v infixovom výraze zmení unárne mínus na ~ */
void fixUnaryMinus(std::vector<token> & infix) {
    for (int i = 0; i < (int)infix.size(); i++) {
        if (infix[i].op == '-'
                && (i == 0 || !isOperand(infix[i - 1]))) {
            infix[i].op = '~';
        }
    }
}

/** Hlavný program načítava a vykonáva postupnosť príkazov tokenize, postfix, infix a end.
 * Príkaz tokenize tokenizuje a vypíše vstupný výraz.
 * Príkaz postfix načíta výraz v postfixovom formáte a vypíše jeho hodnotu.
 * Príkaz infix načíta výraz v infixovom formáte, upraví v ňom unárne - na ~.
 * prevedie ho do postfixového formátu, vyhodnotí postfixový výraz a naopokon
 * vyhodnotí aj priamo infixovú formu výrazu.  */
int main() {
    const int maxLine = 100;
    char command[maxLine];
    char expression[maxLine];

    while (true) {
        int ret = scanf("%s", command);
        if (ret < 1 || strcmp(command, "end") == 0) {
            break;
        } else if (strcmp(command, "tokenize") == 0) {
            fgets(expression, maxLine, stdin);
            std::vector<token> tokens;
            tokenize(expression, tokens);
            printf(" tokens:");
            printTokens(tokens);
        } else if (strcmp(command, "postfix") == 0) {
            fgets(expression, maxLine, stdin);
            std::vector<token> postfix;
            tokenize(expression, postfix);
            double value = evaluatePostfix(postfix);
            printf(" value: %g\n", value);
        }
        if (strcmp(command, "infix") == 0) {
            fgets(expression, maxLine, stdin);
            std::vector<token> infix;
            tokenize(expression, infix);
            fixUnaryMinus(infix);
            printf(" infix:");
            printTokenExpression(infix);
            std::vector<token> postfix;
            infixToPostfix(infix, postfix);
            printf(" postfix:");
            printTokenExpression(postfix);
            double value = evaluatePostfix(postfix);
            printf(" value of postfix: %g\n", value);
            double value2 = evaluateInfix(infix);
            printf(" value of infix: %g\n", value2);
        }
    }
}
```
