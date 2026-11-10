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




