# Automation studio 6.7

## Správna konfigurácia

Ak máme pripravenú základnú hardvérovú konfiguráciu (komunikácia + vstupno-výstupné karty), môžeme túto konfiguráciu nahrať do fyzického PLC. Pred nahraním programu je dôležité byť prepnutý na tú hardvérovú konfiguráciu, ktorá zodpovedá nášmu reálnemu PLC.

## Pripojenie sa k PLC

Pre pripojenie sa PLC je potrebné otvoriť "Online Settings", ktoré sa nachádza pod záložkou "Online".

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-22.png" width="450">

V základnom okne sa nachádza preddefinované TCP spojenie na adresu 127.0.0.1, čo je východzia IP adresa pre pripojenie sa na simulátor.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-23.png" width="600">

Pre pripojenie sa k reálnemu PLC musíme vytvoriť nové TCP IP spojenie pomocou pravého kliku myšou. Vyberieme "Add TCP IP connection"

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-24.png" width="600">

a následne môžeme naše nové spojenie premenovať podľa potreby. Dôležité je zadať správnu IP adresu PLC, na ktoré sa chceme pripojiť, čo je v našom prípade 10.10.10.11.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-25.png" width="600">

Po vyvolaní kontextového menu pravou myšou klikneme na "Connect", ak je správne zadaná IP adresa a PLC pripojené, mali by sme vidieť stav PLC. Ak už bolo v PLC niečo nahrané, vo väčšine prípadov to bude RUN. Iné statusy znamenajú nie prevádzkový stav. Môže to byť SERV - servisný mód alebo BOOT - PLC bez nahraného runtime (OS).

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-26.png" width="600">

Alternatívna možnosť pripojenia sa je pomocou funkcie vyhľadávania aktívnych PLC na sieti.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-27.png" width="600">

## Build a transfer

Ak sme pripojený k PLC, ďalší krok je build nášho projektu a následný transfer do PLC. Na to slúžia ikonky BUILD, REBUILD a TRANSFER. 

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-28.png" width="850">

Ak ešte nemáme projekt zbuildovaný, zbuildujeme ho pomocou príkazu build. Ak v projekte nemáme žiadne chyby, po úspešnom builde nám Autoamtion Studio samé ponukne možnosť nahrať projekt do PLC.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-29.png" width="850">

Následne už len potvrdíme transfer a projekt sa nahrá do PLC a tasky z projektu sa začnú cyklicky vykonávať.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-30.png" width="450">