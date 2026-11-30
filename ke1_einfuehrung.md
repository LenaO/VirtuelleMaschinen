# Einführung in Virtuelle Maschinen
Dieses Kapitel führt verschiedene Arten virtueller Maschinen ein, beleuchtet ihre Unterschiede und erläutert die Schnittstellen, auf denen sie implementiert sind. Es dient somit als Grundlage und Zusammenfassung des weitreichenden Themas der Virtualisierung, um in den nachfolgenden Kapiteln detaillierter auf einzelne Aspekte eingehen zu können.

## Kursziele und Voraussetzungen
Virtuelle Maschinen sind Ihnen wahrscheinlich bereits in vielen Bereichen Ihres Arbeitsalltags begegnet. Insbesondere in der Ära von Cloud-Computing und Big Data spielen virtuelle Maschinen eine zentrale Rolle in zahlreichen Anwendungen. Ob es sich um einen virtuellen Server handelt, der eine Webseite bereitstellt, einen Container, der einen spezifischen Dienst bereitstellt, oder um die Java Virtual Machine, die einen Hadoop-Prozess {cite}`Hadoop` ausführt
> **Apache Hadoop ist ein freies, in Java geschriebenes Framework für skalierbare, verteilt arbeitende Software. Es basiert auf dem MapReduce-Algorithmus von Google Inc. sowie auf Vorschlägen des Google-Dateisystems und ermöglicht es, intensive Rechenprozesse mit großen Datenmengen (Big Data, Petabyte-Bereich) auf Computerclustern durchzuführen.**
– virtuelle Maschinen sind omnipräsent und werden vielfältig eingesetzt.

In diesem Kurs liegt der Fokus nicht auf der Nutzung oder Einrichtung virtueller Maschinen. Es geht vielmehr darum, einen Blick unter die Oberfläche zu werfen. Was versteht man unter Virtualisierung? Welche verschiedenen Formen von Virtualisierung und virtuellen Maschinen existieren? Was bedeutet Emulation? Welche Herausforderungen und Einschränkungen sind mit Virtualisierung verbunden?

Um diese Fragen zu beantworten, ist ein grundlegendes Verständnis von *Computersystemen* und *Computerarchitektur* unerlässlich. Um beispielsweise die Virtualisierung eines Prozessors zu verstehen, ist es hilfreich, zumindest auf einer abstrakten Ebene zu wissen, wie ein Prozessor funktioniert und die Unterschiede zwischen RISC- und CISC-Architekturen zu kennen.

Für das Verständnis der Herausforderungen bei der Virtualisierung von Betriebssystemen ist es wichtig, die grundlegenden Funktionen eines Betriebssystems zu kennen.

> **Voraussetzungen**

In diesem Kurs werden einige Grundlagen aus diesen Bereichen aufgefrischt. Er kann jedoch keinen detaillierten Kurs in diesen Bereichen ersetzen. Es ist daher erforderlich, dass Sie sich die notwendigen Grundkenntnisse selbst aneignen, falls Ihnen diese fehlen. Die Kursleitung steht Ihnen gerne mit Tipps zu Materialien zur Verfügung. Bei Bedarf kontaktieren Sie uns bitte per E-Mail.

Ein Großteil dieses Skriptes basiert auf dem Buch *Virtual machines: versatile platforms for systems and processes* von Jim Smith und Ravi Nair {cite}`smith2005virtual` aus dem Jahr 2005, das sehr zu empfehlen ist, wenn sie einen tieferen Einblick in die Thematik haben wollen. An vielen Stellen wurden jedoch die Inhalte  aktualisiert.

> **Überblick über dieses Kapitel**

Dieser erste Teil des Kurses beginnt mit einem kurzen Überblick über Computerarchitektur und die wichtigsten Schnittstellen, die für die Virtualisierung erforderlich sind. Anschließend wird eine Taxonomie der virtuellen Maschinen erstellt und einige Beispiele vorgestellt.

## Computerarchitektur
Bevor wir uns mit dem Thema *Virtualisierung* befassen, ist es wichtig, den Aufbau von Computersystemen zu verstehen. Es wird sich zeigen, dass die Diskussion über virtuelle Maschinen oft eng mit der Computerarchitektur verknüpft ist.

Virtuelle Maschinen haben die Fähigkeit, architektonische Barrieren zu überwinden. Bei ihrer Konzeption ist entscheidend, wie genau sie diese Schnittstellen nachbilden. Ein tiefgreifendes Verständnis des Aufbaus und der Interaktion von Systemkomponenten ist essenziell, um die Funktionsweise von Virtualisierung nachvollziehen zu können.

Die Architektur eines Gebäudes definiert dessen Funktion und Erscheinungsbild für die Bewohner, ohne jedoch konstruktive Details wie beispielsweise die Spezifikationen der Sanitäranlagen festzulegen. Analog dazu beschreibt die Computerarchitektur die Funktionalität und das Erscheinungsbild eines Computersystems oder eines seiner Teile, nicht aber die konkreten Implementierungsdetails.

Ein Beispiel: Die Details einer Festplatte, etwa ihre Unterteilung in Sektoren und Spuren oder ob es sich um eine SSD handelt, werden vom Betriebssystem (engl. *Operating System*, OS) abstrahiert. Ein Softwareentwickler kann Dateien bearbeiten, ohne die genaue Konstruktion der Festplatte zu kennen.

Die Abstraktionsebenen innerhalb eines Computersystems sind hierarchisch organisiert. Die unteren Ebenen beziehen sich auf die Hardware, während die oberen Ebenen in der Software angesiedelt sind.

:::{figure} Bilder/computersystem_schnittstellen.drawio.pdf
:width: 80%
:label: fig:ch1:arch

Computersystem-Architekturen. Implementierungsschichten kommunizieren vertikal über die gezeigten Schnittstellen. Diese Sichtweise der Architektur orientiert sich an einer Darstellung von Glenford Myers.

(1) System-ISA (inkl. Benutzer-ISA)

(2) Benutzer-ISA

(3) Systemaufrufe

(4) API

(5) Speicherarchitektur

(6) E/A Architektur (E: Eingabe, A: Ausgabe)

(7) Speicherzugriffssignale vom Prozessor

