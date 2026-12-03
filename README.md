# Leaf Client (Fabric-Mod für Minecraft 1.21.11)

Mit der **rechten Shift-Taste** öffnet und schließt sich das Leaf-Client-Menü (nur in einer Welt).

Version 1.0.0 kann:
- FPS Booster (kleinere Sichtweite, keine Wolken)
- Better HUD: Leaf-Client-Label, FPS, Koordinaten, CPS
- Dark Mode für die Anzeigen

## So bekommst du die fertige Mod (JAR) – ohne Programme auf dem PC

1. Gehe auf https://github.com und erstelle ein kostenloses Konto (falls du keins hast).
2. Oben rechts auf **+** → **New repository**. Name: `leafclient`, **Public**, dann **Create repository**.
3. Auf der neuen Seite auf **uploading an existing file** klicken.
4. Entpacke diese ZIP und ziehe **alle Dateien und Ordner** (auch den Ordner `.github`) in das Browserfenster. Unten **Commit changes**.
5. Oben auf **Actions** klicken. Der Build läuft (gelber Punkt, 3–5 Minuten) und wird grün.

## Mod im Launcher benutzen (LeafClient.exe)

**Weg A – automatisch (empfohlen):**
Im Launcher unter **Settings** bei „Leaf Client mod: GitHub repository“ eintragen: `DEINNAME/leafclient`
(DEINNAME = dein GitHub-Benutzername). Bei jedem Klick auf **PLAY** lädt der Launcher dann die neueste Mod
und installiert automatisch die Fabric API. Fertig.

**Weg B – von Hand:**
Auf **Actions** → grüner Eintrag → unten **Artifacts** → ZIP laden → `leafclient-1.0.0.jar` (die Datei ohne `-sources`)
in den Ordner `leaf-mod` legen (Launcher → Settings → **Open leaf-mod folder**).

Im Spiel dann in eine Welt gehen und die **rechte Shift-Taste** drücken.

## Wenn der Build rot wird

Klicke auf den roten Eintrag → **build** → öffne den Schritt mit dem Fehler und schicke mir einen Screenshot vom Fehlertext.
