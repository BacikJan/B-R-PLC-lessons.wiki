# Automation Studio 6.7

## Transfer programu do PLC

"Najjednoduchší" spôsob ako overiť, či program funguje je pomocou priameho pripojenia LED a tlačidla a následného odskúšania. K tomu testu je ale potrebné v prvom kroku prepojiť naše vstupné a výstupné premenné s reálnym fyzickými vstupmi a výstupmi prídavných kariet. K tomuto účelu vo všeobecnosti slúži takzvaný "IO mapping". Vo všeobecnosti znamená, že cez "IO mapping" neprepájame iba vstupy a výstupy ale celkovo všetky dostupné registre PLC s našimi premennými. Tým pádom aj digitálny vstup je vo svojej podstate register, ktorému priradíme premennú.