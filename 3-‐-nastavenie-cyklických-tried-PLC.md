# Automation studio 6.7

## PLC Configuration

Všetky nastavenia týkajúce sa nastavenia CPU PLC nájdeme v záložke "Physical view", pravý klik na PLC pre vyvolanie kontextového menu, a následne zvolíme "Configuration".

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-31.png" width="450">

Samotná karta "Configuration" nám umožňuje nastaviť rôzne periférie súvisiace priamo s PLC ako takým. Okrem vlastností súvisiacich s časovaním (Timing) a cyklickými triedami (Resources) tu nájdeme aj nastavenie systému, pamäte, rôznych serverových služieb a ďalších periférii, ktoré dané PLC ponúka.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-32.png" width="450">

## Cyklické triedy

Ešte pred tým, než začneme meniť časovanie PLC, pozrime sa aké je defaultné rozdelenie cyklických tried a čo všetko nám umožňuje konkrétny model PLC. 

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-33.png" width="450">

Okno "Softvér" reprezentuje rozdelenie pracovného taktu PLC na jednotlivé cyklické triedy a zároveň slúži na aktiváciu/deaktiváciu jednotlivých programov a knižníc v PLC. Programy, ktoré nie sú priradené žiadnej cyklickej triede, hoc v našom projekte existujú, sa nebudú vykonávať. V PLC sa vždy vykonávajú iba tie programy, ktoré sú priradené cyklickej triede. Keďže sme doteraz žiaden program nevytvorili, cyklické triedy existujú ale nemajú priradený žiaden program.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-34.png" width="850">

V tomto momente je dôležité si všimnúť jednotlivé časy vytvorených cyklických tried. V ďalšom kroku si vysvetlíme súvis medzi týmito časmi, konfiguráciou PLC a technickými údajmi PLC.

## Nastavenie cyklických tried

Začneme nastavením "Timing", ktorá slúži na nastavenie základného CPU taktu PLC. Defaultná hodnota je nastavená 1 000us. Je to ale najnižšie hodnota? Akú hodnotu môžem nastaviť?

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-35.png" width="850">

Na túto otázku najlepšie odpovie technická špecifikácia PLC, ktorú vieme nájsť v HELP-e.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-36.png" width="850">

V HELP-e vieme nájsť údaj "Shortest task class cycle time" pre všetky modely Compact-S PLC, v našom prípade je to model X20CP0483, ktorý udáva hodnotu tohto parametre 800us. Túto hodnotu môžeme použiť ako najmenší základný takt PLC pre náš projekt.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-37.png" width="450">

Čo je dôležité si všimnúť je zmena časov cyklických tried v záložke "Softvér". Jednotlivé časy už nie sú násobky pôvodného taktu 1 000us, ale zmenili sa na násobky taktu 800us. Takt CPU a čas cyklickej triedy sú teda pevne previazané.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-38.png" width="850">

O aký násob je cyklická trieda zväčšená nastavujem v záložke "Resources". 

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-39.png" width="450">

V tejto záložke vieme nastaviť čas každej cyklickej triedy, pričom platí, že tento čas je vždy násobok základného taktu, nie ľubovoľné číslo. Okrem samotného času cyklickej triedy môžeme nastaviť aj to, či chceme, a ak áno, akú veľkú toleranciu.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-40.png" width="250">

 Takto vieme nastaviť každú cyklickú triedu separátne. Po uložení sa nám zmeny automatický prenesú do okna "Softvér".

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-41.png" width="550">
