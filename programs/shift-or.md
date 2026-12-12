---
title: Program shift-or.cpp
---

[Súbor na stiahnutie](./shift-or.cpp)

```cpp
/* Program Shift-Or,
 * bitový algoritmus na vyhľadávanie vzorky v texte,
 * z prednášky 24. */

#include <iostream>
#include <string>
#include <map>
#include <cassert>
#include <bitset>

int main() {
    // načítame vzorku a text
    std::string pattern, text;
    std::cout << "Enter pattern: ";
    std::getline(std::cin, pattern);
    std::cout << "Enter text: ";
    std::getline(std::cin, text);
    // overíme predpoklady na dĺžku vzorky a textu
    assert(pattern.length() > 0 && pattern.length() <= 32
           && text.length() >= pattern.length());

    // vytvoríme slovník masiek pre znaky vo vzorke
    std::map<char, unsigned int> masks;
    for (unsigned int i = 0; i < pattern.length(); i++) {
        char c = pattern[i];
        // ak znak ešte nie je v slovníku, pridáme mu masku 0
        if (masks.find(c) == masks.end()) {
            masks[c] = 0;
        }
        // pridáme bit na pozíciu i v maske pre znak c
        masks[c] |= 1u << i;
    }

    // počiatočný stav je 0
    unsigned int state = 0;
    // maska pre detekciu nájdenia vzorky (posledný bit vzorky)
    unsigned int done = 1u << (pattern.length() - 1);

    for (unsigned int i = 0; i < text.length(); i++) {
        // iterátor ukazuje na masku pre aktuálny znak textu
        auto it = masks.find(text[i]);
        if (it == masks.end()) {
            // ak znak nie je vo vzorke, stav sa vynuluje
            state = 0;
        } else {
            // posunieme stav doľava, pridáme jednotku
            // a aplikujeme masku pre aktuálny znak
            state = ((state << 1) | 1u) & it->second;
        }

        // vypíšeme stav po spracovaní aktuálneho znaku
        // binárny tvar sa vypíše pomocou triedy std::bitset
        std::cout << "State after processing character '"
                  << text[i] << "' at index " << i << ":\n  "
                  << std::bitset<32>(state) << std::endl;

        // ak v stave je nastavený bit pre posledný znak vzorky,
        // vzorka bola nájdená
        if (state & done) {
            std::cout << "Pattern found at index "
                      << i - pattern.length() + 1
                      << std::endl;
        }
    }
}
```
