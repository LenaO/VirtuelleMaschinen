# Prozessbasierte Virtuelle Maschinen

Der typische Benutzer eines Computers arbeitet häufig gleichzeitig mit einer Vielzahl von Programmen, die in einer Systemumgebung koexistieren. Diese Umgebung besteht aus einem oder mehreren Prozessoren, Speicher, einem Dateisystem und verschiedenen Peripheriegeräten. Die Programme greifen über Bibliotheken und Betriebssystemschnittstellen auf diese Ressourcen zu.

Eine zentrale Einschränkung besteht darin, dass sich nur Programme ausführen lassen, die für den Befehlssatz des verwendeten Prozessors und das jeweilige Betriebssystem kompiliert wurden. Eine wichtige Anwendung virtueller Maschinen (VMs) ist es, diese Einschränkung zu überwinden und die Ausführung von Programmen zu ermöglichen, die ursprünglich für ein anderes System vorgesehen waren.

Es existieren unterschiedliche VM-Architekturen, die diese Funktionalität bereitstellen. In diesem Kapitel betrachten wir die aus Benutzersicht einfachste Form: die *prozessbasierte virtuelle Maschine*. Eine solche Prozess-VM erlaubt es, Programme zu installieren und auszuführen, als wären sie native Anwendungen, obwohl sie für ein anderes System entwickelt wurden. Sowohl der Benutzer als auch andere Programme interagieren mit dem Gastprogramm wie mit einer gewöhnlichen, nativen Anwendung.

> **Anwendungsszenarien und ABI-Kompatibilität**

Computerprogramme werden in der Regel als ausführbare Binärdateien verteilt. Diese orientieren sich an dem *Application Binary Interface* (ABI), das sowohl den Befehlssatz der Hardware als auch das Betriebssystem beschreibt, wie wir bereits im ersten Kapitel besprochen haben. Um ein Programm also auf einer anderen ABI ausführen zu können, müssen beide Teile dieser Schnittstelle beachtet werden.

Ein aktuelles Beispiel für den Einsatz einer Prozess-VM ist *Windows für ARM*. ARM-Prozessoren finden zunehmend Verwendung in energieeffizienten Laptops und Tablets. Viele Windows-Anwendungen wurden jedoch für x86-64-Prozessoren entwickelt, optimiert und übersetzt und lassen sich nicht direkt ausführen. Um dennoch Kompatibilität zu gewährleisten, enthält Windows für ARM eine *x86-64-Emulation*, die klassische Windows-Programme lauffähig macht. Diese Emulation nutzt dynamische *Just-in-Time (JIT)*-Übersetzung, um die Ausführung zu beschleunigen, und stellt eine typische Prozess-VM dar.

## Definition und Bedeutung der Kompatibilität

Ein zentrales Thema bei der Implementierung einer *Virtuellen Maschine (VM)* ist die *Kompatibilität*. Bevor wir die Details von Prozess-VMs betrachten, klären wir, was unter Kompatibilität zu verstehen ist und welche Herausforderungen sich daraus, gerade für prozessbasierte VMs,  ergeben.

Kompatibilität beschreibt, *mit welcher Genauigkeit* das Verhalten eines Gastprogramms auf einer Host-Plattform dem Verhalten auf einer nativen Plattform entspricht. *Idealerweise* sollte dieses Verhalten identisch sein. In der Praxis ist jedoch häufig eine teilweise Kompatibilität ausreichend, um ein Gastprogramm sinnvoll auszuführen.

Die Definition von Kompatibilität bezieht sich dabei ausschließlich auf die funktionale Korrektheit, nicht jedoch auf die *Ausführungsgeschwindigkeit*. Dennoch ist die Performance entscheidend, da sie darüber mitbestimmt, welches Maß an Kompatibilität praktikabel ist.

In diesem Abschnitt untersuchen wir die *Kompatibilität prozessbasierte VMs*, insbesondere auf *ABI-Ebene*, anhand typischer Szenarien aus der *Programmemulation*.

### Ebenen der Kompatibilität

Eine strikte Definition würde fordern, dass alle Programme einer Vorgegebenen ABI zu jedem Zeitpunkt mit 100 % Genauigkeit lauffähig sind. Für System-VMs mit ISA-Kompatibilität ist dies oft notwendig, jedoch auch leichter umzusetzen, zumindest so lange die gleiche ISA verwendet wird.  Für Prozess-VMs wäre eine solche Forderung zu restriktiv. Daher unterscheiden wir zwei Kompatibilitätsformen:

1. **Intrinsische Kompatibilität** bezeichnet die vollständige und fehlerfreie Emulation eines Gast-Systems, unabhängig von Programm oder Eingabedaten. Auch Programme, die absichtlich Fehler provozieren (z. B. mit nicht dokumentierten Instruktionen), müssen korrekt ausgeführt werden. Diese *innere* Kompatibilität ist das Idealziel,  etwa bei der ISA-Kompatibilität von Mikroprozessoren. Für Prozess-VMs ist sie jedoch oft weder notwendig noch realistisch.
2. **Extrinsische Kompatibilität** basiert auf zusätzlichen Annahmen über die Gastsoftware oder externe Zertifizierungen. Nur bestimmte Programme gelten als kompatibel, z. B. solche:
   - die mit einer bestimmten Compiler-/Bibliotheksversion erstellt wurden,
- deren Ressourcenbedarf begrenzt ist,
- die durch Tests als kompatibel validiert wurden.
  Ein Beispiel ist erneut *Windows für ARM*: Nur ausgewählte Anwendungen sind offiziell zertifiziert.

### Ein Rahmenwerk für Kompatibilität

Die Überprüfung der Kompatibilität, sei sie intrinsisch oder extrinsisch, ist eine komplexe Aufgabe. In der Praxis werden Test-Suiten sowie
fachliche Analysen durch Experten eingesetzt, um sicherzustellen, dass eine VM mit der gewünschten Software funktioniert.
Ein systematischer Ansatz zur Untersuchung von Kompatibilität besteht darin, die VM-Umgebung in zwei Hauptaspekte zu
unterteilen:
1. **Operationen (Operations)**: Wie werden Instruktionen und Systemaufrufe verarbeitet?
2. **Zustandsabbildung (State Mapping)**: Wie werden Gastressourcen (Register, Speicher, Dateisystem) auf Hostressourcen abgebildet?

Diese Struktur dient der systematischen Analyse möglicher Kompatibilitätsprobleme und bildet die Grundlage für die weitere Diskussion in diesem Kapitel.

### Operationen und Kontrolltransfers
Betrachten wir zunächst die Zustandsabbildung und fragen uns, wann es eine eindeutige Abbildung zwischen Gastressourcen und Hostressourcen geben muss.
Ein Programm wechselt regelmäßig zwischen Benutzerinstruktionen und Betriebssystemfunktionen (z. B. durch Systemaufrufe oder Interrupts).

In einer Prozess-VM erfolgt dies analog:
- Benutzercode wird interpretiert, mittels JIT übersetzt oder direkt ausgeführt (bei gleicher ISA).
- Systemfunktionen werden durch Emulation in der Laufzeitumgebung oder durch direkte Host-Aufrufe realisiert, die von der Laufzeitumgebung an das Host-Betriebssystem weiter gegeben werden.

Diese Vorgänge sind in Abbildung {ref}`ch5:fig:uebergaenge` skizziert. Wichtig: Im Benutzer-Modus dürfen nur Benutzer-Zustände verändert werden, im Betriebssystem-Modus sind *auch* Systemzustände betroffen. Benutzer-Zustände können in diesem Fall der Wert eines Registers oder einer Speicherstelle sein. Zu den Systemzustände können z.B. eine geöffnete Datei oder eine Netzwerkverbindung gehören.

:::{figure} Bilder/Uebergaenge.drawio.pdf
:label: ch5:fig:uebergaenge

Übergänge zwischen Benutzer-Modus und Betriebssystem, dargestellt anhand des Isomorphismus zwischen den Gast und Host Status einer prozessbasierten virtuellen Maschine
:::

Beim Übergang vom Benutzer- zum Betriebssystemkontext muss der Gastzustand dem des Hosts entsprechen. Entsprechen bedeutet hier, dass Zustandsabbildung eindeutig dem  Zustand bei nativer Ausführung entspricht.

Wichtig: Dieser Abgleich ist *nur an Übergängen nötig*, nicht nach jeder Instruktion. Das erlaubt flexible Optimierungen des übersetzten Codes, solange der Zustand an Kontrollpunkten konsistent ist. Andernfalls wird die Kompatibilität verletzt.

Auch beim Rücksprung zur Benutzeremulation muss der Zustand korrekt abgebildet sein. Die kombinierte Laufzeitumgebung sollte das gleiche Verhalten zeigen wie das reale Gastsystem.

Für bestimmte Funktionen (z. B. Grafik, Netzwerk) müssen nicht nur Zustände, sondern auch die Abfolge der Operationen exakt übereinstimmen, um deterministisches Verhalten sicherzustellen.

In Abbildung {ref}`ch5:fig:uebergaenge` ist dieses Prinzip des *Isomorphismus* dargestellt: Nur an den Punkten der Kontrollübertragung muss Äquivalenz gewährleistet sein. Dieses Prinzip ist wichtig im Hinterkopf zu behalten, wenn es um den Entwurf einer prozessbasierten virtuellen Maschine geht.

## Aufbau einer Prozess-virtuellen Maschine

Nachdem wir im vorherigen Abschnitt die Anforderungen an Kompatibilität definiert und analysiert haben, widmen wir uns nun dem generellen Aufbau einer *prozessbasierten virtuellen Maschine*. Ziel ist es, die zentralen Komponenten zu identifizieren und deren Funktionen zu beschreiben, bevor wir in den folgenden Abschnitten auf deren konkrete Implementierung eingehen.

:::{figure} Bilder/Prozess_VM.drawio.pdf
:label: ch5:fig:prozessVM

Die wichtigsten Bestandteile einer Prozessbasierten Virtuellen Maschine. Datenstrukturen sind in blau dargestellt.
:::

Die wesentlichen Funktionsblöcke und Datenstrukturen einer Prozess-VM sind in Abbildung {ref}`ch5:fig:prozessVM` dargestellt. Sie erfüllen folgende Aufgaben:

- **Loader:** Der Loader lädt den Gastcode sowie die zugehörigen Daten in einen reservierten Speicherbereich, der das Speicherabbild des Gastsystems repräsentiert. Er initialisiert außerdem die Laufzeitumgebung. Obwohl dieser Speicherbereich sowohl Programmcode als auch Daten enthält, wird alles als *Daten* behandelt, da der Code nicht direkt ausgeführt wird, sondern als Eingabe für die *Emulation-Engine* dient (durch Interpretation oder binäre Übersetzung).
- **Initialisierungsblock:** Nach dem Laden übergibt der Loader die Kontrolle an den Initialisierungsblock. Dieser reserviert Speicher für den Code-Cache und andere, während der Emulation benötigte, Datenstrukturen. Zudem registriert er Signalhandler für relevante Ausnahmesituationen (Traps), sofern das Host-Betriebssystem die zugehörigen Signale unterstützt. Nach Abschluss der Initialisierung startet der eigentliche Emulationsprozess.

