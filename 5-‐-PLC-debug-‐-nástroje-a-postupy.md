# Automation Studio 6.7

## Transfer programu do PLC a fyzický test

"Najjednoduchší" spôsob ako overiť, či program funguje je pomocou priameho pripojenia LED a tlačidla a následného odskúšania. K tomu testu je ale potrebné v prvom kroku prepojiť naše vstupné a výstupné premenné s reálnym fyzickými vstupmi a výstupmi prídavných kariet. K tomuto účelu vo všeobecnosti slúži takzvaný "IO mapping". Vo všeobecnosti znamená, že cez "IO mapping" neprepájame iba vstupy a výstupy ale celkovo všetky dostupné registre PLC s našimi premennými. Tým pádom aj digitálny vstup je vo svojej podstate register, ktorému priradíme premennú. Ako prvý si nastavíme "IO mapping" pre kartu digitálnych vstupov. Okno si otvoríme pomocou kontextového menu cez "Physical view".

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-59.png" width="650">

Otvorí sa nám okno, v ktorom môžeme vidieť jednotlivé digitálne vstupy.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-60.png" width="850">

Dvojklikom si otvoríme okno, v ktorom vyberieme premennú, ktorú chceme vstupu priradiť. V tomto prípade TLAČIDLO z LADDER programu, keďže sa jedná o vstup.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-61.png" width="850">

Rovnako postupujeme aj v prípade výstupnej karty, kde prvému digitálnemu výstupu priradíme premennú LED, rovnako z LADDER programu.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-62.png" width="850">

Následne fyzicky pripojíme k PLC tlačidlo a LED, nahráme program, a ak sme postupovali podľa návodu, pri stlačení tlačidla by nám mala LED svietiť.

## Monitor, watch a debugger

Čo ale v prípade ak nie sme fyzicky pri PLC? Existuje spôsob ako overiť funkčnosť programu? Práve na to nám slúžia nástroje "Monitor", "Watch" a "Debugger". Monitor je špeciálny mód v Automation Studio, kedy sa pripojíme k PLC a môžeme sledovať, poprípade kontrolovať, premenné priamo v PLC. Ikonku pre zapnutie monitora nájdeme v hornom menu.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-64.png" width="850">

Demonštrovať si monitor môžeme priamo na karte, kde sme nastavovali digitálny výstup. Ako si môžeme všimnúť, zmenili sa nám farby v Automation Studio ale hlavne, pri stláčaní tlačidla vidíme ako sa nám mení hodnota premennej spriahnutej s digitálnym výstupom, premennej LED.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-63.png" width="850">

Okrem samotného sledovania stavu premenných monitor umožňuje aj ich ovládanie. Prepísanie aktuálnej hodnoty premennej užívateľom sa tiež nazýva "forcovanie". V stĺpci "ForceActivated Value" si vyberiete hodnotu, ktorú chcete zapísať do daného registra a následne zaškrtnutím checkboxu v stĺpci "ForceActivated" prevezmete kontrolu nad digitálnym výstupom. V tomto prípade bude LED svietiť neprežrite bez ohľadu na stlačenie tlačidla a to dovtedy, kým nezmeníte hodnotu "ForceActivated Value" z TRUE na FALSE (LED ostane trvale vypnutá bez ohľadu na stav tlačidla) alebo vypnete samotné forcovanie odškrtnutím checkboxu "ForceActivated", čím zrušíte samotný forcovací mód.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-65.png" width="850">

Samotný debugger potrebujeme prv povoliť v rámci našej konfigurácie. Otvoríme si okno "Configuration" (physical view, PLC, pravý klik) a v záložke "System" aktivujeme debugger.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-67.png" width="850">

Zároveň musíme povoliť OPC UA, aby sme mohli využívať plnohodnotne monitor aj v rámci Ladder programov, ak to tak neurobíme, po zapnutí monitora v Ladder programe uvidíme túto chybu.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-66.png" width="850">

Pre monitor mód využijem program vytvorený v ST. Akonáhle zapneme monitor, na pravej strane sa nám otvorí okno "Watch". Do neho môžeme jednotlivé premenné vložiť buď systémom drag and drop priamo z programu alebo cez kontextové menu "Insert Variable ...".

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-68.png" width="850">

Rovnako ako v karte "IO Mapping" môžeme aj v tomto prípade premenné "forcnúť" priamo z watchu. Stačí označiť hodnotu premennej a prepísať ju na požadovanú hodnotu.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-69.png" width="850">

Tu je dôležité zdôrazniť rozdiel, že forcing premenných vs vstupov/výstupov priamo na HW karte sa líši. HW vstup/výstup sa forcne natvrdo, to znamená, že ignoruje hodnotu procesných premenných z programu. Ak ale forcujeme procesnú premennú, tak hoc vieme zmeniť jej hodnotu, program nám ju môže prepísať hneď po jej zmene. Môžeme si to všimnúť aj na našom príklade. Ak zmeníme hodnotu premennej TLAČIDLO, zmení sa hodnota premennej LED. Ale ak to urobíme opačne a zmeníme hodnotu premennej LED, tak si môžeme všimnúť, že program nám ju hneď späť prepíše na hodnotu premennej TLAČIDLO. Je to tým, že program beží v PLC ďalej a našu hodnotu hneď v ďalšom kroku prepíše. Preto týmto spôsobom v okne watch vieme v podstate riadiť iba vstupné procesné premenné.



