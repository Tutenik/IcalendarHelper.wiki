# ToDoHelper Class

Třída poskytuje metody pro interaktivní vytváření, zobrazování a odstraňování úkolů (Todo) v rámci kalendáře Ical.Net.Calendar. Uživatel je konzolově veden k zadání detailů úkolu, jako jsou začátek, konec, název, popis, důležitost a stav úkolu.

`internal class ToDoHelper`

## Výčtový typ STATUS
Definuje možné stavy úkolu:

`NeedsAction` — Úkol čeká na zpracování.

`Completed` — Úkol dokončen.

`InProcess` — Úkol je v procesu řešení.

`Cancelled` — Úkol zrušen.

# Metody

## `public static Todo Create()`

### Popis:
Interaktivně vytvoří nový úkol. Uživatel zadává začátek a konec úkolu, název, popis, prioritu a stav úkolu.

### Návratová hodnota:
`Todo` — instance nového úkolu připravená k přidání do kalendáře.

## `public static void Show(Calendar calendar)`

### Parametry:
`Calendar calendar` — kalendář, jehož úkoly se mají zobrazit.

### Popis:
Zobrazí všechny úkoly v kalendáři v konzoli s detaily jako název, popis, datum začátku a konce, stav, důležitost, data vytvoření, poslední úpravy a dokončení. Zobrazí také kategorie a účastníky, pokud jsou definovaní.

## `public static void Remove(Ical.Net.Calendar calendar)`

### Parametry:
`Ical.Net.Calendar calendar` — kalendář, ze kterého se mají úkoly odstranit.

### Popis:
Interaktivně umožní uživateli vybrat jeden nebo více úkolů k odstranění. Před odstraněním vyžaduje potvrzení.

