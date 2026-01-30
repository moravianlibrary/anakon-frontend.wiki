## 📘 Úvod

Tento návod je určen zaměstnancům knihoven, kteří pracují s knihovním katalogem nebo digitální knihovnou Kramerius a potřebují lépe porozumět datům, která spravují.
Návod nepředpokládá znalost programování, databází ani technických detailů fungování systémů. Vychází z předpokladu, že uživatel zná základní principy knihovních záznamů (např. MARC 21, pole, podpole, vazby mezi záznamy).
Cílem Anakonu je umožnit knihovníkovi:
- samostatně analyzovat data,
- rychle odhalovat chyby a nesrovnalosti,
- připravovat podklady pro další odbornou práci (opravy, digitalizaci, statistiky),
bez nutnosti zásahu IT oddělení a dalších technických pracovníků.

Aplikace existuje v české a anglické jazykové mutaci.

# 🧩 Co je ANAKON

Anakon je analytický a kontrolní nástroj určený pro práci s knihovními daty. Slouží k pokročilému vyhledávání, kontrole a porovnávání záznamů v:
   - knihovním katalogu,
   - digitální knihovně Kramerius.

Pomocí Anakonu lze:
   - analyzovat konzistenci dat,
   - vyhledávat chybějící nebo neplatně vyplněná pole,
   - odhalovat chyby způsobené překlepy, neplatnými znaky nebo historickými zápisy,
   - porovnávat data mezi katalogem a digitální knihovnou,
   - připravovat podklady pro opravy, statistiky a další práci.

Anakon nenahrazuje katalogizační systém a neumožňuje přímé opravy záznamů. Slouží k analýze a identifikaci problémů, nikoli k jejich editaci.

## 🧭 Jak ANAKON funguje

Anakon je rozdělen do několika hlavních sekcí:

### 📚 Katalog

Sekce Katalog slouží k práci s daty vybrané knihovny. Uživatel může:
   - vyhledávat v celém fondu knihovny,
   - nebo v konkrétní bázi (např. MZK01, MZK03), pokud je fond takto členěn.

### 💻 Kramerius

V sekci Kramerius lze pracovat s daty digitálních knihoven využívajících Kramerius ve verzi 7 a vyšší. Možné je:
   - analyzovat jednu konkrétní digitální knihovnu,
   - nebo pokládat dotazy nad více digitálními knihovnami současně.

Součástí této sekce je také diagnostika, která slouží ke kontrole zjevných chyb v datech digitální knihovny, zejména:
   - problémy ve struktuře dokumentů,
   - chybně přiřazené nebo neplatné licence.

### 🧵 Procesy

Sekce Procesy obsahuje technické skripty, které nelze sestavit běžnou konstrukcí dotazu nad vyhledávacím indexem. Tyto skripty často pracují s neindexovanými daty, případně kombinují data z více systémů (např. katalogu a digitální knihovny).
Z principu svého fungování:
   - jejich provádění trvá delší dobu,
   - běží asynchronně na pozadí,
   - a jsou implementovány jako samostatné procesy na backendu aplikace.

Uživatel je spouští jako hotové procesy, aniž by musel znát jejich technickou implementaci.

Tyto dotazy:
   - připravuje technický administrátor aplikace,
   - slouží k dlouhodobému sledování konkrétních jevů,
   - nejsou běžně vytvářeny samotným uživatelem.

### ⚙️ Administrace

Sekce Administrace je určena pouze oprávněným uživatelům a slouží ke správě aplikace.

### 👤 Uživatelský účet

Slouží k odhlášení uživatele a umožňuje přepnout aplikaci do z češtiny do angličtiny.

## 🧮 Jak ANAKON pracuje s daty

Anakon pracuje s daty podobně jako tabulkový procesor:
   - každý řádek představuje jeden záznam,
   - sloupce odpovídají jednotlivým metadatovým polím,
   - dotaz funguje jako filtr, který určuje, které záznamy se zobrazí.
K jednomu dotazu lze ve druhém kroku přidávat další kontrolní sloupce, které pomáhají s orientací ve výsledcích.

Zadané dotazy je možné ukládat pro opakované použití, je možné nahlížet do jejich historie a sdílet pomocí odkazu s jinými uživateli.

Práce s výsledky je v principu podobná práci s Excelovou tabulkou:
   - lze měnit pořadí sloupců,
   - přidávat další sloupce,
   - data lze stáhnout ve formátu CSV.

