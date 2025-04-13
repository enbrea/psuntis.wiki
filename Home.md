# Einführung

PSUntis ist ein [PowerShell-Modul](https://www.powershellgallery.com/packages/PsUntis) für die Nutzung von Untis auf Kommandozeilenebene. 

## Die Untis-Kommandzeile

### GPU-Export

Mit Untis kannst Du Daten als GPU-Dateien exportieren, dies sind CSV-Dateien. Jede GPU-Datei deckt einen bestimmten Datenaspekt von Untis ab (z.B. werden in der Datei `GPU014.txt` die Vertretungen exportiert). Du hast zwei Möglichkeiten, um GPU-Dateien mit Untis zu erstellen

#### 1. Interaktiv

Du kannst die GPU-Dateien interaktiv aus Untis heraus erstellen (siehe `Datei > Import/Export > Export TXT Datei`). Es empfiehlt sich, die Option `Encoding: UTF-8` zu aktivieren.

#### 2. Kommandozeile

Du kannst die Kommandozeile nutzen, um diese Aufgabe zu automatisieren. 

Der Syntax zum Exportieren einer *einzelnen* GPU-Datei lautet:
```
Untis <Name der Untis-Datei> /exp<xxx>[=<Name der GPU-Datei>]
```	
    
Der Syntax zum Exportieren *aller* GPU-Dateien lautet: 
```
Untis <Name der Untis-Datei> /exp*[=<Name des Ausgabeordners>]
```
    
Beispiele:
```
"c:\Programme\Untis\2020\Untis" c:\daten\beispiel.gpn /exp001=c:\daten\GPU001.txt
"c:\Programme\Untis\2020\Untis" c:\daten\beispiel.gpn /exp*=c:\daten
"c:\Programme\Untis\2022\Untis" c:\daten\beispiel.untis /exp001=c:\daten\GPU001.txt
"c:\Programme\Untis\2022\Untis" c:\daten\beispiel.untis /exp*=c:\daten
```

Beim Einsatz von Untis MultiUser ist der Syntax etwas anders. 

Der Syntax zum Exportieren einer *einzelnen* GPU-Datei lautet hier:
```
Untis DB~<Schulnummer>~<Schuljahr>~<Version> /exp<xxx>[=<Name der GPU-Datei>] /user=<Benutzer> /pw=<Kennwort>
```	
	
Der Syntax zum Exportieren *aller* GPU-Dateien lautet hier: 
```
Untis DB~<Schulnummer>~<Schuljahr>~<Version> /exp*[=<Name des Ausgabeordners>] /user=<Benutzer> /pw=<Kennwort>
```

Beispiele:
```
"c:\Programme\Untis\2020\Untis" DB~12345~2020-2021~1 /exp001=c:\daten\GPU001.txt /user=Administrator /pw=qwertz
"c:\Programme\Untis\2020\Untis" DB~12345~2020-2021~1 /exp*=c:\daten /user=Administrator /pw=qwertz
```

Diese Kommandozeilenbefehle sind im Cmdlet [[Start-UntisExport|Cmdlet-Start-UntisExport]] gekapselt.
	
### XML-Export 

Mit Untis kannst Du Daten als XML-Datei exportieren ([siehe offizielle XSD](https://www.untis.at/fileadmin/downloads/xsd/XmlInterface-3.5.xsd)). Du hast zwei Möglichkeiten, um eine XML-Datei mit Untis zu erstellen.

#### 1. Interaktiv

Du kannst die XML-Datei interaktiv aus Untis heraus erstellen (siehe `Datei > Import/Export > Untis > XML-Export`). Es empfiehlt sich, die Option `Encoding: UTF-8` zu aktivieren.

#### 2. Kommandozeile 

Du kannst die Kommandozeile nutzen, um diese Aufgabe zu automatisieren. 

Der Syntax lautet:
```
Untis <Name der Untis-Datei> /xml[=<Name der XML-Datei>]
```	

Beispiel:
```
"c:\Programme\Untis\2020\Untis" c:\daten\beispiel.gpn /xml=c:\daten\export.xml
```

Beim Einsatz von Untis MultiUser ist der Syntax etwas anders. 

Der Syntax lautet hier:
```
Untis DB~<Schulnummer>~<Schuljahr>~<Version> /xml[=<Name der XML-Datei>] /user=<Benutzer> /pw=<Kennwort>
```

Beispiel:
```
"c:\Programme\Untis\2020\Untis" DB~12345~2020-2021~1 /xml=c:\daten\export.xml /user=Administrator /pw=qwertz
```

Diese Kommandozeilenbefehle sind ebenfalls im Cmdlet [[Start-UntisExport|Cmdlet-Start-UntisExport]] gekapselt.

### Backup-Datei

Mit Untis MultiUser kannst Du eine .gpn-Datei (ab Untis 2022 eine .untis-Datei) als Backup Deiner Untis-Datenbank erzeugen lassen. Du hast zwei Möglichkeiten, um eine Backupdatei zu erstellen.

#### 1. Interaktiv

Du kannst das Backup interaktiv aus Untis heraus erstellen (siehe `Datei > Datenexport in gpn-Datei` bzw. `Datei > Datenexport in untis-Datei`). 

#### 2. Kommandozeile 

Du kannst die Kommandozeile nutzen, um diese Aufgabe zu automatisieren. 

Der Syntax lautet:
```
Untis DB~<Schulnummer>~<Schuljahr>~<Version> /backup[=<Name der Untis-Datei>] /user=<Benutzer> /pw=<Kennwort>
```

Beispiele:
```
"c:\Programme\Untis\2020\Untis" DB~12345~2020-2021~1 /backup=c:\daten\backup.gpn /user=Administrator /pw=qwertz
"c:\Programme\Untis\2022\Untis" DB~12345~2021-2022~1 /backup=c:\daten\backup.untis /user=Administrator /pw=qwertz
```

Dieser Kommandozeilenbefehl ist im Cmdlet [[Start-UntisBackup|Cmdlet-Start-UntisBackup]] gekapselt.