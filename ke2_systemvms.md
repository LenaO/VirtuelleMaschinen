# Systembasierte virtuelle Maschinen

Wir starten mit einem Überblick über die wohl bekanntesten Typen von virtuellen Maschinen: *Systembasierte virtuelle Maschinen* (SVMs), welche auf Systemen mit der *gleichen Befehlssatzarchitektur* operieren. Diese legten den Grundstein für das ursprüngliche Konzept virtueller Maschinen und entsprechen dem, was die meisten Menschen unter einer virtuellen Maschine verstehen.

SVMs bieten Anwendern die Illusion, sie hätten ein komplettes System für sich allein. Sie ermöglichen die simultane Unterstützung mehrerer Systemabbilder, wobei jedes über ein *eigenes Betriebssystem* und die dazugehörigen Anwendungsprogramme verfügt. Dabei verwaltet jedes Betriebssystem eine Reihe von virtualisierten Hardware-Ressourcen, einschließlich Prozessoren, Speicherressourcen und Peripheriegeräten, die für die Ein- und Ausgabe des Systems erforderlich sind.

SVMs bieten zahlreiche nützliche Anwendungen – einige davon historisch bedingt, viele heute relevant und voraussichtlich auch in Zukunft von Bedeutung. Im Folgenden werden einige dieser Anwendungen näher beschrieben.

- *Teilen von Ressourcen*: Die Nutzung von Einzelbenutzer-VMs vereinfacht die Implementierung von Multiprogramming und Zeitteilung, ohne dass ein spezielles Multiprogramming-Betriebssystem erforderlich ist. Jeder Nutzer in einer Multiuser-Umgebung erhält so die Illusion, über eine eigene Maschine mit CPU, Speicher und Peripheriegeräten zu verfügen. Historisch setzten viele Nutzer auf Großrechner wie den IBM System/370 VMs ein, um ein einfacheres, effizienteres Betriebssystem wie das Conversational Monitor System (CMS) anstelle umfangreicher Time-Sharing-Systeme zu nutzen. Heute kann ein Cloud-Anbieter auf einem einzigen physischen System mehrere virtuelle Maschinen bereitstellen.
- *Einzelanwendungs-VMs* erweitern dieses Konzept, indem sie jede Anwendung in einer eigenen VM ausführen. Dies steigert die Systemrobustheit, da Probleme einer Anwendung nicht auf andere VMs übergreifen und so das Gesamtsystem destabilisieren können. Besonders bei der Isolation fehlerhafter oder unsicherer Anwendungen bietet dies Vorteile. An vielen Stellen werden hier heute jedoch eher Container verwendet.
- *Konsistente Umgebungen:* VMs bieten eine standardisierte, isolierte Umgebung für die Ausführung von Software. Unabhängig davon, auf welcher Hardware oder in welchem Betriebssystem eine VM läuft, bleibt die innere Umgebung konsistent. Dies bedeutet, dass Software, die innerhalb einer VM entwickelt oder ausgeführt wird, unabhängig vom Host-System die gleichen Ergebnisse liefert.
- *Snapshot- und Klonfunktionen:* VMs ermöglichen es, den Zustand einer gesamten Maschine zu einem bestimmten Zeitpunkt zu speichern (als Snapshot) und bei Bedarf genau zu diesem Zustand zurückzukehren oder ihn zu klonen.
- *Einfache Verteilung und Portabilität:* VMs können zusammen mit ihrer gesamten Konfiguration, den installierten Anwendungen und Daten als einzelne Dateien verpackt und verteilt werden. Entwicklerinnen und Entwickler können ihre VM-Images leicht mit anderen teilen, was sicherstellt, dass alle Beteiligten in genau derselben Umgebung arbeiten. Dies erleichtert die Reproduktion und Validierung von Ergebnissen erheblich.
- *Isolation und Sicherheit:* Da VMs vom Host-System isoliert sind, können sie Experimente oder Softwaretests in einer kontrollierten und sicheren Umgebung durchführen, ohne das Host-System zu beeinträchtigen. Dies ermöglicht es, potenziell instabile oder unsichere Software zu testen, ohne Risiken für die primäre Arbeitsumgebung einzugehen. Diese Isolation hilft auch dabei, die Einflüsse externer Variablen zu minimieren, die die Reproduzierbarkeit beeinträchtigen könnten.
  Dies ist besonders wichtig für Nutzer, die ihre Daten und Aktivitäten vor dem Zugriff durch andere Nutzer auf demselben Server schützen möchten. VMs bieten eine praktische Lösung, um eine vollständig isolierte Arbeitsumgebung zu schaffen.
- *Vereinfachtes Management von Abhängigkeiten:* In einer VM können spezifische Versionen von Betriebssystemen, Bibliotheken und Werkzeugen installiert werden, die für das Ausführen oder Testen einer Anwendung erforderlich sind, ohne Konflikte mit anderen Anwendungen oder Abhängigkeiten zu riskieren. Dies gewährleistet, dass alle notwendigen Abhängigkeiten genau kontrolliert und reproduziert werden können.
- *Gemischte Betriebssystemumgebungen:* Auf einer einzigen Hardwareplattform sind mit VMs unterschiedliche Betriebssysteme problemlos möglich. Nutzer können so für verschiedene Aufgaben unterschiedliche Betriebssysteme nutzen, ohne die Hardware wechseln zu müssen. Dies erhöht die Flexibilität und Effizienz bei der Arbeit mit diversen Anwendungen und Entwicklungsprojekten.
- *Instrumentalisierung:*
  Die Nutzung von VMs ermöglicht eine fortschrittliche Betriebssystem-Instrumentierung und -Überwachung. VMs erlauben dem Virtual Machine Monitor  eine selektive Überwachung und Protokollierung von Hardware-Ressourcenzugriffen, einschließlich detaillierter Informationen über Ereignisse wie Seitenfehler. Diese Funktionalität unterstützt Betriebssystemforscher effektiv, indem es ermöglicht wird, Experimente isoliert vom Hauptsystem durchzuführen, was die Analyse und das Testen von Systemverhalten unter kontrollierten Bedingungen vereinfacht.
- *Ereignisüberwachung:*
  VMs bieten zudem spezielle Funktionen für die Ereignisüberwachung, die über die Möglichkeiten physischer Systeme hinausgehen. Sie können beispielsweise Ausführungsspuren und Zustandsdumps zu bestimmten Zeitpunkten erfassen und bieten die Möglichkeit, Systemausführungen von gespeicherten Zuständen aus neu abzuspielen. Dies ist besonders nützlich für die tiefgreifende Analyse und das Verständnis unerwarteter Systemverhaltensweisen.
- *Forschung und Entwicklung:* In der Forschung und Entwicklung ermöglichen VMs die einfache Wiederholung von Experimenten unter identischen Bedingungen über Zeit und Raum hinweg. Sie unterstützen die Einhaltung wissenschaftlicher Standards der Nachvollziehbarkeit und Überprüfbarkeit, indem sie gewährleisten, dass Experimente unter denselben Bedingungen wiederholt werden können, unabhängig von individuellen Systemkonfigurationen oder der Verfügbarkeit bestimmter Hardware.

> **Überblick über dieses Kapitel**

In diesem Kapitel besprechen wir zunächst die Grundprinzipien von System-virtuellen Maschinen, wie beispielsweise den virtuellen Maschinen-Monitor (VMM) oder Hypervisor. Anschließend gehen wir auf das Konzept der (effizienten) Virtualisierbarkeit von CPUs ein und stellen das erste Theorem von Popek und Goldberg vor.

Daraufhin widmen wir uns der Speichervirtualisierung sowie der Ein- und Ausgabe von Geräten, wobei wir insbesondere VirtIO näher betrachten. Das Kapitel schließt mit einem Beispiel ab, bei dem wir die Xen-virtuelle Maschine und deren ARM-Implementierung behandeln.

## Schlüsselkonzepte
Im Folgenden wollen wir auf einige Schlüsselkonzepte von System-Virtuellen-Maschinen eingehen.

### Der Virtuelle Maschinen Monitor
Der Virtual Machine Monitor (VMM), auch als Hypervisor bekannt, stellt eine Schlüsselkomponente in jeder System-VM-Umgebung dar. Der VMM ist für die Planung und Verwaltung der Zuweisung von Hardware-Ressourcen an die verschiedenen Gast-Virtuellen-Maschinen verantwortlich.

Er ist auch die Kontrollinstanz für die gemeinsam genutzten physischen Ressourcen im System, einschließlich der CPU-Register, des tatsächlichen Speichers im System und der verschiedenen I/O-Geräte, die an das System angeschlossen sind.

Um einen effizienten Betrieb des Systems zu gewährleisten, sollte daher zumindest ein Teil der VMM-Implementierung höhere Privilegien besitzen als die *tatsächlichen Privilegien* der Gast-Virtuellen Maschinen. Mit *tatsächlichen Privilegien* meinen wir die Privilegien, welcher der Code auf der Hardware hat, während er in der virtuellen Maschinenumgebung läuft. Diese Privilegien können anders sein als die Privilegien, die auf dem Gast wahrgenommen werden.

Das Betriebssystem einer System-virtuellen Maschine sollte zum Beispiel auf der physischen Hardware möglichst in einem Level mit sehr niedrigen Privilegien laufen, also wie ein gewöhnlicher Benutzerprozess. Innerhalb der virtuellen Umgebung sollte das Gast-Betriebssystem jedoch so laufen, als hätte es die benötigten Privilegien eines höheren Levels.
Der VMM hingegen darf, wie bereits gesagt, höhere Privilegien haben, die über die Privilegien eines Benutzerprogramms hinaus gehen.

Das Verhältnis zwischen dem VMM und den virtuellen Maschinen ist analog zum Verhältnis zwischen einem Betriebssystem und Anwendungsprogrammen, bei dem sich das Betriebssystem um die Verwaltung, also auch das Scheduling, verschiedene Anwendungsprogramme kümmert. Im letzteren Fall arbeitet das Betriebssystem typischerweise auf einem höheren Privilegienniveau als die Anwendungen.

> **Native Systeme**

Ein Virtuelles Maschinensystem, in dem der VMM in einem höheren Privilegienmodus als das Betriebssystem der Gast-Virtuellen Maschine läuft, wird als natives VM-System bezeichnet. Der VMM wird auch als Hypervisor Typ 1 bezeichnet.  In einem nativen VM-System arbeitet der VMM als einzige Software auf den höheren,  von der Systemarchitektur definierten Privilegienniveaus.

:::{figure} Bilder/platzierung_betriebssystem_privilegienlevel.drawio.pdf
:width: 99%
:label: fig:ch2:vmm

Platzierung von Betriebssystem, VMMs und Gast-Betriebssystemen in den verschiedenen Privilegien-Level.
:::

Konzeptionell wird der VMM zuerst auf der nackten Hardware installiert, und die Gastbetriebssysteme werden anschließend auf dem VMM installiert. Die Gastbetriebssysteme und andere, weniger privilegierte Anwendungen, laufen auf niedrigeren Privilegienstufen als der VMM. Dies bedeutet typischerweise, dass das Privilegienniveau des Gast-OS vom VMM emuliert wird.

> **Hosted Systeme**

Aus Gründen der Benutzerfreundlichkeit und Implementierungseinfachheit ist es oft vorteilhaft, ein VM-System auf einer Host-Plattform zu installieren, die bereits ein bestehendes Betriebssystem ausführt. Ein solches System wird als *gehostetes* VM-System bezeichnet, wobei der gehostete VMM auch als *Hypervisor Typ 2* bekannt ist. In einem gehosteten VM-System nutzt der VMM, oder Hypervisor Typ 2, die Funktionen des Host-Betriebssystems, um die von den virtuellen Maschinen gewünschten Ressourcen zu steuern und zu verwalten. Die Modifikation eines proprietären kommerziellen Betriebssystems ist oft nicht möglich, entweder weil der Quellcode nicht verfügbar ist oder wegen Lizenzvereinbarungen.  In diesen Fällen kann der VMM auf Benutzerebene implementiert werden, einer Privilegienstufe unterhalb des Host-Betriebssystems. Für die Effizienz ist es jedoch – wie bereits erwähnt –  wünschenswert, dass zumindest ein Teil des VMM im privilegiertesten Modus arbeitet. Dies kann oft durch Modifikation des Host-Betriebssystems über Mechanismen erreicht werden, die üblicherweise zur Erweiterung der Funktionalität eines Betriebssystems bereitgestellt werden, wie Kernel-Erweiterungen oder Gerätetreiber. Ein klassisches Beispiel hier ist KVM und die Kernel-Erweiterungen von KVM.

Ein System, in dem Teile des VMM im privilegierten Modus und andere Teile im nicht-privilegierten Modus arbeiten, wird als Dual-Mode gehostetes VM-System bezeichnet. Hier wird häufig Unterstützung durch das Host-Betriebssystem benötigt.