(8) Signale zum DRAM

(9) Signale vom Controller zum Gerät

(10) Signale vom Speichercontroller zum Gerät

:::

Abbildung {ref}`fig:ch1:arch` veranschaulicht diese hierarchische Struktur und die entscheidenden Schnittstellen in einem typischen Computersystem {cite}`myers1982advances` (S.4). In der Software existieren Schnittstellen zwischen Anwendungsprogrammen und Standardbibliotheken oder dem Betriebssystem. Die Hardwareschnittstellen beinhalten zum Beispiel E/A-Signale oder Speicherzugriffe.

In der Hardware werden verschiedene Architekturen unterschieden, wie die E/A-Architektur, die die Signale für E/A-Geräte-Controller (Schnittstelle 6) beschreibt, die Hardware-Speicherarchitektur für Adressübersetzungen (Schnittstelle 5), eine Schnittstelle für Speicherzugriffssignale vom Prozessor (Schnittstelle 8) und eine weitere für Signale, die die DRAM-Chips im Speicher erreichen (Schnittstelle 10). Das Betriebssystem kommuniziert über eine Reihe von Schnittstellen mit den E/A-Geräten: 1, 6, 7, 9 und 10. Besonders interessieren uns die Schnittstellen und Architekturen, die an der Grenze zwischen Hardware und Software liegen.

> **ISA**

Die *Instruction Set Architecture* (ISA) bildet die Schnittstelle zwischen Hardware und Software und umfasst die Schnittstellen System-ISA und Benutzer-ISA (1 und 2 in Abbildung {ref}`fig:ch1:arch`). Die ISA definiert die grundlegende Hardware-Architektur eines Computers und beinhaltet:
- Den Befehlssatz (z.B. ARM, x86-64, RISC-V)
- Die Bitbreite
- Die Register
- Die Fehlerbehandlung (Traps)
- Die Speicheradressierung

> **System-ISA und Benutzer-ISA**

Die System-ISA umfasst die Aspekte der ISA, die für Supervisor-Software sichtbar sind, wie z.B. das Betriebssystem, das für die Verwaltung von Hardware-Ressourcen zuständig ist.
Die System-ISA beinhaltet die Benutzer-ISA und erweitert sie.

Die Benutzer-ISA umfasst die Aspekte der ISA, die für ein Anwendungsprogramm sichtbar sind.

Die Begriffe System-ISA und Benutzer-ISA werden heutzutage durch sogenannte Privilegienstufen dargestellt. Im folgen wollen wir erläutern, wie dies bei gängigen Prozessoren umgesetzt ist.
Intel-80286-kompatible Prozessoren unterscheiden vier Privilegierungsstufen: Ring $0$, $1$, $2$ und $3$. Dabei stellt Ring $0$, genannt *supervisor mode*, die höchste Privilegierungsstufe dar, die bis zur Stufe $3$ (Ring $3$) immer weiter eingeschränkt wird. Beispiele für Maschinenbefehle, die im Ring $0$, jedoch nicht im Ring $3$ ausgeführt werden dürfen, sind z. B. `cli` und `sti`. Mit diesen Anweisungen wird die Behandlung von (maskierbaren) Hardwareinterrupts ab- bzw. eingeschaltet. Ursprünglich waren die Ringe für den Kernel (Ring $0$), Treiber (Ring $1$), Systemdienste (Ring $2$) und Anwendungsprogramme (Ring $3$) vorgesehen, jedoch werden heute die Ringe 1 und 2 kaum verwendet, wobei Ring 1 gelegentlich in der Virtualisierung Gebrauch findet. {cite}`IntelRing`

:::{figure} Bilder/privilegienstufen.drawio.pdf
:width: 50%
:label: fig:ch1:level

Die Privilegierungsstufen von Intel-80286-kompatiblen Prozessoren
:::

Auf den ARM-Architekturen werden die Privilegienstufen als *Exception Levels* , d. h. Ausnahmestufen, bezeichnet, da der Übergang zwischen Privilegienstufen nur mittels Auftreten einer Ausnahme oder Rückkehr von einer Ausnahmebehandlung möglich ist. Auf AArch64 (Armv8 und später) gibt es vier Exception Levels, die mit EL0 bis EL3 bezeichnet werden. Dabei ist EL0 das unprivilegierte Exception Level und die anderen Exception Levels sind privilegiert, gehören also zur System-ISA, während EL0 die Benutzer-ISA widerspiegelt. {cite}`7551402`

Der *Privilege Mode* von RISC-V hat drei Stufen, genannt U-Mode, S-Mode und M-Mode. Dabei müssen nicht alle Modi implementiert sein. Es gibt auch eine Virtualisierung-Erweiterung, die weitere Modi erlaubt.

Der U-Mode (User/Application) ist für Anwendungsprogramme gedacht. Der U-Mode hat keinen Zugriff auf Kontroll- und Statusregister (CSRs), die Hardwarefunktionen konfigurieren, und unterliegt (falls implementiert) der virtuellen Speicherverwaltung, sodass der Zugriff auf Speicherbereiche eingeschränkt ist. Es ist nicht möglich, Interrupts im U-Mode zu behandeln.

Der S-Mode (Supervisor) ist für Betriebssysteme gedacht. Der S-Mode kann jeden Speicher aller Programme lesen und schreiben, einen Großteil des Systems konfigurieren, sofern der M-Mode dies zulässt, und Traps (Interrupts und Ausnahmen) behandeln. Der S-Mode hat keinen Zugriff auf PMP (Physical Memory Protection), was es dem M-Mode erlaubt, bestimmte Speicherbereiche auch vor dem Betriebssystem abzusichern. Dieser entspricht in unserer Betrachtung der System-ISA.

Der M-Mode (Machine) ist für Firmware gedacht, beziehungsweise  für die Software in sehr einfachen Embedded-Systemen oder Mikrocontrollern, die effektiv keine Privilegienmodi besitzen. Der M-Mode hat als einziger Modus uneingeschränkt Zugriff auf alle Speicherbereiche und CSRs. Eine CPU wird im M-Mode gestartet, und die Firmware übergibt im Laufe des Bootprozesses die Kontrolle an ein Betriebssystem im S-Mode. {cite}`waterman2015risc`

