<p align="center">
  <img src="assets/icon.png" width="112" alt="Argus">
</p>

<h1 align="center">Argus</h1>

<p align="center">
  <b>Der leichte Replay-Clipper für Windows.</b><br>
  Läuft unsichtbar im Hintergrund. Passiert was Geiles, drückst du eine Taste und der Moment ist gespeichert.
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/Mystics0409/argus?label=Download&style=for-the-badge&color=7d6bff" alt="Download"></a>
  <img src="https://img.shields.io/badge/Windows-11-0078d4?style=for-the-badge" alt="Windows 11">
</p>

<p align="center">
  <img src="assets/clips.jpg" alt="Clip-Übersicht von Argus" width="860">
</p>

---

## Warum Argus?

|   |   |
|---|---|
| 🎯 **Eine Taste** | **F8 kurz** = die letzten 30 Sekunden · **F8 halten** = die letzten 2 Minuten. Die Taste kannst du frei wählen, auch Maus-Seitentasten. |
| 🎧 **Getrennte Tonspuren** | Game, Discord und Mikrofon landen jeweils auf einer eigenen Spur. Der Kumpel war zu laut? Im Editor einfach leiser machen. |
| 💬 **Direkt für Discord** | Ein Klick (oder eine eigene Taste) macht den Clip klein genug für Discord **ohne Nitro** und legt ihn in die Zwischenablage: im Chat nur noch **Strg+V**. Auf Wunsch macht Argus das automatisch nach jedem Clip. |
| 🪶 **Leicht** | Die Grafikkarte nimmt auf (Hardware-H.264), der Prozessor hat Pause. Kein Overlay im Spiel, keine Werbung, kein Konto, keine Datensammlung. |
| 🎮 **Spiel hat Vorrang** | Argus stellt sich bei Prozessor, Grafikkarte und Festplatte hinten an. Was es gerade verbraucht, siehst du live in den Einstellungen. |
| 🗂️ **Automatisch sortiert** | Jeder Clip kommt in die Kategorie seines Spiels. Favoriten, eigene Titel, Suche und Sortierung gibt's obendrauf. |
| 🧹 **Räumt selbst auf** | Wenn du willst, kommen alte Clips ab einer Grenze (GB oder Tage) automatisch in den Papierkorb. Favoriten bleiben immer. |
| ✂️ **Zusammenfügen** | Mehrere Clips zu einem Video verbinden, zum Beispiel für einen Zusammenschnitt vom Abend. Das Bild bleibt verlustfrei. |
| 🎙️ **Sauberer Ton** | Beim Export rechnet Argus Rauschen aus deinem Mikro und gleicht die Lautstärken an. Niemand muss den Clip leiser drehen. |

## So geht's

1. **Installieren** – [neueste Version herunterladen](../../releases/latest) und `Argus_…_x64-setup.exe` ausführen.
2. **Einrichten** – beim ersten Start fragt ein kurzer Assistent deine Clip-Taste und die Tonspuren ab und macht einen Test-Clip.
3. **Spielen** – Argus läuft im Hintergrund (Auge-Symbol neben der Uhr). Drück deine Taste, wenn was passiert. Ein kurzer Ton bestätigt, dass Argus clippt.

> **Windows warnt beim Installieren?** Der Installer ist nicht signiert (das kostet Geld), deshalb zeigt SmartScreen „Der Computer wurde durch Windows geschützt“. Klick auf **Weitere Informationen → Trotzdem ausführen**.

## Tasten

| Taste | Was passiert |
|---|---|
| Clip-Taste **kurz** (Standard F8) | speichert die letzten **30 Sekunden** |
| Clip-Taste **halten** | speichert die letzten **2 Minuten** |
| Discord-Taste (frei wählbar, standardmäßig aus) | verkleinert den letzten Clip für Discord und kopiert ihn, danach in Discord **Strg+V** |

Längen, Tasten und alles andere stellst du in Argus unter *Einstellungen* ein.

## Der Editor

Klick auf einen Clip öffnet den Editor: Anfang und Ende zuschneiden, jede Tonspur einzeln lauter, leiser oder stumm, in Zeitlupe (0,25×) oder doppelt so schnell anschauen. **Exportieren** speichert eine neue Datei, dein Original bleibt unverändert. Auf Wunsch wird dabei das Mikro entrauscht und die Lautstärke angeglichen. „Im Explorer zeigen“ bringt dich direkt zur fertigen Datei.