- **Emulation-Engine** Die Emulation-Engine ist das Herzstück der Prozess-VM. Sie führt die Gastinstruktionen aus, entweder durch Interpretation oder mithilfe binärer Übersetzung. Bei letzterem wird der generierte Zielcode in einem ausführbaren *Code-Cache* gespeichert. Wird eine Zwischenrepräsentation verwendet (z. B. für optimierte Interpretation), so werden auch diese dekodierten Instruktionen zwischengespeichert.
- **Code-Cache-Manager:** Da der Code-Cache begrenzt ist, verwaltet der Cache-Manager, welche Einträge entfernt werden können, um Platz für neue Übersetzungen zu schaffen. Er implementiert Strategien zum *Cache Management*, um häufig genutzte Abschnitte möglichst lange verfügbar zu halten.
- **Profildaten:** Während der Ausführung sammelt die Profil-Datenbank statistische Informationen über das Laufzeitverhalten des Programms. Diese Profildaten dienen dazu, Übersetzungen zu optimieren, z. B. durch Inlining oder spezialisierte Pfadoptimierung. Die genaue Nutzung dieser Daten wird im nachfolgenden Kapitel behandelt.
- **Betriebssystem-Emulator:** Systemaufrufe des Gastprogramms werden vom Betriebssystem-Emulator abgefangen und in äquivalente Host-Betriebssystem-Aufrufe übersetzt. Die Rückgabewerte und Seiteneffekte werden so angepasst, dass sie dem Verhalten des Gastsystems entsprechen.
- **Ausnahmen-Emulator:** Dieser Block ist zuständig für die Behandlung aller Ausnahmen, die entweder durch Gastinstruktionen (z. B. Division durch Null) oder durch Host-seitige Signale (z. B. Speicherzugriffsfehler) entstehen. Der Ausnahme-Emulator sorgt dafür, dass der Gastzustand korrekt wiederhergestellt wird, einschließlich Register, Programmzähler und aller betroffenen Ausnahme-Bedingungen. Ausnahmen können entweder vom Host (z. B. durch Signale) oder direkt von der Emulationslogik erkannt werden.
- **Seitentabellen:** Während der Emulation werden zusätzliche Datenstrukturen erzeugt, die für die genaue Abbildung des Gastverhaltens notwendig sind. Diese sogenannten *Seitentabellen* enthalten beispielsweise Informationen über Registerabbildungen, Codepositionen oder Kontrollflusspunkte und ermöglichen unter anderem ein exaktes Ausnahmeverhalten entsprechend der Quell-ISA. Weitere Einsatzbereiche werden in späteren Abschnitten erläutert.

## Zustandsabbildung (State-Mapping)
Nachdem die grundlegenden Komponenten einer prozessbasierten virtuellen Maschine eingeführt wurden, betrachten wir nun einen ihrer zentralen Mechanismen: die Zustandsabbildung (*state mapping*).
Sie beschreibt, wie der Zustand des Gastsystems, bestehend aus Registern, Speicher und ggf. weiteren Ressourcen, auf die wir nicht weiter eingehen werden, auf entsprechende Strukturen im Hostsystem abgebildet wird.

:::{figure} Bilder/abbildunen.drawio.pdf
:width: 80%
:label: ch5:fig:mapping

Abbildung eines Gastzustands auf den Host
:::

Bei der Beschreibung der Zustandsabbildung sprechen wir oft von *Ressourcenabbildung*, da Register und Speicher, welche den Zustand beschreiben, die Ressourcen eines Prozesses sind. Beispielsweise bedeutet die Aussage, dass eine Gastspeicheradresse einer Hostspeicheradresse zugeordnet ist, dass beide Speicherorte denselben Zustand haben. Abbildung {ref}`ch5:fig:mapping` zeigt eine typische Zustandsabbildung: Gastdaten und -code werden in den Benutzeradressraum des Hosts abgebildet und teilen sich diesen mit Laufzeitcode und -daten.

### Logischer statt Physischer Adressraum
Eine prozessbasierte VM arbeitet stets mit einem logischen Adressraum, also mit den Adressen, die ein Programm verwendet, nicht direkt mit dem physischen Speicher des Hosts.
Bei der Abbildung wird daher festgelegt, welche logische Gastadresse welcher logischen Hostadresse entspricht. Physische Speicherzuordnung und Paging sind Aufgaben des Hostbetriebssystems und hier nicht relevant.
Abbildung {ref}`ch5:fig:mapping` verdeutlicht dies, hier werden Regionen des Gastadressraums auf Regionen des Hostadressraums abgebildet. Dabei bleiben wir jedoch im logischen Adressraum.

Der Gastregisterzustand wird in Hostregister abgebildet und/oder im Hauptspeicher gesichert.  Diese macht einen wichtigen Punkt deutlich: Der Gastzustand muss nicht zwingend in derselben Art von Ressource gespeichert werden wie auf der nativen Plattform. In einigen Situationen kann es beispielsweise auch vorteilhaft sein, den Gast-Speicher auf Dateisystemspeicher abzubilden, anstatt den Hauptspeicher des Hosts zu nutzen, wenn z.B. zu wenig Speicher vorhanden ist.  Die Art und Weise, wie diese Zustandsabbildungen durchgeführt werden, hat erheblichen Einfluss auf die verwendeten Emulationstechniken und die daraus resultierende Leistung.

### Registerabbildung
Die Abbildung des Registerraums ist relativ unkompliziert und wurde bereits im vorherigen Kapitel ausführlich behandelt; wir fassen sie hier noch mal zusammen:
- **Gast < Host** Falls die Anzahl der Gast-ISA-Register (deutlich) kleiner als die der Host-ISA-Register ist, können alle Gastregister für die Dauer der Emulation direkt in Hostregistern abgebildet werden. Zusätzlich wird normalerweise ein Registerkontextblock im Speicher durch die Laufzeitumgebung verwaltet. Diese lädt und speichert Registerinhalte aus diesem Block, wenn der Emulator betreten oder verlassen wird.
- **Gast $\approx$ Host** Falls die Anzahl der Register im Gast- und Hostsystem gleich oder nahezu gleich ist, könnte theoretisch eine direkte Abbildung aller Gastregister auf Hostregister erfolgen. Dies kann jedoch problematisch sein, falls der Emulationsprozess eigene Register benötigt (z. B. für die Interpretation) oder wenn die Laufzeitumgebung eine dynamische Optimierung häufig ausgeführter Codeabschnitte vornimmt. Zusätzlich kann in einigen ISAs der Zugriff auf einen Registerkontextblock ein weiteres Register erfordern, um dessen Adresse zu speichern. Falls alle Register durch den Emulationsprozess belegt sind, steht dieses zusätzliche Register nicht zur Verfügung.
- **Gast > Host**
  Falls die Anzahl der Gastregister größer als die der Hostregister ist, müssen einige der Gastregister in einem Registerkontextblock im Hostspeicher gespeichert werden. Das Laufzeitsystem verwaltet dann den Host-Registerraum, indem es Gastregister während der Emulation dynamisch in die Hostregister lädt und wieder auslagert.

### Speicheradressabbildung

Gast- und Hostarchitekturen unterscheiden sich oft in ihrer Speicherorganisation, etwa in Adressraumgröße, Ausrichtungsregeln oder Seitengröße.
Die VM muss daher eine Adressübersetzung durchführen, wenn ein Gastprogramm Speicher an einer Addresse A liest (*load*), schreibt (*store*) oder Instruktionen abruft (*fetch*).

Nach der Zustandsabbildung kann die entsprechende Daten- oder Codeadresse jedoch an einer anderen Hostadresse `A’` gespeichert sein. Die Laufzeitumgebung muss dann eine Adressübersetzung durchführen. Ähnlich wie bei der Befehlsemulation variieren die Performance der Methodik zur Speicheradressabbildung, abhängig davon, ob sie eher auf Software oder Hardware basieren.

> **Softwaregestützte Übersetzungstabellen**

:::{figure} Bilder/softwareTrans.drawio.pdf
:width: 80%
:label: ch5:fig:softwareTrans

Emulation der Speicheradressarchitektur über eine softwareimplementierte Adressübersetzung
Tabelle.
:::

Die flexibelste Methode  verwendet Software-Übersetzungstabellen, wie in Abbildung {ref}`ch5:fig:softwareTrans` dargestellt. Ähnlich wie bei herkömmlichen Seitentabellen ermöglichen diese Tabellen, dass Gast-Speicherblöcke nicht zusammenhängend im Host-Adressraum abgebildet werden. Jeder Gast-Speicherblock kann einem vielfachen der Host-Seitengröße entsprechen. Die Übersetzung erfolgt über eine Tabellenabfrage.

:::{figure} Bilder/softwareTrans2.drawio.pdf
:label: ch5:fig:softwareTrans2

Zuordnung eines Gastadressraums zu einem Bereich des Hostspeichers. Die Laufzeitsoftware
verwaltet den Bereich des Host-Adressraums in ähnlicher Weise wie das Host-Betriebssystem seinen realen Speicher
verwaltet.
:::

Abbildung {ref}`ch5:lst:uebrerstung` zeigt beispielsweise eine Ladeinstruktion, die mithilfe einer Software-Übersetzungstabelle emuliert wird. Hier werden Speicherblöcke als 64 KB groß angenommen. Die Laufzeitumgebung verwaltet die Übersetzungstabelle und speichert ihre Basisadresse in einem Hostregister (z.  B. a1). Um auf Speicher zuzugreifen, wird die Gastadresse um 16 Bit verschoben, um die Blocknummer zu bestimmen, die dann zur Suche der entsprechenden Hostadresse in der Tabelle verwendet wird.

Diese Methode ähnelt der herkömmlichen virtuellen Adressübersetzung. Abbildung {ref}`ch5:fig:softwareTrans2` erweitert diese Analogie, indem sie speicher basierte Speicherung für Gast-Speicherblöcke einführt, die nicht im physischen Speicher des Hosts vorhanden sind. Statt Gastadressen direkt auf den Hostspeicher abzubilden, werden sie auf den virtuellen Speicher des Hosts abgebildet, der wiederum auf die reale Speicherkapazität des Hosts ausgelagert werden kann, die  über *swapping* [^2] auch die Festplatte mit einbeziehen kann. Die Übersetzungstabelle enthält ein *gültig*-Bit, um anzuzeigen, ob ein Speicherblock im Hostspeicher vorhanden ist. Falls nicht, lädt der Laufzeit-Speicherverwalter die erforderlichen Daten von der Festplatte, bevor die Ausführung fortgesetzt wird.

