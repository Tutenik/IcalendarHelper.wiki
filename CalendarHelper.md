# CalendarHelper Class

Slouží jako konzolové rozhraní pro práci s kalendářem typu Ical.Net.Calendar. Umožňuje interaktivní přidávání, odebírání, zobrazování a import/export kalendářních položek v iCalendar formátu.

`internal class CalendarHelper`

### Parametry:

`_calendar`: Kalendářová instance (Ical.Net.Calendar), která bude spravována.

# Veřejné metody

## `void WriteMenu()`
Vypíše hlavní nabídku do konzole.

## `void Input()`
Zpracuje vstup od uživatele a volá příslušné akce podle výběru z nabídky.

## `static DateTime GetDateFromUser(string input)`
Interaktivní metoda, která zpracuje vstup uživatele a převede jej na instanci DateTime.

### * Parametry:

`input`: Počáteční textový vstup s datem.

### * Návratová hodnota:

`DateTime`: Validní datum, případně s časem, pokud byl zvolen.

## `static TimeSpan GetTimeFromUser()`
Vyžádá si od uživatele časový údaj ve formátu hh:mm.

### * Návratová hodnota:

`TimeSpan`: Časová hodnota zadaná uživatelem.

## `static bool AreYouSure(string question)`
Zobrazí potvrzovací dotaz v konzoli a očekává odpověď Y/N.

### * Parametry:

`question`: Text otázky pro potvrzení.

### * Návratová hodnota:

`true`, pokud uživatel potvrdí; jinak false.

# Privátní metody

## `void Export()`
Exportuje aktuální kalendář do .ics souboru podle cesty zadané uživatelem.

## `void Import()`
Načte .ics soubor z disku a vytvoří novou instanci Calendar.

## `void Show()`
Zobrazí jednotlivé typy kalendářních položek (VEVENT, VTODO, VFREEBUSY) podle volby uživatele.

## `void Add()`
Umožňuje uživateli přidat novou událost, úkol nebo volno do kalendáře.

## `void Remove()`
Umožňuje uživateli odebrat položky z kalendáře podle typu (událost, to-do, volno).