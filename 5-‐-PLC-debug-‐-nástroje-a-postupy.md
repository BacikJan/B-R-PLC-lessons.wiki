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

## Nastavenie OPC/UA

V prvom kroku je potrebné nainštalovať si technologický balíček "OpcUaCs", ak ešte nebol nainštalovaný. K inštalácii sa dostaneme cez Tools, Upgrades..

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-77.png" width="250">

Vyhľadáme si balíček a nainštalujeme.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-78.png" width="750">

Po jeho inštalácii vieme tento balíček zahrnúť do runtime nášho PLC cez Procejt, Change runtime versions.., kde si zvolíme verziu podľa základného Automation Runtime.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-79.png" width="250">

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-80.png" width="650">

Ďalšie zmeny sa týkajú už našej konkrétnej konfigurácie, preto sa preklikneme do "Configuration View", kde musíme pridať položku "Connectivity" pod priečinok s názvom PLC.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-81.png" width="1050">

Následne do vzniknutého priečinka OpcUaCs pridáme položku "Client/Server Configuration", ktorú otvoríme a povolíme OPC/UA.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-82.png" width="1050">
<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-83.png" width="650">

Posledný krok je pridanie užívateľa, pokračujeme v okne Configuration View a pod priečinok "UserRoleSystem" pridáme položku "User".

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-84.png" width="1050">

Tú si otvoríme a už iba pridáme užívateľovi rolu "BR Engineer".

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-86.png" width="450">

## Prihlásenie do UPC/UA

Následne po všetkých týchto krokoch sa nám po zapnutí Monitor módu zobrazí prihlasovacie okno, kde zadáme meno "User", čo je meno používateľa, ktoré sme vytvorili v prechádzajúcom kroku. Toto meno je default, nakoľko sme ho nemenili. V prípade potreby si meno a heslo užívateľa vieme nastaviť.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-85.png" width="650">

## Monitor ST

Pre monitor mód využijem program vytvorený v ST. Pre program v ST nie sú vyššie uvedené kroky potrebné. Akonáhle zapneme monitor, na pravej strane sa nám otvorí okno "Watch". Do neho môžeme jednotlivé premenné vložiť buď systémom drag and drop priamo z programu alebo cez kontextové menu "Insert Variable ...".

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-68.png" width="850">

Rovnako ako v karte "IO Mapping" môžeme aj v tomto prípade premenné "forcnúť" priamo z watchu. Stačí označiť hodnotu premennej a prepísať ju na požadovanú hodnotu.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-69.png" width="850">

Tu je dôležité zdôrazniť rozdiel, že forcing premenných vs vstupov/výstupov priamo na HW karte sa líši. HW vstup/výstup sa forcne natvrdo, to znamená, že ignoruje hodnotu procesných premenných z programu. Ak ale forcujeme procesnú premennú, tak hoc vieme zmeniť jej hodnotu, program nám ju môže prepísať hneď po jej zmene. Môžeme si to všimnúť aj na našom príklade. Ak zmeníme hodnotu premennej TLAČIDLO, zmení sa hodnota premennej LED. Ale ak to urobíme opačne a zmeníme hodnotu premennej LED, tak si môžeme všimnúť, že program nám ju hneď späť prepíše na hodnotu premennej TLAČIDLO. Je to tým, že program beží v PLC ďalej a našu hodnotu hneď v ďalšom kroku prepíše. Preto týmto spôsobom v okne watch vieme v podstate riadiť iba vstupné procesné premenné.

Ďalším užitočným nástrojom pre ST programy je Debugger. Ten nám umožňuje krokovať program. Zapína sa v rámci monitor režimu ikonou Debugger.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-70.png" width="850">

Ak chceme pridať breakpoint, musíme označiť malý trojuholníček na konkrétnom riadku kódu, kde chceme program zastaviť ak sa tam dostane. V prípade, že sa program dostane na nami zvolený riadok, program sa zastaví, vysvieti sa na žlto a následne vieme program krokovať alebo pustiť pomocou tlačidiel v hornej lište.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-71.png" width="850">

## Trace

Monitor a watch sú dobré pre debuggovanie pomalých procesov. Ale ak sa nám premenné veľmi rýchlo menia, tak neviem zachytiť ich priebeh iba voľným okom v rámci watch okna. Ak ale chceme zachytiť priebeh premennej v čase, napríklad rýchle stláčanie tlačidla za sebou, musíme využiť nástroj "Trace". Trace okno si otvoríme vyvolaním kontextového menu priamo v programe.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-72.png" width="850">

V Trace okne si vytvoríme nový trace cez kontextové menu.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-73.png" width="850">

Premennú, ktorú chceme sledovať pridáme znova cez kontextové menu voľbou Insert New Variable, zvolíme si premennú LED z ST programu.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-74.png" width="850">

Následne si Trace nainštalujeme ikonkou hore, po inštalácii sa Trace automatický spustí.

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-75.png" width="850">

Keď chceme zastaviť cyklický zber priebehu dát, zvolíme tlačidlo "STOP", trace sa zastaví a následne si vieme zobraziť dáta pomocou tlačidla "SHOW TARGET DATA". Ak by sme chceli trace spustiť znova, k tomuto účelu slúži tlačidlo "START".

<img src="https://raw.githubusercontent.com/BacikJan/B-R-PLC-lessons/main/zakladny-kurz-images/obr-76.png" width="850">

Týmto spôsobom si vieme zobratí priebeh rýchlych zmien nami sledovanej premennej. Veľkosť bufferu vieme zmeniť pomocou Properties. Tu je dôležité ale zdôrazniť, že veľkosť okna musíme zmeniť ešte pred inštaláciu Trace do PLC. Ak už je nainštalovaný, musíme ho prv odinštalovať, zmeniť veľkosť okna, a následne ho nainštalovať znova.



