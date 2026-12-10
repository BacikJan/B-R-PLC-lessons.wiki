# Automation Studio 6.7

## Vizualizácia - nastavenia mappView

V prvom kroku je potrebné si nainštalovať mappView technologický balíček pomocou Tools -> Upgrades...

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-98.png" width="750">

a následne cez Project -> Change runtimes versions... aplikovať nainštalovanú verziu mappView.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-99.png" width="350">

Po tomto kroku následne vieme pridať mappView komponent do nášho "Logical view".

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-100.png" width="1050">

Potvrdíme default nastavenie pomocou tlačidla Finish.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-101.png" width="450">

A skontrolujeme pridanie mappView do nášho projektu.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-102.png" width="250">

Dokončenie základného setupu vizualizácie dokončíme pridaním "mapp View Configuration" objektu pod mapView v rámci "Configuration view"

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-103.png" width="1050">

a následne po jeho otvorení zmeníme protokol z HTTPS na HTTP a Startup User z force login na anonymous token.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-104.png" width="750">

Projekt uložíme, rebuildneme a transferneme do nášho PLC/simulátora.

V prípade ak otvárame vizualizáciu na simulátore, vizualizáciu načítame v browseri pomocou http://localhost:81/index.html. Ak nám vizualizácia beží na PLC, namiesto localhost musíme zadať IP adresu PLC, napr. http://10.10.10.11:81/index.html.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-105.png" width="1050">

Ak sme všetko správne nastavili, po zadaní adresy by sme mali vidieť logo B&R a následne základnú prázdnu stránku s textom "mapp View content".

## Vizualizácia - základné princípy - tlačidlo a LED

Ešte pred vytvorením jednotlivých vizuálnych komponentov musíme dokončiť nastavenia OPC UA servera, vrátime sa do Configuration view a otvoríme si v priečinku Connectivity UaCsConfig.uacfg a po jeho otvorení zmeníme zobrazenia na advanced. Súbor UaCsConfig.uacfg je automaticky pridaný len v rámci HW konfigurácie simulátor, pre ostatné HW konfigurácie je potrebné tento súbor pridať z pravého okna Toolbox systémom drag and drop.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-106.png" width="950">

a zmeniť Authentication Methods - Anonymous na Enable a pridat do Authorization User Role 1.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-107.png" width="850">

Posledny krok je pridanie DefaultView do OpcUaCs priečinka, čo vytvorí súbor OpcUaCsMap.uad.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-108.png" width="950">

Tento súbor slúži na to, aby sme si v ňom definovali tie premenné, ktoré chceme aby OPC UA komunikovalo do wer servera vizualizácie. Na to, aby sme vo vizualizácii premenné videli a mohli používať, musíme každú jednu premennú označiť a zapnúť Enable Tag. Pre náš príklad si vyberieme premenné TLAČIDLO a LED z programu LADDER 1.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-109.png" width="850">

Keď to máme takto pripravené, môžeme vytvoriť obsah, tlačidlo a LED. Vrátime sa do "Logical view" a nájdeme si pod mappView súbor "content_0.content", ktorý otvoríme.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-110.png" width="1050">

Napravo sa nachádza Toolbox, kde si môžeme vybrať jednotlivé dostupné widgety vizualizácie. My si pridáme Button a ImageList.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-111.png" width="950">
<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-112.png" width="950">

## Vizualizácia - nastavenie tlačidla

Označíme si tlačidlo. V dolnej časti Automation Studia sa nachádza panel "Properties". Tento panel sa používa na nastavovanie všetkých widgetov vo vizualizácii. Ako prvé zmeníme text tlačidla, preto musíme byť v rámci "Properties" prepnutý do záložky "Property Page", čo je ikona ozubeného kolesa. Tu vieme následne zmeniť text na tlačidle.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-113.png" width="650">

V ďalšom kroku potrebujeme tlačidlu priradiť operáciu, ktorú ma vykonať. Na to sa musíme prepnúť v "Properties" na záložku "Event Pages", ikonka blesku hneď vedľa "Property Page" záložky.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-114.png" width="650">

Dvojklik na "MouseDown", keďže budeme chcieť, aby LED svietila, kým držíme tlačidlo. Zobrazí sa Vám takéto binding okno. Rozkliknete pomocou malého červeného trojuholníka daný vytvorený zelený event "MouseDown" a pridáte do neho opcUa.Node action systémom drag and drop.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-115.png" width="750">
<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-116.png" width="750">

Vyberieme novú pridanú udalosť a následne v okne "Properties" klikneme na tri bodky v kolonke RefId a vyberieme si premennú, ktorú chceme priradiť (TLAČIDLO).

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-117.png" width="1050">
<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-118.png" width="1050">

Nakoniec už iba zvolíme method a z ponuky vyberieme "SetValueBool" a zmeníme static hodnotu na true - nakoľko chceme premennú nastaviť na logickú jednotku.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-119.png" width="1050">
<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-121.png" width="1050">
<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-120.png" width="750">

Týmto krokom sme nastavili to, že keď stlačíme naše tlačidlo, nastaví sa premenná TLAČIDLO na hodnotu true. Problém ale je, že aktuálne nemáme mechanizmus, ktorý by nám túto premennú resetol. Musíme teda pridať nový Event Binding, tentokrát na MouseUp, priradiť rovnakú premennú akurát na konci nechať hodnotu static na false - chceme premennú resetovať. Výsledný binding vyzerá takto.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-122.png" width="1050">

## Vizualizácia - nastavenie LED

Klasická LED ako widget sa v AS nenachádza. Je ju potrebné vytvoriť pomocou ImageList widgetu, ktorý dokáže zobraziť obrázky a prepínať ich pomocou riadiacej premennej. Predtým ako nastavíme ImageList, musíme do AS samotné obrázky pridať. V "Logical view" prejdeme v rámci mappView do priečinka "Media" a vpravo si dvojklikom otvoríme "Existing File".

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-123.png" width="1050">

Následne si v rámci disku zvolíme všetky obrázky, ktoré chceme pridať. V našom prípade sú to rôzne farby LED diód, ktoré sú k dispozícii v rámci gitu.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-124.png" width="450">

Vrátime sa naspäť na našu vizualizačnú stránku, vyberieme náš ImageList, ktorý sme si už predtým pridali a následne v "Properties" okne pridáme v záložke "imageList" zľava doprava dve naše obrázky, ktoré chceme prepínať pomocou premennej BOOL. Konkrétne LED-OFF.png a LED-BLUE.png.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-125.png" width="1050">

Posledný krok je pridať riadiacu premennú. V okne "Properties" sa presunieme nižšie na Data -> selectedIndex -> Binding, vyberieme našu premennú LED a tým je spárovanie hotové.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-126.png" width="1050">

Skontrolovať to vieme jednoducho otvorením adresy v prehliadači: pre simulátor http://localhost:81/index.html a pre PLC http://10.10.10.11:81/index.html.