Die unterschiedlichen Möglichkeiten, einen VMM laufen zu lassen, sind in Abbildung {ref}`fig:ch2:vmm` dargestellt.

In heutigen Systemen gibt es dazu häufig noch weitere Privilegien-Modi, die speziell für die Virtualisierung erschaffen wurden. Ein Beispiel dazu (für ARM) werden wir im letzten Abschnitt dieses Kapitels vorstellen.

### Der Zustand einer System-VM
Um (mehrere) VMs auf einem System laufen zu lassen und zwischen den VMs und dem Host wechseln zu können, ist es wichtig festzulegen, was alles zum *Zustand* einer VM gehört.

Der *Zustand* (engl. state)  eines Computers wird durch Hardware-Ressourcen definiert. Einige dieser Ressourcen sind in einer Hierarchie angeordnet. Ein Beispiel hier ist der Speicher, der von den Registern bis zum sekundären Speicher mit Festplatten verschiedene Ebenen hat.

In VM-Systemen besitzt jede VM eigene Zustandsinformationen, die nicht immer direkt auf der Host-Hardware abgebildet werden können. Beispielsweise wird  der Registerzustand einer VM möglicherweise – zumindest zeitweise –  im Hauptspeicher des Hosts gespeichert.

Der VMM  steuert den Wechsel zwischen den VMs und sorgt dafür, dass Operationen den Zustand eines Gastes so ändern, wie es auf der nativen Plattform des Gastes geschehen würde. Es gibt hauptsächlich zwei Methoden zur Verwaltung des Gastzustands:
- *Indirektion* Der Zustand jedes Gastes wird an festen Stellen in der Speicherhierarchie des Hosts gehalten.  Dazu kann ein vom VMM verwalteten Zeiger auf den aktuell aktiven Gast genutzt werden.  Bei einem Wechsel auf eine andere VM wird einfach der Zeiger gewechselt.  Diese Methode kann ineffizient sein, wenn die Speicherressource des Gastes andere Eigenschaften als der Host hat.
- *Kopieren*
  Bei Aktivierung durch den VMM werden die Zustandsinformationen eines Gastes in die natürliche Ebene der Speicherhierarchie kopiert und bei Wechsel zurückkopiert. Dies ermöglicht eine direkte Ausführung von Operationen, wie das Verschieben von Werten zwischen Registern, ohne Emulation.

Die Entscheidung zwischen Indirektion und Kopieren hängt von der Nutzungshäufigkeit und der Art der Hardware-Ressourcen ab.
Für oft genutzte Informationen, wie Allzweckregister, wird in der Regel der direkte Wechsel des Zustands bei Aktivierung der VM bevorzugt, um Effizienz und Leistung zu optimieren.

:::{figure} Bilder/registerzustand_mit_zeigermapping.drawio.pdf
:width: 50%
:label: fig:ch2:register1

Register-Zustand mit Zeiger-Mapping
:::

In Abbildung {ref}`fig:ch2:register1` wird beispielhaft dargestellt, wie die Indirektion für die Register aussehen kann. In diesem Beispiel muss der VMM beim Wechsel zwischen zwei virtuellen Maschinen lediglich den Zeiger auf die entsprechende Speicherstelle anpassen. Dies hat jedoch zur Folge, dass bei der weiteren Ausführung der virtuellen Maschine alle Zugriffe auf die Register zunächst in Speicherzugriffe umgewandelt werden müssen. Diese zusätzliche Form der Indirektion verlangsamt die Ausführung, da Speicherzugriffe in der Regel deutlich langsamer sind als direkte Registerzugriffe. Dafür ist der Wechsel zwischen zwei Maschinen schnell durchgeführt.

:::{figure} Bilder/registerzustand_mit_zustandskopie.drawio.pdf
:width: 50%
:label: fig:ch2:register2

Register-Zustand mit Zustands-Kopie
:::

In Abbildung {ref}`fig:ch2:register2` wird die Situation dargestellt, wenn der Register-Kontext zunächst vom VMM kopiert werden muss. Bei einem Wechsel zwischen zwei virtuellen Maschinen muss der VMM zunächst den Status der aktuell laufenden VM in den Hauptspeicher kopieren. Im zweiten Schritt wird dann der Kontext der jetzt aktiven VM in die entsprechenden Register des Host-Systems geladen. Dieser Kopiervorgang bringt zwar einen gewissen Overhead mit sich, ermöglicht jedoch die direkte Ausführung der VM ohne Indirektion, da die Werte direkt aus den Registern gelesen werden können.

### Ressourcenverwaltung und der Timer Interrupt
In System-VM-Umgebungen werden  die benötigten Hardware-Ressourcen – zu denen auch der Prozessor gehört – einer VM zum Zeitpunkt ihrer Erstellung zugewiesen. Einmal einer Gast-VM zugewiesene Ressourcen müssen vom VMM zurückgefordert werden können, um sie einer anderen VM zuweisen zu können, ähnlich wie es auch die Aufgabe eines Betriebssystems ist, die Ressourcen zwischen verschiedenen Prozessen zu verwalten. Daher muss der VMM immer die *Kontrolle* über alle Hardware-Ressourcen behalten, selbst wenn diese momentan von einer Gast-VM genutzt werden.

Ähnliche Herausforderungen treten in konventionellen Time-Sharing-Systemen auf, in denen mehrere Aufgaben gleichzeitig ausgeführt werden, wobei jede Aufgabe jederzeit vollen Zugriff auf die eigenen Ressourcen hat. In diesem Fall behält das Betriebssystem die Kontrolle über die Ressourcen und weist diese den Prozessen zu.

[4]
Anders als normale Prozesse verfügen System-VMs jedoch über ein eigenes Betriebssystem. Ein Betriebssystem hat –im nicht virtuellen System –  jedoch auch Zugang zu bestimmten Ressourcen, wie dem Intervall-Timer, die nicht privilegierten Prozessen nicht zustehen.

Betrachten wir dazu den *Intervall-Timer* als ein wichtiges Beispiel für eine Ressource,  bei der in der Virtualisierung verschiedene Punkte beachtet werden müssen.  Nach seiner Initialisierung durch das Betriebssystem – bei nicht virtuellen Systemen – zählt dieser Timer die Taktimpulse herunter und löst einen Interrupt aus, sobald der Wert Null erreicht wird. Bei einem Interrupt wechselt ein System stets in den Betriebssystemmodus.  Dies ermöglicht dem Betriebssystem, die Kontrolle über den Prozessor zu behalten und zu gewährleisten, dass keine Benutzeranwendung unbegrenzt läuft.

Das Hauptanliegen in einer System-VM-Umgebung ist die gerechte Verteilung der Ressourcen zwischen den verschiedenen VMs. Daher ist es wichtig, dass der  VMM die Kontrolle behält, indem er Zugriffe auf privilegierte Ressourcen, wie den Intervall-Timer, abfängt und deren Betrieb *emuliert*.
Der  VMM  muss daher den Timer-Interrupt vor dem Betriebssystem der virtuellen Maschine behandeln.  Der VMM kann ihn  dann zum Beispiel verwenden, um zwischen verschiedenen VMs zu wechseln. Dazu speichert er den Zustand der aktuellen Gast-VM, bestimmt die nächste zu aktivierende VM, und lädt deren Zustand.

:::{figure} Bilder/vm_wechsel_durch_timerinterrupt.drawio.pdf
:width: 90%
:label: fig:ch2:Interrupt

Zeitlicher Ablauf des Wechsels zwischen zwei VMs durch den Timer-Interrupt
:::

Dies ist in Abbildung {ref}`fig:ch2:Interrupt` dargestellt. Der letzte Punkt bedeutet, dass der VMM das Programm-Counter Register (PC) der CPU auf die nächste Instruktion der VM setzt, die ausgeführt werden soll.

Das Gastbetriebssystem darf auch nicht direkt auf die Intervall-Timer-Funktion des Hosts zugreifen. Wäre dies möglich, könnte das Gastbetriebssystem den Timer einfach zu seinen Gunsten verändern und so dafür sorgen, dass andere virtuelle Maschinen  deutlich weniger Ressourcen erhalten. Daher ist es wichtig, dass der  VMM  die Einstellungen des Timer-Interrupts jeder Gast-VM überwacht und steuert, um eine gerechte Verteilung der Systemressourcen sicherzustellen.

Der VMM kann jedoch der VM einen virtuellen Timer zur Verfügung stellen, um das Gastbetriebssystem davon abzuhalten, den echten Timerwert zu lesen und zu verändern. Wenn also eine Virtuelle Maschine auf den Timer zugreifen will, muss der VMM diesen zugriff abfangen und dafür sorgen, dass der Timer der virtuellen Maschine angepasst wird

Dieses Beispiel verdeutlicht die Notwendigkeit einer sorgfältigen Emulation privilegierter Ressourcen durch den VMM, die nicht nur die Leistungsfähigkeit einzelner Gastsysteme im Blick hat, sondern auch eine effiziente und ausgewogene Betriebsweise des gesamten VM-Systems anstrebt.

Neben Intervall-Timer-Interrupts gibt es weitere Möglichkeiten für den VMM, die Systemkontrolle zu erlangen, insbesondere wenn das Gastbetriebssystem privilegierte Befehle ausführt, die vom VMM abgefangen und emuliert werden. Dazu kommen wir im nächsten Abschnitt ausführlich.

## Prozessorvirtualisierung

Ziel der Virtualisierung eines Prozessors ist die Ausführung von Gastbefehlen, sowohl auf System- als auch auf Benutzerebene. Dabei stehen zwei Methoden zur Verfügung. Die erste Methode ist die Emulation, auf die wir im  vierten Kapitel genauer eingehen werden. Bei der Emulation wird jeder Gastbefehl nacheinander untersucht – wiederholt bei der Interpretation oder einmalig bei der binären Übersetzung – und die exakten Aktionen, die auf realen Ressourcen ausgeführt worden wären, werden auf virtualisierten Ressourcen emuliert.

Emulation ist der einzige Mechanismus zur Prozessorvirtualisierung, der zur Verfügung steht, wenn die ISA des Gastes von der des Hosts abweicht. Darauf werden wir in späteren Kapiteln dieses Kurses noch genauer eingehen.  Wie wir jedoch bald sehen werden, kann ein emulationsähnlicher Prozess gelegentlich auch dann erforderlich sein, wenn die beiden ISAs identisch sind. Dies tritt auf, wenn Anweisungen, die mit Hardware-Ressourcen interagieren, auf einem virtualisierten Prozessor anders funktionieren müssen als auf einem realen Prozessor.

Die zweite Methode der Prozessorvirtualisierung bedient sich der direkten *nativen* Ausführung auf der Hostmaschine. Diese Methode ist ausschließlich möglich, wenn die ISA des Hosts mit der des Gastes identisch ist, und selbst dann nur unter spezifischen Bedingungen.

Eine virtuelle Maschine kann immer mittels Emulation erstellt werden. Allerdings wird, selbst mit fortschrittlichen Techniken wie der binären Übersetzung, die Leistung eines Programms auf der virtuellen Maschine selten so hoch sein wie auf der nativen Hardware. Daher ist ein *grundlegendes Designziel* für System-VMs mit *identischen* Gast- und Host-ISAs, dass ein signifikanter Teil der Befehle *direkt auf der nativen Hardware* ausgeführt wird. Wenn dies möglich ist, läuft ein Programm oft auf einer virtuellen Maschine annähernd so schnell wie auf der nativen Hardware.  Hier gibt es jedoch  Einschränkungen bei den Speicher- oder E/A-Ressourcen, die weiterhin emuliert werden müssen.

Der Overhead durch die Emulation verbleibender Befehle hängt von mehreren Faktoren ab, einschließlich der tatsächlichen Anzahl zu emulierender Befehle, wie komplex es ist diese zu identifizieren und der für die Emulation verwendeten Datenstrukturen und Algorithmen. Die wichtigste Frage dabei ist: *Welche Befehle müssen emuliert werden, da sie nicht nativ  ausgeführt werden können und wie erkennt der VMM diese Befehle?*

In den folgenden  Unterabschnitten werden jene Befehle einer ISA charakterisiert, die emuliert werden müssen, damit ein VMM erfolgreich implementiert werden kann. Wie wir sehen werden, hängen die Techniken zur Emulation spezieller Befehle  von den Eigenschaften der ISA ab.

### Virtualisierbarkeit nach Popek und Goldberg

In ihrem 1974 erschienenen Artikel *Requirements for Virtualizable Third Generation Architectures* {cite}`popek1974formal` formulierten Popek und Goldberg wichtige Anforderungen an eine Prozessorarchitektur, die eine (effiziente)  Virtualisierung ermöglichen. Auch wenn viele der Annahmen vereinfacht sind und – wie oben erwähnt – es durch Emulation möglich ist, eigentlich jede Architektur zu virtualisieren, bietet ihre Arbeit eine gute Grundlage, um die grundsätzlichen Probleme und Herausforderungen für die Prozessor Virtualisierung zu verstehen. Sie stellt zudem die Grundlage dar, um bewerten zu können, ob eine Architektur effizient virtualisierbar ist oder nicht.