<p align="center">
  <img src="assets/editor.jpg" alt="Editor mit getrennten Tonspuren" width="860">
</p>

## Was in einem Clip steckt

Jeder Clip ist eine ganz normale MP4 und läuft überall. Drin sind mehrere Tonspuren:

| Spur | Inhalt |
|---|---|
| 1 · Mix | alles zusammen – das hörst du in jedem Player, in Discord, WhatsApp usw. |
| 2 · Game | der ganze PC-Sound außer Discord |
| 3 · Discord | der Sprachchat |
| 4 · Mikrofon | deine Stimme |

<details>
<summary><b>Einstellungen ansehen</b></summary>
<br>
<p align="center">
  <img src="assets/settings.jpg" alt="Einstellungen von Argus" width="860">
</p>
</details>

## Voraussetzungen

- **Windows 11** (die getrennte Aufnahme von Discord gibt es erst ab Windows 11)
- Grafikkarte mit H.264-Encoder: **NVIDIA** ab GTX 600, **AMD** ab RX 400, **Intel** ab HD 4000 – also praktisch jede aus den letzten zehn Jahren

## Fragen

<details>
<summary><b>Wo landen meine Clips?</b></summary>

Im Ordner `Videos\Argus`. Du kannst ihn in den Einstellungen ändern oder über *Ordner öffnen* direkt aufmachen.
</details>

<details>
<summary><b>Kostet das FPS?</b></summary>

Kaum. Die Aufnahme macht der Video-Encoder der Grafikkarte, ein eigener Chip neben dem Teil, der dein Spiel berechnet. Gemessen bei 1440p mit 60 FPS: Prozessor unter 1 %, Grafikkarte unter 1 %. Mit „Spiel hat Vorrang“ (standardmäßig an) stellt sich Argus außerdem hinten an, wenn es eng wird. Die letzten Minuten liegen im Arbeitsspeicher (je nach Qualität einige hundert MB), auf die Festplatte wird erst beim Clippen geschrieben. Wer will, lässt Argus nur aufnehmen, wenn ein Spiel läuft.
</details>

<details>
<summary><b>Warum muss ich für Discord nichts bezahlen?</b></summary>

Ohne Nitro darf eine Datei in Discord höchstens 20 MB groß sein. „Für Discord“ rechnet den Clip so um, dass er genau darunter passt: kurze Clips bleiben scharf (bis 1080p60), lange werden etwas kleiner. Hast du Nitro, stellst du das Limit in den Einstellungen höher.
</details>

<details>
<summary><b>Kann ich für einzelne Spiele andere Längen einstellen?</b></summary>

Ja: Einstellungen → *Pro Spiel*. Dort z. B. 60 Sekunden für Rainbow Six und 30 für Minecraft einstellen, oder Clippen in einem Spiel ganz ausschalten.
</details>

<details>
<summary><b>Wie beende ich Argus?</b></summary>

Fenster schließen lässt Argus im Hintergrund weiterlaufen, sonst könntest du ja nicht clippen. Ganz beenden: Rechtsklick auf das Auge-Symbol neben der Uhr → **Argus beenden**. Über dasselbe Menü kannst du auch sofort clippen oder den letzten Clip abspielen.
</details>

<details>
<summary><b>Schickt Argus Daten irgendwohin?</b></summary>

Nein. Argus hat kein Konto und keine Statistiken. Einzige Verbindung: Beim Start fragt es hier bei GitHub nach, ob es eine neuere Version gibt (lässt sich in den Einstellungen abschalten). Heruntergeladen wird dabei nichts, du bekommst nur einen Hinweis.
</details>

<details>
<summary><b>Wie werde ich es wieder los?</b></summary>

Windows-Einstellungen → Apps → Installierte Apps → Argus → Deinstallieren. Deine Clips im Ordner `Videos\Argus` bleiben dabei erhalten.
</details>

## Updates

Gibt es eine neue Version, zeigt Argus beim Öffnen ein Fenster mit allen Neuerungen, nie mitten im Spiel. Ein Klick auf **Jetzt aktualisieren** reicht: Argus lädt das Update, prüft es, installiert es und startet neu. Einstellungen, Clips, Favoriten und Titel bleiben erhalten.

> Von **0.2.0** auf 0.3.0 geht es noch einmal von Hand: Im Hinweis auf „Herunterladen“ klicken und den neuen Installer drüber installieren. Ab 0.3.0 reicht der eine Klick.

Alle Versionen findest du unter [Releases](../../releases).
