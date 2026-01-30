# Sekce Katalog

Sekce Katalog slouží k práci s daty vybrané knihovny. Uživatel může:
- vyhledávat v celém fondu knihovny,
- nebo v konkrétní bázi (např. MZK01, MZK03), pokud je fond takto členěn.

## Výběr knihovny

Nejprve je nutné zvolit knihovnu, se kterou chcete pracovat. Pokud má knihovna více bází, můžete:
- vybrat konkrétní bázi,
- nebo vyhledávat napříč všemi bázemi,
- nebo zvolit libovolnou podmnožinu bází ve vybrané knihovně.

Anakon si bude pamatovat poslední zvolenou bázi, dokud tento výběr nezměníte.

## Četnosti

Funkce Četnosti umožňuje zobrazit přehled hodnot uložených v datech a počet jejich výskytů v záznamech.

Uživatel může vybrat:
- jedno pole, nebo
- kombinaci až tří polí.

Výsledkem je tabulka, která zobrazuje jednotlivé hodnoty (nebo jejich kombinace) a počet záznamů, ve kterých se vyskytují. Výsledky jsou automaticky seřazeny od nejčastějších po nejméně časté.

Příklad:  
Při výběru pole autor se zobrazí počet záznamů pro jednotlivé autory.  
Při kombinaci polí autor + žánr se zobrazí počet záznamů pro jednotlivé kombinace autora a žánru (např. Autor A – sci-fi: 15 záznamů).

Četnosti lze využít například pro:
- rychlé statistické přehledy,
- kontrolu nekonzistentních zápisů,
- orientaci v rozsahu problému.

S výslednou tabulkou lze dále pracovat – data lze filtrovat, řadit a použít je jako podklad pro další práci.

## Filtry a podmínky

Výsledky vyhledávání lze dále omezovat pomocí filtrů.

### Podmínky

Filtry se skládají z jednotlivých podmínek, které lze:
- seskupovat pomocí logických operátorů AND / OR,
- vnořovat do sebe,
- kombinovat podle potřeby.

Podmínky lze zadávat nejen v rámci jednotlivých polí, ale i na konkrétní podpole.

### Existence a neexistence polí

Existenci nebo neexistenci pole či podpole lze zadat prázdnou hodnotou a vhodným operátorem:

Existence se zadá jako podmínka, která má prázdný zadaný text a vybraný operátor je „rovná se“.  
U neexistence je to potom operátor „nerovná se“.

Podmínka 700 = → existuje pole 700

Podmínka 700.a = → existuje pole 700 a zároveň v něm existuje podpole a

Podmínka 700 ≠ → neexistuje pole 700

Podmínka 700.a ≠ → neexistuje pole 700 nebo v něm neexistuje podpole a

## Přepínače vyhledávání

### Case sensitive  aA

Výchozí nastavení je nerozlišovat velikost písmen (case insensitive). Toto chování platí pouze pro základní znaky abecedy.
- a = A
- č ≠ Č

Zapnutím přepínače case sensitive se velikost písmen rozlišuje.

### Regulární výraz  .*

U textových polí lze zapnout vyhledávání pomocí regulárního výrazu. To umožňuje pokročilé vzory hledání.

Základní příklady:
- obsahuje písmeno „a“: .*a.*
- začíná na „AB“: AB.*
- končí na .pdf: .*\.pdf
- končí na .jpg, .png nebo .gif: .*\.(jpg|png|gif)

Kotvy ^ a $ nejsou podporované.

### Více hodnot

U některých podmínek je možné zadat více hodnot současně pomocí víceřádkového vstupu. Každá hodnota se zadává na samostatný řádek.

Hodnoty zadané tímto způsobem jsou mezi sebou vždy spojeny logickým operátorem OR. Slouží tedy jako výčet možností, kdy stačí splnění alespoň jedné z nich.

Tento způsob zadávání slouží ke zjednodušení dotazu – není nutné vytvářet samostatnou podmínku pro každou hodnotu zvlášť.

Poznámka:  
Logické operátory AND / OR lze měnit pouze mezi jednotlivými dotazy nebo mezi skupinami podmínek.

V rámci jedné podmínky s víceřádkovým zadáním se vždy používá pouze operátor OR.

## Speciální symboly v textových polích

- * nahrazuje libovolný počet znaků (včetně nuly).
- Pokud hvězdičku nezadáte, systém ji automaticky doplní na začátek i konec (vyhledávání „obsahuje“).

Příklady:
- Karel → obsahuje „Karel"
- "Karel" → přesná shoda
- Karel* → začíná na „Karel"
- *Karel → končí na „Karel"

Pro vyhledávání znaků * nebo " přímo v datech je nutné použít regulární výraz.

Příklad z praxe:  
Zjištění, kolik knih od Karla Absolona není v daném katalogu uvedeno ve stavu “digitalizováno” (nemá vyplněné url v poli 856) a zároveň má přiděleno platné číslo ČNB. Zároveň zjišťuje u jednotlivých záznamů pro nalezení knih ve skladu knihovny (signatury, čárové kódy), aby knihy mohly být připraveny pro digitalizaci.

## Zobrazení výsledků

Výsledky vyhledávání v sekci Katalog se zobrazují v tabulce, která umožňuje další práci s nalezenými daty. Tabulka neslouží pouze k pasivnímu prohlížení výsledků, ale funguje jako pracovní plocha pro jejich třídění, filtrování a přípravu k exportu.

### Práce s tabulkou výsledků

V horní části tabulky se nachází nástroje, které umožňují:
- řazení výsledků podle jednotlivých sloupců,
- změnu pořadí sloupců podle aktuální potřeby,
- filtrování hodnot v konkrétních sloupcích,
- rozdělení vícenásobných hodnot do více řádků, což usnadňuje čtení i další analýzu dat,
- možnost přidání dalších sloupců pro kontrolu nebo doplnění dalších informací z dalších polí.

Tyto nástroje fungují obdobně jako u tabulkových procesorů a umožňují uživateli rychle se zorientovat i ve větším množství výsledků. Vždy je nutné rozkliknout konkrétní pole (název sloupce), aby se panel nástrojů zobrazil.

### Export výsledků

Tabulku výsledků je možné stáhnout ve formátu CSV a dále s ní pracovat například v Excelu nebo jiném analytickém nástroji.

Důležité upozornění:  
Do CSV se vždy exportují pouze ta data, která jsou aktuálně zobrazena v tabulce. Pokud potřebujete stáhnout větší množství záznamů, je nutné tomu předem přizpůsobit počet zobrazených výsledků na stránce.

Export tak přesně odpovídá tomu, co uživatel vidí na obrazovce – včetně aplikovaných filtrů, řazení a úprav sloupců.

### Detail záznamu v katalogu

V sekci Katalog lze z výsledků vyhledávání rozkliknout jednotlivé záznamy a zobrazit jejich detail. Detail slouží k rychlé kontrole katalogizačních dat bez nutnosti přepínat do katalogizačního systému.

V detailu záznamu má uživatel k dispozici tyto záložky:
- INFO – základní informace o záznamu a odkazy na související systémy.
- MARC – kompletní katalogizační záznam ve formátu MARC 21.
- JSON – strukturovaná podoba katalogového záznamu ve formátu JSON, určená především pro technickou kontrolu a další strojové zpracování dat.

Díky detailu záznamu může uživatel:
- rychle ověřit správnost katalogizačních dat,
- zkontrolovat obsah jednotlivých polí a podpolí,
- a v případě potřeby přejít přímo na záznam v knihovním katalogu.
