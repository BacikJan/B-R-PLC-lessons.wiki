# Automation Studio 6.7

## Vytvorenie nového programu v programovacom jazyku LADDER

Všetky programy, knižnice a logické objekty spravuje záložka "Logical View". Ak sa preklikneme na túto záložku, pravé okno "Toolbox" zmení svoju ponuku a ukáže nám všetky logické objekty, ktoré môžeme vytvoriť v rámci "Logical View". Medzi týmito položkami sa nachádzajú aj samotné objekty "Program".

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-42.png" width="1050">

V hornej časti "Toolbox-u" sa nachádza filter, pomocou ktorého si vieme zobraziť iba jednotlivú skupinu súvisiacich projektov. Ešte pred vytvorením nového projektu si vytvoríme "Package", ktorý si nazveme "Programs". V tomto priečinku budeme vytvárať všetky naše programy.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-43.png" width="250">

Systém pridávania je rovnaký ako "Physical View". Stačí použiť drag and drop systém a vložiť "Package" na správne miesto, následne pravým klikom vyvoláme kontextové menu, a priečinok premenujeme na "Programs".

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-44.png" width="1050">

Rovnakým spôsobom nájdeme aj objekt "LADDER", presunieme ho pod package "Programs" a nasledne premenujeme na "PROGRAM_1_ST". Týmto sme vytvorili prvý program, ktorý sa nachádza v našom projekte. Ako bolo spomínane v predchádzajúcej kapitole, na to, aby sa program aktívne PLC vykonával, musí byť priradený cyklickej triede. 

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-45.png" width="1050">

Automation Studio má v defaultnom nastavení zapnutú funkcionalitu, ktorá automaticky po vytvorení programu, priradí tento program 4. cyklickej triede. Toto si ľahko skontrolujeme návratom do "Physical View", následne okno "Softvér" a pod 4. cyklickou triedou by sme mali nájsť náš novovytvorený program.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-46.png" width="850">

Program si vieme ľubovoľne presunúť do nami zvolenej cyklickej triedy. V našom prípade sme zvolili najrýchlejšiu cyklickú triedu 1.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-47.png" width="850">

Keď máme program priradený nami zvolenej cyklickej triede, pozrime sa bližšie na štruktúru programu.

* Cyclic.ld - časť kódu, ktorá sa vykonáva cyklicky, náš hlavný kód
* Init.ld - časť kódu, ktorá sa vykoná raz a ako prvá po nábehu PLC
* Exit.ld - časť kódu, ktorá  sa vykoná raz pri vypnutí PLC
* Types.typ - slúži na vytváranie definícii štruktúrovaných premenných
* Variables.var - slúži na vytváranie lokálnych premenných k danému programu

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-48.png" width="300">

V rámci štruktúry "Logical View" sa nachádzajú a 2 súbory, ktoré majú rovnaké koncovky ako Types a Variables v našom programe.

* Global.typ - definícia štrukturovaných premenných, ktoré sú platné v rámci celého projektu
* Global.var - vytváranie globálnych premenných, ktoré sú platné v rámci celého projektu

Ako prvé si vytvoríme dve lokálne premenné, otvoríme si súbor Variables.var a pomocou kontextového menu si vytvoríme dve nové premenné.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-49.png" width="850">

Názvy premenných zvolíme "LED" a "TLACIDLO", typ premenných zmeníme na BOOL a poprípade môžeme doplniť komentár, čo ktorá premenná znamená.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-50.png" width="850">

Samotný kód budeme vytvárať v "Cyclic.ld", ktorý si otvoríme. Následne sa nám zobrazí okno, do ktorého budeme kód zapisovať. V hornej časti sa nachádza palete jednotlivých symbolov, ktorými vytvárame program.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-51.png" width="850">

Po pridaní nového symbolu (CONTACT) sa nad ním objaví okienko na zadanie premennej, ktorá bude som symbolom prepojená.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-52.png" width="850">

Premennú môžeme priamo zapísať ako text alebo pomocou dvojkliku vyvoláme okno, v ktorom si premennú vieme nájsť. V tomto prípade je to lokálna premenná "LED", ktorú sme vytvorili v predchádzajúcom kroku.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-53.png" width="400">

Program dokončíme pridaním symbolu "COIL" a priradením premennej "LED". Týmto máme prvý jednoduchý program vytvorený.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-54.png" width="850">

Celá logika programu je veľmi jednoduchá, pokiaľ bude premenná "TLACIDLO" v stave TRUE, tak aj premenná LED bude v stave TRUE, a naopak.

## Vytvorenie nového programu v programovacom jazyku STRUCTURED TEXT

Keďže okrem programovacieho jazyka "LADDER" budeme pracovať aj s programovacím jazykom "STRUCTURED TEXT", musíme vytvoriť nový program .st, presunúť ho do prvej cyklickej triedy, a následne napísať samotný kód.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-55.png" width="1050">

Pri vytváraní nového programu postupujeme presne rovnako ako v predchádzajúcom kroku. Vo finále by sme mali mať pripravený nový program "PROGRAM_1_ST". Štruktúra programu je rovnaká ako v predchádzajúcom prípade ale programy Cyclic, Init a Exit sa líšia koncovkou ".st".

* Cyclic.st - časť kódu, ktorá sa vykonáva cyklicky, náš hlavný kód
* Init.st - časť kódu, ktorá sa vykoná raz a ako prvá po nábehu PLC
* Exit.st - časť kódu, ktorá  sa vykoná raz pri vypnutí PLC
* Types.typ - slúži na vytváranie definícii štruktúrovaných premenných
* Variables.var - slúži na vytváranie lokálnych premenných k danému programu

Rovnako ako v predošlom prípade si otvoríme "Variables.var" a vytvoríme si rovnaké dve lokálne premenné.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-56.png" width="850">

Logika programu je rovnaká, hodnota premennej LED kopíruje hodnotu premennej TLACIDLO, preto je výsledný program veľmi jednoduchý.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-57.png" width="850">

Rovnaká logika sa dá ale zapísať aj iným spôsobom. Pre demonštráciu toho, že rovnaká logika sa dá zapísať rôznymi spôsobmi môžeme vytvoriť alternatívny kód pomocou IF. Zároveň si môžeme ukázať komentovanie textu, poprípade nepotrebnej časti kódu, pomocou "//".

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-58.png" width="850">

V tomto kroku máme vytvorené logicky rovnaké programy, jeden v LADDER, druhý v STRUCTURED TEXT, ktoré v ďalšej kapitole nahráme do PLC a vyskúšame, či fungujú rôznymi spôsobmi.