Die Annahmen, die Popek und Goldberg für ihre Analyse der ISA machen, sind wie folgt:
1. **a)** Die Hardware besteht aus einem Prozessor und einem einheitlich adressierbaren Speicher
2. **b)** Der Prozessor kann in einem von zwei Modi arbeiten, dem Systemmodus oder dem Benutzermodus
3. **c)** Ein Teil des Befehlssatzes ist nur im Systemmodus verfügbar.
4. **d)** Die Adressierung des Speichers erfolgt relativ zum Inhalt eines *Umrechnungsregisters* (d.h., ein fester Wert wird zu einer virtuellen Adresse hinzugefügt, um eine physische Speicheradresse zu erhalten).

Die Analyse kann auf mehr als zwei Modi und auf komplexere Speicherarchitekturen erweitert werden, aber die grundlegenden Ergebnisse bleiben unverändert. Auch die Eingabe/Ausgabe wird nicht berücksichtigt, aber der Ansatz und die Analyse können durchaus auch auf E/A erweitert werden.

Um die Idee von Popek und Goldberg zu verstehen, ist es wichtig, zunächst die Begriffe privilegierte und sensitive Instruktion zu definieren.

### Privilegierte Instruktionen
Eine privilegierte Anweisung ist als eine Anweisung definiert, die eine Exception (Trap/Ausnahme) auslöst, wenn die Maschine im Benutzermodus (nicht-privilegierter Modus)  ist und die keinen Trap auslöst, wenn die Maschine im Systemmodus (privilegierter Modus) ist.  Es reicht nicht aus, dass das Verhalten der Anweisung in den beiden Modi unterschiedlich ist; per Definition muss die privilegierte Anweisung einen Trap auslösen, wenn sie im Benutzermodus ausgeführt wird. Hier sei angemerkt, dass diese strikte Definition  dem Zweck der Analyse auf Virtualisierbarkeit dient. Sie kann sich von Definitionen unterscheiden, die anderswo verwendet werden, um spezifische ISAs zu beschreiben.

### Sensitive Instruktionen
Wie bereits erwähnt, sollte in einer virtuellen Maschinen Umgebung ein Betriebssystem, das auf einer Gast-Virtuellen Maschine läuft, nicht in der Lage sein, Hardware-Ressourcen so zu ändern, dass diese andere virtuelle Maschinen oder die Leistung von Programmen außerhalb des Bereichs seiner eigenen virtuellen Umgebung beeinflusst. Wir haben dies am Beispiel des Timer-Interrupts besprochen. Aus diesem Grund laufen virtuelle Maschinen immer in einem nicht privilegierten Modus, der solche Instruktionen nicht möglich macht. Dennoch kann es durchaus sein, dass eine virtuelle Maschine ihren eigenen Zustand ändern möchte.

> **kontrollsensitive und verhaltenssensitive Instruktionen**

Um Anweisungen zu spezifizieren, die mit der Hardware interagieren, werden zwei Kategorien von speziellen Anweisungen definiert. *Kontrollsensitive Anweisungen* sind solche, die versuchen, die Konfiguration von Ressourcen im System zu ändern, zum Beispiel den einem Programm zugewiesenen physischen Speicher oder den Modus des Systems. *Verhaltenssensitive* Anweisungen sind solche, deren Verhalten oder  Ergebnis von der Konfiguration der Ressourcen abhängen, dies kann zum Beispiel die Abfrage der aktuellen CPU Frequenz sein. Ist eine Anweisung weder kontrollsensitiv noch verhaltenssensitiv, bezeichnen wir sie als harmlos.

### Eigenschaften eines VMM nach Popek und Goldberg

Nach Popek und Goldberg muss ein potenzieller virtueller Maschinenmonitor drei Eigenschaften erfüllen, bevor er als echter virtueller Maschinenmonitor qualifiziert werden kann: *Effizienz*, *Ressourcenkontrolle* und *Äquivalenz*.

Effizienz bedeutet, dass alle harmlosen Anweisungen *nativ* auf der Hardware ausgeführt werden müssen, ohne Eingreifen oder Emulation durch den VMM.

Ressourcenkontrolle bedeutet, dass es für Gastsoftware nicht möglich sein darf, die Konfiguration von ihr zur Verfügung stehenden Systemressourcen direkt zu ändern, z.B. echten Speicher zu allozieren, ohne dass dies durch den VMM kontrolliert wird.

Äquivalenz bedeutet, dass jedes Programm, das auf einer virtuellen Maschine ausgeführt wird, sich genauso verhalten muss, wie es direkt auf der nativen Hardware gelaufen wäre, mit nur wenigen Ausnahmen. Die zulässigen Ausnahmen sind:
- Die Leistung bestimmter Anweisungen kann aufgrund der Emulation (z.B. Interpretation)  geringer sein.
- Es kann eine Begrenzung des Umfangs der verfügbaren Ressourcen geben, z.B. Speicherplatz, wenn das System von mehreren virtuellen Maschinen geteilt wird .
- Es kann Unterschiede in der Leistung aufgrund veränderter Zeitbeziehungen geben, z.B. zwischen E/A und dem Prozessor.

> **Virtualisierbar und effizient virtualisierbar**

Hier muss angemerkt werden, dass diese Formulierung eines VMM etwas im Widerspruch zur gängigen Definition und der Definition, die an anderer Stelle in diesem Kurs verwendet wird, steht. Es ist intuitiv klar, dass die Eigenschaften der Ressourcenkontrolle und Äquivalenz für ein VMM gelten sollten. Weiterhin sollte es immer möglich sein, ein VMM mit diesen Eigenschaften zu konstruieren, wie ineffizient auch immer, indem bei Bedarf Emulationstechniken eingesetzt werden.
In der Formulierung von Popek und Goldberg muss ein VMM auch *effizient* sein, um als echter VMM betrachtet zu werden.

Eine alternative Formulierung würde ein VMM nur mit den Eigenschaften der Ressourcenkontrolle und Äquivalenz definieren und dann einen effizienten VMM als einen VMM definieren, das auch die Effizienzeigenschaft erfüllt. Mit Ausnahme der Theoreme von Popek und Goldberg verwenden wir diese alternative Definition in diesem Kurs.

Nun kommen wir aber zum ersten Theorem von Popek und Goldberg:

:::{admonition} Hinweis
Theorem 1:  Für jeden konventionellen Prozessor der dritten Generation kann ein virtueller Maschinenmonitor erstellt werden, wenn die Menge der sensiblen Anweisungen für diesen Prozessor eine Teilmenge der Menge der privilegierten Anweisungen ist.
:::

Auf Englisch:[^1]

:::{admonition} Hinweis
For any conventional third-generation computer, a virtual
machine monitor may be constructed if the set of sensitive instructions for
that computer is a subset of the set of privileged instructions.
:::

Abbildung {ref}`fig:ch2:sensitiv` veranschaulicht die im Theorem enthaltene hinreichende Bedingung.

:::{figure} Bilder/instruktionen_nach_popek_goldberg.drawio.pdf
:width: 50%
:label: fig:ch2:sensitiv

Zusammenhang von sensitiven, privilegierten und Nutzer-Instruktionen nach Popek/Goldberg
:::

Dies ist ein überraschend einfaches Theorem, hat jedoch wichtige Implikationen. Es besagt, dass eine effiziente Implementierung einer virtuellen Maschine konstruiert werden kann, wenn Anweisungen, die mit dem *korrekten oder effizienten* Funktionieren des VMM (d.h. sensible Anweisungen) interferieren könnten, immer im Benutzermodus abgefangen werden.

Mit anderen Worten: Führt das Betriebssystem der Virtuellen Maschine eine sensitive Instruktion aus - und ist diese auch privilegiert, wird ein Trap erzeugt. Dieser kann dann durch den VMM abgefangen werden. Der VMM interpretiert dann diese sensible Anweisung entsprechend dem aktuellen Status der virtuellen Systemressourcen und dem Zustand der virtuellen Maschine.  Das bedeutet aber auch, dass alle nicht-privilegierten Anweisungen  nativ auf der Host-Plattform ausgeführt werden können.

:::{figure} Bilder/vm_wechsel_durch_privilegierte_instruktion.drawio.pdf
:width: 90%
:label: fig:ch2:change

Wechsel zwischen VM und VMM durch eine priviligierte Instruktion
:::

Daher muss das Betriebssystem einer virtuellen Maschine in einem *tatsächlichen* Modus ausgeführt werden, der die direkte Modifikation von Systemressourcen wie z.B. dem CPU-Intervall-Timer untersagt. Folglich muss die gesamte Software des Gast-Betriebssystems im Benutzermodus ausgeführt werden. Das bedeutet, dass privilegierte Instruktionen, wenn sie durch das Gast-Betriebssystem aufgerufen werden, auf dem Host *trappen*, also einen Fehler auslösen.

Der VMM kann dann die von der virtuellen Maschine gewünschte Aktion, die die sensible Anweisung ausgestellt hat, untersuchen und die Anfrage im Kontext des gesamten virtuellen Maschinensystems neu formulieren.

Dies ist beispielhaft in Abbildung {ref}`fig:ch2:change` dargestellt. Das Betriebssystem der Gast-VM führt eine privilegierte Instruktion aus, die einen Trap auslöst, da das Betriebssystem des Gastes im Nutzer-Modus des Hosts ausgeführt wird. Durch diesen Trap erhält der VMM die Kontrolle. Ein Dispatcher wird gestartet, der den abgefangenen Interrupt einer entsprechenden Routine zuweist. In dieser Routine wird entschieden, wie mit der Instruktion weiter verfahren wird und der (virtuelle) Zustand der VM entsprechend angepasst. Anschließend kann die Kontrolle entweder an die VM zurückgegeben werden oder der VMM wechselt zu einer anderen VM.

Es wurden mehrere vereinfachende Annahmen bezüglich der Typen von Architekturen gemacht, die bei der Entwicklung von Theorem 1 berücksichtigt wurden, und einige praktische Aspekte wie E/A und asynchrone Unterbrechungen (Interrupts) wurden ignoriert. Dennoch ist das Theorem nützlich, da es einen praktischen Weg vorschlägt, eine ISA  darauf hin zu analysieren, ob es möglich ist, einen effizienten VMM zu implementieren.  Das Theorem bietet auch klare Richtlinien für Computerarchitekten und Architektinnen, die sicherstellen möchten, dass eine neue ISA sich für effiziente Virtualisierung eignet. Diese Punkte wurden z.B. bei dem Design der RISC-V Architektur und auch neuerer ARM-Architekturen beachtet. Auch Intel hat Erweiterungen eingeführt, die eine effiziente Virtualisierung ermöglichen.

Auch wenn viele ISAs  diese Vorgaben nicht erfüllen (oder früher nicht erfüllt haben), gibt es Möglichkeiten, diese zu virtualisieren. Eine Möglichkeit ist zum Beispiel, den  Quellcode der virtuellen Maschine nach allen kritischen Instruktionen, welche also sensitiv sind, aber keinen Trap auslösen, zu durchsuchen und diese durch eine Instruktion zu ersetzen, die einen Trap auslöst und so die Kontrolle an den VMM zurückgibt. Dies ist jedoch sehr aufwendig, da es in der Regel zur Laufzeit geschieht.  Wir werden im Abschnitt über Emulation und binäre Übersetzung noch zeigen, wie man in diesem Fall vorgeht.

Verbreiteter ist heute jedoch die Para-Virtualisierung, auf die wir im nächsten Abschnitt eingehen werden.

### Para-Virtualisierung
Eine Möglichkeit, mit den oben beschriebenen Problemen umzugehen, ist die Paravirtualisierung oder Para-Virtualisierung. Dabei wird einer virtuellen Maschine eine Software-Schnittstelle – auf dem ISA-Level – präsentiert, die der zugrunde liegenden Hardware-Software-Schnittstelle ähnlich, aber nicht identisch ist. Die Idee dahinter ist, dass zwar die ISA geändert wird, nicht jedoch die ABI. Mit anderen Worten: Nur die System-ISA wird verändert. Auf diese Weise können alle Programme, die auf der ABI-Ebene aufsetzen, unverändert in der virtuellen Maschine laufen. Dies ist in Abbildung {ref}`fig:ch2:para` zu sehen.

:::{figure} Bilder/paravirtualisierung_vs_klassische_virtualisierung.drawio.pdf
:width: 90%
:label: fig:ch2:para

Para-Virtualisierung vs. Klassische Virtualsierung
:::

Das Gast-Betriebssystem wird bei der Para-Virtualisierung so angepasst, dass es direkt mit dem Hypervisor oder Virtual Machine Monitor (VMM) kommunizieren kann. Dazu werden spezielle Schnittstellen, sogenannte Hooks, definiert. Diese ermöglichen es dem Gast-Betriebssystem und dem Hypervisor, Aufgaben effizienter zu übernehmen, die ansonsten aufwendiger im vollständig virtualisierten Modus ausgeführt würden.

