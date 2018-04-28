## Problem: Datentyp 'geopoint'

Das Konvertieren von Längen- und Breitenkoordinaten aus Float-Werten in den Geo_Point Datentyp, der von Kibana benötigt wird, um einen Heatmap zu erstellen.

**Lösung:** Es wurde eine zusätzliche Konstruktion erstellt, in die die Werte von Länge und Breite eingefügt wurden und danach wurde diese Konstruktion in den Geo_Point Typ konvertiert.