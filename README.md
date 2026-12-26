Was in diesem Ordner liegt
==========================
Die .geode-Datei wurde entpackt. Dateien in "analyse/" wurden zusätzlich erzeugt:

  *.strings.txt  alle lesbaren Texte aus der Binärdatei (Offset + Text)
  *.pe.txt       Windows-DLL: Sektionen, Exporte, Importe (mit Klasse::Methode, wenn lesbar)

Binärdateien gefunden:
  - absolllute.megahack.android32.so: 2.71 MB, 13764 Strings (nur Strings, kein PE-Format)
  - absolllute.megahack.android64.so: 4.48 MB, 8231 Strings (nur Strings, kein PE-Format)
  - absolllute.megahack.dll: 17.74 MB, 89697 Strings, x64, 30 Exporte, 31 importierte DLLs [libcocos2d.dll (1152), Geode.dll (108)]
  - absolllute.megahack.dylib: 7.64 MB, 29817 Strings (nur Strings, kein PE-Format)

Echten Pseudo-C-Code bekommst du mit Ghidra (kostenlos, https://ghidra-sre.org):
  1. Neues Projekt anlegen, die .dll/.so/.dylib per File > Import File laden.
  2. Auto-Analyse starten (Standardoptionen).
  3. Im Symbol Tree Funktionen suchen, im Decompile-Fenster steht der Pseudo-C-Code.
  4. Namen der Geometry-Dash-Funktionen findest du in https://github.com/geode-sdk/bindings
Hinweis: Variablennamen, Kommentare und Dateistruktur des Originalcodes gehen beim Kompilieren verloren.
Prüfe vorher, ob die Mod Open Source ist (Link meist in mod.json oder im Geode-Index).
