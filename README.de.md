<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="kcd1-coop" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/kcd1-coop/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/kcd1-coop?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Kingdom%20Come:%20Deliverance-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/kingdomcomedeliverance/mods/2571"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · **Deutsch** · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

**Kingdom Come Co-Deliverance** — Koop für das erste **Kingdom Come: Deliverance**: erlebt die Geschichte des Hosts gemeinsam, bis zu 4 Spieler.

> **Erste öffentliche Beta (v0.4.11) — rechne mit Fehlern.** Bisher wurde die Mod auf einem einzigen PC getestet, 1 bis 3 Freunde spielte ein Programm. Mit mehreren echten Spielern über Steam hat sie noch niemand ausprobiert, du gehörst also vielleicht zu den Ersten. Wenn etwas kaputtgeht, drücke F7 → „Log an den Autor senden“ oder schreib auf der Nexus-Seite: Das hilft sehr.

## Was schon geht
- Bis zu 4 Spieler. Beitritt per Steam-Einladung oder Lobby-Code, auch mitten im Spiel. Geht der Host, übernimmt ein anderer Spieler.
- **Die Geschichte des Hosts ist gemeinsam:** Aufgaben und Ziele beginnen, laufen weiter und enden auch in deinem Spiel. In den Dialogen des Hosts stimmen die Umstehenden über die Antwort ab.
- Du siehst deine Freunde gehen, reiten, kämpfen und eine Fackel tragen, in ihrer eigenen Kleidung und mit ihren eigenen Waffen.
- NPCs, Tiere, Gegner und Tageszeit teilst du mit den Freunden in der Nähe; auch Beute kann geteilt werden, und du bekommst die Hälfte der Erfahrung von Freunden neben dir.
- Gegner verteilen sich auf alle Spieler und kämpfen auf jedem Bildschirm gegen denselben.
- Statt an einem Schlag zu sterben, gehst du für 60 s zu Boden, und ein Freund kann dir aufhelfen.
- Geh zu einem Freund und drücke **E**: Handel, Duell mit Einsatz, Würfeln, Wettrennen, Bogenschießen. Du kannst ihm sogar die Taschen leeren.
- „Kameradschaft“: ein Talentzweig, der nur durch gemeinsames Spielen wächst, 8 Stufen und 8 Talente.
- Sitzt ein Freund im Kerker, hast du 60 s, um bei einer beliebigen Wache seine Kaution zu zahlen.
- Chat, Markierungen, Zeichen auf dem Kompass, Sprachchat (zuerst aus).
- **Koop-Spielstände landen in einer eigenen Spiellinie**, deine Einzelspieler-Spielstände bleiben, wie sie sind.
- Ein neues Spiel kann den Prolog überspringen.
- Menü und Hinweise auf Englisch, Russisch, Polnisch, Deutsch, Tschechisch, Spanisch, Portugiesisch (Brasilien) und Chinesisch (vereinfacht).

## Was noch fehlt
- Gemeinsam schlafen und warten: Schläft ein Spieler, kann die Zeit bei allen springen, und Aufgaben mit Zeitlimit können scheitern.
- Zwischensequenzen gemeinsam ansehen: Nur wer sie ausgelöst hat, sieht sie, die anderen bekommen einen Hinweis.
- Die Geschichten der DLCs wurden im Koop nicht getestet.
- Eine verlorene Faustkampf-Aufgabe zählt noch, als hätte dich ein Gegner niedergeschlagen. Die Korrektur ist unterwegs.

## Installation
1. Entpacke das Archiv irgendwohin und schließe das Spiel.
2. Starte `install.bat`. Es findet das Spiel über Steam und legt zuerst eine Kopie deiner Spielstände in `Saved Games\kingdomcome_backups` an.
3. Starte das Spiel wie gewohnt über Steam. Alle brauchen dieselbe Version der Mod.

Entfernen: `uninstall.bat`. Deine Spielstände werden nicht angerührt.

## So wird gespielt
1. Alle laden einen Spielstand nach dem Prolog oder beginnen ein neues Spiel mit „Prolog überspringen: Ja“. **Ein neues Spiel kann die alten Spielstände auf seinem Platz löschen:** Mach eine Kopie und lies, was das Spiel fragt.
2. Ein Spieler drückt **F7** (oder Esc → „Koop“) und wählt „Spiel für Freunde erstellen“. Dort steht der Lobby-Code.
3. Die anderen wählen „Mit Code beitreten“ oder nehmen die Steam-Einladung an. Ihr müsst mit dem Host auf Steam befreundet sein; für andere wählt der Host „Öffentliches Spiel erstellen“.
4. Zu weit auseinander? F7 → Spieler → Name des Freundes → zu ihm gehen.

Tasten:
- **F7** — das Koop-Buch (Menü)
- **E** neben einem Freund — mit ihm reden
- **Y** — Chat
- **Mittlere Maustaste** — Markierung
- **F8** — einem Freund nach seiner Schnellreise folgen (innerhalb von 30 s)

Im Buch gibt es auch eine „Tester-Ausrüstung“: die beste Ausrüstung, 100 000 Groschen und alle Fähigkeiten auf 20. Sie verändert deine Figur dauerhaft, also lass sie liegen, wenn du normal spielen willst.

## Berichte und Log
Diese Beta schickt dem Autor ihr Log: beim Start und beim Beenden, im Koop jede Minute (allein alle 3 Minuten) und wenn etwas kaputtgeht. Namen, Chat, Lobby-Codes, Steam-IDs, Adressen und Ordner werden vorher entfernt, Speicherabbilder werden nie gesendet. Beim Start fragt die Mod außerdem GitHub nach einer neuen Version. Zum Abschalten der Berichte kommt das in `Bin\Win64\co_deliverance.ini`:
```
[telemetry]
send_reports=0
```
Mit `send_logs=0` stattdessen werden nur die Logs abgeschaltet, Fehlerberichte bleiben an.

## Voraussetzungen
Kingdom Come: Deliverance auf Steam, die aktuelle Version (1.9.8). Alle brauchen dieselbe Version der Mod. Andere Mods: Beitreten geht nur mit solchen, die auch der Host hat.

## Lizenz
© 2026 ImmortalSouull. Alle Rechte vorbehalten — diese Mod ist **nicht Open Source**. Sie wird nur hier auf GitHub und auf [Nexus Mods](https://www.nexusmods.com/kingdomcomedeliverance/mods/2571) veröffentlicht. Ihr dürft sie spielen, in Videos und Streams zeigen (nennt die Mod, ihren Autor ImmortalSouull und die Seite, von der ihr sie habt, mit Link) und zu Nexus-Collections hinzufügen. Erneutes Hochladen, veränderte Versionen, Übersetzungen und die Wiederverwendung des Codes nur mit meiner Erlaubnis — Discord: **immortal_souul**. Vollständige Bedingungen: [LICENSE](LICENSE); Teile Dritter: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