[4]

> **ABI**

Das *Application Binary Interface* (ABI) bezieht sich auf zwei wichtige Schnittstellen eines Computersystems: Benutzer-ISA und Systemaufrufe (2 und 3 in Abbildung {ref}`fig:ch1:arch`). Das ABI ermöglicht es Benutzer-Programmen, auf die Hardware-Ressourcen und Dienste eines Systems zuzugreifen. Es besteht aus zwei Hauptkomponenten:

1. Die erste Komponente umfasst das gesamte Set an Nutzeranweisungen, welche durch die Benutzer-ISA definiert sind. Diese Anweisungen sind es, die ein Anwendungsprogramm, welches in der Regel in der Stufe mit den niedrigsten Privilegien läuft,  direkt nutzen kann. Wichtig ist dabei, dass Systemanweisungen nicht Teil der ABI sind, sondern Teil der System-ISA. Sie operieren auf tieferer Ebene im System und benötigen deshalb mehr Privilegien.
2. Die zweite Komponente ist die Systemaufruf-Schnittstelle. Hier interagieren Anwendungsprogramme *indirekt* mit den Hardware-Ressourcen, indem sie  Betriebssystemdienste aufrufen. Diese Systemaufrufe erlauben es dem Betriebssystem, im Auftrag des Programms, bestimmte Operationen auszuführen, vorausgesetzt, dass das Programm die entsprechenden Berechtigungen hat.

Die Systemaufruf-Schnittstelle funktioniert ähnlich wie ein Verfahrens- oder Unterprogrammaufruf in der Programmierung. Sie überträgt die Kontrolle an das Betriebssystem, allerdings mit dem Unterschied, dass die Zieladresse des Aufrufs auf eine spezifische Adresse im Betriebssystem beschränkt ist. Die Argumente für einen Systemaufruf werden üblicherweise über die Register des Prozessors oder über einen Stapelspeicher (Stack) übergeben. Diese Übergabe erfolgt nach bestimmten Konventionen, die ein Teil der Systemaufruf-Schnittstelle sind.

Ein wichtiger Aspekt des ABIs ist, dass ein Programm, welches für ein spezifisches ABI kompiliert wurde, nur auf einem System ausgeführt werden kann, das dieselbe *Instruction Set Architecture* (ISA) und dasselbe Betriebssystem verwendet. Das bedeutet, dass das ABI eine Art Brücke zwischen der Anwendungssoftware und der zugrundeliegenden Hardware darstellt, wobei es spezifisch für die Kombination aus Hardware und Betriebssystem ist.

> **API**

Eine eng verwandte Schnittstelle ist das *Application Programming Interface* (API), Schnittstelle 4 in Abbildung {ref}`fig:ch1:arch`. Ein API wird üblicherweise in Bezug auf eine Hochsprache (engl. *High Level Language* HLL) definiert und beinhaltet oft eine oder mehrere Standardbibliotheken. Diese Bibliotheken ermöglichen es einer Anwendung, verschiedene Dienste des Systems zu nutzen, einschließlich jener, die vom Betriebssystem bereitgestellt werden. Ein auf *Quellcode-Ebene* definiertes API erleichtert die Portierung von Anwendungen, die für dieses API entwickelt wurden, auf andere Systeme, welche dasselbe API unterstützen, indem sie einfach neu kompiliert werden.

Das API dient der Abstraktion von Implementierungsdetails der Dienste, besonders jener, die auf privilegierter Hardware-Ebene arbeiten. Ein gutes Beispiel dafür ist `libc`, eine verbreitete Bibliothek, die die Programmiersprache C im UNIX-System unterstützt. Das API von `libc` bietet ein Speichermodell, das aus Text (für den Code) und einem Heap sowie einem Stapelspeicher (für Daten) besteht. Routinen, die zum API gehören, beinhalten in der Regel einen oder mehrere Aufrufe auf der ABI-Ebene des Betriebssystems und fassen diese zusammen. Manche Routinen in einer API-Bibliothek fungieren als einfache Wrapper – sie übersetzen den Code von der HLL-Aufrufkonvention in die binäre Konvention, die vom Betriebssystem erwartet wird. Andere API-Routinen können komplexer sein und mehrere Betriebssystemaufrufe beinhalten. Insgesamt bieten sie jedoch eine vereinfachte Schnittstelle an.

## Vorteile und Grenzen von Schnittstellen
Wohl definierte Schnittstellen ermöglichen eine klare Trennung der Designaufgaben zwischen Hardware und Software. Dadurch können Teams unabhängig voneinander arbeiten. Zum Beispiel entwickeln Teams bei Unternehmen wie Intel und AMD Prozessoren, die den x86-Befehlssatz verwenden. Gleichzeitig schreiben andere Teams Software, die speziell für diesen Befehlssatz konzipiert ist.

Allerdings können solche Schnittstellen auch Einschränkungen mit sich bringen. Wenn Systemkomponenten für eine spezifische Schnittstelle entworfen werden, sind sie oft nicht kompatibel mit Komponenten, die für andere Schnittstellen entwickelt wurden. Das bedeutet, dass Anwendungsprogramme an bestimmte Befehlssätze und Betriebssysteme gebunden sind. Manche Betriebssysteme sind beispielsweise speziell für bestimmte Systemarchitekturen entwickelt worden und verwalten Hardware-Ressourcen direkt. Dies führt jedoch dazu, dass sie nicht ohne weiteres auf anderen Systemen eingesetzt werden können.

Ein zusätzliches Problem stellt die Annahme dar, dass die Hardware-Ressourcen eines Systems immer nur von einem einzelnen Betriebssystem verwaltet werden. Diese Einschränkung kann die Flexibilität erheblich reduzieren, insbesondere wenn es um die gemeinsame Nutzung von Ressourcen in komplexen Systemen geht.

## Virtualisierung

Virtualisierung bietet eine Lösung, um die zuvor erwähnten Einschränkungen zu mildern und die Flexibilität zu steigern. Wenn ein System oder ein Subsystem, wie beispielsweise ein Prozessor, Speicher oder ein E/A-Gerät, virtualisiert wird, werden seine Schnittstellen und alle über die Schnittstellen zugänglichen Ressourcen auf ein reales System abgebildet.