[4]
Para-Virtualisierung erfordert jedoch, dass das Gast-Betriebssystem speziell für die Para-Virtualisierungs-API angepasst oder portiert wird. Ein herkömmliches Betriebssystem, das nicht für Para-Virtualisierung entwickelt wurde, kann nicht auf einem VMM ausgeführt werden, der für paravirtualisierte virtuelle Maschinen konzipiert ist.

Es gibt allerdings Situationen, in denen das Betriebssystem nicht modifiziert werden kann. Auch hier können Komponenten bereitgestellt werden, die dennoch einige der Vorteile der Para-Virtualisierung nutzen. Auf diese Möglichkeit werden wir noch im Abschnitt über E/A-Virtualisierung eingehen.

Para-Virtualisierung wurde beispielsweise in Xen verwendet, um die Virtualisierung von Intel-CPUs effizienter zu gestalten. Heute ist die Unterstützung für Para-Virtualisierung bereits in vielen Betriebssystemen integriert. Ein Beispiel dafür sind die `paravirt_ops` (kurz `pv-ops`), die Teil der Linux-Kernel-Infrastruktur sind. Diese ermöglichen es, den Linux-Kernel paravirtualisiert auf einem Hypervisor auszuführen. Ursprünglich unterstützte diese Infrastruktur VMwares VMI, Rusty's lguest und Xen; VMI und lguest wurden mittlerweile aus dem Linux-Kernel entfernt, die Unterstützung für Xen besteht weiterhin.

Durch diese Infrastruktur ist es möglich, ein einzelnes Kernel-Binärprogramm zu erstellen, das entweder nativ auf der Hardware oder paravirtualisiert in einer der unterstützten Umgebungen startet, je nachdem, welche Optionen bei der Kernel-Konfiguration aktiviert wurden.

## Speichervirtualisierung
Neben der Virtualisierung der CPU ist die Verwaltung des Speichers ein wichtiger Aspekt.

In mancher Hinsicht kann eine virtuelle Maschine als eine Verallgemeinerung des Konzepts des virtuellen Speichers betrachtet werden, wie wir es von Desktop-Betriebssystemen kennen.
Virtueller Speicher unterscheidet zwischen der *logischen* Sicht des Speichers, wie sie von einem Anwendungsprogrammierer gesehen wird, und der tatsächlichen Hardware-Speicherressource, wie sie vom Betriebssystem verwaltet wird. Sie sollten das Thema virtuelle Speicherverwaltung bereits in den Grundlagenfächern (z. B. Betriebssysteme und Computersysteme) kennengelernt haben, daher gehen wir hier nicht weiter darauf ein.

In einer System-VM-Umgebung hat jede Gast-VM eigene virtuelle Speichertabellen. Die Adressübersetzung in jeder der Gast-VMs wandelt Adressen im virtuellen Adressraum der VM in Adressen im *realen* Speicher um.  Dieser reale Speicher würde dem physischen Speicher auf einer nativen Plattform entsprechen; auf einer VM-Plattform ist dies jedoch nicht notwendigerweise der Fall. Vielmehr muss in einer System-VM-Umgebung die reale Speicheradresse eines Gastes oft einer weiteren Umrechnung unterzogen werden, um die Adresse im physischen Speicher der Host-Hardware zu bestimmen. Hierbei wird eine klare Unterscheidung zwischen *realem* Speicher und *physischem* Speicher getroffen; Begriffe, die in anderen Kontexten oft synonym verwendet werden. Physischer Speicher ist der Hardware-Speicher. Realer Speicher ist die Illusion einer Gast-VMs von physischem Speicher; eine Illusion, die durch den VMM unterstützt wird, wenn er den realen Speicher eines Gasts auf physischen Speicher abbildet. Diese reale-zu-physische Abbildung implementiert die Virtualisierung des Speichers in einem VM-System.

Das Hinzufügen einer weiteren Ebene in der Speicherhierarchie erfordert zusätzliche Mechanismen für das Speichermanagement. Die zusammengezählte Gesamtspeichergröße des realen Speichers aller Gäste ist oft größer als der tatsächliche physische Speicher im System. Daher verwaltet der VMM oft einen Swap-Space, der sich von den Swap-Spaces jedes Gastes unterscheidet. Der VMM verwaltet den physischen Speicher, indem er reale Seiten der Gäste in seinen eigenen Swap-Space hinein und heraus tauscht.

Abbildung {ref}`fig:ch2:virtMem` zeigt eine Reihe von Seitentabellen, welche zu zwei verschiedenen Gast-VMs in einem virtuellen Maschinen-System gehören. Jeder Eintrag in den Seitentabellen  ordnet eine Seite im virtuellen Speicher einer Anwendung einer Position im *realen* Speicher der Gast-VM zu.

:::{figure} Bilder/vm_speichertypen.drawio.pdf
:label: fig:ch2:virtMem

Zusammenhang zwischen virtuellem, logischem und physischem Speicher bei virtuellen Maschinen
:::

So wird zum Beispiel die virtuelle Adresse $1000$ von Programm 1 in der VM1 zunächst auf die reale Seite $5000$ des realen Speichers der VM 1 abgebildet. Die virtuelle Adresse $1000$ von Programm 2 ist dagegen nicht abgebildet, d.h. es gibt derzeit keine reale Addresse, die dieser virtuellen Adresse entspricht.  In der VM 2 dagegen wird die virtuelle Adresse von Programm 1 auf die reale Adresse $500$ abgebildet.
Um nun zu der physikalischen Adresse zu gelangen, ist ein weiterer Schritt notwendig.  Hierzu führt der VMM eine reale Zuordnungstabelle, welche die realen Seiten den physischen Seiten zuordnet, dies ist in der Abbildung {ref}`fig:ch2:virtMem` unten dargestellt.

Die physischen Seiten mit den Nummern $500$, $1000$ sind der VM 1 zugewiesen, während die Seite an der Adresse $3000$ einer realen Seite von VM2 zugewiesen ist. Die verbleibenden physischen Seiten können entweder anderen virtuellen Maschinen oder dem VMM selbst zugewiesen werden.

### Die Rolle des TLB
Auf modernen Plattformen wird die Seitenübersetzung durch eine Kombination aus einer Seitentabelle und einem Translation Lookaside Buffer (TLB) unterstützt. Abhängig von der ISA ist entweder die Seitentabelle oder der TLB Teil der Architektur. Wenn die Seitentabelle Teil der Architektur ist, dann ist ihre Struktur durch die ISA definiert, und das Betriebssystem und die Hardware arbeiten zusammen, um sie zu pflegen und zu nutzen. In diesem Fall wird der TLB nur von der Hardware gepflegt und genutzt; er ist für das Betriebssystem nicht sichtbar. Bei einem TLB-Miss durchsucht die Hardware die architekturspezifische Seitentabelle, um den entsprechenden Eintrag im TLB zu platzieren. Wenn der Eintrag nicht dem physischen Speicher zugeordnet ist, tritt ein Seitenfehler auf und das Betriebssystem übernimmt die Kontrolle.

Andererseits, wenn der TLB Teil der Architektur ist, dann sind seine Struktur und spezielle Anweisungen zu seiner Manipulation Teil der ISA. Die Seitentabellen sind Teil der Implementierung des Betriebssystems. Die Hardware ist sich der Struktur der Seitentabelle nicht bewusst. Bei diesem Ansatz tritt bei einem TLB-Miss sofort ein Trap zum Betriebssystem auf. Das Betriebssystem verwendet dann seine Seitentabelleninformationen, um die entsprechende Aktion auszuführen.  Die Virtualisierung von Speicherressourcen in einer VM-Umgebung wird unterschiedlich durchgeführt, je nachdem, ob die Seitentabelle oder der TLB Teil der Architektur ist.

**Virtualisierung, wenn die Seitentabelle Teil der Architektur ist**
Das Betriebssystem in jeder Gast-VM verwaltet seine eigenen Seitentabellen. Diese Tabellen spiegeln die Zuordnung von virtuellem zu realem Speicher wider, die das Gast-Betriebssystem verwaltet.
Im Gegensatz zu dieser virtuellen-zu-realen Zuordnung wird die virtuelle-zu-physische Zuordnung vom VMM in sogenannten *Schattenseitentabellen* gepflegt, jeweils eine für jeden Prozess der Gast-VM.

Abbildung {ref}`fig:ch2:tlb1` zeigt die Schattenseitentabellen für das Beispiel in Abbildung {ref}`fig:ch2:virtMem`. Diese Tabellen werden von der Hardware verwendet, um virtuelle Adressen zu übersetzen und den TLB auf dem neuesten Stand zu halten. Die Einträge in diesen Schattenseitentabellen eliminieren im Wesentlichen eine Ebene der Indirektion in der virtuellen-zu-realen-zu-physischen Zuordnung.

Damit dies funktioniert, wird das *Seitentabellenzeigerregister* virtualisiert. In diesem Register steht die Adresse der Seitentabelle, die gerade verwendet wird.  Der VMM verwaltet den realen Seitentabellenzeiger und hat Zugriff auf die virtuelle Version des Registers, von welcher jede VM eine Instanz hat.

:::{figure} Bilder/wechsel_der_seitentabelle.drawio.pdf
:label: fig:ch2:tlb1

Wechsel der Seitentabelle
:::

Wenn der VMM eine Gast-VM aktiviert, aktualisiert er den Seitentabellenzeiger so, dass er auf die richtige Schattenversion der aktuellen Seitentabelle des Gastes zeigt. Wenn ein Gast versucht, auf den Seitentabellenzeiger zuzugreifen, sei es zum Lesen oder Schreiben, führt die Lese- oder Schreibanweisung zu einem Trap, welcher durch den VMM abgefangen wird.

Der Trap erfolgt in der Regel automatisch, weil die Anweisungen, die auf das Register zugreifen,  in der Regel privilegiert sind.  Wenn der Versuch, auf den Seitentabellenzeiger zuzugreifen, ein Leseversuch ist, gibt der VMM den virtuellen Seitentabellenzeiger des Gastes zurück. Wenn es ein Schreibversuch ist, aktualisiert der VMM zunächst virtuelle Version und dann den realen Seitentabellenzeiger, um auf die entsprechende Schattentabelle zu verweisen.

Die tatsächliche Zuordnung von virtuellen zu physischen Seiten kann sich von der virtuellen zu realen Ansicht unterscheiden, die ein Gastbetriebssystem hat. Die Behandlung von Seitenfehlern muss dies berücksichtigen.  Dies gilt sowohl aus der Sicht des VMMs als auch aus der Sicht des Gast-Betriebssystems.

> **Seitenfehler**

Wenn das Gast-Betriebssystem eine virtuelle Seite nicht im realen Speicher hat, sollte der VMM keine virtuelle-zu-physische Seitenzuordnung für diese Seite in einer Schattentabelle haben. Andernfalls würde ein Zugriff, der aus der Sicht des Gastes einen Seitenfehler verursachen sollte, keinen Seitenfehler in der VM-Umgebung verursachen und damit die Kompatibilität brechen.

Andersherum kann es bei einem auftretendem Seitenfehler des Hostes, der durch den VMM behandelt wird, beides vorkommen. Die Seite kann in der virtuellen Tabelle des Gast-Betriebssystems  zugeordnet sein oder nicht. Wenn die Seite zugeordnet ist, sollte der Seitenfehler vollständig vom VMM behandelt werden und keinen Seitenfehler beim Gast ausgelöst werden. Das kann vorkommen, wenn der VMM die reale Seite in seinen eigenen Swap-Bereich verschoben hat. Folglich bringt der VMM die reale Seite zurück in den physischen Speicher und aktualisiert dann die reale Zuordnungstabelle und die betroffenen Schattentabellen entsprechend. Das Gast-Betriebssystem wird nicht über den Seitenfehler informiert, da ein solcher Seitenfehler nicht aufgetreten wäre, wenn das Gast-Betriebssystem nativ ausgeführt worden wäre.

Wenn die Seite hingegen auch im Gast nicht zugeordnet ist, überträgt der VMM die Kontrolle an den Trap-Handler des Gastes und signalisiert einen Seitenfehler. Das Gast-Betriebssystem gibt dann Anfragen aus, um den Seitenfehler zu beheben und z. B. die Seite zu laden und anschließend, um seine Seitentabelle zu ändern. Diese Anfragen werden vom VMM abgefangen, entweder weil es sich um privilegierte Anweisungen handelt oder weil der VMM den Speicherbereich schützt, der die Seitentabelle des Gastes enthält. Zu diesem Zeitpunkt aktualisiert der VMM die Seitentabelle und auch die Zuordnung in der entsprechenden Schattentabelle, bevor er die Kontrolle an die Gast-VM zurückgibt.