```{code-block} mipsasm
:label: ch5:lst:uebrerstung
:caption: Adressübersetzung: wir gehen der Einfachheit von 32 Bit Adressen aus. Angenommen, die Quelladresse in a0 ist $0xABCD5678$, dann wird mit dem Rechtsschift zunächst $0x0000ABCD$ berechnet, danach um zwei nach links verschoben, was einer Multiplikation mit 4 gleichkommt, in t0 steht dann $0x0002AF34$. Dieser Wert wird dann zu der Adresse der Übersetzungstabelle addiert, um den richtigen Eintrag zu finden. Angenommen, dieser Eintrag lautet $0x00008040$, so wird dieser, nachdem er wieder um 16 Bit nach Links verschoben wird, mit den unteren 16 Bit der Quelladresse kombiniert, was eine Zieladresse/vollständige Adresse von $0x80405678$ ergibt, von welcher in der letzten Codezeile dann der angefragte Wert geladen wird.
# Annahmen:
# a0  - Quelladresse, die übersetzt werden soll
# a1  - Basisadresse der Übersetzungstabelle

srli t0, a0, 16        # Rechtsverschiebung um 16 Bit
slli t0, t0, 2         # Multipliziere mit 4, um Byte-Adresse in
                       # Tabelle zu erzeugen
add  t0, a1, t0        # Berechne die Addresse des Blocks
                       # in der Überstungstabelle
lw   t0, 0 (t0)        # Lade Blockadresse aus der
                       # Übersetzungstabelle

slli t1, a0, 16        # Linksverschiebung  um 16 Bit
srli t1, t1, 16        # Rechtsverschiebung um 16 Bit

slli t0, t0, 16        # Shift up Ziel-Blocknummer
or   t0, t1, t0        # Kombiniere die Blocknummern zu einer
                       # vollständigen Adresse

lw   a2, 0(t0)         # Lade Wert

```

### Hardware gestützte Übersetzung
Eine alternative Methode stützt sich stärker auf Hardware und weniger auf Software, ähnlich der binären Übersetzung für die Befehlsemulation. Abbildung {ref}`ch5:fig:hwtrans` zeigt zwei direkte Abbildungsmethoden.

- **Abbildung mit festem Offset**: Der Gast-Adressraum wird um einen festen Offset verschoben, bleibt aber im Host-Adressraum zusammenhängend. Dieser Offset wird in einem Hostregister gespeichert und
  bei jeder Gastadresse während der Emulation addiert.
- **Identitätsabbildung:** Die Gastadressen werden direkt denselben Speicherorten im Host-Adressraum zugeordnet, wodurch zusätzliche Adressübersetzungsanweisungen entfallen. Die Laufzeitumgebung muss dafür außerhalb des reservierten Gast-Adressraums platziert werden. Es handelt sich hier um einen Spezialfall der Abbildung mit festem Offset, bei dem der Offset gleich Null ist.

Während softwaregesteuerte Abbildungsmethoden Kompatibilität und Flexibilität bieten, führen sie zu Leistungseinbußen, insbesondere in Umgebungen mit binärer Übersetzung. Sie können jedoch erforderlich sein, wenn sich die Gast- und Host-ABIs erheblich unterscheiden, beispielsweise wenn ein 64-Bit-Gastsystem auf einer 32-Bit-Hostplattform emuliert wird.

:::{figure} Bilder/hwtrans.drawio.pdf
:label: ch5:fig:hwtrans

Direkte Abbildung eines Gastadressraums in den Raum des Hosts. (a) wenn die Gastadressen
um eine Konstante im Speicherbereich des Hosts versetzt sind; b) wenn die Gastadressen an denselben
Stellen im Speicherbereich des Hosts platziert sind
:::

Direkte Abbildungsmethoden ermöglichen eine eins-zu-eins-Übersetzung von Lade- und Speicherinstruktionen und verbessern die Leistung erheblich. Sie erfordern jedoch einen ausreichend großen Host-Adressraum, um sowohl den Gast-Speicher als auch Laufzeitdaten unterzubringen.

### Kompatibilitätsprobleme
Abhängig vom angestrebten Maß an Leistung und Kompatibilität hat das relative Größenverhältnis zwischen dem Adressraum[^3] des Gastes und dem des Hosts erhebliche Auswirkungen auf die Auswahl geeigneter Methoden zur Speicherabbildung und -übersetzung. Ein zentraler Aspekt besteht darin, dass die Laufzeitumgebung (sowohl Code als auch Daten) denselben Adressraum wie die Gastanwendung nutzt.

Soll eine hohe Kompatibilität bei gleichzeitig hoher Performanz der virtuellen Maschine erreicht werden, so ist es in der Regel notwendig, dass der Adressraum des Hosts größer ist als jener des Gastes. Nur dann können sowohl der Gastprozess in seiner maximalen Größe als auch die Laufzeitumgebung gleichzeitig im Host-Adressraum abgebildet werden.

Ist der Adressraum des Hosts hingegen nicht groß genug, um sowohl die Laufzeitumgebung als auch einen Gastprozess mit einem maximalen Speicheranforderung aufzunehmen, muss entweder auf Performance oder auf intrinsische Kompatibilität verzichtet werden. Wird ein softwarebasiertes Übersetzungsverfahren eingesetzt, kann zwar eine hohe Kompatibilität erreicht werden, dies jedoch zum Preis mehrerer Zielbefehle pro Quellbefehl für einfache Speicherzugriffe.

Allerdings nutzt eine Gastanwendung in der Praxis oft nicht den maximal durch die Host-ABI zulässigen Speicherbereich. Die Mehrheit der Programme ist nicht auf eine bestimmte Speichergröße oder spezifische Speicheradressen angewiesen.

In solchen Szenarien reicht eine extrinsische Kompatibilität oftmals aus, bei der man den verfügbaren Adressraum einschränkt. Diese ist dann gegeben, wenn die virtuellen Speicheranforderungen der Gastanwendung den nach Platzierung der Laufzeitumgebung verbleibenden Adressraum   nicht überschreiten. Für intrinsische Kompatibilität müsste die virtuelle Maschine dagegen den theoretisch maximal zulässigen Speicherbereich unterstützen.

## Emulation der Speicherarchitektur
Basierend auf einer gewählten Speicheradressabbildung  und der gewählten Implementierungsmethode müssen in einer prozessbasierten virtuellen Maschine mehrere Aspekte der Speicherarchitektur emuliert werden. Insbesondere sind drei zentrale Merkmale der ABI-Speicherarchitektur,  also der Speicherarchitektur aus Sicht der Benutzeranwendung  zu berücksichtigen:
- *Die Gesamtstruktur des Adressraums:* Unter die Gesamtstruktur des Speichers fällt z. B.,  ob der Adressraum in Segmente unterteilt ist oder ob es sich um einen flachen, linearen Adressraum handelt. Für den Großteil der Betrachtung wird ein linearer Adressraum angenommen, da dieser bei modernen ABIs vorherrscht (auch wenn dieser intern z. B. in Heap und Stack unterteilt sein kann). Techniken zur Virtualisierung segmentierter Speicher können auf Basis der Verfahren für lineare Adressräume entwickelt werden.
- *Die unterstützten Zugriffsrechte:* Einige ABIs unterstützen die Rechte Lesen, Schreiben und Ausführen (*(R)ead, (W)rite, (E)xecute*), während andere nur Lesen und Schreiben erlauben.
- *Die Granularität Allokation und Speicherschutz:* Gemeint ist die kleinste Speichereinheit, die vom Betriebssystem alloziert wird, sowie die Ebene, auf der Schutzrechte durchgesetzt werden. In den meisten Systemen ist diese Granularität gleich, obwohl dies streng genommen nicht erforderlich ist.

### Speicherzugriffsrechte
Ein zentraler Aspekt der Speicherarchitektur ist der Schutzmechanismus für Speicherzugriffe. Die meisten ISAs erlauben es, Zugriffsrechte auf Speicherbereiche zu definieren – typischerweise als Kombination aus *Lesen (r[ead])*, *Schreiben (w[rite])*, *Ausführen (e[execute])* oder keinem Zugriff.

Wenn eine softwarebasierte Übersetzungstabelle verwendet wird, ist die Emulation von Schutzmechanismen relativ einfach: Die Rechteinformationen werden in der Übersetzungstabelle mitgeführt und im Rahmen der Adressübersetzung überprüft. Diese softwarebasierte Umsetzung ist zwar funktional korrekt, geht jedoch mit Leistungseinbußen einher.

Bei direkter oder Adressierung mit einem Offset,   existiert hingegen *keine* solche Tabelle zur Verwaltung von Zugriffsrechten, da ja auch keine Tabelle zur Übersetzung existiert.  Es ist zwar möglich, eine zusätzliche Softwaretabelle nur für Schutzprüfungen einzuführen, dies ist jedoch ineffizient, da auch dann bei jedem Zugriff die Rechte überprüft werden müssen, was eigentlich vermieden werden sollte. Effizienter ist ein Verfahren, das auf Unterstützung durch das Host-Betriebssystem setzt: Die Laufzeitumgebung muss in der Lage sein, das Betriebssystem anzuweisen, für bestimmte Seiten Zugriffsrechte gemäß den Anforderungen der Emulation zu setzen.

Die Emulation von Speicherzugriffsrechten kann mithilfe von zwei Funktionen erfolgen, die bei vielen Betriebssystemen verfügbar sind:
- Ein Systemaufruf (hier aufgerufen durch die Laufzeitumgebung), der einer Seite spezifische Zugriffsrechte (Lesen, Schreiben, Ausführen, Kein Zugriff) zuweist.
- Ein Signal, das ausgelöst wird, wenn ein Zugriff erfolgt, der nicht den gesetzten Rechten entspricht.

Einige Betriebssysteme bieten diese Funktionen direkt an. Unter Linux stehen beispielsweise der Systemaufruf `mprotect()` und das Signal `SIGSEGV` zur Verfügung.  Die Funktion `mprotect()` erhält drei Argumente: (1) eine an Seitengröße ausgerichtete Adresse, (2) eine Größe (vielfaches einer Seite) und (3) eine Bitmaske der gewünschten Rechte (keine, lesen, schreiben, ausführen). Das Signal `SIGSEGV` wird ausgelöst, wenn ein Zugriff gegen diese Rechte verstößt.

:::{figure} Bilder/mmap_file.drawio.pdf
:width: 90%
:label: ch5:fig:mmap

