# Set-UntisTermAsActive

Aktiviert die übergebene Periode in einer gpn-Datei.

```
Set-UntisTermAsActive
    [-File] <String>
    [-ShortName] <String>
```

## Beschreibung

Das Cmdlet `Set-UntisTermAsActive` markiert die übergebene Periode als aktiv in einer gpn-Datei. Diee gpn-Datei wird also aktualisiert. Unterstützt werden Untis in den Versionen 2017 bis 2021.

:fire: Bitte **IMMER ein Backup** der gpn-Datei erstellen, bevor Du `Set-UntisTermAsActive` ausprobierst. Das Format von gpn-Dateien ist proprietär, kann sich also jederzeit ändern.

## Beispiele

### Beispiel 1

Aktiviert die Periode mit dem Namen "Periode2" in einer gpn-Datei

```
Set-UntisTermAsActive -File beispiel.gpn -ShortName Periode2
```

### Beispiel 2

Aktiviert die Periode mit dem Namen "Periode 2" in einer gpn-Datei. Beachte die Hochkomma, die das Leerzeichen miteinschließen.

```
Set-UntisTermAsActive -File beispiel.gpn -ShortName 'Periode 2'
```

## Parameter

+ ``-File``
	
    Dateipfad zur gpn-Datei
	
+ ``-ShortName``	

    Name der Periode