Poznámka: S ohledem na rozsah knihovních fondů se pro stažení připraví vždy pouze počet záznamů zobrazených na aktuální stránce. Počet zobrazených záznamů lze upravit pomocí přepínače. Je možné zobrazit 50 – 20 000 záznamů.

# 🧭 Jak pracovat s jednotlivými sekcemi

## 📚 Sekce Katalog

### 🏛 Výběr knihovny

Nejprve je nutné zvolit knihovnu, se kterou chcete pracovat. Pokud má knihovna více bází, můžete:
   - vybrat konkrétní bázi,
   - nebo vyhledávat napříč všemi bázemi,
   - nebo zvolit libovolnou podmnožinu bází ve vybrané knihovně.

Anakon si bude pamatovat poslední zvolenou bázi, dokud tento výběr nezměníte.

<img width="574" height="619" alt="image" src="https://github.com/user-attachments/assets/795f3017-e4dc-4166-b5c1-5c08ad6de6e4" />

### 📊 Četnosti

Funkce Četnosti umožňuje zobrazit přehled hodnot uložených v datech a počet jejich výskytů v záznamech.
Uživatel může vybrat:
   - jedno pole, nebo
   - kombinaci až tří polí.

Výsledkem je tabulka, která zobrazuje jednotlivé hodnoty (nebo jejich kombinace) a počet záznamů, ve kterých se vyskytují. Výsledky jsou automaticky seřazeny od nejčastějších po nejméně časté.

🧪 **Příklad:**

Při výběru pole autor se zobrazí počet záznamů pro jednotlivé autory.

Při kombinaci polí autor + žánr se zobrazí počet záznamů pro jednotlivé kombinace autora a žánru (např. Autor A – sci-fi: 15 záznamů).

Četnosti lze využít například pro:
   - rychlé statistické přehledy,
   - kontrolu nekonzistentních zápisů,
   - orientaci v rozsahu problému.

S výslednou tabulkou lze dále pracovat – data lze filtrovat, řadit a použít je jako podklad pro další práci.

🔸 Zadání s jedním polem četnosti:

<img width="1191" height="654" alt="image" src="https://github.com/user-attachments/assets/73d5e7bd-4136-4487-a349-0203e8efa5b1" />

<img width="1188" height="576" alt="image" src="https://github.com/user-attachments/assets/b7edba94-dda8-46f4-a8e9-81082d5f810d" />


🔸 Zadání s kombinací polí četnosti a volba konkrétní podmínky:

<img width="1193" height="668" alt="image" src="https://github.com/user-attachments/assets/fd2f8076-6e4f-4ec5-868d-ce145eae67f0" />

<img width="1186" height="577" alt="image" src="https://github.com/user-attachments/assets/faff1ae2-1771-41d4-8f35-f4f0dd02d505" />


### ☑️ Filtry a podmínky

Výsledky vyhledávání lze dále omezovat pomocí filtrů.

#### 🧩 Podmínky

Filtry se skládají z jednotlivých podmínek, které lze:
   - seskupovat pomocí logických operátorů AND / OR,
   - vnořovat do sebe,
   - kombinovat podle potřeby.

Podmínky lze zadávat nejen v rámci jednotlivých polí, ale i na konkrétní podpole.

#### 🚫 Existence a neexistence polí

Existenci nebo neexistenci pole či podpole lze zadat prázdnou hodnotou a vhodným operátorem:
Existence se zadá jako podmínka, která má prázdný zadaný text a vybraný operátor je „rovná se“. U neexistence je to potom operátor „nerovná se“.

Podmínka 700 = → existuje pole 700  
<img width="915" height="55" alt="image" src="https://github.com/user-attachments/assets/f9ebd29c-56ff-493d-8f0a-4471227ac0be" />

Podmínka 700.a = → existuje pole 700 a zároveň v něm existuje podpole a  
<img width="922" height="59" alt="image" src="https://github.com/user-attachments/assets/45e96d30-47f1-4727-a62e-3fb6606068e4" />

Podmínka 700 ≠ → neexistuje pole 700  
<img width="917" height="60" alt="image" src="https://github.com/user-attachments/assets/81d156ab-cb04-4a7e-a3ee-5d6532e1d0ee" />

Podmínka 700.a ≠ → neexistuje pole 700 nebo v něm neexistuje podpole a
<img width="917" height="61" alt="image" src="https://github.com/user-attachments/assets/cfcea19f-a88e-488e-9fbb-c1288a0022a3" />

### 🔀 Přepínače vyhledávání

#### 🔤 Case sensitive  aA