> **Isomorphismus**

Dadurch wird das reale System so transformiert, dass es wie ein anderes, virtuelles System oder sogar wie eine Menge  von mehreren virtuellen Systemen erscheint.

*Formal betrachtet, bezeichnet Virtualisierung die Erstellung eines Isomorphismus, der ein virtuelles Gastsystem auf einen realen Host abbildet.*

Dieser Isomorphismus, der in Abbildung {ref}`fig:ch1:iso` dargestellt ist, bildet den Zustand des Gastes auf den Zustand des Hosts ab (Funktion $V$). Für eine Sequenz von Operationen $e$, die den Zustand im Gastsystem ändert (von $S_i$ zu $S_j$), gibt es eine entsprechende Sequenz von Operationen $e'$ im Hostsystem, die eine äquivalente Zustandsänderung bewirkt (von $S_i'$ zu $S_j'$).

:::{figure} Bilder/isomorphie_gast_host.drawio.pdf
:width: 70%
:label: fig:ch1:iso

In formaler Hinsicht ist Virtualisierung der Aufbau einer Isomorphie zwischen einem Gastsystem und einem Host.
:::

### Einordnung Virtueller Maschinen

> **Was bedeutet der Begriff *Maschine*, wenn wir eine Virtuelle Maschine betrachten?**

Um zu verstehen, was eine virtuelle Maschine ist und welche Arten es gibt, müssen wir zunächst definieren, was unter dem Begriff *Maschine* zu verstehen ist.

:::{figure} Bilder/vm_perspektive_programm.drawio.pdf
:width: 50%
:label: fig:ch1:procview

Betrachtung der Maschine aus der Perspektive eines Programms
:::

Dies ist jedoch eine Frage der Perspektive: Aus der Perspektive eines *Prozesses*, der ein Benutzerprogramm ausführt, besteht die Maschine aus einem logischen Speicheradressraum, der dem Prozess zugewiesen wurde, zusammen mit benutzerspezifischen Registern und Anweisungen, welche die Ausführung von zum Prozess gehörendem Code ermöglichen. Der E/A-Teil der Maschine ist nur über das Betriebssystem sichtbar, indem Systemaufrufe getätigt werden.  Ein Benutzerprozess kann also in der Regel mit dem E/A-System nur mit Hilfe von Betriebssystemaufrufen interagieren. Prozesse sind normalerweise von kurzer Dauer (obwohl nicht immer). Sie werden erstellt, laufen für eine bestimmte Zeit, erzeugen möglicherweise andere Prozesse und beenden sich schließlich.

Zusammenfassend besteht die Maschine aus Sicht eines Prozesses aus dem Betriebssystem und der zugrunde liegenden Benutzer-Hardware. Mit anderen Worten: Die *ABI* stellt die Schnittstelle zwischen dem Prozess und der Maschine bereit. Dies ist auch in Abbildung {ref}`fig:ch1:procview` noch einmal dargestellt.

Aus der Perspektive des Betriebssystems bildet *ein gesamtes System* die Maschine. Ein System ist also eine vollständige Ausführungsumgebung, die gleichzeitig eine Vielzahl von Prozessen unterstützen kann, die potenziell verschiedenen Benutzern gehören. Alle Prozesse teilen sich ein Dateisystem und andere E/A-Ressourcen. Die Systemumgebung besteht im Laufe der Zeit fort (mit gelegentlichen Neustarts), während Prozesse kommen und gehen. Das System weist physikalischen Speicher und E/A-Ressourcen den Prozessen zu und ermöglicht den Prozessen, über ein Betriebssystem, das Teil des Systems ist, mit den Ressourcen zu interagieren. Daher wird die Maschine aus Sicht eines Systems allein durch die zugrunde liegende Hardware implementiert, und die *ISA* stellt die Schnittstelle zwischen dem System und der Maschine bereit. Dies ist in Abbildung {ref}`fig:ch1:sysview` dargestellt.

:::{figure} Bilder/vm_perspektive_betriebssystem.drawio.pdf
:width: 50%
:label: fig:ch1:sysview

Betrachtung der Maschine aus der Perspektive des Betriebssystems
:::

### Eine Taxonomie für virtuelle Maschinen
Eine virtuelle Maschine (engl. *virtual machine, VM*)  führt Software auf dieselbe Weise aus wie die Maschine, für die die Software entwickelt wurde.
Je nachdem, ob ein einzelner Prozess oder ein ganzes System virtualisiert wird, unterscheidet man zwischen *Prozessvirtualisierung* und *Systemvirtualisierung*. Da für einen einzelnen Prozess die *ABI* die Maschine darstellt, folgt daraus, dass auch eine *Prozessbasierte virtuelle Maschine* (PVM) auf dieser Ebene ansetzt. Das bedeutet, dass eine PVM auf dieser Ebene abstrahiert.
Eine *Systembasierte virtuelle Maschine* (SVM) setzt auf der Ebene der *ISA* an.

:::{figure} Bilder/prozessbasierte_vm.drawio.pdf
:width: 80%
:label: fig:ch1:procvm

Eine Prozessbasierte virtuelle Maschine (PVM)
:::

:::{figure} Bilder/systembasierte_vm.drawio.pdf
:label: fig:ch1:sysvm

Eine Systembasierte virtuelle Maschine (SVM)
:::

[4]
Dies ist in den Abbildungen {ref}`fig:ch1:procvm` und {ref}`fig:ch1:sysvm` dargestellt. Wie hier zu erkennen ist, setzt die Virtualisierung für PVMs auf der ABI-Ebene auf, während sie für SVMs auf der ISA-Ebene ansetzt. SVMs virtualisieren also nicht nur einzelne Prozesse, sondern das gesamte Betriebssystem. PVMs hingegen benötigen auch eine Schicht, die Systemaufrufe abfängt und verarbeitet.

