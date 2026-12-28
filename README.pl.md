<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="kcd1-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/kcd1-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/kcd1-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Kingdom%20Come:%20Deliverance-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/kingdomcomedeliverance/mods/2571"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · **Polski** · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

**Kingdom Come Co-Deliverance** — kooperacja do pierwszego **Kingdom Come: Deliverance**: przeżywajcie razem fabułę gospodarza, do 4 graczy.

> **Pierwsza publiczna beta (v0.4.11) — spodziewaj się błędów.** Dotąd mod był testowany na jednym komputerze, a 1–3 przyjaciół udawał program. Nikt jeszcze nie próbował go z kilkoma prawdziwymi graczami przez Steam, więc możesz być jednym z pierwszych. Jeśli coś się zepsuje, naciśnij F7 → „Wyślij dziennik autorowi” albo napisz na stronie Nexus: to bardzo pomaga.

## Co już działa
- Do 4 graczy. Dołączanie przez zaproszenie Steam albo kod lobby, także w trakcie gry. Jeśli gospodarz wyjdzie, jego miejsce zajmuje inny gracz.
- **Fabuła gospodarza jest wspólna:** zadania i cele zaczynają się, postępują i kończą także w twojej grze. W dialogach gospodarza na odpowiedź głosują ci, którzy stoją obok.
- Widać, jak przyjaciele chodzą, jeżdżą konno, walczą i niosą pochodnię, w swoich ubraniach i ze swoją bronią.
- Postacie, zwierzęta, wrogowie i pora dnia są wspólne z przyjaciółmi w pobliżu; łup też może być wspólny, a do tego dostajesz połowę doświadczenia przyjaciół obok.
- Wrogowie dzielą się między wszystkich graczy i na każdym ekranie walczą z tym samym.
- Zamiast zginąć od ciosu padasz na 60 s, a przyjaciel może cię podnieść.
- Podejdź do przyjaciela i naciśnij **E**: wymiana, pojedynek o stawkę, kości, wyścig, łucznictwo. Możesz mu nawet opróżnić kieszenie.
- „Braterstwo”: gałąź umiejętności, która rośnie tylko od wspólnej gry, 8 poziomów i 8 umiejętności.
- Gdy przyjaciel trafi do więzienia, masz 60 s, by wpłacić za niego kaucję u dowolnego strażnika.
- Czat, znaczniki, znaki na kompasie, czat głosowy (na początku wyłączony).
- **Zapisy co-op trafiają do osobnej linii gry**, zapisy z gry solo zostają nietknięte.
- W nowej grze można pominąć prolog.
- Menu i powiadomienia po angielsku, rosyjsku, polsku, niemiecku, czesku, hiszpańsku, portugalsku (Brazylia) i chińsku (uproszczonym).

## Czego jeszcze nie ma
- Wspólnego snu i czekania: gdy śpi jeden gracz, czas może przeskoczyć u wszystkich, a zadania z limitem czasu mogą się nie udać.
- Wspólnego oglądania przerywników: widzi je tylko gracz, u którego się zaczęły, pozostali dostają powiadomienie.
- Fabuły DLC nie były sprawdzane w kooperacji.
- Przegrana w bójce na pięści z zadania nadal liczy się jak powalenie przez wroga. Poprawka jest w drodze.

## Instalacja
1. Rozpakuj archiwum w dowolnym miejscu i zamknij grę.
2. Uruchom `install.bat`. Sam znajdzie grę przez Steam i najpierw zrobi kopię zapisów w `Saved Games\kingdomcome_backups`.
3. Uruchamiaj grę ze Steam jak zwykle. Wszyscy muszą mieć tę samą wersję moda.

Odinstalowanie: `uninstall.bat`. Zapisy pozostają nietknięte.

## Jak grać
1. Wszyscy wczytują zapis po prologu albo zaczynają nową grę z opcją „Pomiń prolog: Tak”. **Nowa gra może usunąć stare zapisy w swoim miejscu:** zrób kopię i przeczytaj, o co pyta gra.
2. Jeden gracz naciska **F7** (albo Esc → „Kooperacja”) i wybiera „Utwórz grę dla przyjaciół”. Tam widać kod lobby.
3. Pozostali wybierają „Dołącz kodem” albo przyjmują zaproszenie Steam. Trzeba mieć gospodarza w znajomych na Steam; aby grać z innymi, gospodarz wybiera „Utwórz grę publiczną”.
4. Jesteście daleko od siebie? F7 → gracze → imię przyjaciela → idź do niego.

Klawisze:
- **F7** — księga co-op (menu)
- **E** obok przyjaciela — rozmowa
- **Y** — czat
- **Środkowy przycisk myszy** — znacznik
- **F8** — podążaj za przyjacielem po jego szybkiej podróży (w ciągu 30 s)

W księdze jest też „Zestaw testera”: najlepszy ekwipunek, 100 000 groszy i wszystkie umiejętności na 20. Zmienia postać na stałe, więc nie bierz go, jeśli chcesz grać normalnie.

## Raporty i dziennik
Ta beta wysyła autorowi swój dziennik: przy starcie i wyjściu, co minutę w kooperacji (co 3 minuty solo) i gdy coś się zepsuje. Nazwy, czat, kody lobby, Steam ID, adresy i foldery są najpierw wycinane, a zrzuty pamięci nigdy nie są wysyłane. Przy starcie mod pyta też GitHuba o nową wersję. Aby wyłączyć raporty, dodaj do `Bin\Win64\co_deliverance.ini`:
```
[telemetry]
send_reports=0
```
Jeśli zamiast tego wpiszesz `send_logs=0`, wyłączysz tylko dzienniki, a raporty o błędach zostaną.

## Wymagania
Kingdom Come: Deliverance na Steam, aktualna wersja (1.9.8). Wszyscy muszą mieć tę samą wersję moda. Inne mody: dołączyć można tylko z tymi, które ma też gospodarz.

## Licencja
© 2026 ImmortalSouull. Wszelkie prawa zastrzeżone — ten mod **nie jest open source**. Publikuję go tylko tutaj, na GitHubie, i na [Nexus Mods](https://www.nexusmods.com/kingdomcomedeliverance/mods/2571). Możesz w niego grać, pokazywać go w filmach i na streamach (podając nazwę moda, autora ImmortalSouull i link do strony, z której go pobrano) oraz dodawać go do kolekcji Nexus. Ponowne wrzucanie, zmienione wersje, tłumaczenia i używanie kodu wymagają mojej zgody — Discord: **immortal_souul**. Pełne warunki: [LICENSE](LICENSE); komponenty innych autorów: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
