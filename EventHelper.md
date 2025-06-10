# EventHelper Class

Třída poskytuje metody pro interaktivní vytváření, zobrazování a odstraňování kalendářních událostí (CalendarEvent) v rámci kalendáře Ical.Net.Calendar. Uživatel je vedený konzolovými výzvami k zadání detailů události, včetně názvu, popisu, lokace, kategorií, datumu a času, stavu, opakování a připomenutí.

`internal class EventHelper`

### Výčtový typ STATUS
Popisuje možné stavy události:

`TENTATIVE` — Návrh, neformální.

`CONFIRMED` — Potvrzená událost.

`CANCELLED` — Zrušená událost.

# Metody
## `public static CalendarEvent Create()`

### Popis:
Interaktivně vytvoří novou událost. Uživatel zadává informace o názvu, popisu, lokaci, kategoriích, datu začátku a konce, stavu události, připomenutí a možnosti opakování.

### Návratová hodnota:
`CalendarEvent` — instance nově vytvořené události připravená pro přidání do kalendáře.

## `public static void Show(Ical.Net.Calendar calendar)`

### Parametry:
`Ical.Net.Calendar calendar` — kalendář, jehož události se mají zobrazit.

### Popis:
Zobrazí v konzoli všechny události v kalendáři včetně jejich základních vlastností, jako je název, popis, lokace, začátek, konec, délka, datum vytvoření, poslední úprava, stav a počet úprav.

## `public static void Remove(Ical.Net.Calendar calendar)`

### Parametry:
`Ical.Net.Calendar calendar` — kalendář, ze kterého se mají události odstranit.

### Popis:
Interaktivně umožní uživateli vybrat jednu nebo více událostí k odstranění. Po výběru uživatel potvrzuje odstranění jednotlivých položek.

## `private static List<RecurrencePattern> AddRecurrence()`

### Popis:
Interaktivní metoda pro přidání pravidla opakování události. Uživatel zadává frekvenci (denní, týdenní, měsíční, roční), interval opakování a konec opakování (počet výskytů nebo datum).

### Návratová hodnota:
`List<RecurrencePattern>` — seznam pravidel opakování (většinou s jedním prvkem).