**Virtualisierung, wenn der TLB Teil der Architektur ist**
Wenn eine ISA einen softwareverwalteten TLB bereitstellt, muss dieser TLB vom VMM virtualisiert werden. Um den TLB zu virtualisieren, hält der VMM eine Kopie des Inhalts jedes Gast-TLBs und verwaltet auch den realen TLB. Alle Anweisungen, die den  TLB ändern, sind sensibel und werden vom VMM abgefangen, so dass er die virtuellen Kopien auf dem neuesten Stand halten kann.

Eine einfache Möglichkeit, den realen TLB zu verwalten, besteht darin, dass der VMM den TLB jedes Mal neu schreibt, wenn eine Gast-VM aktiviert wird. Das bedeutet, dass der VMM die virtuellen TLB-Einträge der VM in den physischen TLB kopiert, nachdem er die realen Adressen im virtuellen TLB angemessen in physische Adressen im physischen TLB übersetzt hat. Dies ist im Wesentlichen dasselbe wie das Schatten-Mapping  bei den Seitentabellen im letzen Abschnitt. Ein Problem bei diesem Schema ist, dass alle TLB-Einträge jedes Mal neu geschrieben werden müssen, wenn die Kontrolle von einer Gast-VM zu einer anderen (oder zum VMM) wechselt. Dieses verursacht einen ziemlich hohen Overhead, insbesondere bei großen TLBs.

Eine alternative Methode besteht darin, die Adressraumkennungen ( address space identiﬁers , ASIDs) zu nutzen, die normalerweise in jedem Eintrag eines softwaregesteuerten TLB enthalten sind. Diese sollen es ermöglichen, dass mehrere Prozesse gleichzeitig den TLB nutzen und ein regelmäßiges Löschen und Neuschreiben verhindern.  Es gibt dann zusätzlich  ein ASID-Register. Jedes Mal, wenn auf den TLB im Rahmen der Adressübersetzung zugegriffen wird, muss der aktuelle ASID-Registerwert mit dem ASID-Wert in einem TLB-Eintrag übereinstimmen, damit der TLB-Eintrag für den aktiven Prozess als gültig betrachtet wird.

Der ASID-Mechanismus kann virtualisiert werden, um dem VMM zu ermöglichen, den TLB auf eine global effiziente Weise zu verwalten. Bei diesem Ansatz hat jede Gast-VM auch ein virtuelles ASID-Register. Der VMM verwaltet das reale ASID-Register. Zu jedem Zeitpunkt ordnet der VMM bestimmte Gast-ASID-Werte realen ASID-Werten für Einträge zu, die im realen TLB vorhanden sind. Daher können verschiedenen Gast-VMs mit verschiedenen Prozessen, mit verschiedenen Adressräumen gleichzeitig im realen TLB vorhanden sein, unter Kontrolle und Verwaltung des VMM.

:::{figure} Bilder/adressuebersetzung_mit_asid_register.drawio.pdf
:label: fig:ch2:tlb2

Adressübersetung mit einem ASID-Register
:::

Wenn der VMM entscheidet, einen Eintrag in den TLB zu setzen, und einem Adressraum, der von dem Eintrag verwendet wird, noch kein realer ASID zugewiesen wurde, muss der VMM diesem neuen Adressraum einen realen ASID zuweisen. Wenn ein Gast in sein virtuelles ASID-Register schreibt, sollte der Schreibvorgang eine sensible Anweisung sein, welche vom VMM abgefangen wird. Der VMM kann dann die virtuelle Kopie im Speicher ändern und auch den ASID-Wert ändern, der dem virtuellen ASID entspricht.

Abbildung {ref}`fig:ch2:tlb2` veranschaulicht diese Methode anhand des früher gegebenen Beispiels in Abbildung {ref}`fig:ch2:virtMem`. Die virtuellen TLBs sind links dargestellt. Diese entsprechen den virtuellen-zu-realen Seitenzuordnungen für jede der Gast-VMs. Die beiden Programme haben beide Einträge im virtuellen TLB von VM1, und unterschieden sich durch zwei verschiedene ASIDs.

[4]
Der VMM verwaltet die gleichen real-zu-physischen Zuordnungstabellen wie in Abbildung {ref}`fig:ch2:virtMem` gezeigt. Der reale TLB ist rechts in Abbildung {ref}`fig:ch2:tlb2` dargestellt. Es gibt einen realen TLB.  Einträge zu Übersetzung von den beiden VMs sind gleichzeitig vorhanden. Die vom VMM verwaltete ASID-Zuordnungstabelle ordnet die virtuellen ASIDs den im realen, im TLB vorhandenen  ASIDs zu. Beachten Sie, dass Programm 1 in VM1 und Programm 2 in VM2 denselben virtuellen ASID (3) in ihren jeweiligen virtuellen Maschinen haben, diese jedoch anderen realen ASIDs (4 und 9)  zugeordnet werden.

(ch2:sec:EA)=
## Virtualisierung des Eingabe-/Ausgabe-Systems
Die Virtualisierung des Eingabe-/Ausgabe-Subsystems gehört zu den schwierigeren Aspekten bei der Implementierung einer System-Virtualisierungsumgebung.

Jeder E/A-Gerätetyp weist eigene charakteristische Merkmale auf und muss auf spezielle Weise gesteuert werden. Die Herausforderung bei der Virtualisierung von E/A-Geräten wird durch die große und ständig wachsende Anzahl von Geräten noch verstärkt. Die Virtualisierung einer derart großen Anzahl von Geräten stellt eine bedeutende Herausforderung für jeden  Hypervisor dar.

Die Virtualisierungsstrategie für einen bestimmten E/A-Gerätetyp besteht darin, eine virtuelle Version des Geräts zu erstellen und dann die E/A-Aktivitäten, die an das Gerät gerichtet sind, zu virtualisieren.
Die grundlegende Überlegung ist, Anfragen zur Nutzung eines virtuellen Geräts durch eine Gast-VM vom VMM/Hypervisor abfangen zu lassen. Der VMM wandelt die Anfrage in eine äquivalente Anfrage für das zugrunde liegende physische Gerät um und führt sie aus. Das Ergebnis wird dann an die VM zurückgegeben.  Die nächsten  Unterabschnitte befassen sich mit Techniken zur Virtualisierung von Geräten und zur Durchführung dieser virtuellen E/A-Aktivitäten.

> **E/A auf nativen Systemen**

[4]

:::{figure} Bilder/zugriff_auf_ea_geraete_normal.drawio.pdf
:width: 50%

Zugriff auf EA-Geräte in nicht-virtuellen Systemen
:::

Zunächst wollen wir kurz wiederholen, wie auf E/A-Geräte zugegriffen wird.
Ein Betriebssystem abstrahiert die meisten Besonderheiten von Hardwaregeräten und macht diese E/A-Geräte über die Systemaufrufschnittstelle und die Gerätetreiber-Schnittstelle zugänglich. Auf einer noch niedrigeren Ebene befindet sich die eigentliche Betriebsschnittstelle, bei der einzelne Befehle mit dem E/A-System interagieren, typischerweise durch das Platzieren von gerätespezifischen Adressen und Daten auf einem E/A-Bus. Anders ausgedrückt:  Ein Anwendungsprogramm stellt geräteunabhängige E/A-Anforderungen wie `open()` und `read()` über die *Systemaufrufschnittstelle*. Das Betriebssystem wandelt dann die geräteunabhängigen Anforderungen in Aufrufe von Gerätetreiber-Routinen um. Ein Gerätetreiber arbeitet im Systemmodus und kümmert sich um die gerätespezifischen Aspekte der Durchführung einer E/A-Transaktion,

Wenn eine E/A-Aktion in einer Virtuellen Maschine  ausgeführt werden soll, wird ein Teil der Aktion durch das Gast-Betriebsystem und ein Teil vom VMM (Virtual Machine Monitor) ausgeführt.
Im Allgemeinen kann der VMM eine E/A-Aktion des Gastes  abfangen und sie von einer virtuellen Geräteaktion in eine reale Geräteaktion  umwandeln. Hier sind prinzipiell drei Schnittstellen möglich: die Systemaufrufschnittstelle, die Gerätetreiberschnittstelle oder die Betriebsschnittstelle.
> **Virtualisierung**

Wir werden alle drei Möglichkeiten besprechen, in umgekehrter Reihenfolge, beginnend mit der Betriebsschnittstelle.

Da der VMM direkt mit der Hardware  interagiert, muss  er entweder den Gerätetreiber aufrufen oder den Zugriff auf den Gerätetreiber steuern oder eine eigene Version des Gerätetreibers implementieren.

### Virtualisierung auf dem E/A-Level (Betriebssystemschnittstelle)

Bei speicherabbildenden E/A (Memory-Mapped I/O, MMIO)  wird mit E/A-Geräten durch das Lesen oder Schreiben an bestimmte Speicheradressen kommuniziert. Intern werden diese Adressen dann auf das Bussystem abgebildet.  Diese Speicheradressen werden normalerweise vom Betriebssystem geschützt, indem sie im Benutzermodus unzugänglich gemacht werden [^2].

Die privilegierte –oder geschützte– Natur der E/A-Operationen macht es dem VMM einfach, sie abzufangen, weil ein Zugriff auf sie im Benutzermodus eine einen Trap (Exception / Ausnahme) auslöst. Sobald ein solcher Trap   abgefangen wurde, kann es für den VMM jedoch schwierig sein, genau zu bestimmen, welche E/A-Aktion genau angefordert wurde. Eine vollständige E/A-Aktion (z.B. ein Festplattenlesevorgang) beinhaltet normalerweise, dass der Gerätetreiber mehrere E/A-Anweisungen ausführt oder mehrere, kleine Zugriffe auf den abgebildeten Speicherbereich  durchführt. Damit der VMM die eigentlich E/A-Aktion bestimmen kann, muss er in der Lage sein, die einzelnen Operationen *rückzuentwickeln* und die vollständige E/A-Aktion abzuleiten. Dies hat sich in der Praxis als äußerst schwierig erwiesen.

### Virtualisierung auf dem Treiber-Level

Bei einer typischen E/A-Anforderung  wird ein Systemaufruf wie `read()` vom Betriebssystem in einen oder mehrere Aufrufe an die Gerätetreiberschnittstelle umgewandelt. Wenn der VMM den Aufruf des virtuellen Gerätetreibers abfangen kann, kann er die virtuellen Geräteinformationen in die entsprechenden physischen Geräteinformationen umwandeln und den Aufruf an ein Treiberprogramm für das physische Gerät umleiten. Dieses Schema ist unkompliziert und ermöglicht die Virtualisierung an einem natürlichen Punkt, erfordert jedoch, dass der VMM-Entwickler einige Kenntnisse des Gastbetriebssystems und seiner internen Gerätetreiberschnittstellen hat.

Dieser Ansatz erfordert auch, dass der VMM in einem nativen VM-System echte Gerätetreiber für jedes an das System angeschlossene Gerät hat. Dieses Problem kann vereinfacht werden, indem Treiber und die Treiberschnittstelle von einem bestehenden Betriebssystem *ausgeliehen* werden, wie im nächsten Abschnitt beschrieben, die Virtualisierung auf der Systemaufruf-Ebene stattfindet.

### Virtualisierung auf der Systemaufruf-Ebene

Theoretisch könnte der Virtualisierungsprozess effizienter gemacht werden, indem die anfängliche E/A-Anforderung an der Betriebssystem-Schnittstelle (der ABI) abgefangen wird. Dann könnte die gesamte E/A-Aktion vom VMM durchgeführt werden. Um dies zu erreichen, müsste der VMM jedoch ABI-Routinen haben, welche die für den Benutzer verfügbaren ABI-Routinen nachbilden. Diese Routinen wären für jeden Typ von Gastbetriebssystem unterschiedlich. Das Schreiben der ABI-Emulationsroutinen müsste Teil der VMM-Entwicklungsaufgabe sein und würde ein viel breiteres Wissen über die Interna des Gastbetriebssystems erfordern als das Schreiben von Treibern. Darüber hinaus müssten alle Interaktionen zwischen den ABI-Emulationsroutinen und anderen Teilen des Gastbetriebssystems getreu nachgebildet werden.

### Paravirtualisierung von Geräte-Treibern

Heute unterstützen die meisten virtuellen Maschinen und Hypervisoren Paravirtualisierung für E/A Geräte. Die zuvor beschriebenen Mechanismen sind in der Regel Methoden für die vollständige Virtualisierung von E/A-Geräten. Bei der vollständigen Virtualisierung ist der Gast nicht darüber informiert, dass er virtualisiert wird, und es sind keine Änderungen erforderlich, um in dieser Konfiguration zu arbeiten. Im Gegensatz dazu ist das Gastbetriebssystem bei der Paravirtualisierung nicht nur darüber informiert, dass es auf einem Hypervisor läuft, sondern enthält auch Code, um die Übergänge zwischen Gast und Hypervisor effizienter zu gestalten.

