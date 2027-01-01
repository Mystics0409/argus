# Argus

Leichtgewichtiger Replay-Clipper für Windows 11. Läuft im Hintergrund und speichert per Tastendruck die letzten Sekunden:

- **Taste kurz drücken** → die letzten 30 Sekunden
- **Taste halten** → die letzten 2 Minuten

Game, Discord und Mikrofon landen auf getrennten Tonspuren. Dazu gibt es einen kleinen Editor zum Zuschneiden und eine Discord-Taste, die den letzten Clip unter das Upload-Limit ohne Nitro bringt und in die Zwischenablage kopiert. Kein Overlay, keine Werbung, kein Konto.

## Installieren

1. Unter [**Releases**](../../releases/latest) die Datei `Argus_x.y.z_x64-setup.exe` herunterladen.
2. Ausführen. Windows SmartScreen kann warnen, weil der Installer nicht signiert ist: *Weitere Informationen → Trotzdem ausführen*.
3. Beim ersten Start fragt ein kurzer Assistent Clip-Taste und Tonspuren ab.

Gibt es eine neue Version, zeigt Argus beim Start einen Hinweis mit Download-Knopf.

## Voraussetzungen

- Windows 11
- Grafikkarte mit H.264-Hardware-Encoder (NVIDIA ab GTX 600, AMD ab RX 400, Intel ab HD 4000)

Clips landen in `Videos\Argus`. Beenden: Rechtsklick aufs Auge-Symbol neben der Uhr → *Argus beenden*.
