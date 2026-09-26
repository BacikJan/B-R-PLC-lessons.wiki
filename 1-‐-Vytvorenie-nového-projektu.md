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