In beiden Fällen ist zumindest ein Teil der ISA in dieser Schnittstelle enthalten. Für die Virtualisierung macht es einen großen Unterschied, ob die ISA zwischen Gast und Host identisch ist oder nicht. Der Host ist dabei das tatsächliche System, auf welchem der Prozess oder das System läuft, während der Gast das virtuelle System beschreibt, für den die Software entwickelt wurde.
Bei PVMs und auch bei SVMs wird zwischen Virtualisierung mit identischer und mit unterschiedlicher ISA unterschieden.

Neben der Benutzer-ISA ist auch die Schnittstelle zwischen Anwendungsprogramm und Betriebssystem für PVMs von Bedeutung, welche durch  Systemaufrufe abgebildet wird. Und auch hier macht es einen großen Unterschied, ob man ein Programm virtualisieren möchte, welches für das gleiche oder ein anderes Betriebssystem entwickelt wurde. Wie Sie vielleicht aus eigener Erfahrung wissen, ist es nicht ohne weiteres möglich, ein für Windows entwickeltes Programm unter Linux oder MacOS laufen zu lassen, auch wenn die ISA gleich ist. Daher kann man bei den PVMs noch zwischen Virtualisierungen mit gleichem und unterschiedlichen Betriebssystem unterscheiden. Für SVMs ist diese Unterscheidung in der Regel nicht notwendig. Hier werden die Aufgaben in der Regel durch die Virtualisierungs-Software abgefangen.

:::{figure} Bilder/taxonomie_virtueller_maschinen.drawio.pdf
:label: fig:ch1:taxo

Taxonomie Virtueller Maschinen
:::

Bei SVMs setzt die Virtualisierung auf der *ISA* auf, daher muss hier nicht unterschieden werden, ob es sich um gleiche oder unterschiedliche Betriebssysteme handelt. Hier gibt es jedoch die Sonderklasse der Para-VMs, die Änderungen im Gastbetriebssystem erfordern. Auf diese werden wir später im Kurs noch eingehen. In Abbildung {ref}`fig:ch1:taxo` ist die Taxonomie virtueller Maschinen zusammengefasst.

## Beispiele für virtuelle Maschinen
Wir werden im Kurs auf die unterschiedlichen VM-Typen genauer eingehen. Dieses Kapitel schließt jedoch mit einigen Beispielen für VMs ab, damit Sie zum einen Überblick über weitere Themen des Kurses haben und zum anderen einen Bezug herstellen können zu den in diesem Kurs teilweise sehr theoretisch behandelten Themen und den ihnen aus der Praxis bekannten VMs. Wir werden die VMs zudem in der oben beschriebenen Taxonomie einordnen.

### Prozessbasierte virtuelle Maschinen mit gleicher ISA und ABI

> **Mehrprogrammbetrieb**

Die erste und am weitesten verbreitete Form der virtuellen Maschine ist so alltäglich geworden, dass wir oft vergessen, dass es sich überhaupt um eine handelt. Diese besteht aus der Kombination der Betriebssystem-Schnittstelle und der Benutzer-ISA und bildet die Basis für die Ausführung von Benutzerprozessen. Die meisten Betriebssysteme sind in der Lage, mehrere Benutzerprozesse gleichzeitig zu unterstützen. Jeder dieser Prozesse hat dabei die Illusion, über eine vollständige Maschine zu verfügen.

Sie erinnern sich vielleicht an Ihre Kurse über Betriebssysteme und Computersysteme, in denen die virtuelle Speicherverwaltung behandelt wurde. Jeder Prozess verfügt über seinen eigenen Adressraum und Zugriff auf ein eigenes Dateisystem. Das Betriebssystem teilt die Hardware-Ressourcen zwischen den Prozessen auf und verwaltet sie, um diese parallele Ausführung zu ermöglichen. Ein einzelner Prozess merkt, abgesehen von möglichen Leistungseinbußen, nicht, dass das System auch von anderen Prozessen genutzt wird. Das Betriebssystem stellt also effektiv eine PVM für jede gleichzeitig laufende Anwendung bereit. Dabei handelt es sich um eine virtuelle Maschine mit *gleicher ISA und gleichem ABI*, auch bekannt unter dem Begriff Mehrprogrammbetrieb (*engl. multiprogramming*).

> **Container**

Eine besondere Klasse des Mehrprogrammbetriebs sind Container. Aus der Sicht des Betriebssystems sind Container nur ein Prozess oder ein eigener Prozessbaum. Auch Container benötigen das gleiche Betriebssystem und die gleiche ISA, für die sie ursprünglich entworfen wurden. Der Unterschied zu anderen Prozessen besteht jedoch in einer deutlich stärkeren Isolation. Auf diese wird im Kapitel über Container noch näher eingegangen.

### Prozessbasierte virtuelle Maschinen mit unterschiedlichem Betriebssystem
Wesentlich komplizierter wird es, wenn ein Programm ausgeführt werden soll, das ursprünglich für ein anderes Betriebssystem entwickelt wurde. Vielleicht kennen Sie das Problem, dass ein Programm, das Sie verwenden möchten, nicht für Ihr Betriebssystem verfügbar ist. Auch hier gibt es Laufzeitumgebungen, die dies ermöglichen.

> **Wine**
Ein Beispiel unter Linux ist Wine (*Wine is not an Emulator*), welches es ermöglicht, Windows-Programme unter Linux auszuführen.  Wine übersetzt die Windows-Systemaufrufe in Echtzeit in die entsprechenden POSIX-Aufrufe, wodurch eine sehr leichtgewichtige Kompatibilitätsschicht entsteht. Dabei ist Wine kein Emulator, sondern stellt lediglich eine Implementation der Funktionen der Windows-API auf GNU/Linux und anderen Unix-ähnlichen Betriebssystemen zur Verfügung. Die Systemaufrufe werden an Linux beziehungsweise den Unix-Kernel weitergereicht.
So ist es möglich, dass die über Wine ausgeführten Programme ähnlich schnell wie unter dem Originalbetriebssystem laufen können.

> **WSL1**

Ein ähnlicher Ansatz wurde für das Windows Subsystem für Linux Version 1 (WSL1) gewählt. WSL1 ist eine Kompatibilitätsschicht, die es ermöglicht, native Linux-Binärdateien unter Windows 10 auszuführen, ohne eine virtuelle Maschine zu benötigen. WSL1 basiert auf einer leichtgewichtigen Übersetzungsschicht, die Linux-Systemaufrufe von Linux-Anwendungen abfängt und an die entsprechenden Windows-Systemaufrufe umleitet.

