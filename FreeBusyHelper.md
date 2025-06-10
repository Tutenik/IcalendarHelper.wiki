# FreeBusyHelper Class

Poskytuje pomocné metody pro práci s komponentami typu FreeBusy v kalendáři Ical.Net.Calendar. Umožňuje interaktivní vytváření, zobrazování a odstraňování položek FreeBusy pomocí konzolového rozhraní.

`internal class FreeBusyHelper`

# Metody

## `public static FreeBusy Create()`
### Popis:
Vytvoří novou komponentu typu FreeBusy na základě vstupu uživatele. Uživateli se zobrazí výzva k zadání e-mailu organizátora a časového rozmezí (od - do).

### Návratová hodnota:
`FreeBusy` — nová instance komponenty s nastaveným UID, časovým razítkem, organizátorem, začátkem a koncem.

## `public static void Show(Calendar calendar)`

### Parametry:
`Calendar calendar` — instance kalendáře, jehož FreeBusy komponenty se mají zobrazit.

### Popis:
Zobrazí všechny FreeBusy komponenty v zadaném kalendáři. Pro každou komponentu vypíše začátek, konec, organizátora a případné účastníky.

## `public static void Remove(Ical.Net.Calendar calendar)`

### Parametry:
`Calendar calendar` — instance kalendáře, ze kterého se mají komponenty odstranit.

### Popis:
Interaktivně umožní uživateli vybrat a odstranit jednu nebo více FreeBusy položek z kalendáře. Po výběru položky uživatel potvrdí odstranění.