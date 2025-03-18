# Grunbdvoraussetzungen

1. Installiere Visual Studio Code (oder eine andere Entwicklungsumgebung)
1.1 überprüfe in der Powershell node -v und npm -v ob bereits versionen installiert sind. Versionen sollten wie unten angegeben sein, ansonsten deinstallieren und neu installieren´:

***

# Download and install fnm:
winget install Schniz.fnm
-- Powershell neu starten
# Download and install Node.js:
fnm install 22
# Verify the Node.js version:
node -v # Should print "v22.14.0".
# Verify npm version:
npm -v # Should print "10.9.2".

***

2. Installiere git Windows: öffne powershell und führe: 'winget install --id Git.Git -e --source winget' aus
3. Falls VS Code geöffnet war, schließe es und öffne es erneut, falls die installation erfolgreich war git git --version 'git version 2.48.1.windows.1' aus
4. Öffne den Ordner in den das Repository gecloned werden soll
5. Führe im Terminal: git clone https://github.com/Scotty2404/EventPlanner.git  aus
6. Öffne den Ordner in VSCode und überprüfe ob git node und npm mit ihre jkorrekten versionen vorhanden sind´

# Projekt Dependencies
öffne das frontend und führe npm i aus
öffne das Backend und führe npm i aus

# Starten des Projekts
starte zuerst den Backend server und die Backend API
starte jetzt das Frontend