Abbildung eines Teils des Gast-Virtuellen-Adressraumes in eine Datei, auf die via `mmap` zugegriffen werden kann
:::

So erlaubt beispielsweise der `mmap()`-Systemaufruf unter Linux, einen Speicherbereich mit einer Datei zu verknüpfen, sodass Speicherzugriffe auf diesen Bereich denselben Effekt haben wie Dateioperationen. Abbildung {ref}`ch5:fig:mmap`  zeigt, wie ein Teil des virtuellen Gastadressraums auf eine Datei mit definierter Rechtevergabe abgebildet wird. Bei einem unzulässigen Zugriff wird auch hier ein SIGSEGV-Signal ausgelöst.

Falls keine dieser Mechanismen verfügbar ist, muss die Laufzeitumgebung auf die ineffizientere softwarebasierte Schutzprüfung zurückgreifen.

Ein weiteres Thema ist eine unterschiedliche Seitengröße von Gast- und Hostsystem. Diese muss bei der Allokation und dem Schutz von Speicher berücksichtigt werden. Wenn die Gast-Seitengröße ein ganzzahliges Vielfaches der Host-Seitengröße ist, können alle betreffenden Hostseiten mit den gleichen Rechten versehen werden.

Kritisch wird es, wenn die Gastseiten kleiner sind als die Hostseiten: Dann können mehrere unterschiedliche Gastseiten auf einer einzigen Hostseite liegen, möglicherweise mit verschiedenen Schutzrechten. Abbildung {ref}`ch5:fig:double` illustriert einen Fall, in dem eine Code- und eine Datenseite des Gastes sich eine Hostseite teilen, aber unterschiedliche Rechte benötigen. In einem solchen Fall müssten beide mit denselben Rechten versehen werden, was zu Sicherheitsproblemen führt.

Eine mögliche Lösung besteht darin, Code- und Datenbereiche an Hostseitenaddressen auszurichten. Dies erfordert jedoch, die Gastadressen zu verschieben und die Emulationssoftware anzupassen, was die Effizienz senkt und die Portabilität der Emulation beeinträchtigen kann. Eine alternative Lösung besteht darin, dem gesamten betroffenen Hostbereich die restriktivsten Rechte zuzuweisen und zusätzliche Fehlerbehandlungen in der Laufzeitumgebung zu implementieren.

:::{figure} Bilder/doublePage.drawio.pdf
:width: 50%
:label: ch5:fig:double

Gast-Seite ist kleiner als die Hostseite. Hier kann es sein, dass innerhalb einer Seite unterschiedliche Rechte gelten sollen.
:::

Ein weiteres Problem ergibt sich aus unterschiedlichen Definitionen von Zugriffsrechten: Falls der Host mehr Rechte unterstützt als der Gast, kann eine exakte Abbildung erfolgen. Unterstützt der Host jedoch weniger Rechte, muss konservativ agiert oder softwarebasiert geprüft werden.

Ein praxisrelevanter Fall ist die Emulation eines Gastes mit R/W/E-Rechten auf einem Host, der nur R/W-Rechte kennt. Bei der Interpretation kann mit ein wenig zusätzlichen Aufwand überprüft werden, ob die Daten an einer Adresse ausführbar sind undd bei einem unrechtmäßigen zugriff einen Fehler in der Laufzeitumgebung zu erzeugen. Bei binärer Übersetzung genügt es, beim Einlesen und Übersetzen des Gastcodes die Ausführbarkeit zu prüfen. Änderungen der Schutzrechte durch den Gast müssen erkannt und übersetzter Code gegebenenfalls  verworfen werden,  dies lässt sich aber effizient im Rahmen der Systemaufruf-Emulation umsetzen.

### Selbstreferenzierender und selbstmodifizierender Code
Einige Programme greifen im Laufe ihrer Ausführung auf ihren eigenen Codebereich zu oder versuchen sogar, diesen zur Laufzeit zu verändern. Ein Beispiel dafür sind hochoptimierte Bibliotheken, wie z. B. libxsmm {cite}`heinecke2016libxsmm`, welche zur Laufzeit sehr spezielle, auf die CPU-Architektur zugeschnittene Maschineninstruktionen (GEMM-/Convolution-Kerne) erzeugt und in ausführbaren Code-Caches ablegt. Solche Zugriffe stellen eine besondere Herausforderung bei der Emulation oder binären Übersetzung dar: Der tatsächlich ausgeführte Code ist nicht der Original-Code, sondern eine übersetzte Version. Damit das Verhalten des Programms erhalten bleibt, muss die Emulationsumgebung sicherstellen, dass auch selbstreferenzierender oder selbstmodifizierender Code korrekt nachgebildet wird.

Das grundlegende Verfahren zur Handhabung dieser Fälle basiert auf einer konsistenten Abbildung des Gast-Speicherabbilds: Alle Lese- und Schreibzugriffe in übersetzten Code werden auf den originalen Adressraum des Gastes abgebildet, unabhängig davon, ob es sich dabei um Daten- oder Codezugriffe handelt. Selbstreferenzierender Code funktioniert damit automatisch korrekt, da ein Zugriff auf das originale Abbild des Codes geht. Dies ist in Abbildung {ref}`ch5:fig:selfref` dargestellt.

:::{figure} Bilder/self_referencinb.drawio.pdf
:width: 90%
:label: ch5:fig:selfref

Umgang mit Selbstreferenzierender Code: Der Code kann direkt aus dem Speicherabbild des Programms gelesen werden.
:::

Bei selbstmodifizierendem Code wird es umständlicher. Die einfachste Möglichkeit ist, den Codebereich schreibgeschützt zu setzen. Dann führt jeder Schreibversuch zu einer Schutzverletzung. Diese löst ein Signal aus, das von der Laufzeitumgebung abgefangen wird. Diese kann daraufhin gezielt alle betroffenen Übersetzungen im Code-Cache verwerfen und temporär den Schreibschutz aufheben, um in einen Interpretationsmodus zu wechseln. Dieser erlaubt es, die betroffene Stelle korrekt auszuführen, bis die Modifikation abgeschlossen ist. Anschließend kann der Schreibschutz wieder aktiviert und die betroffene Code-Seite neu übersetzt werden. So ist dies z. B. in Qemu realisiert. Die Seiten, welche den Original Code von Übersetzten Blöcken enthalten, werden als Schreibgeschützt markiert. Sollte nun versucht werden, auf eine solche Seite zuzugreifen, wird eine Ausnahme ausgelöst und von der Lautzeitumgebung abgefangen. Alle Basisblöcke, die in dieser Seite gespeichert und bereits übersetzt sind werden dann als verändert markiert{cite}`qemu_tcg_translator_2025`.

:::{figure} Bilder/self_moidfiing.drawio.pdf
:width: 90%
:label: ch5:fig:selfmod

Umgang mit selbstmodifizierendem Code: Versucht das Programm den Code zu schreiben erzeugt eine Trap, die dann durch die Laufzeitumgebung abgefangen werden kann
:::

> **Pseudo-selbstmodifizierender Code**

In vielen Fällen handelt es sich nicht um echten selbstmodifizierenden Code, sondern um sogenannte pseudo-selbstmodifizierende Zugriffe: Schreibbare Datenbereiche befinden sich auf denselben Seiten wie der Code, ohne dass tatsächlich Code verändert wird. Dennoch führen diese Zugriffe zu unnötigen Schutzverletzungen.

Ein möglicher Lösungsansatz ist hier, bei jeder Ausführung eines übersetzten Blocks vorab zu prüfen, ob sich der zugehörige Original-Code seit der Übersetzung verändert hat. Wird keine Änderung festgestellt, kann der Block normal ausgeführt werden. Diese Technik kann die Zahl der Schutzverletzungen drastisch reduzieren, verursacht aber durch die Vergleichsoperationen einen gewissen Overhead.

Noch effizienter ist ein Ansatz, bei dem der Prüfcode in einen separaten Prolog ausgelagert wird. Dieser wird nur direkt nach einer Schutzverletzung ausgeführt. Ergibt die Prüfung, dass der Code eines Basisblock unverändert ist, wird der Prolog entfernt, der Block bis zur nächsten Rechteverletzung ohne weitere Prüfung ausgeführt. Probleme entstehen hier vor allem dann, wenn der schreibende und der gelesene Code auf derselben Speicherseite liegen, was zu wiederholten Schutzverletzungen führen kann. Eine Lösung hierfür besteht darin, den Codebereich feingranularer als auf Seitenebene zu schützen.
Statt ganze Speicherseiten zu schützen, kann der Codebereich in kleinere Blöcke unterteilt werden, etwa in Abschnitte von 128 Byte. Eine Bitmaske pro Seite hält fest, welche Abschnitte schreibgeschützt sind. Wird nun ein Schreibzugriff registriert, kann anhand der Maske entschieden werden, ob tatsächlich Code betroffen ist. Falls nicht, kann der Zugriff erlaubt werden, ohne dass Übersetzungen ungültig gemacht werden müssen. Diese Technik erfordert etwas zusätzlichen Speicher- und Verwaltungsaufwand, reduziert aber die Zahl unnötiger Neuübersetzungen erheblich.

### Schutz der Laufzeitumgebung
Da sich der Gastcode und die Laufzeitumgebung oft denselben Adressraum teilen, muss letztere besonders geschützt werden. Ein Schreib- oder Lesezugriff auf Speicherbereiche der Laufzeit, sei es absichtlich oder durch einen Fehler im Gast, darf nicht stillschweigend akzeptiert werden. Stattdessen muss ein solcher Zugriff als Fehler signalisiert werden.

Dieser Schutz kann entweder rein softwarebasiert (mit Zugriffsprüfungen in der Adressübersetzung) oder hardwaregestützt erfolgen, etwa durch gezielte Verwendung von `mprotect()` in Linux bei Moduswechseln zwischen Gastcodeausführung und der Laufzeitumgebung.

Ein besonderes Problem entsteht jedoch, wenn Gastregister in Speicherbereiche der Hostarchitektur abgebildet werden, da diese Registerabbildungen prinzipiell lesbar und schreibbar sein müssen.

Normalerweise kann jedoch durch ein Programm nicht direkt auf Register zugegriffen werden. Wird jedoch ein Registerkontext im Speicher abgelegt, können fehlerhafte oder bösartige Speicherzugriffe des Gastprogramms diesen Bereich verfälschen, was das Verhalten des Programms verfälschen kann [^1]. In anderen Fällen ist es jedoch auch Hilfreich, wenn man z.B. den Zustand bestimmter Register zu Debugging- oder Analysezwecken betrachten möchte. Eine mögliche Lösung besteht in softwarebasierten Prüfungen bei jedem Speicherzugriff auf ein solches abgebildetes Register, was jedoch auch den Overhead erhöht.

