# Automation studio 6.7

## New project
Otvorte Automation Studio a vľavom hornom rohu vyberte New Project...

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-3.png" width="250">

Následne zvoľte názov projektu a cestu kam ho chcete uložiť

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-4.png" width="700">

V ďalšom kroku sa vytvára konkrétna hardvérová konfigurácia, v tomto prípade ju nazveme PLCv1 a bude obsahovať riadiace PLC X20CP0483.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-5.png" width="700">

PLC X20CP0483 vyhľadajte manuálne alebo si pomôžte filtrom, v tomto prípade je použitý filter s vyhľadávaním textu 83.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-6.png" width="700">

Ak v tomto kroku zlyhá "Next" a AS vypíše problém s chýbajúcou runtime verziou, je potrebné zrušiť vytváranie projektu a prv nainštalovať správny runtime. Zrušte pomocou Cancel vytváranie aktuálneho projektu a v hornej ponuke zvoľte Upgrades...

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-1.png" width="450">

Jednotlivé verzie runtimes sa nachádzajú v záložke Automation Runtimes. Pomocou filtra alebo manuálne nájdite X20CP04xx runtime a následne ho nainštalujte.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-2.png" width="700">

Po inštalácia sa môžete vrátiť k vytvorenie projektu a v kroku výberu controllera by sa už error s chýbajúcim runtime nemal zobraziť. Z ponuky Bus module zvoľte X20BB52 a pokračujte tlačidlom Finish.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-7.png" width="700">

Následne sa projekt vytvorí a uvidíte základné rozloženie pracovného okna s novým projektom.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-8.png" width="1000">

## Logical vs Configuration vs Physical view

Tieto 3 základné karty slúžia na správu jednotlivých logických celkov projektu.
* Physical view reprezentujue hardvérovú štruktúru PLC, jeho interných periférii a pripojených vstupno-výstupných zariadení.
* Logical view reprezentuje štruktúru všetkých softvérových knižníc, programov a vizualizácii vytvorených v rámci projektu.
* Configuration view slúži na správu rôznych hardvérových konfigurácii v rámci jedného projektu.

## Nastavenie komunikácie

Prvým krokom po vytvorení nového projektu je správne nastaviť komunikačné rozhranie PLC. Toto nastavenie sa vykonáva pomocou Physical view. V hardvérovom strome vyberiem ETH - ettherne a zvolíme Configuration. 

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-9.png" width="300">

V prípade ak máme PLC prepojené s PC pomocou routera, defaultnu možnosť "get IP address from DHCP server" nemeníme. Router pridelí PLC IP adresu automaticky.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-10.png" width="1000">

Ak máme PC a PLC prepojené priamo, čo je aj prípad zapojenia PLC v laboratóriu, zvolíme možnosť "enter IP address manually". Dôležité je poznať nastavenia ethernetovej karty priamo v PC. V laboratóriu je sieť počítača nastavená ako 10.10.10.0 s maskou 255.255.255.0. PC má pridelenú adresu 10.10.10.10, pre PLC volíme adresu 10.10.10.11.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-11.png" width="1000">

Uložíme zmeny a pokračujeme pridaním vstupno-výstupných kariet.

## Vstupno-výstupné karty

Existujú 2 spôsoby ako pridať hardvérový komponent do nášho projektu. V prvom spôsobe ostávame na karte Physical view a vpravo, na karte Toolbox, zadáme do vyhľadávacieho formuláru názov komponentu, ktorý hľadáme. V tomto prípade hľadáme vstupnú kartu X20DI8371, preto sme do vyhľadávania zadali časť jej názvu. Ak máme komponent vylistovaný, stačí ho chytiť a systémom drag and drop presunúť pod X2X zbernicu na karte Physical view. 

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-12.png" width="1000">

Ak sme kartu správne priradili, objaví sa hierarchicky na zbernici X2X.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-13.png" width="300">

Druhý spôsob je využiť Configuration View a súbor Hardware.hwl, na ktorý keď klikneme, otvorí sa nám okno s grafickou reprezentáciu nášho hardvéru. 

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-14.png" width="1000">

Rovnako ako v prvom kroku si vyhľadáme kartu, ktorú chceme pridať, a znova systémom drag and drop ju pripneme k PLC na miesto, kde sa aj fyzicky nachádza.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-15.png" width="1000">

Priradenie karty pod X2X zbernicu si môžeme skontrolovať opätovne vo Physical View.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-16.png" width="300">

## Vytvorenie alternatívnej hardvérovej konfigurácie

Nakoľko sa v laboratóriu nachádzajú dva rôzne konfigurácie PLC a vstupno-výstupných kariet, v tomto kroku si projekt rozšírime o druhú alternatívnu konfiguráciu. Na to využijeme okno Configuration view, ktoré už poznáme z predchádzajúceho kroku. Ako si môžeme všimnúť, keď sme kliknutí v Configuration view, v Toolbox-e sa nachádza iba jedna jediná položka a to Configuration. Systémom drag and drop ju presunieme do záložky Configuration view.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-17.png" width="1000">

Akonáhle položku Configuration presunieme, otvorí sa nám okno ako pri zakladaní nového projektu. V tomto prípade nazveme novú konfiguráciu PLCv2 a podľa predošlého postupu si zvolíme rovnaký typ PLC a príslušného Bus-u.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-18.png" width="700">

Po výbere PLC sa vytvorí nová konfigurácia s rovnakým PLC, ale prázdna, ako keď sme vytvorili prvú konfiguráciu v rámci nového projektu. Táto nová prázdna konfigurácia je samostatná entita, ktorá nesúvisí s predošlou konfiguráciu a všetko si pre túto konfiguráciu musíme samostatne nastaviť.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-19.png" width="1000">

Čo sa týka komunikácie, rovnako v nastavení ethernetu nastavíme pevnú adresu 10.10.10.11. Táto nová konfigurácia sa bude líšiť iba vstupno-výstupnou kartou, ktorá je v tomto prípade X20DMF320. 

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-20.png" width="1000">

Rovnakým postupom drag and drop ju priradíme k X2X zbernici.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-21.png" width="700">

Medzi jednotlivými konfigurácii sa mi vieme prepínať pomocou dvoj-kliku v záložke Configuration View. Vždy môže byť v projekte aktívna iba jedna jediná konfigurácia.