Die Übersetzungsschicht stellt auch eine Linux-kompatible Dateisystemschnittstelle zur Verfügung, indem sie Linux-Dateisystemaufrufe in Windows-Dateisystemaufrufe umwandelt. Wenn eine Linux-Anwendung, die unter WSL1 läuft, auf eine Datei zugreift, fängt die Übersetzungsschicht die Anfrage ab und übersetzt sie in den entsprechenden Windows-Dateisystemaufruf.

Für Version 2, also WSL2, wurde ein anderer Ansatz gewählt, da hier ein kompletter Linux-Kernel zur Verfügung steht und somit ein komplettes Betriebssystem virtualisiert wird.

### Prozessbasierte virtuelle Maschinen mit unterschiedlicher ISA

> **QEMU**
Ein Beispiel für PVMs mit unterschiedlicher ISA ist QEMU. QEMU kann verschiedene CPUs (einschließlich x86, ARM, PowerPC und MIPS) auf einem Hostsystem mit einer anderen CPU-Architektur emulieren. Software, die zum Beispiel für ein ARM-basiertes System kompiliert wurde, kann so auf einem x86-basierten System ausgeführt werden. Dazu wird die ARM-CPU emuliert und ihre Anweisungen in x86-Anweisungen übersetzt, die das Hostsystem verstehen und ausführen kann. Dies ermöglicht es Entwicklern, Software auf verschiedenen Architekturen zu testen und zu debuggen, ohne auf physische Hardware zugreifen zu müssen, was oft teuer und zeitaufwendig wäre.

Ein anderes, auch im Betrieb verwendetes Beispiel hierfür ist die Emulation von x86 Applikationen für Windows auf ARM, die es ermöglicht, für Windows entwickelte x86-Programme auch auf ARM-Systemen auszuführen.

### Virtuelle Maschinen für höhere Programmiersprachen
Eine besondere Klasse der PVMs mit unterschiedlicher ISA sind die HLL-VMs (engl. *High Level Language VM*). Für die zuvor beschriebenen PVMs ist die plattformübergreifende Portierbarkeit ein sehr wichtiges Ziel. Der Ansatz, einen bestimmten Befehlssatz in einen anderen zu übersetzen, ermöglicht jedoch nur auf Einzelfallbasis eine plattformübergreifende Kompatibilität und erfordert häufig einen großen Programmieraufwand.

Um eine vollständige plattformübergreifende Portierbarkeit zu erreichen, ist es eine Idee auch den Befehlssatz in das Software-Framework zu integrieren. Dies kann erreicht werden, indem man eine PVM gleichzeitig mit der Anwendungsentwicklungsumgebung definiert. Die VM-Umgebung entspricht dann keiner realen, in physikalischer Hardware existierenden Plattform, sondern ist für eine einfache Portierbarkeit entworfen und entspricht den Merkmalen einer Hochsprache, die für die Anwendungsprogrammentwicklung verwendet wird.

In einem konventionellen System besteht der Compiler aus einem Frontend, das lexikalische, syntaktische und semantische Analysen durchführt, um einen einfachen Zwischencode zu erzeugen. Dieser Zwischencode enthält keine spezifischen Registerzuweisungen. Ein Codegenerator erzeugt dann aus dem Zwischencode eine Binärdatei, die Maschinencode für eine *spezifische* ISA und ein Betriebssystem enthält. Diese Binärdatei wird verteilt und auf Plattformen ausgeführt, die die gegebene ISA/Betriebssystem-Kombination unterstützen.

Bei Hoschsprachen-VMs wird dieses Modell geändert. Die Schritte ähneln denen des konventionellen Systems, aber die Programmdistribution erfolgt auf einer höheren Ebene. Ein konventionelles Compiler-Frontend erzeugt abstrakten Maschinencode, der einer Zwischenform sehr ähnlich ist. Bei vielen HLL-VMs handelt es sich dabei um eine eher generische, stapelbasierte (engl. *stack-based*) ISA.

:::{figure} Bilder/unterschied_konventionell_und_hllvm.drawio.pdf
:width: 50%
:label: fig:ch1:hllvm

Unterschied zwischen einem konventionellen und einem Hochsprachen-System
:::

Dieser portierbare virtuelle ISA-Code wird für die Ausführung auf verschiedenen Plattformen verteilt. Für jede Plattform wird eine VM implementiert, die in der Lage ist, diese virtuellen ISA auszuführen. Dieser Unterschied ist in Abbildung {ref}`fig:ch1:hllvm` dargestellt. In ihrer einfachsten Form enthält die VM einen Interpreter, der jeden Befehl dekodiert und die erforderlichen Zustandstransformationen durchführt.   I/O-Funktionen werden über einen Satz von standardisierten Bibliotheksaufrufen durchgeführt, die
als Teil der VM definiert sind. In anspruchsvolleren VMs kann der abstrakte Maschinencode in Host-Maschinencode kompiliert werden, um direkt auf der Host-Plattform ausgeführt zu werden.

Ein Vorteil einer Hochsprachen-VM ist, dass Software leicht portierbar ist, sobald die VM auf einer Zielplattform implementiert ist.  Während die Implementierung der VM einen gewissen Aufwand erfordert, ist dies oft eine viel einfachere Aufgabe als die Entwicklung eines Compilers für jede Plattform und die erneute Kompilierung jeder Anwendung, wenn sie portiert wird. Es ist auch einfacher als die Entwicklung einer konventionellen emulierenden PVM für eine typische reale ISA.

> **JVM, CLI, CPython VM**
Die Java Virtual Machine (JVM) von Sun Microsystems und die Microsoft Common Language Infrastructure (CLI), die das Fundament des .NET-Frameworks bildet, sind Beispiele für weit verbreitete HLL-VMs. Ein weiteres Beispiel ist die CPython Virtual Machine.

### Systembasierte virtuelle Maschinen

Systembasierte virtuelle Maschinen (SVMs) wurden erstmals in den 1960er und frühen 1970er Jahren entwickelt und legten den Grundstein für das Konzept der virtuellen Maschine. Durch SVMs kann eine einzige Host-Hardwareplattform gleichzeitig mehrere Gast-Betriebssystemumgebungen unterstützen.

