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

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-34.png" width="450">

V tomto momente je dôležité si všimnúť jednotlivé časy vytvorených cyklických tried. V ďalšom kroku si vysvetlíme súvis medzi týmito časmi, konfiguráciou PLC a technickými údajmi PLC.