Bei der vollständigen Virtualisierung muss der Hypervisor die Gerätehardware wie oben beschrieben emulieren. Obwohl die Emulation auf dieser Abstraktionsebene sauber ist,  ist sie auch ineffizient und kompliziert. Im Para-Virtualisierungs-Schema können der Gast und der Hypervisor kooperativ arbeiten, um diese Emulation effizient zu gestalten. Der Nachteil des Para-Virtualisierungsansatzes ist, dass das Betriebssystem darüber informiert ist, dass es virtualisiert wird und Modifikationen erfordert, um zu funktionieren.

:::{figure} Bilder/paravirtualisierung_von_geraetetreibern.drawio.pdf
:width: 80%
:label: fig:ch2:paraEA

Para-Virtualisierung von Gerätetreibern
:::

Die rechte Seite von Abbildung {ref}`fig:ch2:paraEA` zeigt den Fall der Para Virtualisierung für E/A-Geräte. Hier ist das Gastbetriebssystem darüber informiert, dass es auf einem VMM läuft und enthält Treiber, die als *Front-End* fungieren. Der VMM implementiert die Back-End-Treiber für die jeweilige Geräteemulation. Die Idee von Paravirtualisieung ist nun, dass die Front-End Treiber in der virtuellen Maschine direkt mit den Back-End-Treibern des VMM kommuniziert. Der Hypervisor kommuniziert dann entweder direkt mit den Treibern des Hosts oder gibt die E/A-Anfragen an das Hostsystem weiter.

### VirtIO

Der bekannteste und am weiten verbreitete Standard für die Para-Virtualisierung von E/A Geräten ist *VirtIO*, das heute in vielen Implementierungen von virtuellen Maschinen und Hypervisoren verwendet wird.

Die in den vorherigen Abschnitten eingeführten Front-End- und Back-End-Treiber sind der Ort, an dem VirtIO ins Spiel kommt, indem es eine *standardisierte Schnittstelle* für die Entwicklung von emuliertem Gerätezugriffen bereitstellt, um die Wiederverwendung von Code zu fördern und die Effizienz zu steigern. Die Architektur von VirtIO besteht aus drei Hauptteilen: Front-End-Treibern, Back-End-EmuGeräten und den VirtQueues und VRings. In Abbildung {ref}`fig:ch2:enter-label` können wir sehen, wo sich jeder Teil in einer typischen Host- und Gastkonfiguration mit VirtIO befindet.{cite}`virtI0`

:::{figure} Bilder/virtio_mit_zwei_beispieltreibern.drawio.pdf
:label: fig:ch2:enter-label

VirtIO mit zwei Beispiel-Treibern
:::

**VirtIO-Treiber (Front-End):** In einer typischen Host- und Gastkonfiguration mit VirtIO befinden sich die VirtIO-Treiber im Kernel des Gasts. Im Gastbetriebssystem wird jeder VirtIO-Treiber als Kernelmodul betrachtet. Die Kernaufgaben eines VirtIO-Treibers sind:

[4]- Annahme von E/A-Anforderungen von Prozessen innerhalb der VM
- Übertragung dieser E/A-Anforderungen an das entsprechende Back-End-VirtIO-Device
- Abruf abgeschlossener Anforderungen vom VirtIO-Geräte-Gegenstück

Wir wollen dies an einem Beispiel verdeutlichen: Die E/A-Anforderung von `virtio-scsi` könnte darin bestehen, dass ein Benutzer oder eine Benutzerin ein Dokument aus dem Speicher abrufen möchte. Der `virtio-scsi`-Treiber akzeptiert die Anforderung, das Dokument abzurufen und sendet die Anforderung an das `virtio-scsi` emulierte Gerät (EmuGerät, Back-End). Sobald das `VirtIO`-Device die Anforderung abgeschlossen hat, wird das Dokument dem VirtIO-Treiber zur Verfügung gestellt. Der VirtIO-Treiber ruft das Dokument ab und stellt es der Benutzerin oder dem Benutzer zur Verfügung.

**VirtIO-EmuGerät (Back-End)**: In einer typischen Host- und Gastkonfiguration mit VirtIO befinden sich die VirtIO-EmuGeräte im VMM.  Die Hauptaufgaben eines VirtIO-EmuGerätes sind:
- Annahme von E/A-Anforderungen vom entsprechenden Front-End-VirtIO-Treiber
- Bearbeitung der Anforderung durch Auslagern der E/A-Operationen auf die physische Hardware des Hosts
- Bereitstellung der verarbeiteten angeforderten Daten für den VirtIO-Treiber

Zurück zum Beispiel mit virtio-scsi: Der virtio-scsi-Treiber benachrichtigt das emulierte Gerät (EmuGerät), welches im Hypervisor implementiert ist,  und teilt mit, dass er das angeforderte Dokument im Speicher auf der tatsächlichen physischen Hardware abrufen soll. Das virtIO-scsi-EmuGerät akzeptiert diese Anforderung und führt die notwendigen Aufrufe durch, um die Daten von der physischen Hardware abzurufen. Schließlich stellt das EmuGerät die Daten dem Treiber zur Verfügung, indem es die abgerufenen Daten in eine gemeinsame VirtQueue legt.

**VirtQueues:** Der letzte Bestandteil der VirtIO-Architektur sind die sogenannten *VirtQueues*. Diese Datenstrukturen unterstützen Emulationsgeräte und Treiber dabei, ihre Operationen durchzuführen und Daten auszutauschen.

VirtQueues werden im physischen Speicher des Gastes *gemeinsam* angelegt, was bedeutet, dass sowohl der VirtIO-Treiber als auch das Emulationsgerät auf dieselbe Speicherregion im RAM zugreifen. Anders ausgedrückt: Die VirtQueues von Treiber und Emulationsgerät sind keine getrennten Speicherbereiche, die synchronisiert werden müssen, sondern eine gemeinsame Datenstruktur, auf die beide zugreifen können.

Es gibt viele Unklarheiten in der Beschreibung einer VirtQueue. Einige verwenden den Begriff synonym mit *VRings* (oder virtio-rings), während andere zwischen beiden unterscheiden. Dies liegt daran, dass VRings das zentrale Element der VirtQueues bilden. VRings sind die eigentlichen Datenstrukturen, die den Datenaustausch zwischen einem VirtIO-Gerät und einem Treiber ermöglichen. In diesem Text werden wir beide Begriffe getrennt behandeln, da eine VirtQueue mehr umfasst als nur die VRings.

Eine VirtQueue ist eine Warteschlange, ein Puffer, der vom Gast bereitgestellt wird, um vom Host verarbeitet zu werden. Jeder Puffer ist ein Scatter-Gather-Array[^3], das aus lesbaren und beschreibbaren Abschnitten besteht. Die Struktur der Daten hängt dabei vom jeweiligen Gerätetyp ab. Zudem ist die Organisation einer VirtQueue spezifisch für das Betriebssystem des Gasts.

Wie bereits erwähnt, sind VRings das zentrale Element der VirtQueues und stellen die Kerndatenstrukturen dar, die die tatsächlichen Daten zur Übertragung enthalten. Sie werden als *Ringe* bezeichnet, da sie im Wesentlichen ein Array sind, das nach dem letzten Eintrag wieder zum Anfang zurückkehrt – also ein Ringpuffer. Manchmal werden sie auch als *Areas* bezeichnet, wir verwenden hier jedoch weiterhin den Begriff *VRing*.

Jede VirtQueue kann bis zu drei Arten von VRings  haben, auf die wir im folgenden genauer eingehen werden:

- Available Ring (Treiberbereich)
- Used Ring (EmuGerät Bereich)
- Descriptor Ring (Deskriptorbereich):

**Der Descriptor Ring** (oder Deskriptortabelle, Deskriptorbereich) ist im Wesentlichen ein zirkuläres Feld von Deskriptoren, wobei ein Deskriptor eine Datenstruktur ist, die einen Datenpuffer beschreibt. Ein Deskriptor enthält folgende Informationen über seinen Datenpuffer:
- `addr`: Gast-reale Adresse
- `len`: Länge des Datenpuffers
- `flags` Flags (NEXT, WRITE, INDIRECT)
- `next`: Index (im Deskriptor-Ring) des nächsten verknüpften Deskriptors

> **Flags und Deskriptoren in VirtIO**

Flags informieren das EmuGerät darüber, ob  1. **a)** im nächsten Deskriptor weitere zugehörige Daten vorhanden sind *(NEXT)*,
2. **b)** dieser Puffer nur beschrieben, aber vom Treiber gelesen werden kann *(WRITE)*, oder
3. **c)** der Puffer eine indirekte Deskriptortabelle enthält *(INDIRECT)*.

Auf indirekte Deskriptortabellen werden wir hier nicht weiter eingehen.

Das *NEXT*-Flag wird gesetzt, wenn Daten im Puffer des aktuellen Deskriptors im Puffer des *nächsten* Deskriptors fortgesetzt werden. Wenn ein oder mehrere Deskriptoren auf diese Weise verknüpft sind, spricht man von einer *Deskriptorverkettung*. Das *Next*-Feld bezieht sich auf den Index (im Deskriptor-Ring) des nächsten verknüpften Deskriptors.

Es ist zu beachten, dass Deskriptorverkettungen sowohl aus beschreibbaren als auch aus nur lesbaren Deskriptoren bestehen können.

Nur der Treiber kann Deskriptoren in den Deskriptor-Ring einfügen (schreiben). Ein emuliertes Gerät kann nur auf einen beschreibbaren Puffer zugreifen, wenn das Flag des Deskriptors anzeigt, dass der Puffer schreibbar ist (d.h. das *WRITE*-Flag gesetzt ist). Wenn der Puffer nur lesbar ist (das *WRITE*-Flag nicht gesetzt wurde), kann der Treiber in den Puffer schreiben, aber das emulierte Gerät kann ihn nur lesen. Dadurch, dass entweder nur gelesen oder geschrieben werden kann, wird die Synchronisation vereinfacht.

Dieses Konzept wollen wir anhand eines Beispiels, dargestellt in Abbildung {ref}`fig:ch2:descriptor` , näher erläutern.

In Abbildung {ref}`fig:ch2:descriptor`  sehen wir einen Deskriptor-Ring mit vier Deskriptor-Einträgen, von denen zwei miteinander verkettet sind. Der erste Deskriptor-Eintrag bei Index {0} zeigt, dass der Datenpuffer bei der Gast-Realen Addresse (GRA) von $0x600$ liegt, sein Datenpuffer ist $0x100$ Bytes lang und er ist als schreibbar für das EmuGerät (W) markiert. Wir wissen, dass dieser Eintrag nicht der Kopf einer Deskriptor-Kette ist, da kein Next-Flag vorhanden ist und das Next-Feld auf 0 gesetzt ist.

:::{figure} Bilder/beispiel_deskriptortabelle.drawio.pdf
:width: 80%
:label: fig:ch2:descriptor

Beispiel einer Deskriptor-Tabelle
:::

Der zweite Deskriptor-Eintrag ({1}) zeigt, dass sein Datenpuffer bei  $0x810$ liegt, mit einer Datenpufferlänge von $0x200$ Bytes, und als beschreibbar für das emulierte Gerät markiert ist. Auch das Next-Flag ist gesetzt, also ist dieser Deskriptor der Kopf einer Deskriptor-Kette. Das Next-Feld zeigt an, dass der nächste Deskriptor in dieser Kette bei Index {2} des Deskriptor-Rings liegt.

Der Datenpuffer des dritten Deskriptor-Eintrags ({2}) setzt sich bei GRA $0xA10$ für weitere $0x200$ Bytes fort, und der Puffer ist ebenfalls für das EmuGerät schreibbar. Die Deskriptor-Kette endet hier, da kein Next-Flag gesetzt ist.

Schließlich zeigt der vierte Deskriptor-Eintrag ({3}), dass sein Datenpuffer bei GRA $0x525$ liegt, mit einer Datenpufferlänge von $0x50$ Bytes, und keine Flags gesetzt sind ( nur lesbar durch das EmuGerät, keine Deskriptor-Kette).
In einem Deskriptor-Ring dürfen GRA und Länge eines Puffers nicht mit dem Speicherbereich eines anderen Eintrags überlappen. Die GRA des Anfangs des nächsten Puffers muss aber nicht unbedingt höher sein als die des vorherigen (z. B. Deskriptor-Eintrag {3}).

**Available Ring (Treiberbereich):**
Der Available Ring (oder *avail ring*, Treiberbereich) ist ein zirkuläres Array von Verweisen auf *verfügbare* Deskriptoren im Deskriptor-Ring. Mit anderen Worten: Jeder Eintrag im Available Ring verweist auf einen Deskriptor (oder den Kopf einer Deskriptor-Kette) im Deskriptor-Ring, den der Treiber *bereitgestellt* hat, damit er vom EmuGerät gelesen werden kann.

Zusätzlich zum Available Ring Array besteht der Available Ring aus den folgenden Feldern:

- `flags`: Konfigurationsflags
- `idx`: Index des nächsten verfügbaren Eintrags im Available Ring
- `ring[]`: Das eigentliche Available-Ring-Array