Výchozí nastavení je nerozlišovat velikost písmen (case insensitive). Toto chování platí pouze pro základní znaky abecedy.
   - a = A
   - č ≠ Č

Zapnutím přepínače case sensitive se velikost písmen rozlišuje.

#### 🧬 Regulární výraz  .*

U textových polí lze zapnout vyhledávání pomocí regulárního výrazu. To umožňuje pokročilé vzory hledání.
Základní příklady:

   - obsahuje písmeno „a“: .*a.*
   - začíná na „AB“: AB.*
   - končí na .pdf: .*\.pdf
   - končí na .jpg, .png nebo .gif: .*\.(jpg|png|gif)

Kotvy ^ a $ nejsou podporované.

#### 🧾 Více hodnot <img width="26" height="24" alt="image" src="https://github.com/user-attachments/assets/2ceaa99d-2dfd-4097-8553-b8bf5e2de4d0" />

U některých podmínek je možné zadat více hodnot současně pomocí víceřádkového vstupu. Každá hodnota se zadává na samostatný řádek.
Hodnoty zadané tímto způsobem jsou mezi sebou vždy spojeny logickým operátorem OR. Slouží tedy jako výčet možností, kdy stačí splnění alespoň jedné z nich.

Tento způsob zadávání slouží ke zjednodušení dotazu – není nutné vytvářet samostatnou podmínku pro každou hodnotu zvlášť.

Poznámka:

Logické operátory AND / OR lze měnit pouze mezi jednotlivými dotazy nebo mezi skupinami podmínek.

V rámci jedné podmínky s víceřádkovým zadáním se vždy používá pouze operátor OR.

### ✳️ Speciální symboly v textových polích

   - * nahrazuje libovolný počet znaků (včetně nuly).
   - Pokud hvězdičku nezadáte, systém ji automaticky doplní na začátek i konec (vyhledávání „obsahuje“).

🧪 **Příklady:**
   - Karel → obsahuje „Karel"
   - "Karel" → přesná shoda
   - Karel* → začíná na „Karel"
   - *Karel → končí na „Karel"

Pro vyhledávání znaků * nebo " přímo v datech je nutné použít regulární výraz.

🧪 **Příklad z praxe:**

Zjištění, kolik knih od H. P. Lovecrafta není v daném katalogu uvedeno ve stavu “digitalizováno” (nemá vyplněné url v poli 856) a zároveň má přiděleno platné číslo ČNB. Zároveň zjišťuje u jednotlivých záznamů pro nalezení knih ve skladu knihovny (signatury, čárové kódy), aby knihy mohly být připraveny pro digitalizaci.

<img width="1181" height="552" alt="image" src="https://github.com/user-attachments/assets/8c98e9bd-678a-4706-b419-25905fa984ea" />

<img width="1179" height="578" alt="image" src="https://github.com/user-attachments/assets/1357998e-d2a7-4709-8418-530cc046c646" />

### 📋 Zobrazení výsledků

Výsledky vyhledávání v sekci Kramerius se zobrazují v tabulce, která umožňuje další práci s nalezenými daty. Tabulka neslouží pouze k pasivnímu prohlížení výsledků, ale funguje jako pracovní plocha pro jejich třídění, filtrování a přípravu k exportu.

#### 🧰 Práce s tabulkou výsledků

V horní části tabulky se nachází nástroje, které umožňují:
   - řazení výsledků podle jednotlivých sloupců,
   - změnu pořadí sloupců podle aktuální potřeby,
   - filtrování hodnot v konkrétních sloupcích,
   - rozdělení vícenásobných hodnot do více řádků, což usnadňuje čtení i další analýzu dat
   - možnost přidání dalších sloupců pro kontrolu nebo doplnění dalších informací z dalších polí

Tyto nástroje fungují obdobně jako u tabulkových procesorů a umožňují uživateli rychle se zorientovat i ve větším množství výsledků. Vždy je nutné rozkliknout konkrétní pole (název sloupce), aby se panel nástrojů zobrazil.

<img width="1198" height="461" alt="image" src="https://github.com/user-attachments/assets/6f1f81fb-800e-4c2e-8078-47eda6b6a896" />

<img width="1190" height="90" alt="image" src="https://github.com/user-attachments/assets/e9ae37f5-75f6-4a78-9b92-a27781109e45" />


#### 💾 Export výsledků