## Emulation von Instruktionen
Die Emulation einzelner Instruktionen bildet das Herzstück einer prozessbasierten virtuellen Maschine. Grundlegende Techniken zur Instruktionsemulation,  insbesondere Interpretation und binäre Übersetzung, wurden bereits im vorherigen Kapitel eingeführt. In diesem Abschnitt betrachten wir, wie diese Techniken in eine leistungsfähige Gesamtarchitektur einer virtuellen Maschine integriert werden können.

Für eine optimale Laufzeitleistung kombinieren moderne Emulations-Engines in der Regel mehrere Emulationsmethoden. Typischerweise beginnt die Ausführung im Interpretationsmodus und wechselt bei Bedarf zur (optimierten) binären Übersetzung.

### Zielkonflikt zwischen Startzeit und Laufzeitleistung
Ein zentraler Aspekt bei der Auswahl geeigneter Emulationsstrategien ist der Zielkonflikt zwischen Initialisierungsaufwand *(Start-up Time)* und durchschnittlicher Ausführungsgeschwindigkeit *(Steady-State Performance)*. Initialisierungszeit bezeichnet dabei den einmaligen Aufwand, Code in eine andere Form zu überführen, z. B. in eine einfach interpretierbare Zwischenrepräsentation oder durch vollständige binäre Übersetzung in die Ziel-ISA. Auch bei dynamischen Optimierungen innerhalb derselben ISA entstehen Initialisierungskosten, selbst wenn keine vollständige Umwandlung erforderlich ist.

Im Gegensatz dazu benötigt die einfache Interpretation per Dekodieren und Ausführen keine Initialisierungszeit, sie kann direkt beginnen. Dafür ist die Ausführungsgeschwindigkeit im Durchschnitt deutlich geringer, weil für jede Instruktion mehere Instruktionen zur Emulation benötigt werden.

Die Gesamtlaufzeit zur Emulation eines bestimmten Codes, der N Mal ausgeführt wird, lässt sich als

$$
S + N\times T
$$

modellieren, wobei $S$ für die einmalige Initialisierungszeit  und $T$ für die durchschnittliche Zeit pro emulierter Instruktion steht.

:::{figure} Bilder/staged1.png
:width: 80%
:label: fig:ch5:staged

Interpreter vs. Übersetzer: Wie häufig muss etwas ausgeführt werden, damit sich eine Übersetzung lohnt?
:::

Ein einfaches Beispiel [^4] verdeutlicht diesen Zusammenhang: Bei einer binären Übersetzung beträgt die Initialisierungszeit  1000 Takte, während pro übersetzter Instruktion nur 2 Takte benötigt werden. Bei Interpretation entfällt die Initialisierungszeit  (0 Takte), aber jede Instruktion benötigt 20 Takte zur Emulation. Die Interpretation ist zu Beginn deutlich schneller, doch mit zunehmendem $N$ überholt die Übersetzung in der Gesamtlaufzeit. In diesem Beispiel liegt der sogenannte *Crossover Point* bei $N \approx 55$: Unterhalb dieses Werts ist Interpretation schneller, darüber lohnt sich die binäre Übersetzung.

### Stufenweise Emulation

:::{figure} Bilder/staged_ablauf1.drawio.pdf
:width: 90%
:label: ch5:fig:stagedAb

Möglicher Ablauf einer stufenweise Emulation
:::

Auf Basis des beschriebenen Zielkonflikts nutzen viele Virtuelle Maschinen einen stufenweisen Ansatz *(engl. staged emulation)*, bei dem unterschiedliche Emulationsmethoden kombiniert werden. Abbildung {ref}`ch5:fig:stagedAb` zeigt ein typische Struktur mit Interpreter und binärem Übersetzer, die von einem Emulationsmanager gesteuert werden.

Da sich die Wiederholungsrate einzelner Codeabschnitte im Voraus schwer abschätzen lässt, beginnt die Ausführung in der Regel mit der Interpretation, also ohne Startkosten. Währenddessen sammelt das System Profildaten (siehe das nächste Kapitel), insbesondere wie häufig bestimmte Instruktionen oder Blöcke ausgeführt werden.

Wird ein Schwellenwert überschritten, nimmt das System an, dass dieser Block künftig häufiger ausgeführt wird, und übergibt ihn zur binären Übersetzung. Die Ausführung erfolgt fortan über den übersetzten Code. Wird dieser erneut häufig verwendet, kann er zusätzlich optimiert werden, wieder auf Kosten höherer Initialisierungszeit, aber mit nochmals verbesserter Laufzeitleistung.

### Ablauf einer gestuften Emulation

:::{figure} Bilder/staged_oped.drawio.pdf
:width: 90%
:label: ch5:fig:stagedopen

Aufbau einer stufenweisen Emulation mit Interpretation und Übersetzung
:::

Der Ablauf im Detail ist in Abbildung {ref}`ch5:fig:stagedopen` dargestellt: Die Ausführung beginnt im Interpreter. Sobald ein Sprung oder Verzweigungspunkt erreicht ist, wird die sogenannte Programmzähler-Zuordnungstabelle konsultiert, welche wir bereits aus der Emulation kennen (SPC-TPC Tabelle).  Ist der Zielprogrammzähler dort eingetragen, wurde der Block bereits übersetzt, und die Ausführung springt direkt in den Code-Cache.

Dort können mehrere übersetzte Blöcke hintereinander ausgeführt werden, solange sie über Chaining verbunden sind. Endet die Kette, kehrt die Ausführung zum Emulations-Motor zurück. Findet sich der Programmzähler  nicht in der Tabelle, prüft die Profildatenbank, ob der neue Block bereits als *heiß* (d. h. oft ausgeführt) markiert ist. Falls ja, erfolgt eine sofortige Übersetzung; andernfalls wird zunächst weiter interpretiert.

Bei Systemaufrufen wird die Kontrolle an die Laufzeitumgebung übergeben. Dieser kann ggf. ein Betriebssystem-Emulationsmodul aufrufen und danach den emulierten Programmfluss fortsetzen. Auch bei Ausnahmen oder Signalen greift dieser Mechanismus: Das Laufzeitsystem übernimmt die Kontrolle und behandelt die Ausnahme konform zur emulierten Architektur.

### Erweiterung durch Superblöcke
Ein gängiger weitere Optimierungsschritt besteht darin, statt einzelner Basisblöcke größere Einheiten zu übersetzen – etwa sogenannte Superblöcke. Dabei handelt es sich um Sequenzen von Basisblöcken mit einem gemeinsamen Einstiegspunkt, aber mehreren möglichen Ausgängen. Im nächsten Kapitel werden wir diese Technik ausführlicher diskutieren.

## Emulation von Ausnahmen

Ausnahmebedingungen (*Exceptions*) können zu nahezu jedem Zeitpunkt während der Ausführung auftreten und das oft auch unerwartet. Die korrekte Behandlung dieser Ausnahmen ist eine der größten Herausforderungen für eine kompatible Emulationsumgebung.

> **Einordnung von Ausnahmen**

Wir bezeichnen innerhalb dieses Kurses mit dem Begriff Ausnahme (*Exception*) sowohl *Traps* als auch *Interrupts*:

- Eine *Trap* entsteht direkt durch die Ausführung einer bestimmten Instruktion (z. B. Division durch null).
- Ein *Interrupt* wird durch ein externes Ereignis ausgelöst (z. B. durch einen Timer oder ein externes Gerät).

Für die Behandlung von Ausnahmen ist es zudem wichtig, zu unterschieden, ob eine Ausnahme *präzise* ist oder nicht.
Eine Ausnahme gilt als *präzise*, wenn:
1. alle vorhergehenden Instruktionen vollständig ausgeführt wurden,
2. keine nachfolgenden Instruktionen ausgeführt wurden,
3. und – falls laut ISA-Spezifikation gefordert – die auslösende Instruktion nicht ausgeführt wurde.

Interrupts sind in der Regel nicht präzise, sie können jederzeit auftreten und hängen in der Regel nicht direkt von einer bestimmten Instruktion ab. Bei den meisten Traps ist dies jedoch anders. Für die Kompatibilität ist daher zu beachten, dass präzise Traps auch präzise emuliert werden, da sonst die Kompatibilität verletzt wird.

In prozessbasierten virtuellen Maschinen, für welche die ABI die entscheidende Schnittstelle darstellt, ist außerdem noch die *ABI-Sichtbarkeit* wichtig.
- **ABI-sichtbare Ausnahmen:** Vom Gastbetriebssystem oder der Anwendung wahrgenommen (z. B. durch ein Signal).
- **ABI-unsichtbare Ausnahmen:** Intern behandelt, ohne sichtbare Wirkung auf das Gastprogramm (z. B. Timer-Interrupts).

Wir müssen bei  *prozessbasierten* virtuellen Maschinen nur ABI-Sichtbare Interrupts und Traps  behandeln, da diese, wie wir bereits diskutiert, auf der ABI-Schnittstelle abstrahieren.

### Erkennung von Traps
Wir wollen uns nun zunächst mit der Emulation von Traps, also Ausnahmen, die von einer bestimmten Routine ausgelöst werden, befassen. Wie wir oben schon festgestellt haben, ist es hier für eine kompatible Emulation notwendig, diese auch präzise zu emulieren. Das bedeutet, dass die Instruktion, welche den Trap ausgelöst hat, genau erkannt werden muss.

Wenn die  Emulation durch eine Interpretation realisiert wird, können wir bei jeder Routine, die emuliert wird und einen Trap auslösen kann, durch explizite Prüfungen  mögliche Traps erkennen. So kann z.B. bei einer Division  überprüft werden, ob der Divisor gleich Null ist. Ist dies der Fall, kann direkt aus dem Interpreter in die Laufzeitroutine zur Trapbehandlung gesprungen werden.

Eine andere Möglichkeit, die auch bei der Binärübersetzung funktioniert, ist es die Signale des Host-Betriebssystems abzufangen und auszuwerten.  Zu diesem Zwecke muss die Emulationsumgebung  alle Signale registrieren, die vom Host unterstützt werden [^5]. Registriert das Gastprogramm eigene Signalbehandlungen, werden diese so auch durch die Laufzeitumgebung mitprotokolliert.

Je nach Sichtbarkeit und Signalverfügbarkeit ergeben sich drei Fälle:
1. Signal sichtbar in Gast- und Host-ABI: Die Ausnahme kann direkt behandelt werden.
2. Signal nur im Gast sichtbar:  Es ist notwendig, die Signale durch Interpretation einzelner Befehle zu identifizieren.
3. Signal nur im Host sichtbar: Ausnahme muss ggf. ignoriert oder übersetzt werden.