Das `flags`-Feld repräsentiert die Konfiguration des Available Rings sowie einige seiner Operationen, auf die wir hier nicht näher eingehen. Das `idx`-Feld zeigt den Index des nächsten verfügbaren Eintrags an, in dem der Treiber den nächsten Verweis auf einen Deskriptor (oder den Kopf einer Deskriptor-Kette) einfügen kann. Schließlich repräsentiert das `ring`-Feld das eigentliche Available-Ring-Array, in dem die Verweise auf den Deskriptor-Ring vom Treiber gespeichert werden.

:::{figure} Bilder/available_ring_ohne_eintraege.drawio.pdf
:width: 50%
:label: fig:ch2:avail1

Available Ring ohne Einträge
:::

Nur der Treiber kann den Available Ring konfigurieren und Einträge hinzufügen, während das entsprechende EmuGerät nur daraus lesen kann. Zu Beginn, bevor der Treiber seinen ersten Eintrag zum Available Ring hinzufügt, sieht der Available Ring (ohne Flags) etwa wie in Abbildung {ref}`fig:ch2:avail1` aus.

In Abbildung {ref}`fig:ch2:avail1` sehen wir einen Available Ring ohne Einträge und ohne gesetzte Flags. Der Index (`idx`) ist 0, da der nächste verfügbare Eintrag im Available-Ring-Array `ring{0\`} ist.

Nun, unter Verwendung der Abbildung {ref}`fig:ch2:descriptor` als unseren Deskriptor-Ring, nehmen wir an, dass der Treiber den ersten Deskriptor-Eintrag im Deskriptor-Ring hinzufügt (oder verfügbar macht). Der Available Ring würde dann wie in Abbildung {ref}`fig:ch2:avail2` aussehen.

:::{figure} Bilder/available_ring_mit_einem_eintrag.drawio.pdf
:label: fig:ch2:avail2

Available Ring mit einem Eintrag
:::

Hier sehen wir, dass der Treiber den ersten Deskriptor-Eintrag verfügbar gemacht hat, indem er den Index der Deskriptor-Tabelle zum ersten verfügbaren Eintrag im Available Ring (`ring[0]`) hinzugefügt hat. Wir sehen auch, dass idx jetzt 1 ist, da `ring[1]` jetzt der nächste verfügbare Eintrag im Ring ist. In diesem Zustand ist nur der erste Eintrag des Deskriptor-Rings für das EmuGerät lesbar.

Nehmen wir nun an, der Treiber fügt den nächsten Deskriptor-Eintrag zu seinem Available Ring hinzu. Der nächste Deskriptor-Eintrag  ist der Kopf einer Deskriptor-Kette. Der Available Ring würde dann wie in Abbildung {ref}`fig:ch2:avail3` aussehen.

:::{figure} Bilder/available_ring_mit_zwei_eintraegen.drawio.pdf
:label: fig:ch2:avail3

Available Ring mit zwei Einträgen
:::

Der Treiber hat so den zweiten und dritten Deskriptor-Eintrag verfügbar gemacht hat (verkettete Deskriptoren). Jetzt verweist `ring[1]` auf den Kopf einer Deskriptor-Kette und gibt so dem EmuGerät Zugriff auf alle verknüpften Deskriptoren. Der idx-Wert ist auf $2$ gesetzt, da `ring[2]` jetzt der nächste verfügbare Eintrag im Available Ring ist.

Schließlich nehmen wir an, der Treiber fügt den nächsten Deskriptor-Eintrag zum Available Ring hinzu. Nun sieht der Available Ring wie in Abbildung {ref}`fig:ch2:avail4` aus.

:::{figure} Bilder/available_ring_mit_drei_eintraegen.drawio.pdf
:label: fig:ch2:avail4

Available Ring mit drei Einträgen
:::

Hier sehen wir, dass der Treiber den vierten Deskriptor-Eintrag verfügbar gemacht hat, indem er dessen Deskriptor-Ring-Index zum nächsten verfügbaren Eintrag im Available Ring `ring[2]` hinzugefügt hat. Der Deskriptor-Ring-Index ist $3$, da `ring[1]` sowohl die Deskriptor-Ring-Indizes 1 und 2 (verkettet) enthält. Schließlich ist der idx-Wert des Available Rings jetzt $3$, da der nächste verfügbare Eintrag im Available Ring `ring[3]` ist.

Nur der Treiber kann Deskriptor-Einträge und Einträge im Available Ring zu den Deskriptor- und Available-Rings hinzufügen.  Das EmuGerät kann  nicht auf die Deskriptoren und die dort beschriebenen Puffer zugreifen, bis der Treiber den entsprechenden Deskriptor-Ring-Index in den Available Ring einfügt hat.

**Used Ring (Device-Bereich):**
Nun fehlt noch, wie das EmuGerät dem Treiber Rückmeldung geben kann. Dies geschieht mit Hilfe des Used Rings.
Der Used Ring ist dem Available Ring ähnlich, außer dass es sich um ein zirkuläres Array von Verweisen auf *benutzte* Deskriptor-Einträge im Deskriptor-Ring handelt (d.h. das EmuGerät hat den Datenpuffer eines Deskriptors geschrieben oder gelesen).

Die folgenden Felder bilden den Used Ring:
- `flags:` Konfigurationsflags
- `idx:` Index des nächsten verfügbaren Eintrags im Used Ring
- `ring[]:` das  Used-Ring-Array (von Datenpaarstrukturen)
- `id:` Index des Deskriptor-Rings, auf den sich dieses Element bezieht
- `len:` Länge der Daten, die in den Puffer des (der) Deskriptors (Deskriptoren) geschrieben wurden

Im Gegensatz zum Available-Ring-Array sind die Einträge im Used Ring Paare von Daten (dargestellt als "used element"-Struktur), die erstens den Index (id) eines Deskriptors (oder Kopf einer verketteten Deskriptorenliste) im Deskriptor-Ring beschreiben, der auf verwendete (gelesene oder geschriebene) Puffer verweist, und zweitens die gesamte Länge der Daten, die in den Puffer eines Deskriptors geschriebene wurde (len) (oder die gesamte geschriebene Länge der Daten in allen Puffern in einer Deskriptor-Kette).

Ähnlich wie beim Available Ring verwendet auch der Used Ring die Felder `flags` und `idx`. Das Index-Feld ist das gleiche wie das Index-Feld für den Available Ring, nur dass es für den Used Ring den nächsten verfügbaren Eintrag im Used-Ring-Array darstellt.

Im Gegensatz zum Available Ring kann nur das EmuGerät den Used Ring konfigurieren und Einträge hinzufügen, während der entsprechende Treiber nur daraus lesen kann.

Zu Beginn, bevor das Gerät mit der Verarbeitung von Daten aus dem Available Ring beginnt, würde der Used Ring (ohne Flags) wie in Abbildung {ref}`fig:ch2:usedl1` aussehen.

:::{figure} Bilder/used_ring_zu_beginn.drawio.pdf
:width: 50%
:label: fig:ch2:usedl1

Used Ring zu Beginn
:::

Hier sehen wir einen leeren Used Ring mit dem nächsten verfügbaren Used-Ring-Index (idx), der auf 0 für ring[0] gesetzt ist.

Schauen wir nun, was passiert, wenn das EmuGerät die Verarbeitung des ersten Available-Ring-Eintrags abschließt und einen Eintrag zu seinem Used Ring hinzufügt. Erinnern wir uns daran, dass der Datenpuffer des ersten Deskriptors als schreibbar für das EmuGerät markiert war. Nehmen wir also an, das EmuGerät hat $0x50$ Bytes in den  Puffer des Deskriptors geschrieben. Der resultierende Used Ring würde dann aussehen, wie in Abbildung {ref}`fig:ch2:usedl2`.

:::{figure} Bilder/used_ring_nach_erster_nutzung.drawio.pdf
:label: fig:ch2:usedl2

Used Ring, nachdem der erste Puffer durch das Gerät genutzt wurde
:::

In der Abbildung sehen wir das Datenpaar des Used-Ring-Eintrags: $0 \mid 0x50$. Die $0$ repräsentiert den Index im Deskriptor-Ring, an welcher das EmuGerät den Datenpuffer des Deskriptors verwendet hat (in diesem Fall beschrieben hat). Die $0x50$ (len) ist die Anzahl der in den Datenpuffer des Deskriptors geschriebenen Bytes. Schließlich wird der `idx` des Used Rings auf $1$ gesetzt, da dies nun der nächste verfügbare Eintrag im Used Ring ist.

:::{figure} Bilder/used_ring_nach_deskriptorkettennutzung.drawio.pdf
:label: fig:ch2:usedl3

Used Ring nachdem die Deskriptor-Kette durch das Gerät genutzt wurde.
:::

Schauen wir nun, wie der nächste Eintrag im Used Ring aussieht, nachdem das Gerät den zweiten Available-Ring-Eintrag verarbeitet hat. Erinnern wir uns daran, dass der zweite Eintrag des Available Rings auf eine Deskriptor-Kette verweist, bei der beide Deskriptoren schreibbar durch das EmuGerät sind. Nehmen wir außerdem an, das Gerät hat $0x200$ Bytes in den Datenpuffer des ersten Deskriptors und $0x150$ Bytes in den Datenpuffer des zweiten Deskriptors geschrieben. Der resultierende Used Ring ist in Abbildung {ref}`fig:ch2:usedl3` dargestellt.

Hier sehen wir, wie ein Used-Ring-Eintrag bei einer Deskriptor-Kette mit mehreren beschriebenen Datenpuffern aussieht. Der Index eines Used-Ring-Eintrags verweist immer entweder auf einen einzelnen Deskriptor oder auf den Kopf einer Deskriptor-Kette. In diesem Fall verweist used `ring[1]` auf den Kopf der Deskriptor-Kette im Deskriptor-Ring bei Index $1$.

Die Länge im Used-Ring-Eintrag für eine Deskriptor-Kette stellt die Gesamtanzahl der in jeden der verketteten Deskriptor-Datenpuffer geschriebenen Bytes dar. Da das EmuGerät $0x200$ Bytes in den Datenpuffer des ersten verketteten Deskriptors und $0x150$ Bytes in den Datenpuffer des zweiten verketteten Deskriptors geschrieben hat, beträgt die insgesamt geschriebene Länge über alle verketteten Deskriptoren $0x350$.

Zum Schluss lassen wir das Gerät den dritten Eintrag des Available Rings verarbeiten und seinen entsprechenden Used-Ring-Eintrag hinzufügen. Der dritte Eintrag des Available Rings verweist auf einen Deskriptor ohne Flags, was bedeutet, dass es sich um einen einzelnen Deskriptor handelt und sein Datenpuffer für das Gerät schreibgeschützt ist. Der Used Ring würde dann wie in Abbildung {ref}`fig:ch2:usedl4`  aussehen

:::{figure} Bilder/used_ring_nach_letzter_eintrag_nutzung.drawio.pdf
:label: fig:ch2:usedl4

Used Ring nachdem  der letzte Eintrag verwendet wurde
:::

Hier sehen wir, wie ein Used-Ring-Eintrag bei einem einzelnen schreibgeschützten Deskriptor aussehen würde. Die Länge ist $0x0$  einfach weil nichts in diesen Puffer geschrieben wurde (da er für das Gerät nur lesbar ist). Schließlich ist, wie erwartet, der Index im Used-Ring-Eintrag hier 3, da der Index 2 des Deskriptor-Rings Teil einer Deskriptor-Kette war.

Über diese Ringe können nun der Treiber in der virtuellen Maschine und das emulierte Gerät im Hypervisor miteinander kommunizieren. Welche Daten genau ausgetauscht haben, hängt dabei natürlich von dem spezifischen Gerät ab. VirtIO bietet lediglich einen Standard, wie diese Daten ausgetauscht werden können. Inzwischen werden viele weitere Standards für verschiedene Arten von Geräten festgelegt. Dies macht es Entwicklern und Entwicklerinnen leichter, Para-Virtuelle Unterstützung für ihr Gerät zu erhalten.

Eine andere Form der Para-Virtualsiserung kennen sie vielleicht von VirtualBox: die GuestAdditions. Das sind spezielle Treiber, die sie innerhalb der Virtuellen Maschine installieren können und die eine effizientere Benutzung  von E/A-Geräten erlauben.

## Beispiel: Xen Virtuelle Maschine mit ARM

Wir wollen uns einige der bisher besprochenen Punkte zum Abschluss dieses Kapitels einmal in der Praxis anschauen. Dafür betrachten wir den Typ-1-Hypervisor Xen.{cite}`Xen` Einen besonderen Blick wollen wir dabei auf den Support von ARM für XEN werfen. Zwar ist Intel die am weitesten verbreitete Architektur, jedoch wird ARM auch immer bedeutender und hat einige interessante Erweiterungen implementiert, die speziell für die Virtualisierung spannend sind.

### Xen Hypervisor
Xen ist ein Typ-1-Hypervisor, welcher nur eine minimale Menge an Hardwareunterstützung direkt im Hypervisor implementiert. Stattdessen wird eine spezielle privilegierte VM, genannt *Dom0*, ausgeführt, die ein bestehendes Betriebssystem wie Linux betreibt und alle vorhandenen Gerätetreiber für dieses Betriebssystem verwendet. Xen nutzt dann Dom0, um Ein-/Ausgaben mit vorhandenen Gerätetreibern im Namen normaler VMs, auch bekannt als `DomUs`  durchzuführen. Dies ist auch in Abbildung {ref}`fig:ch2:xen` dargestellt.

:::{figure} Bilder/xen_hypervisor.drawio.pdf
:width: 90%
:label: fig:ch2:xen

Xen Hypervisor
:::

Übergänge von einer VM zum Hypervisor erfolgen immer dann, wenn der Hypervisor die Systemkontrolle übernimmt, wie zum Beispiel bei der Verarbeitung von Unterbrechungen oder Ein-/Ausgaben. Der Hypervisor kehrt zur VM zurück, sobald er seine Arbeit bei der Verwaltung der Hardware abgeschlossen hat, sodass die Arbeiten in den VMs weiterhin ausgeführt werden können. Die Kosten solcher Übergänge sind reiner Overhead und können erhebliche Latenzzeiten in der Kommunikation zwischen dem Hypervisor und der VM verursachen. Ein primäres Ziel bei der Gestaltung sowohl der Hypervisor-Software als auch der Hardwareunterstützung für die Virtualisierung ist es, die Häufigkeit und die Kosten von Übergängen so weit wie möglich zu reduzieren.
### ARM Virtualisierbarkeit

Früher war die ARM-Architektur nicht (effizient) virtualisierbar. Sie enthielt  sensitive, unprivilegierte Anweisungen, die die Kriterien von Popek und Goldberg für strikte Virtualisierung verletzten. Diese Anweisungen betrafen Benutzerregister, Statusregister und Speicherzugriffe, die vom CPU-Modus abhängen, wie in Tabelle {ref}`ch2:tab:arm` aufgeführt {cite}`Dall2018TheDI`.

(ch2:tab:arm)=
**ARM: Sensitive, aber nicht privilegierte Instruktionen**

| **Beschreibung** | **Instruktion** |
| --- | --- |
| Load/Store Multiple (User registers) | LDM (User registers), STM (User registers) |
| Status registers | CPS, MRS, MSR, RFE, SRS, LDM (Exception return) |
| Data processing | ADCS, ADDS, ANDS, BICS, EORS, MOVS, MVNS, ORRS, RSBS, RSCS, SBCS, SUBS |
| Load/Store Unprivileged | LDRBT, LDRHT, LDRSBT, LDRSHT, LDRT, STRBT, STRHT, STRT |

Diese spezifischen Anweisungen wurden für ARMv6 identifiziert, sind aber auch in anderen Versionen der Architektur vorhanden. Beispielsweise ähnelt ARMv7 in dieser Hinsicht ARMv6. Ähnliche problematische Anweisungen finden sich auch in der ARM-Architektur, ARMv8. Virtualisierungsbemühungen für ältere Versionen von ARM verwendeten oft einen (leichten) paravirtualisierten Ansatz, bei dem die oben beschriebenen Anweisungen durch Traps oder Hypercalls ersetzt wurden. Mit ARMv8 wurden jedoch die ARM-Virtualisierungserweiterungen eingeführt, die eine vollständige Virtualisierung mit einem unveränderten Betriebssystem ermöglichen.

### ARM Virtualization Extensions

Um Hypervisoren zu ermöglichen, VMs effizient mit unveränderten Gast-Betriebssystemen auszuführen, hat ARM Hardware-Virtualisierungserweiterungen eingeführt, um die oben beschriebenen Einschränkungen zu überwinden.

Die ARM-Virtualisierungserweiterungen fügen ein neues CPU-Privilegierungslevel hinzu, *EL2*, das zusätzlich zu den vorhandenen Ebenen *EL0* (Benutzer) und *EL1* (Kernel) existiert. Software, die in *EL2* läuft, soll dabei virtuelle Maschinen verwalten, damit die VMs ansonsten so arbeiten, als ob sie direkt auf der physischen Maschine laufen, während sie vom Rest des Systems isoliert bleiben. Der  Hypervisor läuft also in *EL2* , überwacht die virtuellen Maschinen und übergibt die Kontrolle an die VMs, wenn diese ausgeführt werden. Die VM läuft in *EL0* (Benutzer) und *EL1* (Kernel der VM), bis eine Bedingung eintritt, die das Eingreifen des Hypervisors erfordert. Die Hardware löst dann einen *Trap* nach *EL2* aus und übergibt die Kontrolle an den Hypervisor. Sobald dieser seine Aufgaben erledigt hat, kehrt die Steuerung zurück zur VM. Wenn die Virtualisierungsfunktionen deaktiviert sind, verhält sich die Software in *EL1* und *EL0* wie auf einem nicht-virtualisierten System, das vollen Hardware-Zugriff erlaubt {cite}`7551402`.

Die Architektur der Virtualisierungserweiterungen erfüllt das *Popek-Goldberg-Theorem*, jedoch in einer abgeänderten Form. Anstatt nur zwei möglicher Privilegienstufen für Instruktionen hat ARM einen neuen privilegierten Modus (EL2) eingeführt, der oberhalb der bisherigen CPU-Privilegierungsebenen arbeitet. Dies gewährleistet die Rückwärtskompatibilität zu älteren Versionen der ISA.  Aus diesem Grund kann man das Theorem auch folgendermaßen Umformulieren: In einer Architektur mit einem separaten Hypervisor-Modus kann ein Virtual Machine Monitor (VMM) gebaut werden, wenn alle sensiblen Instruktionen im Hypervisor-Modus ausgeführt werden. Wenn diese Anweisungen im Nicht-Hypervisor-Modus ausgeführt werden, kommt es zu einem *Trap* in den Hypervisor-Modus {cite}`Dall2018TheDI`.

> **Speichervirtualisierung**

:::{figure} Bilder/ARMV_memory.drawio.pdf
:label: fig:ch2:armmemory

Speichervirtualisierung in ARM
:::

ARM bietet auch eine Unterstützung für Speichervirtualisierung, indem es Software in EL2 ermöglicht, auf eine Reihe von Seitentabellen (sogenannte Stage-2-Seitentabellen) zu verweisen, die verwendet werden, um die Sicht der VM auf physische Adressen in Maschinenadressen zu übersetzen. Wenn die Stage-2-Übersetzung aktiviert ist, definiert die ARM-Architektur drei Adressräume: virtuelle Adressen (VA), intermediäre physische Adressen (IPA) und physische Adressen (PA). Die Stage-2-Übersetzung, die in EL2 konfiguriert wird, übersetzt von IPAs zu PAs.

Abbildung {ref}`fig:ch2:armmemory` zeigt das vollständige Adressübersetzungsschema. Dabei werden drei Ebenen von Seitentabellen  für die Stage-1-Übersetzung von virtuellen zu Gast-physikalischen Adressen verwendet, und vier Ebenen von Seitentabellen werden für die Stage-2-Übersetzung von Gast- zu Host-physikalischen Adressen. Die Stage-2-Übersetzung kann vollständig aktiviert oder deaktiviert werden, indem ein Bit im  Hypervisor-Konfigurations-Register gesetzt wird.
Das Basisregister für die erste Ebene (L1) der Stage-2-Seitentabelle wird durch das *Virtualization Translation Table Base Register* (VTTBR) angegeben. Beide Register sind nur von EL2 aus konfigurierbar.

> **Interrupt Virtualisierung**

Die Virtualisierung von Interrupts kann sehr komplex sein.
Einige Interrupts könnten direkt vom Hypervisor verarbeitet werden. Andere Interrupts könnten von Geräten stammen, die einer virtuellen Maschine (VM) zugeordnet sind, und müssen von der Software innerhalb dieser VM behandelt werden. Es kann auch vorkommen, dass die VM, die von einem Interrupt betroffen ist, zu dem Zeitpunkt, an dem der Interrupt empfangen wird, nicht aktiv läuft.

Das bedeutet für ARM, dass Mechanismen erforderlich sind, um die Verarbeitung bestimmter Interrupts in EL2 durch den Hypervisor zu unterstützen. Außerdem werden Mechanismen benötigt, um andere Interrupts an eine bestimmte VM oder eine bestimmte virtuelle CPU (vCPU) innerhalb einer VM weiterzuleiten.

Um diese Mechanismen zu ermöglichen, unterstützt die ARM Virtualisierung-Erweiterung virtuelle Interrupts. Diese virtuellen Interrupts verhalten sich wie ihre physischen Gegenstücke, können jedoch nur während der Ausführung in EL0 und EL1 signalisiert werden. Es ist nicht möglich, einen virtuellen Interrupt während der Ausführung in EL2 oder EL3 zu empfangen. Kontrolliert werden alle Interrupts durch den  *GIC(Generic Interrupt Controller)*.

Schauen wir uns nun ein Beispiel an, das die Weiterleitung eines virtuellen Interrupts an eine vCPU zeigt. In diesem Beispiel betrachten wir ein physisches Peripheriegerät, das einer VM zugewiesen wurde, wie in der Abbildung {ref}`fig:ch2:armInterrups` dargestellt.

:::{figure} Bilder/ARMV_Interrupts.drawio.pdf
:label: fig:ch2:armInterrups

Ablauf eines Interrupts
:::

1. Das physische Peripheriegerät löst sein Interrupt-Signal im GIC (Generic Interrupt Controller) aus.
2. Der GIC generiert eine physische Interrupt-Ausnahme,  die  an EL2 weitergeleitet wird. Der Hypervisor identifiziert das Peripheriegerät und stellt fest, dass es einer VM zugewiesen wurde. Er prüft, an welche vCPU der Interrupt weitergeleitet werden soll.
3. Der Hypervisor konfiguriert den GIC so, dass der physische Interrupt als virtueller Interrupt an die vCPU weitergeleitet wird. Der GIC wird dann Interrupt Signal auslösen, aber der Prozessor wird dieses Signal ignorieren, solange er sich in EL2 befindet.
4. Der Hypervisor gibt die Kontrolle an die vCPU (zurück).
5. Sobald der Prozessor sich in der vCPU (EL0 oder EL1) befindet, kann der virtuelle Interrupt vom GIC übernommen werden.

> **Virtuelle Timer**

Schließlich bietet ARM einen virtuellen Timer, der von der VM konfiguriert werden kann, ohne dass ein Trap zum Hypervisor erforderlich ist. Wenn der virtuelle Timer jedoch abläuft, verursacht er einen physischen Interrupt, der vom Hypervisor behandelt und in einen virtuellen Interrupt umgewandelt werden muss. Dieser kann dann an die VM – wie oben beschrieben – weitergeleitet werden.

> **Xen für ARM**

Xen als Typ-1-Hypervisor-Design passt sich leicht an die ARM-Architektur an, indem der gesamte Hypervisor in EL2 läuft und der Benutzermodus und der Kernelmodus der VM in EL0 bzw. EL1 ausgeführt werden.
Xen verwendet einen zweistufigen Übersetzungsmechanismus, um  virtuellen Maschinen Speicher zuzuweisen. Außerdem nutzt Xen generische Timer, um Timer-Interrupts zu empfangen und zu injizieren, sowie um den Timer virtuellen Maschinen zugänglich zu machen. Darüber hinaus verwendet Xen den GIC (Generic Interrupt Controller), um Interrupts in die Gäste zu empfangen und zu injizieren.

Wie bereits oben beschrieben, delegiert  Xen E/A-Operationen  im Namen der normalen VMs - die auch als DomUs bekannt sind - an die privilegierte Domäne (Dom0). Dies erfolgt durch virtuelle Backend- und Frontend-Treiber, wie wir oben für virt-I/O beschreiben.  Die Backend-Treiber laufen in der privilegierten Domäne (Dom0) und verwalten die tatsächlichen physischen Hardware-Ressourcen.

[^1]: Wir haben im Deutschen computer mit Prozessor übersetzt, da das deutsche Wort Computer häufig deutlich mehr umfasst, es in diesem Fall aber vornehmlich um die CPU geht.
[^2]: Es gibt  einige Geräte, die eine direkte Interaktion im Benutzermodus ermöglichen, indem bestimmte Bereiche in den Adressraum des Benutzermodus abgebildet werden.  Wir werden sie hier nicht diskutieren, da diese eine besondere Herausforderung bei der Virtualisierung darstellen.
[^3]: Ein Scatter-Gather Array ist eine Datenstruktur, um Daten effizient zwischen nicht zusammenhängenden Speicherbereichen und einem zusammenhängenden Speicherbereich zu übertragen. Beim Scatter werden Daten aus einem zusammenhängenden Block in mehrere verstreute Ziele verteilt, während beim Gather Daten aus verstreuten Quellen in einem zusammenhängenden Ziel gesammelt werden.
