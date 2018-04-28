## Probleme

1. Das Konvertieren von Längen- und Breitenkoordinaten aus Float-Werten in den Geo_Point Datentyp, der von Kibana benötigt wird, um einen Heatmap zu erstellen.
Lösung: Es wurde eine zusätzliche Konstruktion erstellt, in die die Werte von Länge und Breite eingefügt wurden und danach wurde diese Konstruktion in den Geo_Point Typ konvertiert.
2. Das Konvertieren von Strings in den Date Typ.
Lösung: Man kann angeben, wie das vorhanden Datum im String aussieht durch die Verwendung durch Pattern wie zum Beispiel dd-MM-yyyy.
3.Datum war in zwei Verschiedenen Schreibweisen angegeben, sollte aber für eine gemeinsame Auswertung in den gleichen Typ konvertiert werden.
Lösung: In beiden CSVs wurde jeweils das Datumsfeld geklont und ein neuer, in beiden Dateien gleicher Name vergeben.