Tabulku výsledků je možné stáhnout ve formátu CSV a dále s ní pracovat například v Excelu nebo jiném analytickém nástroji.
Důležité upozornění:
Do CSV se vždy exportují pouze ta data, která jsou aktuálně zobrazena v tabulce. Pokud potřebujete stáhnout větší množství záznamů, je nutné tomu předem přizpůsobit počet zobrazených výsledků na stránce.
Export tak přesně odpovídá tomu, co uživatel vidí na obrazovce – včetně aplikovaných filtrů, řazení a úprav sloupců.

#### 🔎 Detail záznamu v katalogu

V sekci Katalog lze z výsledků vyhledávání rozkliknout jednotlivé záznamy a zobrazit jejich detail. Detail slouží k rychlé kontrole katalogizačních dat bez nutnosti přepínat do katalogizačního systému.

V detailu záznamu má uživatel k dispozici tyto záložky:
   - INFO – základní informace o záznamu a odkazy na související systémy.
   - MARC – kompletní katalogizační záznam ve formátu MARC 21.
   - JSON – strukturovaná podoba katalogového záznamu ve formátu JSON, určená především pro technickou kontrolu a další strojové zpracování dat.

Díky detailu záznamu může uživatel:
   - rychle ověřit správnost katalogizačních dat,
   - zkontrolovat obsah jednotlivých polí a podpolí,
   - a v případě potřeby přejít přímo na záznam v knihovním katalogu.

🧪 **Příklad zobrazení záznamu:**

<img width="1213" height="570" alt="image" src="https://github.com/user-attachments/assets/9dcf47b8-b029-44ba-8b0e-d57024963afc" />

## 💻 Sekce Kramerius

Sekce Kramerius je určena pro analýzu a kontrolu dat v digitálních knihovnách využívajících systém Kramerius (verze 7 a vyšší).

### 🔎 Vyhledávání v jedné nebo více digitálních knihovnách

Při práci v této sekci si uživatel může zvolit:
   - konkrétní digitální knihovnu, nad kterou bude dotaz proveden,
   - nebo vyhledávání napříč všemi dostupnými digitálními knihovnami současně.
Tento přístup je vhodný zejména v situacích, kdy:
   - porovnáváte stav digitalizace mezi více institucemi,
   - hledáte konkrétní dokumenty nebo údaje bez ohledu na to, ve které digitální knihovně Kramerius se nacházejí,
   - chcete nejprve získat celkový přehled a teprve následně se zaměřit na vybrané knihovny.
Po provedení dotazu nad více knihovnami je možné:
   - rozbalit výsledky zvlášť pro jednotlivé digitální knihovny,
   - detailně se věnovat pouze těm institucím, které jsou pro vaši práci relevantní.

#### 📊 Četnosti a filtry

Funkce Četnosti i Filtry fungují v sekci Kramerius obdobně jako v katalogové části. Uživatel může:
   - zobrazit přehled hodnot vybraných polí,
   - filtrovat výsledky pomocí podmínek,
   - kombinovat podmínky pomocí logických operátorů AND / OR.

Tyto nástroje umožňují rychle identifikovat například:
   - dokumenty bez licence,
   - chybné nebo neúplné vazby,
   - objekty s neplatnými nebo chybějícími identifikátory.

#### 🔎 Detail záznamu v digitální knihovně

Jednou z klíčových výhod sekce Kramerius je možnost rozkliknout jednotlivé dokumenty přímo z výsledků vyhledávání a zobrazit jejich detail.

V detailu dokumentu má uživatel k dispozici několik přehledně oddělených záložek, které umožňují nahlédnout na objekt z různých úhlů:
   - ÚDAJE – základní přehled informací o dokumentu.
   - MODS – metadata ve formátu MODS.
   - SOLR – indexovaná data, se kterými Kramerius pracuje při vyhledávání.
   - OCR – text získaný pomocí OCR.
   - ALTO – strukturovaná OCR data ve formátu ALTO.
   - INFO – základní informace o objektu (technické a systémové)
   - OBRÁZEK – náhled obrazových dat dokumentu.
   - POTOMCI – přehled podřízených objektů (např. stránky, svazky).
   - URL – odkaz, který po rozkliknutí otevře daný objekt v samostatném panelu přímo v příslušné digitální knihovně Kramerius.

Díky tomu uživatel může:
   - rychle ověřit stav metadat bez nutnosti přepínat mezi systémy,
   - porovnat indexovaná data s původními metadaty,
   - zkontrolovat OCR či strukturu dokumentu,
   - a v případě potřeby okamžitě přejít na objekt v produkčním rozhraní digitální knihovny.

