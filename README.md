# Dragonbane – wspólne archiwum kampanii

Archiwum do prowadzenia wielu przygód w **Dungeons & Dragons 5e (edycja 2024)**.

## Główna koncepcja
- **Bohater** to trwała karta postaci. Nie jest przypisany na stałe do jednej przygody.
- **Drużyna** to zestaw bohaterów, którzy wspólnie grają w danym okresie. Ta sama drużyna może brać udział w wielu przygodach.
- **Przygoda** to osobna historia z własnymi lokacjami, NPC, zadaniami i sesjami.
- **Świat** i **zasady** są wspólne, chyba że dana przygoda jawnie wprowadza wyjątek.

Nie kopiujemy kart postaci między przygodami. W pliku drużyny zapisujemy identyfikatory bohaterów, którzy biorą udział w danej historii.

## Struktura repozytorium
```text
campaign/
  world/                 # wspólny świat, regiony, historia i lore
  adventures/             # niezależne przygody
    _TEMPLATE/            # szablon nowej przygody
parties/                  # składy drużyn
characters/
  player-characters/      # bohaterowie graczy – po jednym katalogu na bohatera
  npcs/                   # wspólne NPC; NPC przygody zapisujemy przy tej przygodzie
sessions/                 # wspólne szablony i indeks sesji
rules/                    # zasady D&D 2024 i ustalenia stołu
templates/                # szablony bohatera, drużyny i przygody
assets/                   # mapy, ilustracje i handouty
dragonbane/               # osobna dokumentacja operacyjna kampanii Dragonbane
```

## Jak zacząć nową przygodę?
1. Skopiuj `campaign/adventures/_TEMPLATE/` do nowego katalogu, np. `campaign/adventures/001-zaginiona-kopalnia/`.
2. Utwórz lub wybierz drużynę w `parties/` i wpisz w niej identyfikatory bohaterów.
3. Uzupełnij plik `adventure.md` oraz notatki pierwszej sesji.
4. Po sesji zapisz jej przebieg w katalogu danej przygody.
5. Trwałe zmiany bohaterów aktualizuj w ich kartach – nie twórz kopii kart w przygodzie.

## Jak dodać bohatera?
Skopiuj `templates/character.md` do `characters/player-characters/<id-bohatera>/character.md`. Nadaj bohaterowi unikalny identyfikator, np. `bore`, `lyra`. Następnie dodaj ten identyfikator do pliku odpowiedniej drużyny.

## Zasady archiwizacji
- Fakty, plotki i hipotezy oznaczamy osobno.
- Nie przenosimy automatycznie wydarzeń z jednej przygody do drugiej.
- Bohater zachowuje ciągłość między przygodami tylko wtedy, gdy zdecydujemy, że to ta sama postać i ustalimy jej stan na początku kolejnej historii.
- Każda przygoda może mieć własny punkt startowy, poziom postaci i zasady przejścia.
- Zasady mechaniczne opieramy na D&D 5e 2024; przy niejasnościach zapisujemy źródło i decyzję MG.

## Indeks
- [Wspólny świat](campaign/world/README.md)
- [Przygody](campaign/adventures/README.md)
- [Drużyny](parties/README.md)
- [Bohaterowie graczy](characters/README.md)
- [NPC](characters/npcs/README.md)
- [Sesje i szablony](sessions/README.md)
- [Zasady D&D 2024](rules/dnd-2024.md)
- [Szablony](templates/README.md)

## Dragonbane

Osobna dokumentacja dla kampanii Dragonbane. Nie mieszać jej z zasadami D&D 5e:
- [START HERE — instrukcja i mapa dokumentacji](dragonbane/START_HERE.md)
- [Główne opracowanie zasad Dragonbane](dragonbane/OMOWIENIE_PODRECZNIKA_ZASADY.md)
- [Oryginalny podręcznik zasad — PDF](dragonbane/DB_Box_Zasady_2026-03_WEB.pdf)
- [Skrót zasad dla MG](dragonbane/ZASADY_SZYBKI_DOSTEP.md)
- [Drużyna — skrót przy stole](dragonbane/DRUZYNA.md)
- [Indeks NPC](dragonbane/NPC_INDEX.md)
- [Stan kampanii](dragonbane/STAN_KAMPANII.md)