Gerade der zweite Fall stellt dabei eine Herausforderung dar, da durch zusätzlich benötigte Interpretation ein zusätzlicher Overhead erzeugt wird.  Im dritten Fall werden die Ausnahmen direkt durch die Laufzeitumgebung behandelt, die dann auch entscheiden kann, wie und ob diese Ausnahme an die Applikation weiter gegeben wird.

### Bestimmung des Orts und Zustands bei einem Trap
Um einen Trap präzise zu emulieren ist es wichtig, die exakte Instruktion zu bestimmen, die diesen Trap ausgelöst hat, also den Ort zu bestimmen, an dem es zum Trap kam.

> **Bestimmung bei der Interpretation**

Bei der Interpretation werden die Instruktionen typischerweise nacheinander in der ursprünglichen Programmlogik emuliert. Dementsprechend wird der Quell-Programmzähler  während der Interpretation kontinuierlich aktualisiert. Auch der korrekte Quellzustand,  sowohl Speicher als auch Register,  wird an jeder Instruktionsgrenze entsprechend aktualisiert.

Betrachten wir zum Beispiel den ADDI-Interpretercode, wie er bereits zuvor in Abbildung {ref}`fig:ch4:DaD` gezeigt wurde (hier wiedergegeben in Abbildung  {ref}`fig:ch5:addi`). Wenn die Addition überläuft, kann dies durch einen Trap erkannt werden, wenn die Anweisung `rd = rs1 + imm`  ausgeführt wird. Zu diesem Zeitpunkt ist der Quellprogrammzähler  noch nicht aktualisiert worden und verweist somit weiterhin auf die (überlaufende) Additionsinstruktion. Ein Problem könnte  sein, dass der Wert von `rd` bereits überschrieben wurde, wenn `rd` der Register-Abbildung entspricht. In diesem Fall müsste dies in der Trap-Routine der Laufzeit gegebenenfalls angepasst werden und vor der Addition abgefragt werden, ob es einen Überlauf gibt.

```{code-block} python
:label: fig:ch5:addi
:caption: Die ADDI Routine für einen RISC-V Interpreter
def ADDI (rd, rs1, imm)
    rd = rs1 + imm
    pc+=4
    return

```

Der Routine zur Signalbehandlung, welche in der Laufzeitumgebung implementiert ist,  wird bei dem Auftritt eines Traps ein Zielprogrammzähler  übergeben, der in die ADDI-Anweisung im Code des Interpreters verweist. Die Routine zur Signalbehandlung sollte jedoch den Quellprogrammzähler  verwenden, genauer gesagt den Programmzähler  der Instruktion, die gerade emuliert wurde. Da dieser jedoch von der Laufzeitumgebung verwaltet wird, ist es nicht schwierig, diesen zu extrahieren und zu verwenden. Wie bereits an dem Beispiel oben erläutert, wurde in dem ADDI Beispiel der Programmzähler  zum Zeitpunkt des Traps noch nicht aktualisiert. In diesem Fall kann dann der Programmzähler  der Instruktion, welche den Trap ausgelöst hat, einfach aus dem Zustand des Gastes abgelesen werden. Auch die Zustände der Register und des Speichers sind bei der Interpretation an dieser Stelle eindeutig.

> **Bestimmung bei der Binärübersetzung**

Bei der binären Übersetzung ist es etwas komplizierter. Auch hier beginnt die Wiederherstellung des Zustands nach einer Ausnahme mit der Bestimmung des Quellprogrammzählers der fehlerverursachenden Instruktion. Sobald dieser Programmzähler  bekannt ist, kann der restliche präzise Anwendungszustand rekonstruiert werden.

Ein Problem besteht darin, dass zum Zeitpunkt des Traps der Laufzeitumgebung nur der Zielprogrammzähler  aus dem übersetzten Code zur Verfügung steht, nicht aber der Quellprogrammzähler . Im Gegensatz zur Interpretation wird bei der binären Übersetzung der Quellprogrammzähler  nicht kontinuierlich mitgeführt. Daher muss ein indirekter Mechanismus existieren, um ausgehend vom Zielprogrammzähler  auf den entsprechenden Quellprogrammzähler  der fehlerverursachenden Instruktion zu schließen. Hierfür ist es sinnvoll, eine Seitentabelle mit Programmzähler bezogenen Informationen zu führen.

Zur Wiederherstellung des präzisen Quellprogrammzählers kann eine Rückübersetzungstabelle (*reverse translation table*) verwendet werden. Die einfachste Implementierung dieser Tabelle enthält Paare der Form `<Zielprogrammzähler,  Quellprogrammzähler >`, die für jede übersetzte Instruktion angeben, aus welcher Quellinstruktion sie hervorgegangen ist. So kann der Laufzeitmechanismus bei einem Trap im Zielcode die Tabelle nach dem Zielprogrammzähler  durchsuchen und bei Übereinstimmung den entsprechenden Quellprogrammzähler  (zweiter Teil des Paars) verwenden.

Die so beschriebene Tabelle hat allerdings einige Nachteile: Erstens kann die Suche nach dem Zielprogrammzähler  eine lineare Durchsuchung der Tabelle erfordern. Zweitens ist die Tabelle relativ groß, da sie für jede übersetzte Instruktion ein Paar von Adresszeigern speichert, sie kann also größer als der übersetzte Code selbst sein. Die lineare Suche kann durch eine binäre Suche ersetzt werden, wenn die Zielprogrammzähler in aufsteigender Reihenfolge gespeichert sind.

Die Größe der Tabelle kann reduziert werden, wenn man die Lokalität der Quell- und Ziel-PCs ausnutzt. Beispielsweise können einige PCs vollständig gespeichert werden, während andere relativ als Deltas zu den vollständigen Einträgen angegeben werden. Die PCs am Beginn eines jeden übersetzen Blocks können vollständig gespeichert werden, während die innerhalb des Blocks als Differenzen zu diesem Anfangswert angegeben werden. Eine weitere Vereinfachung ist möglich, wenn die Ziel-ISA festgelegte Instruktionslängen hat. In diesem Fall genügt ein Array mit Quell-PCs, das direkt über die Ziel-PCs indiziert werden kann.

Eine zusätzliche Schwierigkeit entsteht, wenn eine Zielinstruktion mehreren Quellinstruktionen entspricht (also ein Zielprogrammzähler  mehreren Quellprogrammzähler  zugeordnet ist). Dies kann zum Beispiel bei der Übersetzung von RISC- auf CISC-Architekturen geschehen. Zwei RISC-Instruktionen – etwa ein Lade- und ein ALU-Befehl – können zu einer einzigen CISC-Instruktion zusammengefasst werden, die beide Operationen ausführt. Wir haben dies bereits im vorherigen Kapitel an einigen Beispielen für eine X86-64 zu RISC-V Übersetzung gesehen.  Tritt in einem solchen Fall ein Trap auf, ist es unter Umständen schwierig festzustellen, welche Quellinstruktion die Ausnahme ausgelöst hat (im oben genannten Beispiel wäre das jedoch nicht problematisch). Eine verwandte Problematik tritt auf, wenn der übersetzte Code umgeordnet oder optimiert wurde, sodass die Zielinstruktionen in einer anderen Reihenfolge ausgeführt werden als die zugehörigen Quellinstruktionen.

:::{figure} Bilder/FindCodedrawio.pdf
:label: ch5:fig:findeCode

Auffinden des Instruktion bei einem Trap im Übersetzten Code
:::

Beide Probleme werden im nächsten Kapitel detailliert behandelt. Allgemein besteht die Lösung darin, den *Anfang* des Übersetzungsblocks zu identifizieren, der die fehlerverursachende Quellinstruktion enthält, und dann die Kontrolle an die Laufzeitumgebung zurückzugeben. Diese kann den Originalquellcode analysieren oder interpretieren, um den korrekten Quellzustand und den richtigen Quellprogrammzähler  zu ermitteln.

Zur Unterstützung dieser Laufzeitanalyse (und zur Reduktion der Speicheranforderungen der Übersetzungstabelle ) kann die Tabelle blockweise organisiert werden, mit jeweils einem Eintrag pro übersetzten Block. Jeder Eintrag enthält den Anfangs-Zielprogrammzähler  sowie genügend Informationen zur Rekonstruktion des vollständigen übersetzten Blocks.  Mit diesen Informationen kann der Laufzeitmechanismus den Quellcode dieses Block nach einem Trap interpretieren und die fehlerverursachende Instruktion identifizieren.

Wenn der auslösende Befehl gefunden worden ist, muss als nächstes  der korrekte und präzise Registerzustand wiederhergestellt werden. In diesem Abschnitt betrachten wir Methoden, die angewendet werden können, wenn das Optimierungsniveau des übersetzten Binärcodes relativ gering ist. Insbesondere wird angenommen, dass keine Umordnung von Code stattgefunden hat und keine Instruktionen zur Aktualisierung des Registerzustands im Zuge von Optimierungen entfernt wurden.

Eine weitere Herausforderung ist die Herstellung des Präzisen Zuszands der Maschine. Der einfachste Fall liegt vor, wenn der Emulator eine konsistente Abbildung von Quell- auf Zielregister verwendet und die Aktualisierung des Registerzustands sowohl im Quell- als auch im Zielcode in der gleichen Reihenfolge erfolgt. Unter einer konsistenten Registerabbildung verstehen wir, dass der Speicherort eines bestimmten Quellregisters (sei es ein Zielregister oder ein Speicherbereich) über die gesamte Emulation hinweg gleich bleibt. In diesem Fall kann der Quellregisterzustand jederzeit aus dem Zielregisterzustand rekonstruiert werden.

Ein etwas komplexerer Fall tritt auf, wenn sich die Quell-zu-Ziel-Registerabbildung zwischen oder sogar innerhalb von Übersetzungsblöcken ändert, aber die Reihenfolge der Registeraktualisierungen im Quell- und Zielcode übereinstimmt. In diesem Fall kann eine Seitentabelle für die übersetzten Codeblöcke verwendet werden, um anzugeben, wie die Registerabbildung wiederherzustellen ist. Alternativ kann – ähnlich wie bei der Ermittlung des Trap-Programmzähler  – der Quellcode erneut ab dem Beginn des entsprechenden Übersetzungsblocks analysiert werden. Dabei können die aktuellen Registerzuweisungen rekonstruiert und anschließend zur Wiederherstellung des korrekten Quellregisterzustands verwendet werden.

Neben dem Registern muss auch der Speicherstand im Falle eines Traps dem Zustand des Gastes auf der nativen Hardware entsprechen.
Der Speicherzustand wird durch Speicher-Schreibbefehle (store instructions) verändert. Solange die Speicherbefehle des Quellprogramms in der ursprünglichen Programmlogik emuliert werden, ist es vergleichsweise einfach, einen präzisen Speicherzustand aufrechtzuerhalten. Werden darüber hinaus alle potenziell Trap-auslösenden Quellinstruktionen in der gleichen Reihenfolge wie die Speicherbefehle emuliert, so kann sichergestellt werden, dass der Speicherzustand zum Zeitpunkt eines Traps mit dem rekonstruierbaren Quellprogrammzähler konsistent ist.