Zur Zeit ihrer Entwicklung waren Großrechner extrem groß und kostspielig, und Computer wurden fast immer von einer großen Anzahl von Nutzenden gemeinsam genutzt. Verschiedene Nutzergruppen wollten gelegentlich unterschiedliche Betriebssysteme auf der gemeinsam genutzten Hardware ausführen, und SVMs ermöglichten dies.

Die einst großen und kostspieligen Großrechner sind heutzutage Server, Serverfarmen oder Cloud-Computing-Zentren. Auch diese Server können und werden von einer Reihe von Nutzenden oder Nutzergruppen gemeinsam genutzt. SVMs bieten eine sichere Möglichkeit, große Systeme zu partitionieren, die gleichzeitig auf derselben (Host-) Hardwareplattform ausgeführt werden. Tatsächlich ist es heute sogar möglich, eine virtuelle Maschine zwischen verschiedenen Servern zu migrieren.

Software, die auf einem Gastsystem läuft, ist von Software isoliert, die auf anderen Gastsystemen ausgeführt wird. Darüber hinaus wird die Software, die auf anderen Gastsystemen läuft, nicht beeinträchtigt, wenn die Sicherheit eines Gastsystems kompromittiert wird oder wenn das Gast-Betriebssystem ausfällt. Die Möglichkeit, verschiedene Betriebssysteme wie Windows und Linux gleichzeitig auf einem physischen System zu unterstützen, ist ein weiterer Grund für ihre Attraktivität.

Das Hauptmerkmal von SVMs ist die Plattformreplikation, die vom Virtual Machine Monitor (VMM) bereitgestellt wird. Das zentrale Problem besteht darin, einen einzelnen Satz von Hardware-Ressourcen auf mehrere Gast-Betriebssystemumgebungen zu verteilen. Der VMM – oder auch Hypervisor genannt – verwaltet alle Hardware-Ressourcen für die virtuelle Maschine. Ein Gast-Betriebssystem und die für dieses Betriebssystem kompilierten Anwendungsprogramme werden dann unter der (verborgenen) Kontrolle des VMM verwaltet.

Im Wesentlichen lassen sich zwei Arten von VMMs (oder Hypervisoren) unterscheiden:

> **VMware ESXI, Hyper-V, Xen**

1. Typ-1-Hypervisor (auch bekannt als "Bare-Metal" Hypervisor oder VMM): Dieser Hypervisor läuft direkt auf der physischen Hardware des Host-Systems und verwaltet die virtuellen Maschinen direkt. Beispiele hierfür sind VMware ESXi, Microsoft Hyper-V (wenn dieser direkt auf der Hardware läuft) und Xen.
2. Typ-2-Hypervisor (auch bekannt als "Hosted" Hypervisor oder Hosted VMM): Dieser Hypervisor läuft auf einem konventionellen Betriebssystem (dem Host-OS) als eine Anwendung. Virtuelle Maschinen werden vom Typ-2-Hypervisor verwaltet, der sich wiederum auf die Dienste des Host-Betriebssystems verlässt, um auf die physische Hardware zuzugreifen. Beispiele hierfür sind VMware Workstation, Oracle VirtualBox und Parallels Desktop.

> **VMware Workstation, Oracle VirtualBox und Parallels Desktop**

Der Hauptunterschied zwischen den beiden Typen von Hypervisoren/VMMs liegt in ihrer Positionierung innerhalb der Systemarchitektur und in der Art und Weise, wie sie Zugriff auf die physische Hardware erhalten. Ein Typ-1-Hypervisor hat direkten Zugriff auf die physische Hardware (oder auch die System-ISA), während ein Typ-2-Hypervisor diesen Zugriff über das Host-Betriebssystem erhält. Wir werden auf diese Themen noch genauer im folgenden Abschnitt über SVMs eingehen.

> **KVM**

Ein Sonderfall, der sich nicht sauber in dieses Schema einordnen lässt, ist KVM (Kernel-based Virtual Machine). Bei KVM wird der Linux-Kernel selbst um Hypervisor-Funktionalität erweitert und dadurch zum Hypervisor. Da dieser Kernel direkt auf der Hardware läuft und direkten Zugriff auf die System-ISA hat, handelt es sich der Definition nach eigentlich um einen Typ-1-Hypervisor. Da man aber weiterhin ein gewöhnliches Linux-System mit allen üblichen Anwendungen und Diensten vor sich hat, in dem die Virtualisierung gewissermaßen nur als Kernel-Erweiterung "nebenbei" mitläuft, entsteht in der Nutzung eher das Gefühl eines Typ-2-Hypervisors. KVM wird in der Literatur daher uneinheitlich eingeordnet; sauber beschrieben ist es ein Typ-1-Hypervisor, der sich den Host-Kernel mit einem allgemeinen Betriebssystem teilt.

### Whole-System VMs mit Emulation

In den zuvor beschriebenen konventionellen SVMs nutzen sowohl die Systemsoftware (Gast und Host) als auch die Anwendungssoftware dieselbe ISA wie die zugrundeliegende Hardware. In einigen wichtigen Situationen verfügen jedoch das Host- und das Gastsystem nicht über eine gemeinsame ISA.

In diesen Fällen sind SVMs erforderlich, die ein komplettes Software-System – sowohl Betriebssystem als auch Anwendungen – auf einem Host-System unterstützen, das eine andere ISA und ein anderes Betriebssystem ausführt. Diese werden als Ganzsystem-VMs (engl. *Whole System VMs*) bezeichnet, da sie im Wesentlichen die gesamte Software und Hardware virtualisieren.

