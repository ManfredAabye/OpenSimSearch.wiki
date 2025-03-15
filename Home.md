OpenSimSearch-Zusatzmodul für Open Simulator

opensimsearch dotnet 6 & 8 Test - Kopieren Sie das Verzeichnis „Add-on-Modules“ nach OpenSim/addon-modules und erstellen und kompilieren Sie dann OpenSim vor.

Webroot nicht getestet

Anforderungen

Der Webserver benötigt PHP-Unterstützung mit Unterstützung für CURL und XMLRPC.
HINWEIS: Möglicherweise verfügen nicht alle Webserver über CURL- und XMLRPC-Unterstützung für PHP.


Über die Dateien

README - Die Datei, die Sie gerade lesen

bin/OpenSimSearch.Modules.dll - Ein vorkompiliertes Modul, das Sie verwenden können

OpenSimSearch/ - Quellcode für das OpenSim-Suchmodul

webroot/*.php – Auf dem Webserver zu installierende Dateien

webroot/sql/ossearch.sql – Dadurch werden die benötigten Datenbanktabellen erstellt
webroot/sql/update-*.sql – Dateien zum Aktualisieren einer älteren Installation

webroot/wiredux/ – Dateien, die zu einer Installation von wiredux hinzugefügt werden sollen


So funktioniert es

Wenn Sie eine detaillierte Erklärung suchen, wie das Add-on-Suchsystem
funktioniert, sollten Sie den Inhalt der Dateien studieren, die dieser README beiliegen
Datei. Es folgt ein allgemeiner Überblick über das Suchpaket, um Ihnen einen
Vorstellung davon, wie die Teile zusammenpassen, falls Sie Probleme haben.

OpenSimSearch besteht aus drei Hauptkomponenten: einer Datenbank, einer DLL
Datei und mehrere PHP-Dateien.

Die meisten Tabellen in der Suchdatenbank enthalten Details zu Artikeln, die
werden in den Ergebnissen einer Suche angezeigt. Die Ausnahme ist die Tabelle hostsregister.
Die hostsregister-Tabelle enthält die Liste der OpenSim-Instanzen, die
wird regelmäßig auf Informationen zu durchsuchbaren Elementen überprüft.

Wenn eine OpenSim-Instanz startet, greift sie auf das Skript register.php zu (mit dem
URL des data_services-Eintrags in OpenSim.ini), um die Hostadresse aufzuzeichnen und
Port der Instanz in der hostsregister-Tabelle der Datenbank. Der Host und
Porteinträge werden von parser.php verwendet, um die zu indizierenden Daten abzurufen
die laufenden Instanzen.

Beachten Sie den letzten Teil des vorherigen Absatzes, in dem es heißt:
parser.php wird verwendet, um die Daten einer OpenSim-Instanz zu indizieren und nicht von einem
Region. Der Parser ruft Daten von einer OpenSim-Instanz ab. Wenn die Instanz
eine einzelne Region ausführt, werden die Daten für eine einzelne Region aktualisiert. Wenn
Die Instanz führt mehrere Regionen aus. Die Daten für alle Regionen werden von gehostet
diese Instanz wird indiziert.

OpenSim-Instanzen verwenden das Daten-Snapshot-Modul, um einen XML-basierten Datensatz zu erstellen
aller durchsuchbaren Elemente in den Regionen, die sie hosten. Der XML-Datensatz wird abgerufen
durch parser.php unter Verwendung einer URL, die aus Host, Port und Abfragezeichenfolge erstellt wurde
"?method=collector" (z.B. http://127.0.0.1:9001/?method=collector ). Die
parser.php Datei erhält jeweils ein Host/Port-Paar aus der Hostregister-Tabelle
beim Aufruf. Es analysiert die XML-Daten der OpenSim-Instanz und
Speichern Sie die Daten in den verschiedenen Tabellen der Suchdatenbank.

Die Datei query.php ist das Herzstück des Suchvorgangs. Sie erhält eine XML
Nachricht von der DLL basierend auf der Suchanfrage, die von einem Viewer stammt.
Die XML-Nachricht wird analysiert, um die Art der durchgeführten Suche zu bestimmen.
SQL-Abfragen werden erstellt und ausgeführt, um die Daten aus der Datenbank abzurufen
Tabellen, und schließlich werden die Ergebnisse als XML-Nachricht an die DLL-Datei gesendet
zur abschließenden Bearbeitung, bevor sie zur Anzeige an den Betrachter weitergeleitet werden.


Kompilieren des Moduls

Der einfachste Weg, die von OpenSim benötigte DLL-Datei zu erstellen, besteht darin, die
OpenSimSearch C#-Quelldatei in den Quellbaum von OpenSim, damit es
gleichzeitig mit OpenSim kompiliert werden.

Kopieren Sie das OpenSimSearch-Verzeichnis in das Addon-Module-Verzeichnis Ihres
OpenSim-Quellbaum. Nachdem Sie dies getan haben, kompilieren Sie OpenSim in der üblichen
Weg (runprebuild und nant), um die DLL-Datei zu erstellen. Wenn nant fertig ist,
wird eine OpenSimSearch.Modules.dll Datei im Haupt-Bin-Verzeichnis von haben
Ihren OpenSim-Quellbaum zusammen mit einer passenden .pdb (oder .mdb) Datei. Diese
Zwei Dateien werden in das Bin-Verzeichnis Ihrer OpenSim-Instanzen kopiert
während der Installations- oder Aktualisierungsschritte.


Erstinstallation

Der erste Installationsschritt ist die Erstellung einer Datenbank, die
die zu durchsuchenden Daten. Wenn Sie das Add-on-Profil bereits installiert haben
Modul sollten Sie die osprofile-Datenbank als Such- und Profil verwenden
Module haben einige Tabellen gemeinsam.

Wenn Sie das Modul osprofile nicht installiert haben, müssen Sie ein
neue Datenbank, die die Suchtabellen enthalten wird. Sobald Sie den Namen kennen
der Datenbank, die Sie für die Suchdaten verwenden, können Sie ossearch.sql verwenden
(befindet sich im Verzeichnis webroot/sql), um die erforderlichen Tabellen im
Datenbank. Der Name dieser Datenbank wird in einem späteren Schritt benötigt, wenn Sie
Konfigurieren Sie eine der PHP-Dateien.

Kopieren Sie die PHP-Dateien (im Webroot-Verzeichnis) auf Ihren Webserver.
Denken Sie daran, den Besitz und die Berechtigungen für die Dateien festzulegen, damit der Webserver
kann auf die Dateien zugreifen. Öffnen Sie databaseinfo.php in einem Texteditor und geben Sie
den Namen oder die IP-Adresse des Datenbankservers, den Namen der Datenbank,
sowie den Benutzernamen und das Kennwort, die für den Zugriff auf die Datenbank erforderlich sind.

Der nächste Teil des Installationsprozesses besteht darin, Ihr
OpenSim-Instanzen.

Kopieren Sie die beiden OpenSimSearch.Modules-Dateien, die während der Kompilierungsschritte erstellt wurden
(oben) in das Bin-Verzeichnis jeder Ihrer OpenSim-Instanzen. Der nächste
Teil des Installationsprozesses erfordert einige Änderungen an der OpenSim.ini
in all Ihren OpenSim-Instanzen.

Fügen Sie allen OpenSim.ini-Dateien die folgenden Zeilen hinzu:

      [Suchen]
      Module = "OpenSimSearch"; //Diese Zeile ist optional und zeigt den Standard.
      ;//////////////////////////////////////////////////////////////////////
      ;// Die Such-URL ist wichtig. Sie muss korrekt sein, sonst funktioniert die Suche nicht. //
      ;// //
      ;// Ändern Sie die URL, sodass sie auf die Datei query.php auf Ihrem eigenen Webserver verweist //
      SearchURL = " http://192.168.0.1/query.php "
      ;// //
      ;//////////////////////////////////////////////////////////////////////

HINWEIS: Sie müssen die obigen Zeilen nicht einrücken, wenn Sie sie zu Ihrem eigenen hinzufügen
OpenSim.ini Dateien. Die Zeilen wurden eingerückt, um sie vom Rest der
Text in dieser Datei.

Entfernen Sie die Kommentarzeichen und bearbeiten Sie die Zeile SearchURL, sodass sie die richtige Adresse enthält für
der Webserver und der benötigte Pfad zum Installationsort der Datei query.php
Ihr Webserver.

Die letzten Änderungen an der Datei OpenSim.ini sind im [DataSnapshot] zu finden.
Abschnitt. Ändern Sie index_sims auf true. Sie können data_exposure auf alle setzen, außer
Es ist besser, es auf dem Minimum zu belassen, damit Benutzer steuern können, welche Elemente angezeigt werden können
in den Suchergebnissen, indem Sie die Kontrollkästchen "In der Suche anzeigen" verwenden. Sie können
default_snapshot_period auskommentiert oder Sie können es auskommentieren und auf
den gewünschten Wert. Der Abschnitt zur Optimierung der Konfiguration
helfen Ihnen, einen geeigneten Wert für diese Einstellung zu bestimmen.

Die letzte Änderung in OpenSim.ini betrifft die Einstellung für data_services. Diese Zeile
muss unkommentiert sein und eine gültige URL für Ihren Webserver und den Pfad enthalten
zur Datei register.php, die Sie zuvor installiert haben. Wenn Sie kein
gültige URL wird die OS-Instanz nicht in der hostsregister-Tabelle aufgeführt und
Suchdaten für die von der OS-Instanz gehosteten Regionen werden nicht aufgezeichnet oder
aktualisiert. Nachdem Sie die URL eingegeben haben, beenden Sie die aktualisierte OpenSim.ini-Datei und speichern Sie sie.


Aktualisieren einer vorhandenen Installation

Das Aktualisieren einer bestehenden Installation von ossearch ist nur eine Frage des Kopierens einer
einige Dateien an die gleichen Stellen, an denen Sie die Dateien zuvor installiert hatten.

Kopieren Sie alle PHP-Dateien (im Webroot-Verzeichnis) AUSSER
databaseinfo.php in das Verzeichnis auf Ihrem Webserver, in dem Sie die
vorherigen Kopien. Wenn Sie auch databaseinfo.php kopieren, wenn Sie die anderen kopieren
PHP-Dateien müssen Sie databaseinfo.php bearbeiten und die Informationen zurücksetzen
wird zum Herstellen einer Verbindung mit der Datenbank verwendet.

Kopieren Sie die beiden OpenSimSearch.Modules Dateien, die während der Kompilierung erstellt wurden, in das
Bin-Verzeichnis jeder Ihrer OpenSim-Instanzen.

Führen Sie abschließend die Datei ossearch-migrations.sql aus, die sich im Verzeichnis webroot/sql befindet.
Verzeichnis. Dieser Schritt ist sehr wichtig, um sicherzustellen, dass Ihre Datenbanktabellen
sind aktuell.


Konfiguration

Wenn alles eingerichtet ist, besteht der nächste Schritt darin, eine Aufgabe auf Ihrem Webserver einzurichten
(oder eine andere Maschine), die die URL zur Datei parser.php aufruft
Ihren Webserver regelmäßig, um sicherzustellen, dass der Inhalt der Datenbank
aktuell gehalten. Für einen Rechner unter Linux können Sie einen Cron-Job einrichten. Für
Auf einem Computer mit Windows können Sie den Windows-Scheduler verwenden.

Im Abschnitt zur Optimierung der Konfiguration erfahren Sie, wie oft
die Datei parser.php sollte ausgeführt werden.


Optimieren der Konfiguration

Wenn Sie ändern, welche Elemente in der Suche gefunden werden sollen, indem Sie das Kontrollkästchen aktivieren
„In der Suche anzeigen“ oder durch Entfernen eines Elements, das für die Anzeige in den Suchergebnissen eingestellt war
Es gibt eine Verzögerung, bevor die Änderung in den Datenbanktabellen widergespiegelt wird. Es
Es gibt vier Hauptfaktoren, die die Länge dieser Verzögerung beeinflussen. Sie sind: die
Anzahl der OpenSim-Instanzen, der Wert von default_snapshot_period, der von der
DataSnapshot-Modul, die Zeit zwischen den Aufrufen von parser.php und die Anzahl der
OpenSim-Instanzen werden bei jedem Aufruf von parser.php verarbeitet. Man kann nicht einfach
Sie können nicht nur die Anzahl der Instanzen steuern, sondern auch die anderen Faktoren.

Um zu erklären, wie sich die Faktoren auf die Verzögerung auswirken, nehmen wir ein Raster mit 100 Regionen. Wenn
Sie haben eine Region pro Instanz, Sie haben 100 Instanzen. Mit dem Standard
Einstellungen und Aufruf des Parsers einmal pro Stunde würde es 100 Stunden dauern, oder mehr als
vier Tage, bis Änderungen in den Suchergebnissen erscheinen. Ein realistischeres Setup ist
eine, bei der jede OpenSim-Instanz durchschnittlich 4 Regionen betreibt. Dies
reduziert die Verzögerung auf 25 Stunden. Dies ist eine ziemlich lange Verzögerung für eine relativ
geringe Anzahl von Regionen und Instanzen. Die Verzögerung kann erheblich reduziert werden.

Eine einfache Möglichkeit, die Verzögerung zu reduzieren, besteht darin, parser.php häufiger auszuführen. Wenn
parser.php wird alle 15 Minuten statt einmal pro Stunde (60 Minuten) ausgeführt.
Die Verzögerung wird um den Faktor 4 von 25 Stunden auf 6,25 Stunden reduziert. Viel besser
aber immer noch eine lange Verzögerung. Die Verzögerung kann noch weiter reduziert werden, aber um dies zu erreichen
erfordert eine Änderung an der Datei parser.php.

Gegen Ende der Datei parser.php befindet sich eine SQL-Abfrage, die mit „LIMIT 0,1“ endet.
Wichtig ist der Wert "1". Dieser Wert begrenzt die Anzahl der OS
Instanzen, die bei jedem Aufruf von parser.php verarbeitet werden. Wenn der Wert
von 1 auf 3 geändert, dann werden bei jedem Durchlauf drei Betriebssysteminstanzen verarbeitet
die Datei parser.php. Dies reduziert die Verzögerung um den Faktor 3 auf etwas über
2 Stunden. Dies ist eine viel bessere Verzögerung als der ursprüngliche Wert von 25 Stunden.

Für diejenigen unter Ihnen, die Mathematik mögen, kann die Verzögerung wie folgt ausgedrückt werden:
die folgende einfache Formel:
  Verzögerung = Anzahl Instanzen * Zeit zwischen den Parserläufen / Grenzwert im Parser

Drei Faktoren, die die Verzögerung beeinflussen, wurden diskutiert, aber vorher war es
gab an, dass es vier Faktoren gibt. Der vierte Faktor ist der Wert von
default_snapshot_period-Wert im Abschnitt [DataSnapshot] des
OpenSim.ini-Datei. Diese Einstellung wird in Sekunden angegeben und steuert, wie oft
Die von parser.php verwendeten Daten werden aktualisiert. Diese Einstellung hat keine
direkte Auswirkungen auf die Verzögerung zwischen den Aktualisierungen der Datenbank, aber wenn es eingestellt ist
Falsch ausgeführte Ausführung kann die Verzögerung zwischen Datenbankaktualisierungen erheblich verlängern.

Das zuvor besprochene Beispiel-Raster-Setup wurde angepasst, um die Aktualisierung zu reduzieren
Verzögerung auf etwas mehr als 2 Stunden (2 Stunden und 5 Minuten, um genau zu sein). Wenn die
Der Wert von default_snapshot_period ist auf einen Wert eingestellt, der etwas größer ist als der
berechnete Verzögerung wäre es möglich, dass parser.php zweimal aufgerufen wird, bevor
Die abgerufenen Daten wären aktualisiert worden. Dies würde eine Verzögerung von zwei
Stunden in eine Verzögerung von vier Stunden. Die richtige Einstellung ist eine, die *weniger*
als die Verzögerung, die sich aus den anderen drei zuvor besprochenen Faktoren errechnet.

Bei einer Verzögerung von etwas mehr als 2 Stunden ist dies ein guter Wert für default_snapshot_period
wäre 7200 (2 Stunden in Sekunden ausgedrückt). Indem Sie den Wert dieses
Einstellung nahe, aber kleiner als die Verzögerung zwischen der Verwendung von parser.php
zum Abrufen der Daten für eine Instanz wird der Overhead minimiert, der dem
OpenSim-Instanz, wenn sie den Snapshot der durchsuchbaren Elemente erstellt, während
Gleichzeitig wird sichergestellt, dass die Daten beim nächsten Mal aktualisiert sind.
parser.php wird ausgeführt, um die Datenbank zu aktualisieren.

Ein letzter Kommentar zur Einstellung der Zeit zwischen den Ausführungen von parser.php und
den Wert in der Limit-Anweisung in dieser Datei. Vermeiden Sie es, parser.php auch auszuführen
häufig oder setzen Sie den Wert in der LIMIT-Anweisung zu hoch.
kann zu unnötigem Overhead oder hoher Belastung des zum Ausführen verwendeten Webservers führen
parser.php oder auf dem Datenbankserver, während alle Tabellen aktualisiert werden mit
die neuesten Informationen von den OpenSim-Instanzen.


Weitere Informationen

Ein paar Worte zu Veranstaltungslisten und der Veranstaltungsdatenbanktabelle.
Unterstützung für Veranstaltungen ist inbegriffen, aber die Veranstaltungslisten müssen erstellt werden
über eine externe Webseite.
 
Die Kategorie eines Ereignisses wird als Nummer gespeichert. Die Nummern für die
Die Kategorien lauten wie folgt:
0 – Beliebig (HINWEIS: In den Ereignisinformationen wird „*Nicht angegeben*“ angezeigt)
18- Diskussion
19- Sport
20- Live-Musik
22- Kommerziell
23- Nachtleben/Unterhaltung
24- Spiele/Wettbewerbe
25- Festzüge
26- Bildung
27- Kunst und Kultur
28- Wohltätigkeits-/Selbsthilfegruppen
29- Verschiedenes

Das Feld dateUTC in der Datenbank ist ein Zeitstempel für das Ereignis in UTC-Zeit.
Das Feld „Dauer“ gibt die Dauer des Ereignisses in Sekunden an.

Das Feld „Gedeckgebühr“ ist ein Boolean-Wert. Setzen Sie es auf 0, wenn keine Gedeckgebühr anfällt.
für die Veranstaltung. Wenn der Gedeckpreis ungleich 0 ist, liegt der Betrag im Gedeckbetrag
Feld. (Es scheint albern, den Booleschen Wert zu verlangen, aber dies wurde belassen, um
um Kompatibilitätsprobleme zu vermeiden.)

Das Feld „globalPos“ ist der Ort des Ereignisses als globale Gitterkoordinate.
Das Format ist "x,y,z". wobei x und y die Rasterpositionen X und Y sind (Zeiten
256) plus dem X- und Y-Offset innerhalb der durch das Feld simname benannten Region.

Das Feld „Eventflags“ ist 0 für ein PG-Ereignis, 1 für Mature und 2 für Adult.