Falls der Code jedoch umgeordnet wurde, wie im folgenden Kapitel diskutiert, schränken Speicherbefehle die möglichen Umordnungen erheblich ein. Insbesondere darf eine potenziell Trap-auslösende Instruktion nicht hinter einen Speicherbefehl verschoben werden, der ihr im Originalcode nachfolgt. Andernfalls könnte der Speicher bereits überschrieben sein, und der Zustand zum Zeitpunkt des Traps wäre nicht mehr rekonstruierbar. Dies werden wir im folgenden Kapitel noch einmal ausführlicher diskutieren.

### Behandlung von Interrupts

Einige Interrupts können ABI-sichtbar sein; das bedeutet, dass die Anwendung für bestimmte Interruptbedingungen einen Signal-Handler registrieren kann. Tritt ein solcher Interrupt auf, muss er nicht zwangsläufig sofort bearbeitet werden, da er nicht mit einer bestimmten Instruktion verknüpft ist. In der Regel gibt es eine zulässige Reaktionslatenz, innerhalb derer die emulierte Anwendung in einen präzisen Zustand überführt werden kann, bevor die Kontrolle an den Interrupt-Handler übergeben wird. Typischerweise können in dieser Latenzzeit noch mehrere Dutzend oder gar Hunderte von Instruktionen emuliert werden.

Da die Laufzeitumgebung sämtliche Signale registriert hat, wird ein auftretender Interrupt zunächst an die Laufzeitumgebung weitergeleitet. Bei Verwendung eines Interpreters kann die aktuell laufende Interpretationsroutine zu Ende geführt werden, bevor die Kontrolle an die Routine zur Interruptbehandlung des Gastes übergeben wird. In der Praxis ist die Reaktionslatenz für Interrupts in der Regel lang genug, um den Abschluss der Routine zu ermöglichen.

Bei der Verwendung von binärer Übersetzung gestaltet sich die Lage jedoch erneut komplizierter. Wenn ein Interrupt auftritt und das Signal an die Laufzeitumgebung übergeben wird, befindet sich die Ausführung möglicherweise an einer Stelle im übersetzten Code, die nicht unterbrechbar ist.

Ein weiteres Problem der binären Übersetzung besteht darin, dass die Kontrolle bei der Ausführung verketteter übersetzter Blöcke unter Umständen über längere Zeit nicht mehr an die Laufzeitumgebung zurückgegeben wird, wenn Techniken wie die Verkettung verwendet werden, um die Ausführung zu optimieren. Befindet sich die Ausführung beispielsweise in einer Schleife, die mehrere übersetzte Blöcke umfasst, kann es sehr lange dauern, bis diese Schleife verlassen wird. Dies bedeutet, dass besondere Maßnahmen erforderlich sind, um eine akzeptable Interrupt-Reaktionszeit sicherzustellen.

Anders ausgedrückt besteht das Problem darin, dass sich der übersetzte Code beim Eintreffen eines Interrupt-Signals möglicherweise nicht in einem unterbrechbaren Zustand befindet. Wenn die Laufzeitumgebung nun einfach die Kontrolle zurück an den übersetzten Code übergibt und *wartet*, bis dieser von sich aus wieder in die Laufzeitumgebung zurückkehrt, könnte die zulässige Reaktionszeit überschritten werden.

Zur Lösung dieses Problems kann das folgende Verfahren angewendet werden:

1. **Signalannahme:** Wenn ein Interrupt auftritt, wird ein Signal an die Laufzeitumgebung gesendet, und die Kontrolle wird aus dem aktuell laufenden übersetzten Codeblock an die Laufzeitumgebung übergeben.
2. **Verkettung auflösen** Nach dem Empfang des Signals verhindert die Laufzeitumgebung, dass der Code in eine potenziell endlose Kette übersetzter Blöcke übergeht. Dazu lokalisiert sie den aktuell ausgeführten Block und entfernt die Verlinkung zu nachfolgenden Blöcken, z. B. indem sie am Ende des aktuellen Blocks den Sprung so überschreibt, dass er nach Ausführung wieder zur Laufzeitumgebung zurückkehrt.
3. **Kontrollrückgabe:** Die Laufzeitumgebung gibt die Kontrolle an genau die Stelle im übersetzten Code zurück, an der das Interrupt-Signal empfangen wurde.
4. **Blockausführung:** Der aktuelle Block wird beendet und springt danach zur Laufzeitumgebung zurück.
5. **Interrupt-Behandlung:** Die Laufzeitumgebung verarbeitet den Interrupt.

Dieses Verfahren macht zwei Annahmen über die Struktur der Übersetzungsblöcke:

- Es existieren keine internen Schleifen innerhalb eines einzelnen Übersetzungsblocks.
- Am Ende jedes Übersetzungsblocks befindet sich der Code in einem präzise unterbrechbaren Zustand.

Beide Bedingungen werden in typischen binären Übersetzungssystemen erfüllt und stellen weder für den Übersetzer eine unzumutbare Einschränkung dar noch behindern sie die Performance nennenswert.

## Emulation von Betriebssystemfunktionen

Die Betriebssystemschnittstelle ist, ebenso wie die Benutzerinstruktionen, ein zentraler Bestandteil der ABI-Spezifikation. Da eine prozessbasierte VM jedoch lediglich Kompatibilität auf ABI-Ebene garantieren muss, emuliert sie anders als eine systembasierte virtuelle Maschine keine einzelnen Instruktionen des Betriebssystemcodes des Gastes, sondern vielmehr die  *Funktion oder Semantik* der Betriebssystemaufrufe. Dies geschieht typischerweise durch die Umsetzung in entsprechende Operationen des Host-Betriebssystems.

Dabei lassen sich zwei wichtige Fälle unterscheiden: (1) Gast- und Host-Betriebssystem sind identisch (z. B. beide Linux oder beide Windows), und (2) sie unterscheiden sich. Der erste Fall ist einfacher umzusetzen, wenn auch keineswegs trivial, und wird im Folgenden zuerst behandelt.

### Emulation bei identischem Betriebssystem

Sind Gast- und Host-Betriebssystem identisch, besteht die Hauptaufgabe in der Anpassung der Schnittstellensyntax. Die vom Gast erwarteten Funktionen sind zwar im Host vorhanden, jedoch müssen häufig Argumente und Rückgabewerte in Format und Speicherort angepasst werden, etwa von Stack-basiert auf Register-basiert und umgekehrt.

:::{figure} Bilder/wrapperSys.drawio.pdf
:label: fig:ch5:syscall-wrapper

Aufbau eines Wrappers zur Weitergabe von Systemaufrufen bei gleichem Betriebssystem
:::

Abbildung {ref}`fig:ch5:syscall-wrapper` zeigt exemplarisch, wie ein Systemaufruf im Quellcode in einen Sprung in die Laufzeitumgebung umgewandelt wird. Diese führt den sogenannten Wrapper-Code aus, der Parameter überträgt und ggf. konvertiert, bevor der eigentliche Systemaufruf im Host-Betriebssystem erfolgt. Eine performantere Variante wäre das Inlining dieses Wrappers samt Systemaufruf.

Nicht alle Systemaufrufe müssen an das Host-Betriebssystem weitergereicht werden. Manche können direkt durch die Laufzeitumgebung behandelt werden. Ein typisches Beispiel ist das Registrieren einer Routine zur Signalbehandlung.  Die Laufzeit registriert zu Beginn der Emulation alle Routinen zur Signalbehandlung selbst, um jederzeit die Kontrolle zu behalten. Versucht die Anwendung, eine Routine zur Signalbehandlung über einen Systemaufruf zu registrieren, wird dieser Aufruf intern in einer Seitentabelle vermerkt, ohne Beteiligung des Host Betriebssystems.

Ein weiteres zentrales Anwendungsfeld ist das Speichermanagement. Da die Laufzeitumgebung die Prozess-VM vollständig kontrolliert, kann sie Speicheranfragen, etwa per `brk()`-Aufruf unter Linux, direkt beantworten. Weitere Beispiele, wie etwa softwarebasierte Speicherzugriffsrechte,  erfordern eine Umsetzung auf Laufzeitebene durch Anpassung entsprechender Softwareroutinen.

### Praktische Herausforderungen

Die obige Darstellung mag den Eindruck vermitteln, dass die Emulation von Betriebssystem-Funktionalität vergleichsweise einfach sei,  dies ist jedoch nicht der Fall. Die Konzentration auf Linux in der Darstellung vereinfacht die Diskussion erheblich. Bei Windows ist die Situation komplexer: Die Kommunikation zwischen Anwendung und Betriebssystem erfolgt dort über verschiedene, oft undokumentierte Mechanismen. Viele Betriebssystemfunktionen sind dabei eher auf dem API-Level als auf dem ABI-Level definiert und dokumentiert.  Aus diesem Grund sind auch viele Emulationen für Windows-on-Windows (WoW) auf dem API-Level Implementiert und nicht auf dem ABI-Level. Ein Beispiel ist hier WoW64, welches die Ausführung von 32-Bit Programmen unter 64-Bit Windows ermöglicht.

Dabei handelt es sich nicht um eine vollständige Emulation, sondern vielmehr um eine Mischung aus Virtualisierung und dynamischer Anpassung: Die 32-Bit-Anwendungen laufen nativ auf der CPU , die Systemaufrufe und Betriebssystemschnittstellen werden jedoch durch WoW64 abgefangen und auf die 64-Bit-Plattform übersetzt.

Damit dies gelingt, nutzt WoW64 ein Set spezieller *Systembibliotheken*, die zwischen 32-Bit-Anwendungscode und dem 64-Bit-Windows-Kernel vermitteln. Die eigentliche Übersetzung der Funktionsaufrufe erfolgt dabei über sogenannte *Thunks*. Ein Thunk ist eine technische Vermittlungsfunktion, die es erlaubt, einen Funktionsaufruf mit einer bestimmten Aufrufkonvention, Datenstrukturgröße und Speicheradressierung in ein abweichendes Format zu übersetzen. Im Fall von WoW64 bedeutet dies, dass ein Aufruf einer Windows-API-Funktion aus einer 32-Bit-Anwendung durch einen Thunk in einen entsprechenden 64-Bit-Systemaufruf umgewandelt wird, der dann im Kernel korrekt verarbeitet werden kann.

