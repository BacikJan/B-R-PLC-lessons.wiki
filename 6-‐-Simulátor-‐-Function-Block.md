# Automation Studio 6.7

## Simulátor

Simulátor (Standard PC) si pridáme ako novú HW konfiguráciu už známym spôsobom pomocou "Configuration view". Novú konfiguráciu si nazveme simulátor.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-87.png" width="850">

Z ponuky zvolíme "Standard PC".

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-88.png" width="350">

Následne sa nám vytvorí nová HW konfigurácia, ktorej grafická reprezentácia znázorňuje skicu notebooku. Dôležité je po vytvorení konfigurácie povoliť všetky firewalls a iné obmedzenia operačného systému a antivírusovej ochrany. Ak je všetko v poriadku, simulované PLC by malo byť okamžite v RUN-e.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-89.png" width="850">

Pri tejto HW konfigurácii nemeníme default IP adresu, ktorá je nastavená na 127.0.0.1, čo je lokálna IP adresa každej ethernetovej karty. Rovnako ako pri klasickom PLC si môžeme v konfiguráciu CPU zmeniť časovanie a rozloženie časových tried. Pre simuláciu to ale nie je potrebné a odporúčam nechať cyklické triedy v default nastavení.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-90.png" width="850">

Keďže sa jedná o novú konfiguráciu, jednotlivé programy si musíme manuálne priradiť do požadovaných cyklických tried.
Zároveň je potrebné povoliť OPC UA (Connectivity je automaticky pridané) a vytvoriť nového User-a ako pri klasickom PLC.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-91.png" width="850">

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-92.png" width="850">

Týmto je simulované PLC pripravené na používanie, stačí už iba rebuild a transfer programov. 

## Program BLIKAČ - použitie funkčného bloku TON

Pripravíme si nový package, do ktorého si vytvoríme jeden nový program v ladder-i a jeden nový program v štruktúrovanom texte.
Začneme s programom v LADDER, konkrétne si vytvoríme 3 nové premenné.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-93.png" width="850">

Na tomto mieste je dôležité podotknúť prečo sa vytvárajú premenné CASOVAC_1 a CASOVAC_2, ktoré sú typu funkčného bloku TON. Funkčný blok ako taký je virtuálny objekt, ktorý obsahuje kód a premenné, konkrétne vstupné, výstupné a interné premenné. Na rozdiel od funkcie, ktorá vráti stále tú istú hodnotu pre daný vstupný parameter a neuchováva žiadne dáta a medzi výpočty, funkčný blok potrebuje k svojmu fungovanie deklarovať pamäťové miesto. Je to práve z dôvodu ukladania si medzi výpočtov počas spracovanie svojho kódu. Zároveň názov premennej nám slúži ako identifikátor daného konkrétneho časovača. Ako vidíme, v tomto príklade ich máme 2 a bez označenia grafického znaku funkčného bloku TON v kóde by program nevedel, ktorý funkčný blok má v kóde spracovať.

Každý funkčný blok v LADDER-i má aj pomocné EN a ENO kontakty. EN je vstup, ktorý umožňuje povoliť/zakázať používanie funkčného bloku. ENO je status, či je blok povolený alebo zakázaný. Pri niektorých úlohách je táto funkcionalita potrebná. Pre našu úlohu nie, preto ich môžeme zrušiť. 

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-94.png" width="350">

Hotový program na blikanie LED vyzerá nasledovne:

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-95.png" width="350">

Len pre pripomenutie, časový formát sa zapisuje cez T#, napríklad takto: T#2s500ms.

Pre štruktúrovaný text potrebujeme, na rozdiel od programu v ladder-i, iba jeden časovač.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-96.png" width="550">

Hotový kód v ST vyzerá nasledovne:

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-97.png" width="350">









