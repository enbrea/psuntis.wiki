# Get-UntisTerms

Listet alle in einer gpn-Datei definierten Perioden auf.

```
Get-UntisTerms
    [-File] <String>
```

## Beschreibung

Das Cmdlet `Get-UntisTerms` liest alle definierten Perioden in einer gpn-Datei aus. Unterstützt werden Untis in den Versionen 2017 bis 2021.

:fire: Bitte teste `Get-UntisTerms` vor jedem Einsatz mit eigenen Daten, da die Daten direkt aus der gpn-Datei extrahiert werden. Das Format von gpn-Dateien ist proprietär, kann sich also jederzeit ändern.

## Beispiele

### Beispiel

Listet alle in der gpn-Datei definierten Perioden auf. Sind keine Perioden definiert, ist die Ausgabe leer.

```
Get-UntisTerms -File beispiel.gpn
```
	
## Parameter

+ ``-File``
	
    Dateipfad zur gpn-Datei