Diese Thunks stellen sicher, dass alle Parameter und Rückgabewerte so angepasst werden, dass sie den Erwartungen des Zielsystems entsprechen. Beispielsweise müssen 32-Bit-Zeiger in 64-Bit-Adressen konvertiert werden, Strukturen erhalten ggf. ein anderes Layout, und auch die Ablage der Aufrufparameter im Speicher kann sich unterscheiden. WoW64 verwendet dafür dedizierte DLLs [^6] wie `wow64.dll`, `wow64win.dll` und `wow64cpu.dll`, die gemeinsam den Übergang zwischen 32-Bit- und 64-Bit-Kontext organisieren und gleichzeitig Kontextwechsel auf CPU-Ebene verwalten. Letzteres ist notwendig, da die CPU im sogenannten *Long Mode* arbeitet, jedoch beim Ausführen von 32-Bit-Code in einen Kompatibilitätsmodus umschalten muss.

### Emulation bei unterschiedlichen Betriebssystemen

Obwohl eine gewisse Ähnlichkeit zur Emulation von ISAs besteht, unterscheidet sich die Emulation einer Betriebssystemschnittstelle grundlegend. ISAs sind logisch abgeschlossen und ermöglichen prinzipiell jede beliebige Berechnung. Betriebssysteme hingegen interagieren mit der realen Außenwelt, etwa über I/O-Geräte, Prozesse oder Dateisysteme.

Dabei können Fälle auftreten, in denen der Host schlicht keine Entsprechung für eine Funktion des Gastbetriebssystems bereitstellt,  z. B. ein Systemaufruf zur Ermittlung der Tageszeit in einem Hostsystem ohne entsprechende Echtzeituhr. Oder ein Gast-OS unterstützt bestimmte Dateizugriffe, die im Host nicht vorgesehen sind. Weitere Probleme entstehen durch semantische Inkonsistenzen: Ein Gastaufruf kann im Host nicht exakt nachgebildet werden, ohne unbeabsichtigte Seiteneffekte zu erzeugen.

Es ist nahezu unmöglich, allgemeingültige Regeln für die Emulation verschiedener Betriebssysteme aufzustellen. Jeder Fall erfordert eine individuelle Analyse und tiefgehendes Wissen über beide Betriebssysteme. Damit ähnelt der Vorgang dem Portieren von Code, ist in Teilen jedoch komplexer, da das Emulationssystem dynamisch und ohne vollständigen Kontext Entscheidungen treffen muss.

Im Allgemeinen wird ein Gastaufruf durch eine Wrapper-Routine in der Laufzeitumgebung unterstützt. Diese kann entweder durch eine Kombination mehrerer Host-Aufrufe emuliert oder direkt durch Laufzeitroutinen umgesetzt werden.

## Code-Cache-Implementierung und Ersetzungsstrategien

Der *Code-Cache* einer Prozess-Virtuellen Maschine  enthält übersetzte Blöcke des Zielcodes, die durch dynamische Übersetzung des Quellcodes erzeugt werden.  In einigen Aspekten unterscheidet sich der Code-Cache deutlich von einem herkömmlichen Cache-Speicher, insbesondere in folgenden drei Punkten:
1. Die zwischengespeicherten Blöcke haben keine feste Größe. Die Größe eines Code-Cache-Blocks hängt von der Länge des übersetzten Zielblocks ab und kann von wenigen bis zu mehreren Dutzend Instruktionen variieren.
2. Existenz und Lage der Blöcke im Cache sind nicht unabhängig voneinander, sondern durch sogenannte *Verkettungen* (Chaining) miteinander verbunden. Wird ein übersetzter Block aus dem Cache entfernt, müssen alle Zeiger (Link-Pointer), die auf diesen Block verweisen, entsprechend angepasst werden.
3. Es existiert keine Kopie der Cache-Inhalte in einem separaten Hintergrundspeicher („backing store“). Wird ein Block aus dem Cache entfernt, muss er vollständig neu aus dem Quellprogramm regeneriert werden, bevor er erneut in den Cache aufgenommen werden kann.

Alle drei Besonderheiten haben erhebliche Auswirkungen auf die Gestaltung der Verwaltungs– und Ersetzungsalgorithmen des Code-Caches.

Neben dem eigentlichen Code-Cache müssen unterstützende Seitentabellen verwaltet werden. Zwei zentrale Operationen sind dabei erforderlich:

- Ausgehend von einem Quell-Programmzähler  zu Beginn eines Blocks muss der zugehörige Zielprogrammzähler im Code-Cache gefunden werden, sofern eine Übersetzung existiert. Dies ist erforderlich, wenn die Emulation von der Interpretation in den übersetzten Code übergeht.
- Umgekehrt muss ausgehend von einem Ziel-Programmzähler im Code-Cache der ursprüngliche Quellprogrammzähler bestimmt werden, z. B. zur genauen Fehlerlokalisierung bei Ausnahmen.

Diese beiden Abbildungen erfolgen typischerweise über eine *Abbildungstabelle* und eine *Rückübersetzungstabelle*.

### Ersetzungsstrategien im Code-Cache

Wenn die Größe des Code-Caches begrenzt ist, müssen bei Erreichen der Kapazitätsgrenze Blöcke entfernt werden. Anders als bei herkömmlichen Daten-Caches ist dies bei Code-Caches mit besonderen Herausforderungen verbunden.
Eine in anderen Kontexten häufig genutzte Strategie ist die Last Recently Used (LRU) Strategie.

LRU ersetzt den am längsten nicht mehr genutzten Block. Diese Strategie ist aufgrund der zeitlichen Lokalität prinzipiell effektiv, aber für einen Code Cache schwer umzusetzen:
- Jeder Zugriff müsste die Nutzungsstatistik aktualisieren, was zusätzlichen Overhead bedeutet.
- Entfernte Blöcke erfordern das Entfernen der Verbindungen zu allen referenzierenden Blöcken
- Fragmentierung entsteht, da neue Blöcke oft nicht exakt in die frei gewordenen Lücken passen.
- Die Rückübersetzungstabelle verliert ihre Sortierung nach Zielprogrammzähler, was effiziente Suchen erschwert.

Eine einfache Alternative besteht darin, den gesamten Cache zu leeren, sobald er voll ist (*full flush*). Dies vermeidet Verwaltungsaufwand, hat aber den Nachteil, dass alle aktuell aktiven Blöcke neu übersetzt werden müssen. Vorteile dieses Ansatzes sind jedoch:
- Veraltete Superblöcke (basierend auf früheren Kontrollflüssen) werden entfernt.
- Verwaiste Blöcke (z. B. durch Kollisionen in festen Abbildungstabellen) werden beseitigt.

QEMU verwendete lange Zeit standardmäßig eine solche Strategie mit einer Cachegröße von nur 32 MB. In der Praxis führte dies zu häufigen Cache-Leerungen und erheblichem Leistungsverlust. Ab Version 5.0 wurde die Standardgröße auf 1024 MB erhöht, da in Tests der Cache bei 32 MB mehrere hundert Male geleert werden musste{cite}`chamarthy2021qemu`.

Die Vergrößerung des Caches führte zu einer signifikanten Leistungssteigerung, ohne die grundlegende Strategie zu ändern.

## Integration in das Gesamtsystem
Der letzte Schritt bei der Implementierung einer prozessbasierten virtuellen Maschine ist die nahtlose Integration in das Gesamtsystem. Ausführbare Programme liegen typischerweise in standardisierten Binärformaten vor. Neben dem Anwendungscode enthalten diese Formate zusätzliche Informationen wie Kopfzeilen (Header), Relocation-Tabellen (zur Adressumsetzung), Fixups (zur Fehlerbehebung) sowie verschiedene Arten von Metadaten.

Zu den gängigsten Formaten zählen heute:

- PE (Portable Executable) unter Microsoft Windows,
- ELF (Executable and Linkable Format) unter Linux und den meisten Unix-Systemen,
- Mach-O unter macOS und iOS,
- MZ unter DOS.

Eine virtuelle Maschine muss das jeweilige Format interpretieren können, um ein Programm korrekt auszuführen. Dies bildet zugleich die Grundlage für eine reibungslose Integration in das Hostsystem. So erkennt beispielsweise die Windows-on-ARM-Emulation anhand von Headerinformationen automatisch, ob ein Programm emuliert werden muss,  eine explizite Kennzeichnung durch den Benutzer ist nicht erforderlich.

## Zusammenfassung
Prozessbasierte virtuelle Maschinen ermöglichen die Ausführung von Programmen, die für eine andere Plattform entwickelt wurden. Sie emulieren die Ausführungsumgebung auf ABI-Ebene und erscheinen dem Benutzer wie native Anwendungen.

Kernkomponenten sind Loader, Emulations-Engine, Code-Cache-Manager und Betriebssystem-Emulator. Sie sorgen dafür, dass Gastcode geladen, übersetzt und korrekt mit dem Host-System interagiert. Zentrale Aufgaben sind die Abbildung von Speicher- und Registerzuständen, die Übersetzung von Adressen und die Behandlung von Systemaufrufen und Ausnahmen.

Moderne Implementierungen kombinieren Interpretation und dynamische Übersetzung, um Leistung und Kompatibilität auszubalancieren. Bekannte Beispiele wie Windows on ARM, Rosetta 2 oder WoW64 zeigen die praktische Bedeutung solcher Systeme: Sie machen Anwendungen auf neuen Architekturen ohne erneute Kompilierung lauffähig.

Ein konkretes Beispiel wird es im siebten Kapitel geben, wenn wir die Java-Virtual Machine im Detail vorstellen.

[^1]: Das ist besonders dann ungünstig, wenn man mit Hilfe einer Virtuellen Maschine z.B. Sicherheitslücken Überprüfen will
[^2]: Swapping bezeichnet das Auslagern von Speicherinhalten aus dem Hauptspeicher auf ein sekundäres Speichermedium (meist die Festplatte oder SSD), um Platz für andere aktive Prozesse zu schaffen.
Wenn die ausgelagerten Daten wieder benötigt werden, werden sie zurück in den Hauptspeicher geladen — dieser Vorgang wird als Ein- und Auslagern von Speicherseiten bezeichnet.
[^3]: Wichtig: Wir sprechen hier von Adressraum und nicht von Speicher. Unter Adressraum versteht man den Bereich, der adressiert werden kann und nicht den tatsächlich vorhandenen physikalischen Speicher
[^4]: Das Beispiel ist natürlich stark vereinfacht und geht von Durchschnittlichen Werten für die Emulation einfacher Instruktionen aus
[^5]: Ein Signal zu registrieren bedeutet, einen Signal-Handler mit einem bestimmten Signal zu verknüpfen.
[^6]: Eine DLL ist eine dynamisch ladbare Programmbibliothek unter Windows, die gemeinsam genutzte Funktionen zur Laufzeit bereitstellt.
