# Bringe das Zeugnis schrittweise nach 3NF:

![image](https://github.com/user-attachments/assets/cbb6f09c-cf08-474d-9381-1c2cbcb202f6)


Vorgehen: Alle Attribute werden gesammelt:

## Bringe die Tabelle nach 1NF!

```
1NF_Zeugnis (_Nachname_, _Vorname_, _Schuljahr_, _Fächer_, _Halbjahr_, _Geburtsdatum_, Geburtsort, Beruf, Fachklasse, Fehlstd, UnetschFehlstd, Noten, Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung, Bemerkung, Ausstellungsort, Lernbereich)
```

## Bringe die Tabelle nach 2NF!

```
1NF_Zeugnis (_Nachname_, _Vorname_, _Schuljahr_, _Fächer_, _Halbjahr_, _Geburtsdatum_,  Beruf, Fachklasse, Fehlstd, UnetschFehlstd, Noten, Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung, Bemerkung, Ausstellungsort, Lernbereich)

2NF_Student(_Nachname_, _Vorname_, _Geburtsdatum_, Geburtsort)
2NF_Zeugnis(_Nachname_, _Vorname_, _Geburtsdatum_, _Zeugnisdatum_, Fehlstd, UnetschFehlstd, Bestanden, Schulleitung, Bemerkung, Austellungsort)

2NF_Klasse(_Fachklasse_, _Schuljahr_, Klassenleitung, Beruf)

2NF_ZeugnisFach(_Nachname_, _Vorname_, _Geburtsdatum_, _Zeugnisdatum_,_Fach_, Note)

2NF_Fach(_Fach_, Lernbereich)




```


