Moderne, sichere Authentifizierungsmethode, die auf kryptographischen Prinzipien (asymmetrische Verschlüsselung) basiert.

## Geschichte

* 2010: Start vor dem Hintergrund der Schwächen von Benutzername/Passwort. Stichwort: Phishing
* ab 2022: Passkeys werden populärer
* heute: Viele Plattformen nutzen Passkeys
* Zukunft: Passwörter werden vollständig ersetzt (bzw. bleiben als Recovery in der Schublade)

## Verwendung / Beispiele

* In Unternehmen wird die sichere Anmeldung an Systemen mit Passkeys durchgeführt
	* Microsoft: Windows Hello
	* Apple: iCloud/FaceID
	* Google: Passwort Manager
        * Keepass

* Einsatz im Alltag: Github, Google, Apple, Microsoft
* Finanzsektor (Paypal)
* Gaming-Plattformen (Playstation)
* u.v.m.
Webseite, die alle Dienste anzeigt: passkeys.directory
## Vorteile und Nachteile

### Nachteile (=Vorteile von Passwörtern)


* Nicht alle Dienste unterstützen Passkeys / eingeschränkte Verbreitung
* Passkey ist bei vielen Diensten noch nicht (vollständig) unterstützt. Die eigentliche Idee, dass man komplett ohne Benutzername + Kennwort einloggt, ist quasi nirgendwo vollständig unterstützt. Hardware-USB-Schlüssel funktionieren beispielsweise bei Paypal nicht. Passkeys sind in Office365 (in der Schule) nicht unterstützt.
* Erfordert im Zusammenhang mit google (ab Android 9) und Apple moderne Geräte
* Neu und ungewohnt
* Wenn das Gerät mit dem Privaten Schlüssel verloren geht, dann kann man den privaten Schlüssel nicht wieder herstellen, es sei denn man speichert den privaten in der Google-/Apple Cloud. Das wiederum bedeutet, dass man Google / Apple vertrauen muss, weil dadurch ja der technische Vorteil des "nicht kopieren Könnens" ausgehebelt wird. Konkret: Damit Google den Schlüssel wiederherstellen kann, wird der Schlüssel nicht auf dem tollen, kopiersicheren Chip gespeichert, sondern in der Cloud. Das macht den Chip im Prinzip sinnlos.
* Passwörter sind uns vertraut 

### Vorteile

* hohe Sicherheit, da das Kennwort nicht weitergegeben wird und nicht bei dem Dienst gespeichert wird. Nur der öffentliche Schlüssel wird bei dem Dienst hinterlegt.
* Schutz gegen Phishing
* kein Merken von Passwörtern
* schnelle / komfortabel Anmeldung mit Fingerabdruck oder Gesichtserkennung auch in unsicheren Umgebungen (Bsp: Der Lehrer tippt sein Passwort versehentlich im Beamerschein ein oder Schülerinnen / Schüler filmen die Passworteingabe heimlich)
* Biometrie ist einmalig
* Geräteübergreifend nutzbar "one ring to rule them all"
* kein Diebstahl möglich, da der private Schlüssel nicht vom Handy heruntergeladen / kopiert / geklaut werden kann. --> Social Engineering ist nicht möglich, weil der private Schlüssel nicht versehentlich an einen Angreifer gesendet werden kann.
* Backup über Google oder Apple -->kein Verlust, Wiederherstellung auf neuem Handy jederzeit möglich.
* Passwörter verleiten zu falschem / unsicheren Verhalten: 1 PW für viele Seiten
* einfach zu merkende PW sind unsicher
* wir wissen nicht, wie sicher das PW bei einem Dienst gespeichert ist.-> Wir geben Kontrolle ab.

## Wie funktioniert das?
Asymmetrische Verschlüsselung ist ein wichtiger Baustein moderner Sicherheitsarchitektur im Internet Schlüssel treten immer paarweise auf.

#### Mathematischer Hintergrund:

Es kommen math. Verfahren zum Einsatz, die in eine Richtung ganz schnell auszurechnen sind und in die andere Richtung nur sehr schwer lösbar sind. Beispiel:

Zwei Primzahlen können ganz leicht miteinander multipliziert werden. Das Ergebnis liefert der Taschenrechner sofort. Umgekehrt ist es kaum möglich, aus einer sehr, sehr großen Zahl zurückzurechnen, welche beiden Primzahlen multipliziert wurden.

#### Ablauf

* Bei dem Dienst ist unser öffentlicher Schlüssel gespeichert
1. Bei der Anmeldung schickt dann der Dienst eine Challenge an mein Handy.
 1. Das Handy unterschreibt die Challenge mit dem privaten Schlüssel.
2. Die signierte Challenge geht zurück an den Dienst.
3. Der Dienst prüft dann die Echtheit der Signatur mit dem öffentlichen Schlüssel und gewährt Zugang


PK ist auf einem Chip gesichert, der es unmöglich macht den privaten Schlüssel auszulesen.

## Warum Passkeys

Wem nutzt das?
Welches Problem lösen Passkeys?
* KeinePawwörter mehr, keine benutzernamen mehr, nur noch ein 

## Technische Herausforderungen

Chip muss so gebaut sein, dass niemand den privaten Schlüssel herunterladen kann
## Wie richtet man das ein?