Sekce Kramerius tak slouží nejen k vyhledávání, ale i k detailní diagnostice digitálních dokumentů a jejich metadat z jednoho místa.

🧪 **Příklad zobrazení záznamu z digitální knihovny:**

<img width="1202" height="652" alt="image" src="https://github.com/user-attachments/assets/e5f96c12-ad43-4619-a8c7-3179bceacec8" />


### 🧪 Diagnostika

Součástí sekce Kramerius je nástroj Diagnostika, který slouží k rychlé kontrole stavu dat v digitální knihovně.

#### 🏛 Výběr knihovny

Nejprve si uživatel zvolí:
   - jednu digitální knihovnu, nebo
   - více digitálních knihoven současně.
Diagnostika se vždy spouští pouze nad vybranými knihovnami.

<img width="1183" height="647" alt="image" src="https://github.com/user-attachments/assets/7644ddb0-3e34-4b14-9824-5041c73798c8" />

#### ▶️ Spuštění diagnostiky

Uživatel vybere jednu nebo více diagnostik ze seznamu a spustí jejich kontrolu. Diagnostiky jsou rozdělené do tematických skupin (např. strukturální nebo licenční).

Typicky se může jednat například o:
   - kontrolu osamocených objektů (strany, ročníky, výtisky apod.),
   - kontrolu nesprávně připojených objektů,
   - kontrolu chybějících nebo nepravděpodobných licencí.

Konkrétní nabídka diagnostik se může v čase měnit nebo rozšiřovat.

#### 📋 Výsledky diagnostiky

Výsledky diagnostiky se zobrazují v přehledné tabulce. S výsledky lze pracovat stejným způsobem jako s běžnými výsledky vyhledávání:
   - filtrovat je,
   - řadit,
   - rozkliknout detail dokumentu,
   - přejít přímo na objekt v digitální knihovně Kramerius.

Diagnostika slouží jako rychlá kontrola dat, která pomáhá odhalit problémové záznamy bez nutnosti ručního procházení digitální knihovny.

## 🧵 Sekce Procesy

### ⏳ Dlouhotrvající dotazy

Sekce Procesy obsahuje tzv. dlouhotrvající dotazy. Jde o speciální analytické procesy, které nelze realizovat běžným vyhledáváním nad indexovanými poli.

Tyto dotazy jsou určeny zejména pro:
   - složité analytické úlohy,
   - kontroly pracující s neindexovanými daty,
   - vícekrokové zpracování,
   - dlouhodobé nebo opakované sledování konkrétních jevů v datech.

#### ▶️ Spuštění dlouhotrvajícího dotazu

Uživatel spustí proces kliknutím na „Spustit nový dotaz“. Následně:
   1. vybere konkrétní proces,
   2. vyplní požadované vstupní parametry (pokud jsou definovány),
   3. potvrdí spuštění.

Po spuštění může zpracování:
   - trvat delší dobu (v řádu minut i déle),
   - probíhat na pozadí,
   - a výsledek je dostupný až po dokončení běhu procesu.

Délka běhu závisí na typu procesu, rozsahu dat a zadaných parametrech.

#### 🧪 Příklady dlouhotrvajících dotazů

V této sekci se může uživatel setkat například s procesy, které:
   - vyhledávají svazky s podezřele nízkým počtem čísel,
   - kontrolují konzistenci vybraných MARC polí (např. souřadnice),
   - ověřují správnost vyplnění indikátorů,
   - zjistit rozdíly mezi záznamy v katalogu a v digitální knihovně Kramerius.

Například:
Zjištění různých variant jména autora, např. Doyle, Arthur Conan s titulem Sir a bez něj; případně i chybějící nebo různé identifikátory u totožné autority.

Konkrétní nabídka procesů se může lišit podle instalace a potřeb instituce.
Sekce Procesy rozšiřuje možnosti Anakonu o specializované analýzy, které doplňují běžnou práci s katalogem a digitální knihovnou.

#### 👤 Role uživatelů

Běžný uživatel nemůže vytvářet ani upravovat dlouhotrvající dotazy.
   - Skripty připravuje a do systému vkládá specialista z IT oddělení / programátor.
   - Uživatel má k dispozici pouze seznam předem připravených procesů, které může spouštět.

Toto rozdělení rolí je záměrné – dlouhotrvající dotazy mohou být technicky náročné a jejich nesprávná konfigurace by mohla vést k chybným výsledkům nebo k nadměrnému zatížení systému.

