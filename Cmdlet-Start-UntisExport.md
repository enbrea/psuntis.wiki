# Start-UntisExport

Exportiert Daten aus einer Untis-Datei (gpn) oder einer Untis-Datenbank (nur Untis MultiUser)

```
Start-UntisExport 
    -File <String>
    [-Date <DateTime>]
    [-BackupFile <String>]
    [-OutputFolder] <String>
    [-OutputType] <OutputType[]>
```
```
Start-UntisExport 
    -SchoolNo <String>
    -SchoolYear <String>
    [-Version <Int>]
    [-User] <String>
    [-Password] <SecureString>
    [-Date <DateTime>]
    [-BackupFile <String>]
    [-OutputFolder] <String>
    [-OutputType] <OutputType[]>
```

## Beschreibung

Das Cmdlet `Start-UntisExport` kapselt den Untis-Komandozeilenbefehl zum Exportieren von Daten als GPU-Dateien oder XML-Datei. `Start-UntisExport` unterstützt Untis in den Versionen 2017 bis 2023.

Beim Aufruf wird zunächst eine Kopie der gpn-Datei bzw. ein Backup der Untis-Datenbank erstellt, um ein transaktionelles Verhalten beim Export mehrerer Dateien zu ermöglichen und um den Einluss auf operative Daten möglichst gering zu halten.

Konnten keine Exportdateien erstellt werden, gibt `Start-UntisExport` eine Fehlermeldung aus.

Bitte beachte, dass die Eingabe des Kennworts beim Parameter `-Password` einen [SecureString](https://docs.microsoft.com/en-us/dotnet/api/system.security.securestring) erfordert. In der Regel nutzt man dafür das Cmdlet [ConvertTo-SecureString](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.security/convertto-securestring) (siehe Beispiele weiter unten).

## Beispiele

### Beispiel 1

Export aller GPU-Dateien 

```
Start-UntisExport -File beispiel.gpn -OutputFolder c:\output -OutputType GPU
```

### Beispiel 2

Export der GPU-Datei `GPU001.txt` (Stundenplandaten).

```
Start-UntisExport -File beispiel.gpn -OutputFolder c:\output -OutputType GPU001
```

### Beispiel 3

Export der XML-Datei.

```
Start-UntisExport -File beispiel.gpn -OutputFolder c:\output -OutputType XML
```

### Beispiel 4

Export der GPU-Dateien `GPU001.txt` (Stundenplandaten) und `GPU002.txt` (Unterrichtsdaten).

```
Start-UntisExport -File beispiel.gpn -OutputFolder c:\output -OutputType GPU001,GPU002
```

### Beispiel 5

Export aller GPU-Dateien und der XML-Datei für das Datum 11.07.2009. Es werden alle Daten der Periode exportiert, in der das Datum liegt.  

```
Start-UntisExport -File beispiel.gpn -Date 2009-07-11 -OutputFolder c:\output -OutputType GPU,XML
```

### Beispiel 6

Export aller GPU-Dateien und der XML-Datei für das heutige Datum. Es werden alle Daten der Periode exportiert, in der das Datum liegt.  

```
Start-UntisExport -File beispiel.gpn -Date $(Get-Date -f yyyy-MM-dd) -OutputFolder c:\output -OutputType GPU,XML
```

### Beispiel 7

Export aller GPU-Dateien aus einer Untis-Datenbank.

```
Start-UntisExport -SchoolNo 12345 -SchoolYear 2020-2021 -User Administrator -Password (ConvertTo-SecureString 'qwertz' -AsPlainText -Force) -OutputFolder c:\output -OutputType GPU
```

### Beispiel 8

Export der GPU-Dateien `GPU001.txt` (Stundenplandaten) und `GPU002.txt` (Unterrichtsdaten) aus einer Untis-Datenbank für das Datum 11.07.2009. Es werden alle Daten der Periode exportiert, in der das Datum liegt.  

```
Start-UntisExport -SchoolNo 12345 -SchoolYear 2020-2021 -User Administrator -Password (ConvertTo-SecureString 'qwertz' -AsPlainText -Force) -Date 2009-07-11 -OutputFolder c:\output -OutputType GPU001,GPU002
```
	
## Parameter

+ ``-File``
	
    Dateipfad zur gpn-Datei

+ ``-SchoolNo``
	
    Schulnummer bei Zugriff auf Untis-Datenbank

+ ``-SchoolYear``
	
    Schuljahr bei Zugriff auf Untis-Datenbank

+ ``-Version``
	
    Planversion bei Zugriff auf Untis-Datenbank. Diese Angabe ist optional. Der Standardwert ist 1.

+ ``-User``
	
    Benutzer bei Zugriff auf Untis-Datenbank

+ ``-Password``
	
    Kennwort bei Zugriff auf Untis-Datenbank. Erfordert einen [SecureString](https://docs.microsoft.com/en-us/dotnet/api/system.security.securestring).

+ ``-Date``

    Bei einer Untis-Datei oder Untis-Datenbank mit mehr als einer Periode ein Datum in der Form YYYY-MM-TT, das einen Zeitpunkt innerhalb der gewünschten Periode definiert. Diese Angabe ist optional. Standardmäßig werden die Daten der zuletzt in Untis ausgewählten Periode exportiert.

+ ``-BackupFile``
	
    Dateipfad für die Backup-Datei, die während des Exports temporär erstellt wird. Diese Angabe ist optional. Standardmäßig wird eine Datei `untis.backup.gpn` im Exportordner angelegt.

+ ``-OutputFolder``
	
    Ordnerpfad zum Ausgabe- bzw. Exportordner

+ ``-OutputType``
	
    Array der zu erstellenden Exportdateien. Mögliche Werte in dieser Liste sind: 
	
    + GPU 
    + GPU001
    + GPU002
    + GPU003
    + GPU004
    + GPU005
    + GPU006
    + GPU007
    + GPU008
    + GPU009
    + GPU010
    + GPU011
    + GPU012
    + GPU013
    + GPU014
    + GPU015
    + GPU016
    + GPU017
    + GPU018
    + GPU019
    + GPU020
    + GPU021
    + GPU022
    + GPU023
    + XML