Aufgrund der unterschiedlichen ISAs benötigen sowohl Anwendungs- als auch Betriebssystemcode eine Form der Emulation, beispielsweise durch binäre Übersetzung. Bei Ganzsystem-VMs besteht die Implementierungsmethode darin, den Virtual Machine Monitor  oder Hypervisor sowie die Gastsoftware auf einem konventionellen Host-Betriebssystem zu platzieren, das auf der Hardware läuft. Ein herausragendes Beispiel hierfür ist QEMU, der nicht nur die Prozess-Virtualisierung unterstützt, sondern auch die Virtualisierung ganzer Systeme für eine Vielzahl von Architekturen wie x86, ARM, MIPS, RISC-V und viele andere ermöglicht. QEMU kann Betriebssysteme und Programme, die für eine bestimmte Maschinenarchitektur (z.B. eine ARM-basierte Maschine) entwickelt wurden, auf einer anderen Maschinenarchitektur (z.B. einem x86-basierten PC) ausführen. Solche Emulatoren sind besonders in der Entwicklungsphase von Hardware und Software ein wertvolles Werkzeug.

### Co-designed virtuelle Maschinen

Eine besondere Klasse von System-Virtuellen Maschinen mit unterschiedlicher ISA sind die Co-designed VMs.

In allen bisher diskutierten VM-Modellen lag das Ziel auf Funktionalität und Portabilität – entweder um mehrere (möglicherweise unterschiedliche) Betriebssysteme auf derselben Host-Plattform zu unterstützen oder um verschiedene ISAs und Betriebssysteme auf einer Plattform zu unterstützen. In der Praxis werden diese virtuellen Maschinen auf Hardware implementiert, die bereits für eine Standard-ISA entwickelt wurde und für die bereits native (Host-)Anwendungen, Bibliotheken und Betriebssysteme existieren. Überwiegend ist dabei eine verbesserte Leistung (d.h., über die native Plattformleistung hinausgehen) nicht das Ziel – tatsächlich ist oft die Minimierung von Leistungsverlusten das angestrebte Leistungsziel.

Bei Co-designed VMs verfolgt man ein anderes Ziel und geht einen anderen Weg. Diese VMs wurden entwickelt, um durch innovative ISAs und/oder Hardware-Implementierungen verbesserte Leistung, Energieeffizienz oder beides zu ermöglichen. Die ISA des Hosts kann völlig neu sein oder auf einer bestehenden ISA basieren, bei der neue Instruktionen hinzugefügt wurden oder einige Instruktionen entfernt wurden. In einer Co-designed VM gibt es *keine* nativen ISA-Anwendungen. Es ist, als ob die VM-Software tatsächlich Teil der Hardware-Implementierung ist.

In gewisser Weise ähneln Co-designed virtuelle Maschinen einem reinen Hardware-Virtualisierungsansatz, der in vielen leistungsstarken superskalaren Mikroprozessoren verwendet wird. Bei diesen Designs werden in der Architektur (ISA) definierte Register in einer größeren Anzahl von physischen Registern umbenannt, und komplexe Instruktionen werden in einfachere, RISC-ähnliche Instruktionen zerlegt. Hier ist der bekannte x86-Befehlssatz auf Intel-CPUs ein gutes Beispiel: Bei x86 handelt es sich um eine CISC-Architektur mit vielen, teilweise sehr komplexen Befehlen. Auf Prozessorebene werden diese komplexen Befehle in mehrere sogenannte Mikro-Befehle zerlegt, welche dann effizient durch den Prozessor ausgeführt werden können. Dies alles geschieht vollständig in der Hardware. Es gibt, oder besser gesagt gab  jedoch auch Entwürfe für  softwarebasierte Co-designed virtuelle Maschinen.

Das Ziel dieser bestand darin, eine VM-Plattform bereitzustellen, die genau wie eine native Hardware-Plattform funktioniert. Dafür verwendete der Software-Teil einer Co-designed VM einen Speicherbereich, der für keine Anwendung oder Systemsoftware sichtbar war. Dieser versteckte Speicher wurde beim Booten aus dem echten Speicher herausgeschnitten, und die konventionelle Gastsoftware wurde nie über seine Existenz informiert. VMM-Code, der in diesem versteckten Speicher lag, konnte praktisch jederzeit die Kontrolle über die Hardware übernehmen und eine Reihe verschiedener Funktionen ausführen. In seiner allgemeineren Form enthielt die VM-Software einen binären Übersetzer, der Gastanweisungen in native ISA-Anweisungen konvertierte und die übersetzten Anweisungen in einem Bereich des versteckten Speichers zwischenspeichere, wo sie dann von der Hardware ausgeführt werden konnte.

Vielleicht das bekannteste Beispiel für eine Co-designed VM ist der Transmeta Crusoe. Bei diesem Prozessor verwendet die zugrunde liegende Hardware einen nativen VLIW (Very long instruction word)-Befehlssatz, und die Gast-ISA war die Intel IA-32.  In ihrer Implementierung konzentrierten sich die Transmeta-Entwicklerinnen und Entwickler auf die stromsparenden Vorteile der einfacheren VLIW-Hardware.  Die IA-32 ISA wurden dann durch die Virtualisierungssoftware in entsprechende VLIW Code übersetzt. Allerdings haben sich diese Co-designed virtuellen Maschinen nie durchgesetzt, weswegen wir in diesem Kurs nicht genauer auf sie eingehen werden.

## Zusammenfassung

:::{figure} Bilder/virtualisierungsebenen.drawio.pdf
:width: 50%
:label: fig:ch1:virtsum

Beispiel von mehreren Virtualisierungsebenen
:::

Sie haben in diesem Kapitel ein breites Spektrum an virtuellen Maschinen kennengelernt.
Um das breite Spektrum der Anwendungsmöglichkeiten von virtuellen Maschinen zu illustrieren, mit denen sie vielleicht auch in ihrem Berufsalltag  zu tun haben, nehmen wir folgendes Szenario:

Sie planen, ein Python-Programm auszuführen, das über die Python VM betrieben wird. Sie verpacken Ihr Programm, samt all seiner Abhängigkeiten, in einen Docker-Container. Diesen möchten Sie auf einem Windows-System laufen lassen, das WSL-2 nutzt, um den Container zu betreiben. Das genannte Windows-System wird indes auf einer systembasierten virtuellen Maschine betrieben, die Ihnen auf einem Server bereitgestellt wird. Die einzelnen Schichten sind in Abbildung {ref}`fig:ch1:virtsum` dargestellt.

Wir werden in den folgenden Kapiteln auf viele Aspekte der Virtualisierung genauer eingehen.
