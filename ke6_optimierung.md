# Dynamische Binäre Optimierung
Nach der Gewährleistung von Kompatibilität ist die Leistungsfähigkeit einer der wichtigsten Aspekte bei der Umsetzung virtueller Maschinen. In diesem Kapitel steht die Verbesserung der Ausführungsperformance im Fokus als Fortsetzung der vorherigen beiden Kapitel, die sich mit der Basisemulation beschäftigt haben.

Im Vergleich zur Interpretation bietet bereits eine einfache Binärübersetzung einen deutlichen Geschwindigkeitsvorteil. Darüber hinaus können durch zusätzliche Optimierungen auf dem übersetzten Code weitere Leistungsgewinn erzielt werden.

(fig:ch5:noopt1)=
**Beispiel einer einfachen Codeoptimierung für übersetzten RISC-V Code**

{

```{code-block} text
addq %rdx, 4(%rax)  # Addiere den Wert von %rdx
                    # zu der Speicherstelle [rax + 4]
movq 4(%rax), %rdx  # Lade den Wert von [rax + 4]
                    # in das Register %rdx
```

}

{`(a) Originaler x86 Code`}
{

```{code-block} text
addi t1, s4, 4      # Addiert 4 zu s4 (rax)
add t1, t1,s2       # Addiert s2 und t1 (rax+4)
ld   t2, 0(t1)      # Lädt den Wert an t1 in t2
add s7, s7,t2       # Addiert den gelesenen Wert zu rdx
addi t1, s4, 4      # Addiert erneut 4 zu s4 (rax)
add t1, t1, s2      # Addiert s2 und t1 (rax+4)
sd s7, 0(t1)        # speichert den Wert an der Adresse
```

}

{`b) Naiv übersetzter RISC-V Code` }

$\Downarrow$

{
```{code-block} text
addi t1, s4, 4      # Addiert 4 zu s4 (rax)
add t1, t1,s2       # Addiert s2 und t1 (rax+4)
ld   t2, 0(t1)      # Lädt den Wert an t1 in t2
add s7, s7,t2       # Addiert den gelesenen Wert zu rdx
sd s7, 0(t1)        # speichert den Wert an der Adresse
```
}
{`(c) Optimierter  RISC-V Code` }

In vielen virtuellen Maschinen werden zunächst einfache Optimierungen vorgenommen, um sogenannte *Unebenheiten* der direkten Binärübersetzung zu glätten. Solche Unebenheiten beschreiben z. B. doppelt vorkommende Instruktionen, welche durch die Übersetzung entstehen. Ein Beispiel: Eine naive Übersetzung der ersten beiden x86-64 Befehle aus Abbildung {ref}`ch4:fig:binary2`, hier erneut als Abbildung {ref}`fig:ch5:noopt1` gezeigt, ergibt sieben RISC-V-Instruktionen.

Eine einfache Optimierung, wie etwa die Eliminierung gemeinsamer Teilausdrücke (*Common Subexpression Elimination, CSE*), erkennt, dass jeweils zwei der generierten RISC-Befehle denselben Ausdruck `s4+4` bzw. `t1+s2` berechnen, sodass jeweils einer davon entfernt werden kann.

In einigen virtuellen Maschinen werden auch aggressivere Optimierungen eingesetzt, welche z.B. die Struktur des Programms ändern, um die Lücke zur nativen Ausführungsgeschwindigkeit weiter zu schließen, wobei eine vollständig vergleichbare Performance nur schwer erreichbar ist. Dennoch gibt es Anwendungsbereiche virtueller Maschinen, bei denen Optimierung sogar der Hauptgrund für den Einsatz der VM ist. Ein Beispiel dafür sind dynamische Binäroptimierer für dieselbe ISA, deren Ziel es ist, die Performance direkt auf der nativen Plattform zu verbessern, und zwar während das Programm ausgeführt wird.

:::{figure} Bilder/Optimierung1.drawio.pdf
:label: ch6:fig:opt1

Optimierung basierend auf Profilinformationen
:::

Fortgeschrittene Optimierungstechniken bilden oft größere Übersetzungsblöcke, die mehrere Basisblöcke umfassen und blockübergreifende Optimierungen ermöglichen. Dazu gehören nicht nur das Umordnen von Instruktionen, um die Pipeline moderner CPUs effizient nutzen zu können oder der Einsatz klassischer Compilertechniken (wie im Beispiel der *Common Subexpression Elimination*), sondern auch profildatenbasierte Optimierungen, bei denen zur Laufzeit gesammelte Informationen über das Programmverhalten verwendet werden.

Programmanalysen und -profile spielen eine zentrale Rolle für die Optimierung, sowohl für den Übergang zwischen verschiedenen Emulationsmodi, z. B. von Interpretation zu Übersetzung, als auch für gezielte Optimierungen im übersetzten Code. Daher werden wir uns in diesem Kapitel auch damit befassen wie diese Daten gewonnen werden können.

Ein wesentlicher Vorteil der  Optimierung zur Laufzeit  besteht darin, dass Profildaten zur Verfügung stehen, die beim ursprünglichen Kompilieren eines Programms noch nicht bekannt waren. Betrachten wir hierzu das Beispiel in Abbildung {ref}`ch6:fig:opt1`a. [^1] Hier wird Ziel-ISA-Code dargestellt, der aus Quell-ISA-Binärcode übersetzt wurde (der Quellcode selbst ist hier nicht dargestellt).

In diesem Beispiel wurden drei Basisblöcke (A, B und C) übersetzt. Nach Block A folgt, abhängig vom Ausgang einer bedingten Verzweigung, am Ende entweder  Block B oder C. Innerhalb von Block A wird ein neuer Wert in das Register R1 geschrieben, der später in Block B verwendet wird. Wenn jedoch die Verzweigung nach Block C führt, wird R1 direkt neu überschrieben, noch bevor eine Nutzung erfolgt.

Wenn eine Profilbildung zeigen würde,  dass der Sprung überwiegend in Richtung von Block C erfolgt, dann wäre die Zuweisung an R1 in Block A meist unnötig. Eine inter-Block-Optimierung kann diese Zuweisung daher aus Block A entfernen (siehe Abbildung {ref}`ch6:fig:opt1`b), wodurch die Ausführung beschleunigt wird, da eine unnötige Operation eingespart wird.

Für die seltenen Fälle, in denen doch Block B ausgeführt wird, muss der Optimierer einen sogenannten *Kompensationscode* vor dem Eintritt in Block B einfügen. Dieser stellt sicher, dass R1 korrekt gesetzt ist (Abbildung {ref}`ch6:fig:opt1`c).  Kompensationscode bezeichnet zusätzlichen Code, der eingefügt wird, um die korrekte Programmausführung nach einer Optimierung oder Transformation  sicherzustellen. Er kompensiert also Effekte, die durch die Optimierung entstehen, sodass semantisch wieder das ursprüngliche Verhalten garantiert ist.

Eine häufig eingesetzte Optimierungsstrategie basiert also darauf, mit Hilfe von Profilinformationen die vorherrschenden Ausführungspfade (d.h. die Ergebnisse von Verzweigungen und Sprüngen) zu ermitteln und diese gezielt zu optimieren. Dabei kann es notwendig sein, Instruktionen von einem Block in einen anderen zu verschieben, wie im obigen Beispiel gezeigt.

Zusätzlich zu solchen inter-Block-Optimierungen kann auch die Anordnung der Basisblöcke im Speicher verändert werden, sodass der am häufigsten genutzte Pfad linear im Speicher liegt. Dies kann die Effizienz erheblich verbessern, da so die Caches optimal genutzt werden können, z. B. indem ein Prefetcher [^2] den Cache ideal befüllen kann.

## Stufenweise Optimierung
Optimierung ist in der Regel eng mit dem Emulationsprozess verzahnt und Bestandteil eines stufenweisen Emulationsframeworks, wie es im vorherigen Kapitel eingeführt wurde. Ein solches Framework koordiniert verschiedene Emulationsstrategien und wechselt dynamisch zwischen ihnen, abhängig vom Laufzeitverhalten des Gastsystems.

Das Konzept der stufenweisen Emulation basiert auf einem Kompromiss zwischen schneller Startzeit und langfristiger Leistung. Einige Methoden ermöglichen einen schnellen Start, aber nur geringe Performance, während andere eine aufwendigere Initialisierung benötigen, dafür aber bei längerer Laufzeit effizienter sind.

:::{figure} Bilder/stufenweise.drawio.pdf
:label: ch6:fig:stufenweiseOpt

Ein stufenweises Optimierungssystem von einfacher Interpretation über die binärer Übersetzung  hin zu hoch optimierten übersetzten Blöcken
:::

Abbildung {ref}`ch6:fig:stufenweiseOpt` illustriert ein Beispiel mit drei Stufen:

Zunächst erfolgt die Emulation per Interpretation des Quell-Binärabbilds.
Gleichzeitig wird Profilinformation gesammelt, mit der sich häufig genutzte Codestellen identifizieren lassen.

Diese Hotspots werden anschließend binär übersetzt und als dynamische Basisblöcke  im Code-Cache abgelegt.

Mit zusätzlichen Profildaten können die Basisblöcke zu größeren Übersetzungsblöcken (sogenannte Superblöcke[^3]) zusammengefügt und weiter optimiert werden.

Der Optimierer kann während der weiteren Emulation immer wieder aufgerufen werden, um bereits gecachten Code noch weiter zu verbessern.

Um die verschiedenen Strategien der stufenweisen Emulation zu klassifizieren, kann man folgende vier Stufen unterscheiden:

- Interpretation
- Basisübersetzung von Basisblöcken (ggf. mit Blockverkettung)
- Optimierte Übersetzung größerer Blöcke
- Hochgradig optimierte Übersetzung mit umfangreichen Laufzeitprofilen

:::{figure} Bilder/Spektrum.drawio.pdf
:label: ch6:fig:specturm

Spektrum von Emulationstechniken und Leistungskompromissen
:::

Abbildung {ref}`ch6:fig:specturm`  zeigt diese Stufen im Vergleich, jeweils mit ihren typischen Startzeiten und Langzeitleistungseigenschaften. Höhere Optimierungsstufen erfordern aufwendigere Profilierung, sowohl hinsichtlich der Datenvielfalt, als auch des Erfassungsumfangs, was zusätzlichen Aufwand erzeugen kann.

## Dynamisches Programmverhalten und seine Ausnutzung

Beim Start der Emulation ist einer virtuellen Maschine die Struktur des zu emulierenden Programms nicht bekannt. Dennoch ist die Anwendung von Optimierungen für eine gute Performance essenziell. Diese hängen stark vom dynamischen Verhalten des Programms ab. Durch *Laufzeitprofilierung* kann das Emulationssystem nach und nach Informationen über die Programmausführung sammeln und damit gezielt *Optimierungen* auf den übersetzten Code anwenden.

### Vorhersagbarkeit des Kontrollflusses

Ein zentrales Merkmal vieler Programme ist, dass ihr *dynamischer Kontrollfluss* in hohem Maße vorhersagbar ist. Bedingte Sprunganweisungen werden während der Ausführung sehr häufig in die gleiche Richtung entschieden. Dieses Konzept macht sich auch die Sprungvorhersage zu nutzen, die ein wichtiger Bestandteil heutiger Prozessoren ist. Abbildung {ref}`ch6:fig:linear-search` zeigt beispielhaft eine lineare Suche in einem Feld mit 100 Elementen. Wenn der gesuchte Wert (`−1`) selten vorkommt, wird die Schleife meist fortgesetzt (*branch taken*), der Schleifenabbruch hingegen nur selten ausgeführt (*branch not taken*).

```{code-block} text
:label: ch6:fig:linear-search
:caption: Lineare Suche mit typischem Sprungverhalten
        R3 ← 100
loop:   R1 ← mem(R2) ;lade Wert aus Speicher
        Br found if R1 == -1 ; Suche -1
        R2 ← R2 + 4
        R3 ← R3 -1
        Br loop if R3 != 0 ; Ende der Schleife
        ...
found:  ...

```

Solch *bimodales Sprungverhalten* ist typisch. Viele bedingte Sprünge  haben eine Richtung, welcher sie vermehrt folgen.  Dazu lassen sich ein paar generelle Regeln feststellen:
- *Rückwärtssprünge* (z. B. in Schleifen) werden typischerweise genommen (*taken*), wohingegen *Vorwärtssprünge*, die oft für Fehlerprüfungen oder seltene Abbruchbedingungen verwendet werden,  meist nicht genommen werden (*not taken*).
- Indirekte Sprünge (z. B. durch Funktionszeiger) stellen besondere Herausforderungen dar, da die Zieladresse zur Laufzeit bestimmt wird und es damit eine Vielzahl möglicher Sprungziele gibt. In der Praxis zeigen Profile, dass die meisten indirekten Sprünge nur wenige unterschiedliche Ziele annehmen, während einige wenige Ausreißer sehr viele Ziele haben können. Beispielsweise hatte ein großer *switch-case-*Sprung im SPEC CPU2006 Benchmark `perlbench` stolze 57 unterschiedliche statische Zieladressen{cite}`joao2008dynamic` und ein indirekter Funktionsaufruf im SPEC2000 `perlbmk` Benchmark wechselte zur Laufzeit zwischen 43 verschiedenen Zieladressen {cite}`santana2002comprehensive`. Demgegenüber haben virtuelle Methodenaufrufe in objektorientierten Programmen oft nur eine Handvoll mögliche Implementierungen und Funktionszeiger  in C zeigen häufig konstant auf die gleiche Funktion (oder toggeln zwischen zwei Optionen).
- Wichtig für die dynamische Optimierung ist auch zu beachten, dass die Anzahl möglicher Ziele allein nicht zwingend die Vorhersagbarkeit bestimmt. So wurden Sprünge mit nur 3–4 Zielen beobachtet, die dennoch nahezu zufällig zwischen ihren Zielen oszillieren und daher schwer vorherzusagen sind {cite}`santana2002comprehensive`. Umgekehrt lässt sich ein indirekter Sprung mit dutzenden Zielen gut vorhersagen und auch optimieren, wenn beispielsweise eines der Ziele überwiegend genommen wird und die anderen selten aktiviert werden.

Diese Erkenntnisse bilden die Grundlage für viele *Optimierungsstrategien* in dynamisch übersetzenden Systemen, etwa bei der Blockbildung, der Sprungvorhersage oder der Nutzung profildatenbasierter Superblock-Optimierung.

### Arten der Profilbildung

Es gibt verschiedene Arten von Profildaten die in einer  virtuellen Maschine mit dynamische Optimierung verwendet werden können, die sich vor allen Dingen dadurch unterscheiden, wie viel Overhead es benötigt, die Daten zu gewinnen und wie viel Informationen sich aus ihnen ableiten lassen.  Die erste Art gibt lediglich an, wie häufig unterschiedliche Coderegionen ausgeführt werden. Diese Information kann verwendet werden, um zu entscheiden, in welchem Umfang eine bestimmte Region optimiert werden soll. Stark genutzte Coderegionen, sogenannte *Hotspots*, sollten stärker optimiert werden, selten genutzter Code weniger oder gar nicht, da der Optimierungsprozess selbst zeitaufwendig ist und unter Umständen die Leistung verschlechtern kann.

Eine zweite, wichtige Art der Profildaten basiert auf der Vorhersagbarkeit des Kontrollflusses (Verzweigungen und Sprünge). Hier sammelt die Profilbildung Statistiken über den Kontrollflussm die genutzt werden können, um Aspekte des dynamischen Ausführungsverhaltens eines Programms zu bestimmen. Diese Informationen können als Grundlage verwendet werden, um Basisblöcke zu größeren, häufig ausgeführten Codeeinheiten zusammenzufassen (z. B. Traces oder Superblöcke) und anzuordnen.  Solche größeren Codeeinheiten bieten Optimierungsmöglichkeiten über den Umfang einzelner Basisblöcke hinaus und können durch positive Effekte auf die Instruktions-Cache-Lokalität auch zu einer besseren Gesamtleistung führen.

Weitere Arten von Profildaten können eingesetzt werden, um gezielte Optimierungen zu steuern. Diese Profildaten konzentrieren sich beispielsweise auf Daten- oder Adresswerte. Falls eine Optimierung davon abhängt, ob Lade- und Speicheradressen auf natürliche Speichergrenzen ausgerichtet sind,  kann die Profilbildung der Lade- und Speicheradressen feststellen, ob diese Bedingung zumindest meistens erfüllt ist, sodass die Optimierung angewendet werden kann. Ebenso kann festgestellt werden, ob eine Programmvariable überwiegend denselben Wert annimmt, wodurch der Programmcode für den häufigsten Fall vereinfacht oder *spezialisiert* werden kann. Diese spezifischeren Arten der Profildaten werden an dieser Stelle nicht weiter behandelt.

:::{figure} Bilder/knotenKanten.drawio.pdf
:width: 90%
:label: ch6:fig:knotenkanten

Profilbildung angewandt auf ein Kontrollflussdiagramm. Kästchen (Knoten) stellen Basisblöcke dar, und Pfeile
(Kanten) zeigen Kontrollübergänge an. (a) Ein Basisblockprofil (oder Knotenprofil); (b) ein Kantenprofil.
:::

Die beiden zuerst genannten Arten der Profildaten sind nahezu universell in dynamischen Übersetzungs- und Optimierungssystemen im Einsatz und sollen daher näher erläutert werden. Abbildung {ref}`ch6:fig:knotenkanten` zeigt den Kontrollflussgraphen (*control flow graph*) eines Programms. Dieser Graph besteht aus Knoten, die den Basisblöcken des Programms entsprechen, sowie Kanten, die die Basisblöcke miteinander verbinden und den Kontrollfluss durch Verzweigungen und Sprünge darstellen. In der Abbildung endet der Basisblock A mit einer bedingten Verzweigung; ein Pfad dieser Verzweigung, wenn die Verzweigung nicht genommen wird (*Fallthrough-Pfad*), führt zu Basisblock B, während die genommene Verzweigung zu Basisblock C führt.

Um die stark genutzten Coderegionen zu ermitteln, sollte für jeden Basisblock gezählt werden, wie oft dieser innerhalb eines bestimmten Zeitintervalls ausgeführt wird. Die am häufigsten ausgeführten Blöcke gelten dann als *heiß*. Eine solche Profilbildung der Basisblöcke, das Knotenprofil (*node profile*) ist in Abbildung {ref}`ch6:fig:knotenkanten`a dargestellt. Die Zahlen in den Knoten geben dabei an, wie oft der jeweilige Basisblock ausgeführt wurde. Die Blöcke A, B und E sind in diesem Beispiel die am häufigsten ausgeführten, also die Hotspots.

Alternativ dazu zeigt Abbildung {ref}`ch6:fig:knotenkanten`b ein Kantenprofil (*edge profile*). Das Kantenprofil enthält Zähler dafür, wie oft jede Kontrollflusskante durchlaufen wurde. Die jeweiligen Zahlen an den Kanten in der Abbildung geben die Häufigkeit an.

Grundsätzlich gibt es in einem Graphen mehr Kanten als Knoten, weshalb es zunächst aufwendiger erscheinen mag, alle Kanten zu profilieren. Es wurden jedoch Algorithmen entwickelt, um die Anzahl der Kanten, die tatsächlich für ein vollständiges Kantenprofil überwacht werden müssen, deutlich zu reduzieren. Ein wichtiges Beispiel ist hier  Knuths Ansatz, der Kirchhoffs Gesetz nutzt, um zu zeigen, dass man nur die Kanten instrumentieren muss, die nicht Teil eines Spannbaums[^4] sind; alle übrigen Kanten lassen sich eindeutig über Flussgleichungen rekonstruieren, sodass man mit minimalem Overhead ein vollständiges Kantenprofil erhält {cite}`knuth1973optimal`.

Zudem liefern Kantenprofile eine präzisere Sicht auf den Programmablauf als Basisblock- oder Knotenprofile. Das Knotenprofil kann aus dem Kantenprofil abgeleitet werden, indem die Anzahl der eingehenden Kanten jedes Blocks aufsummiert wird (alternativ durch Summieren der ausgehenden Kanten). So kann man in Abbildung {ref}`ch6:fig:knotenkanten`b beispielsweise erkennen, dass der Basisblock D insgesamt 25-mal ausgeführt wurde, was sich aus der Summe der Profilzähler der eingehenden Kanten zu Block D (12 plus 13) ergibt. Umgekehrt ist diese Ableitung nicht immer möglich, das heißt, ein vollständiges Kantenprofil lässt sich nicht in jedem Fall aus einem Basisblock- oder Knotenprofil rekonstruieren. Dies ist nur in sehr einfachen Fällen möglich, wenn sich aus den eingehenden und ausgehenden Kanten ein eindeutig lösbares lineares Gleichungssystem erstellen lässt.

## Profilbildung
Profilbildung oder auch Profiling bezeichnet den Prozess, bei dem Laufzeitdaten und Statistiken über die Ausführung eines Programms gesammelt werden. Diese statistischen Profildaten dienen anschließend als Grundlage für Optimierungen des Programmcodes. Solche Optimierungen basieren darauf, dass Programme typischerweise ein vorhersehbares Verhalten zeigen. Das bedeutet: Eigenschaften, die bei einer vorherigen Programmausführung gemessen wurden, bleiben oft auch bei künftigen Ausführungen gültig und können gezielt zur Steuerung von Optimierungen genutzt werden.

:::{figure} Bilder/staticvsdynamicopt.drawio.pdf
:label: ch6:fig:staticvsdy

Verwendung von Profilbildung. (a) Zeigt den Traditionellen weg, wie Profilbildung über mehrere Programmausführungen gemeinsam mit dem Compiler verwendet wird. (b) zeigt Optimierung zur Laufzeit durch einen dynamisch optimierende VM
:::

Traditionell wurde die sogenannte Code-Profilbildung eingesetzt, um dem Compiler Rückmeldungen über das tatsächliche Laufzeitverhalten eines Programms zu geben. Dabei zerlegt der Compiler das Quellprogramm zunächst in einen Kontrollflussgraphen, analysiert diesen sowie weitere Strukturelemente des Programms und fügt anschließend spezielle Messpunkte (sogenannte Probes) ein, um Profilinformationen zu sammeln.

Eine Probe ist eine kurze Code-Sequenz, die während der Programmausführung Informationen über den Ablauf in ein Profilprotokoll schreibt, das typischerweise im Arbeitsspeicher gehalten wird. So können beispielsweise an den Stellen, an denen Sprunganweisungen ausgeführt werden, Probes eingefügt werden, die dokumentieren, ob ein Sprung genommen wurde oder nicht. Der Compiler erzeugt  einen Programmcode, der diese Probes enthält.

In einem weiteren Schritt wird das instrumentierte Programm mit einem typischen Datensatz ausgeführt. Währenddessen generieren die Probes ein vollständiges Profil der Programmausführung. Dieses Profil wird anschließend offline ausgewertet, und die Ergebnisse fließen zurück in den Compiler. Dieser nutzt die Informationen, um einen besser optimierten Programmcode zu erzeugen.

Die Optimierung kann entweder direkt auf der ursprünglichen Hochsprachebene (*High Level Language*, HLL) oder, was häufiger der Fall ist, auf einer Zwischendarstellung erfolgen, die vom Compiler erzeugt wurde , oder direkt am kompilierten Binärcode selbst.

In diesem statischen Ansatz kann das gesamte Programm im Vorfeld vollständig analysiert werden, wodurch sich die Platzierung der Probes gezielt und effizient vornehmen lässt. Es ist dabei nicht erforderlich, an jeder Verzweigung einen Messpunkt zu setzen, um ein vollständiges Profil des Kontrollflusses zu erhalten. Zudem kann das Profil über den gesamten Ablauf einer Programmausführung hinweg gesammelt werden, um möglichst vollständige Daten zu erhalten. Zur Erhöhung der Aussagekraft können auch mehrere Durchläufe mit unterschiedlichen Eingabedaten durchgeführt werden. Dieses Vorgehen ist in Abbildung {ref}`ch6:fig:staticvsdy`a dargestellt.

Im Gegensatz dazu steht das dynamische Optimierungsszenario, wie es beispielsweise bei prozessbasierten virtuellen Maschinen zum Einsatz kommt. In solchen Fällen ist die Programminformation zu Beginn der Ausführung nicht vollständig bekannt. Die Emulationsumgebung erhält lediglich ein Gast-Binärprogramm im Speicher, und sowohl die einzelnen Befehlsblöcke (dynamische Basisblöcke) als auch die Gesamtstruktur des Programms müssen schrittweise entdeckt werden.

Ohne einen vollständigen Überblick über die Programmlogik, das heißt den vollständigen Kontrollflussgraphen eines Programms,  ist es kaum möglich, Probes global optimal zu platzieren. Zudem muss die Gewinnung von Profildaten in dynamischen Systemen prognoseorientiert ablaufen, das heißt: Die für Optimierungen notwendigen Programmeigenschaften müssen so früh wie möglich erkannt werden, um den maximalen Nutzen daraus zu ziehen. Entscheidungen über Optimierungen basieren hier folglich auf Statistiken, die bereits nach einer nur teilweise erfolgten Programmausführung vorliegen. Ein Beispiel ist in Abbildung {ref}`ch6:fig:staticvsdy`b dargestellt.

Ein zentrales Spannungsfeld bei der Nutzung von Profilbildung besteht im Zielkonflikt zwischen dem zusätzlichen Aufwand, den das Sammeln der Profildaten verursacht, und dem späteren Leistungsgewinn durch besser optimierten Code. Die Kosten der Profildatengewinnung setzen sich aus zwei Phasen zusammen: Zunächst muss die Programmstruktur analysiert werden, um geeignete Stellen für die Platzierung der Probes zu finden. Anschließend verursacht das eigentliche Sammeln der Laufzeitdaten weiteren Aufwand.

Dem gegenüber steht der potenzielle Nutzen, nämlich die Verkürzung der Programmlaufzeit durch verbesserte Optimierung und dem Caching der Ergebnisse. Im klassischen, offline-basierten Ansatz der Profildatengewinnung werden diese Kosten einmalig getragen, meist in späten Phasen der Softwareentwicklung, wenn der Code vor der Freigabe für den Produktionseinsatz optimiert wird. Die entstehenden Zusatzkosten betreffen dabei ausschließlich den Entwickler, etwa in Form längerer Bearbeitungszyklen zwischen den einzelnen Profilbildungs- und Wiederkompilierungs-Durchläufen. Nach der Fertigstellung wird das optimierte Programm an den Anwender ausgeliefert, der von der verbesserten Laufzeit profitiert, ohne weitere Einbußen durch die Profilbildung hinnehmen zu müssen.

Anders verhält es sich bei dynamischer Optimierung, wie sie häufig in virtuellen Maschinen eingesetzt wird. Hier fallen die Kosten für das Platzieren der Probes sowie das Sammeln der Profildaten bei jedem Start eines Gastprogramms erneut an. Zusätzlich verursacht auch die anschließende Optimierung selbst Rechenaufwand. Damit sich der Einsatz lohnt, muss der Performance-Gewinn durch die ausgeführte optimierte Variante des Codes den Mehraufwand übersteigen.

Aufgrund dieser unterschiedlichen Rahmenbedingungen gibt es verschiedene Profilbildungstechniken, die je nach Einsatzzweck einer virtuellen Maschine sinnvoll sind. Insbesondere bei der dynamischen Optimierung innerhalb von Prozess-VMs, aber auch bei Hochsprachen-VMs, die im letzten Kapitel behandelt werden, kommen jeweils angepasste Verfahren zum Einsatz.

Im weiteren Verlauf dieses Kapitels wird ein Überblick über die Bandbreite an verfügbaren Profilbildungstechniken gegeben. Einige davon eignen sich speziell zur Unterstützung dynamisch optimierender Prozess-VMs, andere wiederum spielen eine größere Rolle in Implementierungen für Hochsprachen-VMs.

### Hardware Unterstützte Profilbildung

Moderne Prozessoren verfügen über spezialisierte Hardwarefunktionen, die eine detaillierte Analyse des Verzweigungsverhaltens von Programmen ermöglichen. Diese Funktionen dienen dazu, Kontrollflussinformationen effizient zu erfassen, ohne den normalen Programmablauf erheblich zu verlangsamen. Eine zentrale Technik hierfür sind die sogenannten Last Branch Records (LBR), ergänzt durch umfangreichere Ablaufverfolgungssysteme wie Intel Processor Trace (PT) und ARM CoreSight.

Bei Intel-CPUs gehört LBR seit vielen Generationen zum Standardrepertoire leistungsfähiger Prozessoren. Die Hardware zeichnet dabei kontinuierlich die zuletzt ausgeführten Verzweigungen  in einem Satz spezieller modellabhängiger Register (*Model-Specific Registers* MSRs) auf. Pro Sprung werden dabei sowohl die Quelladresse  als auch die Zieladresse gespeichert, ergänzt durch Metadaten wie z.B. der Sprungtyp. Die Register fungieren als Ringpuffer, der fortlaufend überschrieben wird, sodass stets nur die letzten 4 bis 32 Verzweigungen im Speicher verbleiben. Ein zusätzliches Top-of-Stack (TOS)-Register zeigt dabei auf den zuletzt erfassten Eintrag.

Auch andere Prozessorhersteller bieten vergleichbare Mechanismen. Seit der Zen 3-Generation unterstützt AMD in seinen EPYC-Serverprozessoren das sogenannte *Branch Sampling* (BRS), das ein ähnliches Konzept wie LBR verfolgt. Ab der Zen 4-Generation verfügt auch AMD über ein vollständiges LBR-Registerset, das analog zu Intel kontinuierlich die zuletzt ausgeführten Verzweigungen protokolliert.

Auf ARM-Prozessoren steht mit der Einführung der *Branch Record Buffer Extension* (BRBE) ab ARMv9.2-A ein Ringpuffer für die letzten Verzweigungen zur Verfügung, ähnlich den Implementierungen bei Intel und AMD. Erste Implementierungen finden sich beispielsweise in den Prozessorkernen Cortex-X4, A720 und A520.

Diese Hardware-Basierte Instrumentierung lässt sich zum Beispiel gut mit der Stichprobenmethode kombinieren. Wird ein Trap ausgelöst, um Daten zu Sammeln, können die Registerwerte ausgelesen werden und für die weitere Analyse gespeichert werden.

Während LBRs nur einen begrenzten Ausschnitt des zuletzt durchlaufenen Kontrollflusses bieten, ermöglicht Intel Processor Trace (PT) eine nahezu vollständige Rekonstruktion des Programmablaufs. Bei aktiviertem PT generiert die CPU einen komprimierten Datenstrom, der Änderungen im Kontrollfluss (etwa Sprungziele, Funktionsaufrufe oder Exceptions) in Form von kompakten Paketen protokolliert.

Im Gegensatz zu klassischen  Traces, die potenziell riesige Datenmengen erzeugen, übermittelt PT nur Differenzinformationen, die von spezialisierten Werkzeugen später in die vollständige Ablaufreihenfolge zurückgerechnet werden können. Dadurch bleibt der Overhead zur Laufzeit relativ gering, solange die erzeugten Datenmengen gezielt gefiltert oder nur zeitweise aufgezeichnet werden.

PT eignet sich besonders für Szenarien, in denen ein detailliertes Verständnis des tatsächlichen Programmflusses notwendig ist, etwa bei Fehlersuche, Optimierung komplexer Systeme oder in sicherheitskritischen Anwendungen. Für eine dynamische Optimierung während ein Programm läuft ist sie dagegen weniger geeignet. Die Analyse der PT-Daten  benötigt spezialisierte Software und verursacht bei umfassendem Einsatz erheblichen Speicherbedarf, was in den meisten Fällen einen zu großen Overhead für eine dynamische Optimierung bedeutet.

Ein ähnliches Konzept wie Intel PT bietet die ARM CoreSight-Technologie, die speziell für ARM-basierte Systeme entwickelt wurde. CoreSight besteht aus einer Sammlung von Hardwarekomponenten, die die Laufzeitüberwachung und Ablaufverfolgung unterstützen. Zentrale Bausteine sind dabei der Program Trace Macrocell (PTM) oder Embedded Trace Macrocell (ETM), welche in Echtzeit Informationen über den Programmfluss generieren.

Je nach Konfiguration kann CoreSight vollständige Instruktions-Traces oder gezielte Ereignisse (z. B. nur Verzweigungen) protokollieren. Die Trace-Daten werden dabei über dedizierte Kanäle (z. B. Trace-Ports oder On-Chip-Speicher) ausgegeben und von externen Debuggern oder internen Analysetools ausgewertet.

CoreSight findet traditionell breite Anwendung im Embedded-Bereich, etwa in Automotive- oder IoT-Systemen, wird aber zunehmend auch in High-End-ARM-Servern und Mobilgeräten eingesetzt.

### Sammeln von Profildaten für die dynamische Übersetzung

Bei der  Profilbildung mit Instrumentierung werden typischerweise gezielt programmspezifische Ereignisse erfasst und alle Instanzen dieser Ereignisse gezählt. Beispielsweise, wie oft ein bestimmter Basisblock betreten wird oder wie häufig ein bedingter Sprung genommen, beziehungsweise nicht genommen wird. Grundsätzlich können viele verschiedene Ereignisse gleichzeitig überwacht werden. Die Überwachung kann durch das Einfügen von Messpunkten (Probes) in den zu profilierenden Code oder durch die Nutzung spezieller Hardware erfolgen, wie oben beschrieben. Die Software-Instrumentierung verlangsamt das zu profilierende Programm erheblich, ist jedoch auf jeder Hardwareplattform möglich und lässt sich flexibler den eigenen Ansprüchen anpassen.

Bei der stichprobenbasierten Profilbildung (*Sampling*) läuft das Programm in unveränderter Form. In festen oder zufälligen Zeitintervallen wird das Programm unterbrochen und ein aktueller Messwert zu einem programmspezifischen Ereignis erfasst. Beispielsweise können Programmzählerwerte stichprobenartig erfasst werden oder die Branch Record Register ausgelesen werden.  Nach einer ausreichenden Anzahl solcher Stichproben ergibt sich ein statistisches Bild des Programmverhaltens.

Dies kann in Form der identifizierten Hotspots oder häufig genutzten Programmpfades sein, die mit Hilfe der Branch Record Daten und der gemessenen Programmzähler abgeschätzt werden können.

Ein wichtiger Unterschied zwischen den beiden Methoden besteht darin, dass mit der Instrumentierung eine bestimmte Anzahl von Profildaten in einem wesentlich kürzeren Zeitraum gesammelt werden kann. Allerdings führt die üblicherweise eingesetzte Softwareinstrumentierung zu einer deutlichen Verlangsamung des Programms während der Profilbildung. Die Stichprobenmethode verlangsamt das Programm deutlich weniger, erfordert aber eine längere Laufzeit, um die gleiche Menge an Profilinformationen zu sammeln. Die Verlangsamung hängt dabei stark vom gewählten Stichprobenintervall ab, das oft mehrere tausend Instruktionen beträgt.

Betrachtet man den zusätzlichen Aufwand  pro erfasstem Datenpunkt, ist dieser bei der Stichprobenmethode in absoluten Zahlen meist höher als bei der Instrumentierung. Dies ist der Fall da die Stichproben  Traps auslösen, bei denen zur Profilerfassungssoftware gesprungen werden muss. Dieser Overhead verteilt sich jedoch auf einen deutlich längeren Zeitraum, sodass das Profilbildungsverfahren insgesamt weniger spürbar bremst.

Welche Profilbildungsmethode bevorzugt wird hängt davon ab, an welcher Stelle des Emulationsspektrums  die Optimierung erfolgt. Bei der Interpretation bleibt meist nur die Software-Instrumentierung als Option und selbst dort sind die Möglichkeiten, wie wir noch sehen werden, stark begrenzt. Bei der Optimierung von übersetztem Code der weiter verbessert werden kann, oder in Systemen, welche auf der gleichen ISA arbeiten und  eine dynamische Optimierung anstreben, stehen deutlich mehr Möglichkeiten zur Verfügung. In der Regel greifen dynamische Optimierungssysteme auf Instrumentierung zurück, da diese den Wechsel von langsamem, wenig optimiertem Code zu hoch optimierten Versionen deutlich beschleunigt. Die Stichprobenmethode eignet sich besonders für lang laufende, bereits gut optimierte Programme, bei denen weitere, höherstufige Optimierungen lohnenswert sein könnten.

### Profilbildung  während der Interpretation
Bei einer Profilbildung während der Interpretation sind zwei wesentliche Punkte zu beachten: Zum einen werden die Quellbefehle als Daten verarbeitet, während die Interpreter-Routinen den ausführbaren Code darstellen. Folglich muss jeglicher Code zur Gewinnung von Profildaten in die Interpreter-Routinen integriert werden. Daraus ergibt sich, dass die Profilbildung am einfachsten durchgeführt werden kann, wenn es auf bestimmte Befehlstypen anstatt auf konkrete Quellbefehle angewendet wird. Zum anderen kann so die Profilbildung auf bestimmte Klassen von Befehlen beschränkt werden, die während der Interpretation leicht identifiziert werden können, beispielsweise die Ziele von rückwärtsgerichteten Sprüngen.

[4] Wie wir später sehen werden, dienen diese oft als Ausgangspunkt für die Bildung größerer Übersetzungsblöcke.

Um während der Interpretation eine Profilbildung häufig aufgerufener Basisblöcke durchzuführen, sollte Code zur Gewinnung von Profildaten  allen Kontrollflussbefehlen (z. B. Sprung- und Verzweigungsbefehlen) hinzugefügt werden. Die Instruktionen, die auf Sprung- oder Verzweigungsbefehle  folgen, markieren definitionsgemäß den Beginn eines neuen Basisblocks.  Für ein Kantenprofil können dieselben Kontrollflussbefehle verwendet werden, jedoch werden sowohl der Programmzähler des Kontrollflussbefehls als auch dessen Zieladresse herangezogen, um eine spezifische Kante im Kontrollflussgraphen zu definieren.

Die Profildaten werden in einer Tabelle gespeichert. Da zu Beginn nicht bekannt ist,  wann ein Sprung auftritt, muss es eine Zuordnung zwischen Programmzähler und Tabelleneintrag geben.  Dies wird häufig mit der Hilfe einer Hash-Funktion realisiert.   Die Einträge der Tabelle enthalten dabei die Ausführungszähler für Basisblöcke oder Kanten. Bei bedingten Verzweigungen können getrennte Zähler für die Fälle *genommen* und *nicht genommen* geführt werden.

```{code-block} text
:label: ch6:code:countInterpreter
:caption: RISC-V Branch-Interpreter Routine mit zusätzlichen Code zum Sammeln von Profildaten
branch_not_equal(rs1, rs2, imm) {
    // Code um zu teste, ob der Sprung genommen wird
    branch_taken = !(rs1 == rs2)
    profile_addr = lookup(PC);
    if (branch_taken):
        @profile_cnt(profile_addr, genommen);@
        PC = PC + imm *2;
    else
        profile_cnt(profile_addr, nicht_genommen);
        PC = PC + 4;
}

```

Die Abbildungen {ref}`ch6:code:countInterpreter` und {ref}`ch6:fig:hastable` veranschaulichen die Methode der interpreter-basierten Profilbildung für bedingte Verzweigungen. Abbildung {ref}`ch6:code:countInterpreter` zeigt die Interpreter-Routine für eine bedingte Verzweigungsinstruktion einer RISC-V Architektur. Die Datenstruktur zur Erfassung von Kantenprofilen wird in Abbildung {ref}`ch6:fig:hastable` dargestellt.

:::{figure} Bilder/branchtable.drawio.pdf
:width: 95%
:label: ch6:fig:hastable

Tabelle, um ein Kantenprofil während der Interpretation zu erstellen. Ein Sprung adressiert die Tabelle über einen Hash, der entsprechende Zähler (*genommen* oder *nicht genommen*) wird dann hochgezählt.
:::

Innerhalb der Interpreter-Routine, welche die Verzweigung implementiert, wird zunächst der aktuelle Programmzähler verwendet, um den richtigen Eintrag innerhalb der Tabelle zu finden. Die entsprechenden Einträge in der Tabelle werden anschließend aktualisiert: Ist die Verzweigung *genommen*, wird der entsprechende Zähler erhöht; andernfalls wird der Zähler für *nicht genommen* inkrementiert. Alternativ kann, wenn ein Basisblock-Profil gewünscht wird,  *am Ende* der Verzweigungsinstruktion wiederum der Programmzähler als Schlüssel zur Tabelle verwendet werden. Der Programmzähler, welcher ja dann der ersten Instruktion des nächsten Basisblocks entspricht, kann dann entsprechend hochgezählt werden.

Wird das Profiling wie beschrieben implementiert, steigen die Zähler in der Profiltabelle kontinuierlich an. In der Praxis führt dies zu einem offensichtlichen Problem: Ein Zähler kann irgendwann den maximal darstellbaren Wert seines Feldes überschreiten. Eine einfache Lösung besteht darin, sogenannte *sättigende* Zähler einzusetzen, d. h., sobald ein Zähler den Maximalwert erreicht, verbleibt er dort.

Eine zusätzliche Verbesserung basiert auf der Beobachtung, dass viele Optimierungsmethoden auf relativen Häufigkeiten von Ereignissen beruhen, also etwa darauf, welche Basisblöcke stärker frequentiert werden, nicht jedoch auf absoluten Zählwerten. Zudem ist bei dynamischen Optimierungsentscheidungen vor allem die jüngere Programmhistorie von Bedeutung, weniger das Verhalten in der weiter zurückliegenden Vergangenheit.

Daraus ergibt sich das Konzept des *Abklingens*  von Zählern. Zur Umsetzung dieses Mechanismus werden die Profilzähler in regelmäßigen Abständen durch 2 geteilt (technisch durch eine Verschiebung der Bits nach rechts implementiert). Nach dem Abklingen bleiben die relativen Unterschiede der Zähler erhalten. Gleichzeitig werden Zählerwerte von Ereignissen, die in früheren Phasen aktiv waren, aber inzwischen nicht mehr auftreten, sukzessive auf null reduziert. Dadurch spiegeln die Profilzähler zu jedem Zeitpunkt die relative Aktivität über einen vergleichsweise kurzen Zeitraum hinweg wider.

Bislang lag der Fokus bei der Profilbildung hauptsächlich auf bedingten Verzweigungen. Die Profilbildung für indirekte Sprünge ist etwas komplizierter, da es hier eine Vielzahl möglicher Zieladressen geben kann, die sich mitunter häufig ändern. Dies ist zum Beispiel der Fall bei Rücksprüngen von Prozeduren, die an vielen Stellen aufgerufen werden.

Ein vollständiger Mechanismus zur Profilbildung, der alle möglichen Ziele dieser Sprünge verfolgt, würde erheblich mehr Speicherplatz und Rechenzeit erfordern als die Erstellung von Kantenprofilen für bedingte Verzweigungen. Die Komplexität kann jedoch reduziert werden.  Optimierungen, die durch Profile gesteuert werden,  konzentrieren sich bei indirekten Sprüngen in der Regel auf jene Fälle,  bei denen dieselbe Zieladresse sehr häufig wiederkehrt oder nur wenige verschiedene Ziele auftreten.

Daher genügt es meist, eine Tabelle mit einer kleinen Anzahl an Zieladressen (z. B. ein oder zwei) zu führen und nur die zuletzt häufig genutzten Ziele zu überwachen. Falls die Ziele jedoch häufig wechseln und eine Vielzahl von Adressen betreffen, bleiben die zugehörigen Zähler ohnehin niedrig, sodass Optimierungen auf Basis dieser Sprungziele wenig Effekt zeigen würden.

### Profilbildung bei übersetztem Code
Bei der Profilbildung  von übersetztem  Code kann jede einzelne Instruktion gezielt mit individuellem Code für die Profilbildung  versehen werden. Dies ermöglicht eine selektive Profilbildung. Jeder statischen Instruktion kann bei der Instrumentierung ein dedizierter Profilzähler zugewiesen werden, welcher direkt adressiert werden kann. Dadurch entfallen die aufwändigen Hashzugriffe.

Die Profilzähler können in einem einfachen Array gespeichert werden, wobei der Zugriff über einen fest im Code der jeweiligen Instruktion verankerten Index erfolgt.

:::{figure} Bilder/binaryintrument.drawio.pdf
:width: 95%
:label: ch6:fig:binaryinstrument

Code zum Profilen von Kanten, der in Form von Stubs an einen übersetzten Block angehängt wird.
:::

Abbildung {ref}`ch6:fig:binaryinstrument` zeigt beispielhaft das Einfügen von Instrumentierungscode für Kantenprofile in übersetzten Basisblöcken. Hierbei wird der extra Code in einen sogenannten Stub-Bereich am Ende jedes Basisblockes eingefügt. In diesem Beispiel wird ein Optimierungsalgorithmus aufgerufen, sobald ein Profilwert einen definierten Schwellenwert überschreitet.

Ein wesentlicher Vorteil dieser Methode ist, dass Code zur Profilgewinnung bei Bedarf einfach hinzugefügt oder entfernt werden kann, ohne den übersetzten Code selbst zu verändern.

Software-basierte Profilgewinnung führt zwangsläufig zu zusätzlichem Rechenaufwand innerhalb des Emulationsprozesses. Beispielsweise erfordert das Verfahren in  Abbildung {ref}`ch6:fig:hastable` folgende Zusatzoperationen:
- Zugriff auf die Profiltabelle (inklusive Hashfunktion, mindestens ein Speicherzugriff und ein Vergleich)
- Inkrementieren des entsprechenden Zählers (zwei weitere Speicherzugriffe plus eine Addition)

Bei der Profilbildung während der Interpretation führt dies zu einem zusätzlichen Overhead von etwa 10–20%. Die Interpretation führt ohnehin mehrere Instruktionen der Host-Architektur pro interpretierter Quellinstruktion aus, diese Anzahl wird nun für die Sprungbefehle weiter erhöht.

Bei der Profilbildung von übersetztem Code kann der Overhead geringer ausfallen, da das Hashing entfällt und direkt adressierbare Zähler verwendet werden. Dennoch ist der relative Overhead hier signifikant höher als bei der Interpretation, da der übersetzte Code selbst wesentlich effizienter läuft.

Zusätzlich zum Rechenaufwand verursacht die Profilbildung Speicherbedarf für die Tabellen. Beispielsweise würde eine Profiltabelle wie in Abbildung {ref}`ch6:fig:hastable` etwa vier Speicherwörter pro zu profilierender Instruktion benötigen.

Es gibt verschiedene Ansätze, um diesen Overhead zu reduzieren. Eine Möglichkeit besteht darin, die Anzahl der Instrumentierungspunkte gezielt zu verringern, indem nur eine kleinere, strategisch ausgewählte Teilmenge überwacht wird. Die an diesen Punkten gesammelten Daten können dann genutzt werden, um Rückschlüsse auf die Profilwerte anderer Bereiche zu ziehen.

## Optimierung von binären Code-Blöcken

Wie bereits in der Einführung dieses Kapitels erläutert wurde, gibt es häufig eine zweigeteilte Strategie zur Optimierung von übersetzten Codeblöcken. Der erste Teil dieser Strategie nutzt das Wissen über den dominierenden Kontrollfluss, um die Lokalität im Speicher zu verbessern und so Caches besser auszunutzen.  Dazu werden häufig aufeinanderfolgende Sequenzen von Basisblöcken in benachbarte Speicherbereiche gelegt. In der Praxis handelt es sich hierbei häufig um sogenannte *Superblöcke*. Im zweiten Teil der Strategie werden die vergrößerten Übersetzungsblöcke gezielt optimiert, wobei die Optimierungen auf die häufig genutzten Sequenzen ausgerichtet werden. Das bedeutet, die Optimierungen steigern die Leistung, wenn die häufig genutzten Pfade durchlaufen werden. Bei seltenen Pfaden kann es hingegen zu leichten Leistungseinbußen kommen.

Obwohl diese beiden Teile der Strategie unabhängig voneinander sind, werden sie oft gemeinsam in einem System eingesetzt. Ein typisches Vorgehen besteht darin, zunächst einen lokal optimierten Block zu erzeugen und diesen dann als Ganzes weiter zu optimieren. Die folgende Darstellung orientiert sich an diesem Ablauf.

### Verbesserung der Lokalität

Zunächst wollen wir einmal wiederholen, was man in der Computerarchitektur unter Lokalität versteht. Es gibt zwei Arten von Speicherlokalität:
- **Räumliche Lokalität (spatial locality):** Einem Zugriff auf eine Speicheradresse folgt kurz darauf ein Zugriff auf eine benachbarte Adresse.
- **Zeitliche Lokalität (temporal locality):** Dieselbe Speicheradresse wird innerhalb kurzer Zeit erneut angesprochen.

Befehlszugriffe weisen von Natur aus einen hohen Grad an beiden Lokalitäten auf. Die Hardware zum Laden von Befehlen, z. B. bei der Verwendung eines eigenes Instruktions-Caches oder bei Code-Prefetchern,  arbeitet effizienter, je höher die Lokalität ist. Durch gezielte Umstrukturierung der Speicherplatzierung von Codeblöcken kann diese Lokalität weiter verbessert werden.

:::{figure} Bilder/lokal1.drawio.pdf
:label: ch6:fig:lokalitaet

Beispiel Code-Sequenz
:::

Die Methoden und Vorteile der Verbesserung der Code-Lokalität lassen sich am besten anhand eines Beispiels erklären. Abbildung {ref}`ch6:fig:lokalitaet` zeigt eine Coderegion in ihrer ursprünglichen Anordnung im Speicher. Die Basisblöcke sind mit Großbuchstaben gekennzeichnet, Verzweigungsbefehle explizit dargestellt, andere Befehle durch horizontale Linien symbolisiert. In der zugehörigen Kontrollflussgraphen-Darstellung ist zu erkennen, dass die Sequenz A $\rightarrow$ D $\rightarrow$ E $\rightarrow$ G der am häufigsten genutzte Pfad ist, während Block F nur selten ausgeführt wird.

Durch die Analyse, wie der Code auf Cachezeilen im Instruktions-Cache der CPU abgebildet wird, zeigen sich zwei Probleme:
1. Die gesamte Cachezeile wird geladen, obwohl darin enthaltene Befehle (z. B. aus Block F) selten genutzt werden.
2. Die nutzbare Bandbreite für das Laden von Befehlen sinkt, wenn nur ein Teil der geladenen Instruktionen tatsächlich benötigt wird.

Eine Lösung bietet die gezielte *Profilbildung*, um den Speicheraufbau der Blöcke neu zu strukturieren. Dabei können:
- Bedingungen von Verzweigungen umgekehrt werden,
- bedingungslose Sprünge entfernt oder hinzugefügt werden,
- selten genutzte Blöcke in spezielle Speicherbereiche für selten genutzten Code ausgelagert werden.

:::{figure} Bilder/lokal2.drawio.pdf
:width: 30%
:label: ch6:fig:optlocal

Optimiertes Layout. Da Block F an eine beliebige Stelle im Speicher verschoben wurde, enden die Sprünge, welche den Graphen verlassen, irgendwo zwischen dem optimierten Block und dem verschobenen Block F
:::

Ein Beispiel, wie dies für das Beispiel aus Abbildung {ref}`ch6:fig:lokalitaet` aussehen könnte, ist in Abbildung {ref}`ch6:fig:optlocal` dargestellt. Hier sollte beachtet werden, dass es mit einer reinen Umordnung nicht getan ist. Zum einen wurde der Sprung in Block A umgedreht, so dass er in den meisten Fällen nicht genommen wird und die Ausführung im nächstfolgenden Block (D) weitergeführt wird. Block F wird nur sehr selten aufgerufen. Deswegen kann er an eine beliebige andere Stelle für selten genutzten Code geschoben werden. Der unbedingte Sprung nach Block E konnte entfernt werden und der Code läuft nun direkt weiter in Block G. Dafür musste nach Block G der unbedingte Sprung ergänzt werden, um die Richtigkeit des Ablaufs zu gewährleisten.

Weiterhin lässt sich durch *Einbettung von Funktionen* *(function-inlining)* die räumliche Lokalität weiter steigern. Ein Beispiel hierfür ist in Abbildung {ref}`ch6:fig:inline` dargestellt. In dynamischen Optimierungssystemen wird das Einbetten von Prozeduren oft in dynamischer Form implementiert. Dies basiert auf zur Laufzeit erkannten, typischerweise verfolgten Ausführungspfaden. Dies führt zu einer dynamischen oder partiellen Prozedur-Einbettung. Der wichtige Punkt dabei ist, dass der Code zur Laufzeit schrittweise entdeckt wird. Dadurch ist es oft unpraktisch, eine vollständige Prozedur mit mehreren Kontrollflussverzweigungen zu analysieren und vollständig einzubetten. Beispielsweise kann im Fall von Abbildung {ref}`ch6:fig:inline` bei einem Aufruf der Prozedur xyz von der ersten Aufrufstelle der Ausführungspfad durch die Blöcke X und Y verlaufen; bei einem Aufruf von der zweiten Aufrufstelle hingegen durch die Blöcke X und Z. Beim partiellen Prozedur-Einbetten wird daher nur der tatsächlich beobachtete Ausführungspfad in den Code eingebettet.

:::{figure} Bilder/inline.drawio.pdf
:label: ch6:fig:inline

Einbettung von Funktionen
:::

Auch wenn das Einbetten von Code-Abschnitten große Leistungsvorteile mit sich bringen kann, gibt es hier auch ein paar Nachteile:
- Die Gesamtgröße des Codes steigt, was die Leistung des Instruktions-Caches beeinträchtigen kann.
- Der Bedarf an Prozessorregistern (*Registerdruck*) kann steigen.

Profilinformationen helfen, geeignete Kandidaten für das Einbetten zu finden.  Im Folgenden werden wir uns ansehen, wie wir diese Profilinformationen sinnvoll verwenden können.

Es gibt drei verbreitete Ansätze zur Neuanordnung von Basisblöcken basierend auf dem Kontrollfluss:
1. **Trace-Bildung:** Bildung zusammenhängender, häufig genutzter Pfade (Traces).
2. **Superblock-Bildung:** Erzeugung größerer Blöcke für übergreifende Optimierungen.
3. **Baum-Gruppen-Bildung:** Verallgemeinerung von Superblöcken für schwer vorhersagbaren Kontrollfluss.

Im Folgenden betrachten wir die einzelnen Ansätze im Detail.

### Traces

:::{figure} Bilder/Abbildung_4.21.drawio.pdf
:label: fig:ch6:trace

Darstellung eines Diagramms mit 3 Traces
:::

Die Trace-Optimierung unterteilt den Code in zusammenhängende Sequenzen mehrerer Basisblöcke, sogenannte *Traces*. Im Beispiel aus Abbildung {ref}`fig:ch6:trace` sehen die Traces wie folgt aus:
- Der häufig genutzte Pfad A $\rightarrow$ D $\rightarrow$ E $\rightarrow$ G bildet einen Trace.
- Die weniger häufig genutzte Sequenz B $\rightarrow$ C bildet einen weiteren Trace.
- Block F bildet als selten genutzter Pfad einen eigenen Trace.

Kantenprofildaten helfen, die häufigsten Pfade zu bestimmen. Die klassische, offline-basierte Bildung von Traces erfolgt in mehreren Schritten:
1. Durchführung einer Profilbildung durch Programmläufe mit Testdaten.
2. Auswahl des am häufigsten ausgeführten Basisblocks als Startpunkt, der noch keinem Trace zugeordnet ist, als Startpunkt.
3. Dem dominanten Kontrollflusses anhand des Kantenprofils folgen, bis zu einer Abbruchbedingung (z. B. Schleifenende, Prozedurgrenze).
4. Zusammenfügen der Basisblöcke zu einem Trace, gegebenenfalls Umkehr von Verzweigungsbedingungen und Anpassung bedingungsloser Sprünge.
5. Wiederholung, bis alle Blöcke Teil eines Traces sind.

In *dynamischen* Systemen kann dieser Ablauf zur Laufzeit angepasst und inkrementell durchgeführt werden, sobald *heiße* Coderegionen entdeckt werden. In der Praxis kommen dabei jedoch häufiger Superblöcken oder Baumgruppen zum Einsatz, die im nächsten Abschnitt erläutert werden.

### Superblöcke

Eine weit verbreitete Alternative zu den *Traces* sind die *Superblöcke*. Superblöcke zeichnen sich dadurch aus, dass sie nur einen einzigen Einstiegspunkt am Anfang besitzen und keine Seiteneinstiege zulassen, wohl aber Seitenausstiege. Im Gegensatz dazu können Traces sowohl Seiteneinstiege als auch Seitenausstiege aufweisen. Ein Beispiel dafür ist in Abbildung {ref}`ch7:fig:Byte` dargestellt: Der Trace bestehend aus den Basisblöcken A, D, E und G enthält einen Seitenausstieg von Block D sowie zwei Seiteneinstiege zu Block G.

:::{figure} Bilder/Abbildung_4.22a.drawio.pdf
:width: 70%
:label: fig:ch6:superblock1

Superblock ohne Code-Duplizierung
:::

Wie wir später sehen werden, vereinfacht das Verbot von Seiteneinstiegen nachträgliche Optimierungen des Codes erheblich.
Auf den ersten Blick könnte der Eindruck entstehen, dass Superblöcke,  wenn sie mit einer Methode ähnlich der Trace-Bildung erzeugt werden, relativ klein bleiben. In Abbildung {ref}`fig:ch6:superblock1` etwa bilden die Sequenzen A$\rightarrow$ D$\rightarrow$ E, B$\rightarrow$ C, F und G jeweils vollständige Superblöcke. Diese Blöcke sind kleiner als die Traces und bieten dadurch möglicherweise zu wenige Optimierungsmöglichkeiten.

Es ist jedoch möglich, größere Superblöcke zu erzeugen, indem man erlaubt, dass einzelne Basisblöcke mehrfach vorkommen. Dies ist in Abbildung {ref}`fig:ch6:superblock2` veranschaulicht. Hier sind größere Superblöcke durch das Duplizieren von Blöcken entstanden. Der Superblock A$\rightarrow$ D$\rightarrow$ E$\rightarrow$ G enthält die am häufigsten ausgeführte Sequenz von Basisblöcken gemäß den Profildaten aus Abbildung {ref}`fig:ch6:trace`. Da Block G im Superblock A$\rightarrow$ D$\rightarrow$ E$\rightarrow$ G jedoch über einen Seiteneinstieg erreichbar sein muss, wird dieser Block für andere Superblöcke, die die Sequenzen B$\rightarrow$ C$\rightarrow$ G und F$\rightarrow$ G enthalten, repliziert. Dieser Vorgang, bei dem das Ende eines Superblocks dupliziert wird, um andere Superblöcke zu bilden, wird als Endblock-Duplizierung (engl. *Tail Duplication*) bezeichnet.

:::{figure} Bilder/Abbildung_4.22b.drawio.pdf
:width: 70%
:label: fig:ch6:superblock2

Superblock mit Code-Duplizierung
:::

### Dynamische Superblock-Bildung
Superblöcke können, analog zu Traces, durch ein statisches, profilgesteuertes Verfahren gebildet werden. Dazu wird zunächst mit Testdaten eine *Profilbildung* durchgeführt. Anschließend werden alle Superblöcke im Rahmen eines statischen Übersetzungsschritts generiert. Da Superblöcke jedoch insbesondere in virtuellen Maschinen häufig zur Laufzeit gebildet werden, konzentrieren wir uns im Folgenden auf deren dynamische Erzeugung, da wir ja eine Optimierung zur Laufzeit anstreben.

Der wesentliche Punkt ist dabei, dass Superblöcke inkrementell gebildet werden, während der Quellcode emuliert wird.

Ein Aspekt, der die Bildung von Superblöcken komplizierter macht, ist das Duplizieren von Basisblöcken. Dies erzwingt  wiederum neue Entscheidungen, insbesondere die Frage, wann ein Superblock beendet werden soll. Die drei zentralen Fragen bei der dynamischen Bildung von Superblöcken lauten:

1. An welcher Stelle im Code sollte ein Superblock gestartet werden?
2. Welche Basisblöcke sollen hinzugefügt werden?
3. Wann sollte ein Superblock beendet werden?

Im Folgenden werden diese Fragen der Reihe nach behandelt, wobei der Fokus auf in der Praxis bewährten Heuristiken liegt.

**Startpunkte:**

Ein Superblock sollte an einem stark frequentierten Basisblock beginnen. Dementsprechend wird während der anfänglichen Emulation, sei es durch Interpretation oder einfache Basisblock-Übersetzung, eine *Profilbildung* durchgeführt.  So werden stark genutzte Basisblöcke identifiziert (hier genügt ein Knotenprofil), an denen die Bildung eines Superblocks begonnen werden kann.

Zur Festlegung geeigneter Profilpunkte gibt es zwei Methoden:
- Die Daten aller Basisblöcke werden gesammelt.
- Eine Heuristik basierend auf der Programmstruktur wird verwendet, um nur eine kleinere, vielversprechende Menge an Kandidaten für Startpunkte zu bestimmen.

Eine typische Heuristik sieht vor, die Ziele von Rückwärtsverzweigungen als Kandidaten für Startpunkte zu nutzen. Stark genutzter Code gehört häufig zu einer Schleife, deren Kopf das Ziel einer Rückwärtsverzweigung ist.

Eine zweite Heuristik empfiehlt, die Austrittskanten bestehender Superblöcke als Startpunkte zu verwenden. Diese Kanten sind gute Kandidaten, da die zugehörigen Superblöcke bereits als *heiß* bekannt sind, und auch manche Austrittspunkte häufig ausgeführt werden, wenn auch unter Umständen weniger häufig als der ursprüngliche Startblock.

Durch den Einsatz solcher Heuristiken wird die Anzahl der Profilpunkte erheblich reduziert. Dies reduziert dann ebenso den Aufwand, diese Punkte während der inkrementellen Bildung auf ihre Nutzungshäufigkeit zu überwachen, was zu einem reduzierten Overhead führt.

Unabhängig davon, wie die Startpunkte für die  Profildatensammlung bestimmt werden, definieren die meisten Verfahren zur Superblock-Bildung einen sogenannten *Startschwellenwert*. Sobald die Nutzungshäufigkeit eines beobachteten Basisblocks diesen Schwellenwert erreicht, beginnt die Bildung eines neuen Superblocks mit dem gefunden Basisblock als Startpunkt.

Der genaue Wert des Startschwellenwerts hängt vom Kompromiss zwischen Interpretations- und Übersetzungsaufwand ab, wie bereits zuvor besprochen. Typischerweise liegt dieser Schwellenwert im Bereich von wenigen Dutzend bis hin zu einigen hundert Ausführungen.

**Fortsetzung:**

Nachdem ein Superblock mit einem Startblock begonnen wurde, stellt sich die Frage, welche Basisblöcke während des weiteren Aufbaus hinzugefügt werden sollen. Dabei kann entweder die Knoten- oder die Kantenprofilinformation herangezogen werden. Zwei grundlegende Heuristiken stehen dabei zur Verfügung:
- Meistgenutzte Blöcke (*most-frequently-used*)
- Zuletzt genutzte Blöcke (*most-recently-used*)

Beim Ansatz der meistgenutzten Blöcke wird das Knotenprofil verwendet, um die wahrscheinlichsten Nachfolgeblöcke zu identifizieren. Hierfür wird ein zweiter Schwellenwert definiert, der sogenannte *Fortsetzungsschwellenwert*. Dieser ist in der Regel niedriger als der Startschwellenwert, typischerweise etwa die Hälfte davon.

Da bei diesem Ansatz alle Basisblöcke profiliert werden müssen, ist ein relativ vollständiges Profil der Coderegion erforderlich. Sobald der Startschwellenwert für einen Block erreicht ist, werden alle Basisblöcke gesammelt, die den Fortsetzungsschwellenwert erreicht haben. Diese Blöcke bilden die sogenannte *Fortsetzungsmenge*.

Der Algorithmus beginnt dann mit dem *heißesten* Basisblock und bildet den Superblock, indem er entlang der Kanten des Kontrollflusses nur Blöcke aus der Fortsetzungsmenge hinzufügt. Nach Abschluss eines Superblocks wird die Emulation mitsamt Profilbildung fortgesetzt, bis der nächste Block den Startschwellenwert erreicht.

Diese Fortsetzungsmenge kann vollständig ausgeschöpft werden, indem nach dem ersten Superblock weitere Superblöcke gebildet werden. Man beginnt mit dem jeweils heißesten verbleibenden Block der Menge als Startblock für einen neuen Superblock.
Ein Vorteil dieses Ansatzes liegt darin, dass der Aufwand für die Superblock-Bildung über mehrere Superblöcke hinweg verteilt wird.

Beim Ansatz der zuletzt genutzten Blöcke wird Kantenprofilierung verwendet. Sobald ein Startpunkt gefunden wird, folgt der Algorithmus dem tatsächlich beobachteten Kontrollfluss zur Laufzeit, Kante für Kante. Die Annahme dahinter ist, dass die direkt folgende Blocksequenz mit hoher Wahrscheinlichkeit zu den häufig genutzten Pfaden gehört.

Bei dieser Methode genügt es, nur die Kandidaten für Startpunkte zu profilieren, da die Profilierung der Fortsetzungsblöcke entfällt. Dadurch sinkt der Profilierungsaufwand im Vergleich zum anderen Ansatz deutlich.

Ein dritter, anspruchsvollerer Ansatz kombiniert die Kantenprofilierung mit dem Verfahren, welches die meistgenutzten Basisblöcke sucht. Hierbei werden Sequenzen bedingter Verzweigungen korreliert, um die wahrscheinlichsten Pfade zu identifizieren, welche die Basisblöcke zu Superblöcke verbinden.

**Abbruchbedingungen:**

Die Bildung eines Superblocks muss zu einem geeigneten Zeitpunkt beendet werden. Dazu existieren verschiedene Heuristiken, die einzeln oder in Kombination eingesetzt werden:
1. Erreichen des Startpunkts desselben Superblocks (das Schließen einer Schleife).
2. Erreichen des Startpunkts eines anderen Superblocks.
3. Überschreiten einer maximalen Superblock-Länge, typischerweise im Bereich von einigen Dutzend bis wenigen Hundert Befehlen.
4. Keine weiteren Kandidatenblöcke, die den Fortsetzungsschwellenwert erreicht haben.
5. Erreichen eines indirekten Sprungs oder eines Prozeduraufrufs.

**Beispiel**

Betrachten wir das Verfahren der meistgenutzten Blöcke anhand des Kontrollflussgraphen aus Abbildung {ref}`fig:ch6:trace`. Angenommen, der Startschwellenwert beträgt 100 und der Fortsetzungsschwellenwert 50.

Sobald Basisblock A 100-mal ausgeführt wurde, beginnt die Bildung des Superblocks. Die Blöcke D, E und G haben den Fortsetzungsschwellenwert bereits erreicht, daher wird Superblock A-D-E-G gebildet. Die Bildung endet, da von G ein Rücksprung zu A erfolgt.

Nach Optimierung dieses Superblocks wird die Emulation fortgesetzt. Später erreicht Block B den Startschwellenwert, woraufhin Superblock B$\rightarrow$ C$\rightarrow$ G gebildet wird. Auch hier endet die Bildung, da G zum Startpunkt des Superblocks A$\rightarrow$ D$\rightarrow$ E$\rightarrow$ G führt.

Schließlich könnte Block F den Startschwellenwert erreichen, woraufhin Superblock F$\rightarrow$ G entsteht. Wenn Block F diesen Wert nie erreicht, wird er auch nie Teil eines Superblocks.

Beim Verfahren der zuletzt genutzten Blöcke genügt es, nur Block A zu profilieren. Sobald A den Schwellenwert von 100 erreicht, wird der Superblock entlang des tatsächlichen Ausführungspfads gebildet, was typischerweise zu A$\rightarrow$ D$\rightarrow$ E$\rightarrow$ G führt.

Block B wird anschließend profiliert, da er ein Austrittspunkt von Superblock A$\rightarrow$ D$\rightarrow$ E$\rightarrow$ G ist. Nach dem Erreichen des Schwellenwerts entsteht B$\rightarrow$ C$\rightarrow$ G.

Beide Verfahren liefern häufig das gleiche Ergebnis, können aber je nach Situation variieren. In Fällen, in denen die zuletzt genutzte Methode weniger optimale Superblöcke liefert, kommen häufig Baumgruppen zum Einsatz, die im nächsten Abschnitt vorgestellt werden.

### Baumgruppen
Obwohl Traces und Superblöcke (sowie dynamische Basisblöcke) die am häufigsten genutzten Einheiten für Übersetzung und Optimierung darstellen, gibt es auch andere Möglichkeiten. Sowohl Traces als auch Superblöcke basieren auf dem Prinzip, dass bedingte Verzweigungen überwiegend in eine Richtung entschieden werden. Allerdings trifft dies nicht auf alle Verzweigungen zu.

In einem solchen Fall wird häufig ein Seitenausstieg aus einem Superblock oder Trace  genommen. Dies führt nicht selten zu zusätzlichem Aufwand durch Kompensationscode. Darüber hinaus werden Seitenausstiegspfade in der Regel nicht optimiert, wodurch zusätzliche Leistungsgewinne verloren gehen.

Für Situationen, in denen die Ergebnisse bedingter Verzweigungen eher gleichmäßig verteilt sind, kann es vorteilhafter sein, sogenannte Baumgruppen (*Tree Groups*) anstelle von Superblöcken zu verwenden.  Baumgruppen stellen eine Verallgemeinerung von Superblöcken dar und bieten zusätzliche Optimierungsmöglichkeiten, da sie auch Verzweigungen beinhalten und dadurch potentiell größer werden.  Auch Baumgruppen haben nur einen Einstiegspunkt am Anfang und können mehrere Austrittspunkte besitzen. Im Gegensatz zu Superblöcken, die nur einen einzelnen Kontrollfluss verfolgen, integrieren Baumgruppen mehrere Kontrollflussverläufe. Wie der Name bereits andeutet, bilden sie Baumstrukturen aus verbundenen Basisblöcken.

:::{figure} Bilder/Abbildung_4.24.drawio.pdf
:label: ch6:fig:Baumgruppen

Darstellung der Baumgruppen
:::

Eine Baumgruppe für den in Abbildung {ref}`ch6:fig:lokalitaet` gezeigten Beispielcode ist in Abbildung {ref}`ch6:fig:Baumgruppen` dargestellt. Die Bildung der Baumgruppe erfolgt ebenfalls durch das Duplizieren von Blöcken am Ende eines Pfades, analog zum Verfahren der Endblock-Duplizierung bei Superblöcken. Die Verzweigung am Ende von Block A in Abbildung {ref}`ch6:fig:lokalitaet` weist eine 30–70-Verteilung auf, weshalb in der Baumgruppe beide möglichen Austrittspfade berücksichtigt werden. Die Kante von Block F zu Block G hingegen wird nur selten genommen, weshalb sie nicht Teil der Haupt-Baumregion ist. Sie kann jedoch später Bestandteil einer kleineren Baumgruppe werden, wie ebenfalls in der Abbildung zu sehen ist.

Wie auch bei  Traces und Superblöcken können auch Baumgruppen mithilfe von gesammelten Profildaten gebildet werden. Beispielsweise kann eine Variante der Heuristik der meistgenutzten Blöcke so gestaltet werden, dass der Startschwellenwert bei 100 und der Fortsetzungsschwellenwert bei 25 liegt (der Fortsetzungsschwellenwert wird gegenüber Superblocks bewusst niedriger angesetzt, um die Bildung größerer Baumstrukturen zu begünstigen).

Für den Beispielcode würde die anfängliche Baumgruppe dann die Blöcke A $\rightarrow$ D $\rightarrow$  E $\rightarrow$  G $\rightarrow$  B $\rightarrow$  C $\rightarrow$  G umfassen, wie in Abbildung {ref}`ch6:fig:Baumgruppen` dargestellt. Eine spätere, kleinere Baumgruppe könnte dann die Sequenz F $\rightarrow$  G enthalten.

Auch Baumgruppen lassen sich inkrementell aufbauen. Im Beispiel aus Abbildung {ref}`ch6:fig:Baumgruppen` könnte zunächst die Baumgruppe A $\rightarrow$  D $\rightarrow$  E $\rightarrow$  G (eigentlich ein Superblock) gebildet werden. Nach weiterer Emulation und Profilbildung kann anschließend der Pfad B $\rightarrow$  C $\rightarrow$  G hinzugefügt werden, um die finale Baumgruppe zu erhalten.

Ein Nachteil der inkrementellen Bildung von Baumgruppen besteht allerdings darin, dass bei jedem Hinzufügen eines neuen Pfades eine erneute Optimierung des gesamten Codes notwendig werden kann.

## Ein Rahmenwerk für die Optimierung

In den folgenden Abschnitten beginnen wir mit Traces und Superblöcken und untersuchen Möglichkeiten, Code innerhalb dieser großen Übersetzungseinheiten zu optimieren.

Grundsätzlich unterscheidet sich die hier behandelte dynamische Optimierung von der statischen, compilerbasierten Optimierung dadurch, dass die Optimierung nur auf wohldefinierte, *linear verlaufende* Coderegionen wie Traces oder Superblöcke angewendet wird. Ein weiterer Unterschied besteht darin, dass keine semantischen Informationen aus dem ursprünglichen Hochsprachenprogramm, wie zum Beispiel die Deklaration von Datenstrukturen, verfügbar sind; stattdessen müssen Informationen aus dem Binärcode extrahiert werden.

Die übergeordnete Philosophie besteht darin, schnelle und mit geringem Aufwand verbundene Optimierungen einzusetzen, um sogenannte „low-hanging fruits“ zu ernten. Dynamische Optimierung in virtuellen Maschinen für Hochsprachen (siehe das nächste Kapitel) unterliegen weniger Beschränkungen, da hier mehr semantische Informationen verfügbar sind. Hier kann der Umfang der Optimierung weitaus größer sein als bei den in diesem Kapitel behandelten Techniken.

Dynamische Optimierungen werden zusätzlich zu eventuell bereits durch den Ursprungscompiler vorgenommenen Optimierungen durchgeführt. Da sie jedoch zur Laufzeit stattfinden, eröffnen sich neue Optimierungsmöglichkeiten, die einem statischen Compiler nicht zur Verfügung standen. Solche Möglichkeiten ergeben sich insbesondere entlang häufig durchlaufener Ausführungspfade, die Blockgrenzen überschreiten. Beispielsweise können beim Betrachten aufeinanderfolgender Blöcke redundante Instruktionen erkannt und entfernt oder Befehle blockübergreifend umgeordnet werden.

### Vorgehensweise

:::{figure} Bilder/Framework.drawio.pdf
:label: ch6:fig:framework

Schritte im Optimierungsprozess
:::

Abbildung {ref}`ch6:fig:framework` zeigt den allgemeinen Ablauf einer Optimierung. Basierend auf Profilinformationen werden zunächst Basisblöcke zu einer linearen Codesequenz zusammengeführt (z.B. Trace oder Superblock). Diese Instruktionen werden in eine Zwischenform (*Intermediate Representation, IR*) überführt und von der Übersetzungssoftware in einen Optimierungs- und Planungspuffer gelegt. Die Zwischendarstellung enthält essenzielle Abhängigkeitsinformationen und ist typischerweise im „Single Assignment“-Format aufgebaut [^5], sodass nicht wesentliche Abhängigkeiten vermieden werden. Um die spätere Codegenerierung für das Zielsystem zu vereinfachen, orientiert sich die Zwischendarstellung an jener, wie sie auch von Compilern  (z. B. LLVM) verwendet wird.

Anschließend erfolgen Code-Scheduling und Optimierung, gefolgt von der Registerzuweisung. Parallel zur Optimierung wird auch die Information für sogenannte  *Seitentabellen* erzeugt. Eine solche Seitentabelle kann beispielsweise genutzt werden, um die Beziehung zwischen Quell- und Zielregistern nachzuverfolgen, um bei einem Interrupt oder einer Ausnahme den exakten Maschinenzustand rekonstruieren zu können.  In manchen Fällen wird an Ein- und Austrittspunkten eines optimierten Traces sogenannter Kompensationscode eingefügt (siehe Abbildung {ref}`ch6:fig:opt1`). In der Praxis werden diese Ein- und Austrittspunkte nur selten genutzt, doch ist der Kompensationscode zur Wahrung der Korrektheit dennoch erforderlich.

Ein Beispiel für eine dynamische, blockübergreifende Optimierung wurde bereits zu Beginn des Kapitels gegeben (Abbildung {ref}`ch6:fig:opt1`): Das Wissen, dass der häufigste Kontrollfluss von Block A nach Block C führt, ermöglichte die Bildung eines Superblocks bestehend aus A und C. Im Zuge der Optimierung konnte die Zuweisung zu R1 in Block A entfernt werden. Dadurch musste jedoch Kompensationscode am Ausgang von Block B eingefügt werden.

### Optimierung und Kompatibilität
Ein zentraler Aspekt bei der Optimierung ist die Wahrung der Kompatibilität.  Zur Wiederholung: Bei praktisch einsetzbaren Prozess-VMs streben wir eine isomorphe Beziehung zwischen der Gastebene und der nativen Plattform an. In dieser Beziehung gehen wir davon aus, dass jeder Wechsel der Kontrolle zwischen Programm und Betriebssystem (Systemaufruf, Rückkehr, Ausnahme oder Interrupt)  auf der nativen Plattform zu einer entsprechenden Kontrollübertragungen zwischen Gastprozess und VM-Laufzeitumgebung  im emulierten Prozess führt.

Außerdem muss es zu jedem Zeitpunkt eines solchen Wechsels möglich sein, den vollständigen Zustand des Gastprozesses (Register und Speicher) rekonstruieren zu können. Bei Optimierungen betrifft dies insbesondere die Behandlung von Traps, sowohl im Hinblick auf die Kontrolle als auch auf die Wiederherstellung des Zustands.

Eine Prozess-VM gilt als trap-kompatibel, wenn jede Ausnahme (mit Ausnahme von Seitenfehlern), die während der nativen Ausführung einer Quellinstruktion auftreten würde, auch bei der Emulation der entsprechenden Zielinstruktion(en) auftritt. Umgekehrt muss das auch gelten: Es darf kein Trap ausgelöst werden, der nicht auch bei der nativen Ausführung aufgetreten wäre. Seitenfehler werden ausgeschlossen, da sie nicht durch den laufenden Prozess, sondern durch Ressourcenverwaltung des Host-Betriebssystems entstehen.

Ein Beispiel befindet sich links in Abbildung {ref}`ch6:fig:removeTrap`: Die zweite Quellinstruktion berechnet `r1`, welches sich jedoch als *tote* Zuweisung herausstellt, da der Wert in der nächsten Instruktion nicht gelesen, sondern überschrieben wird. Diese scheinbare Redundanz kann durch die dynamische Blockbildung entstanden sein. Eine offensichtliche Optimierung wäre, die redundante Zuweisung $r1 \leftarrow r2 + r3 $ zu entfernen. Doch dies könnte die Trap-Kompatibilität verletzen, falls diese Instruktion bei Überlauf eine Ausnahme auslöst. Wird sie entfernt, würde eine mögliche Ausnahme unterdrückt und das Programm verhält sich anders als in der Originalausführung.

(ch6:fig:removeTrap)=
**Eine Code-Optimierung, die eine zwar offensichtlich überflüssige Instruktion löscht. Wenn die entfernte Instruktion z.B. durch eine Überlauf (Overlfow) trapt, ist in der optimierten Version kein Trap mehr vorhanden.**

|  |  |  |  |
| --- | --- | --- | --- |
| **Quelle** |  | **Ziel** |  |
| $\dots$ |  |  |  |
| $r4 \leftarrow r6+1$ |  | $\dots$ |  |
| $r1 \leftarrow r2+r3$ | $\Rightarrow$ Trap? | $R4 \leftarrow R6+1$ | Entferne |
| $r1 \leftarrow r4+r5$ |  | $R1 \leftarrow R4+R5$ | tote |
| $r6 \leftarrow 1*r7$ |  | $R6 \leftarrow R1*R7$ | Instruktion |
| $\dots$ |  |  |  |
|  |  |  |  |

Hinsichtlich der umgekehrten Bedingung für Trap-Kompatibilität kann es vorkommen, dass eine Zielinstruktion eine Ausnahme auslöst, die im ursprünglichen Quellcode nicht auftreten würde. Solange die VM-Laufzeit solche Ausnahmen erkennt und unterdrückt, wird die Kompatibilität dennoch nicht verletzt,  denn aus Sicht des Gastprogramms ist die Ausnahme *nicht beobachtet* worden.

Tritt eine Trap auf, so wird der Speicher- und Registerzustand an einer bestimmten Ausführungsstelle im Gastprogramm sichtbar (identifiziert durch das Trap/Interrupt-Programmzähler). Speicher- und Registerkompatibilität sind gegeben, wenn die VM diesen Zustand so rekonstruieren kann, wie er auf einer nativen Plattform gewesen wäre.

Diese Anforderung kann die Art der durchführbaren Optimierungen erheblich einschränken. Zum Beispiel in Abbildung {ref}`ch6:fig:rescheduleTrap`: Es wäre vorteilhaft, die Instruktion zur Berechnung von $r6$ im Code nach oben zu verschieben, um sie mit unabhängigen Instruktionen zu überlappen (etwa weil Multiplikationen mehrere Takte benötigen). Diese umgeordnete Variante ist in der Mitte gezeigt. Sollte jedoch die Addition, welche  $r9$ erzeugt, überlaufen (Overflow) und eine Trap auslösen, wäre der Zustand von $r6$ zum Zeitpunkt der Ausnahme nicht korrekt rekonstruierbar.

(ch6:fig:rescheduleTrap)=
**Code, der umgeordnet wird um die Ausführung einer Multiplikation mit einer unabhängigen Instruktion zu überlappen. Gibt es einen Trap bei der Addition (z.B.Überlauf) , ist der Status des Traphandlers verändert**

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **Quelle** |  | **Ziel** |  | **Ziel mit** |
|  |  |  |  | **gesicherten** |
|  |  |  |  | **Registern** |
|  |  |  |  |  |
| $\dots$ |  | $\dots$ |  | $R1\leftarrow R2+R3$ |
| $r1\leftarrow r2+r3$ |  | $R1\leftarrow R2+R3$ |  | $S1\leftarrow R1*R7$ |
| $r9 \leftarrow r1+r5$ | umsortieren | $R6 \leftarrow R1*R7$ |  | $R9 \leftarrow R1+R5$ |
| $r6 \leftarrow r1*r7$ |  | $R9 \leftarrow R1+R5$ | $\Rightarrow trap?$ | $R6 \leftarrow $S1 |
| $r3 \leftarrow r6+1$ |  | $R3 \leftarrow R6+1$ |  | $R3 \leftarrow S1+1$ |
| $\dots$ |  | $\dots$ |  | $\dots$ |
|  |  |  |  |  |

Die Registerkompatibilität lässt sich einfacher erhalten als die Speicherkompatibilität, da Registerwerte leichter gesichert oder wiederhergestellt werden können. Dies zeigt sich im rechten Codebeispiel von Abbildung {ref}`ch6:fig:rescheduleTrap`: Hier wird das Ergebnis der Multiplikation zunächst in ein temporäres Register $S1$ geschrieben und dann an der Stelle, an welcher $r6$ ursprünglich aktualisiert worden wäre, kopiert. Sollte es zu einem Trap kommen, kann die VM den ursprünglichen Zustand mithilfe von $S1$ rekonstruieren.

Wenn intrinsische Kompatibilität gefordert ist, müssen Optimierungen so gestaltet sein, dass alle Register- und Speicherzustände im Fall einer potenziellen Ausnahme wiederherstellbar sind. Falls  die VM-Entwickler bestimmte Annahmen über den Produzenten eines Binärprogramms treffen können,  etwa dass bestimmte Fehler nicht vorkommen, ein bestimmter Compiler verwendet wird, oder dass gewisse Traps niemals ausgelöst werden, ist dies von Vorteil. Es können zusätzliche Optimierungen vorgenommen werden, ohne die extrinsische Kompatibilität zu verletzen.

### Konsistente Registerabbildung
Zunächst nehmen wir an, dass stets ausreichend Zielregister zur Verfügung stehen, um Quellregisterwerte auf Zielregister abzubilden und zusätzliche Optimierungen durchzuführen. Dies setzt möglicherweise voraus, dass deutlich mehr Zielregister als ursprüngliche Quellregister vorhanden sind.

Eine ausreichende Anzahl an Zielregistern ermöglicht,  dass einzelne Quellregister dauerhaft auf Zielregister abgebildet werden können. Zwar wäre theoretisch auch eine weniger dauerhafte Abbildung auf Basis einzelner Übersetzungsblöcke  möglich, jedoch führt eine derart flexible Abbildung zu Komplikationen, wenn ein Übergang zwischen Übersetzungsblöcken  oder von einem Übersetzungsblock zum Interpreter erfolgt. Dies wird im folgenden Beispiel verdeutlicht.

:::{figure} Bilder/Abbildung_4.29.drawio.pdf
:width: 70%
:label: ch6:fig:inkonsitenreg

Eine inkonsistente Registerabbildung. Wenn ein Superblock in einen anderen verzweigt, muss die Quell-zu-Ziel-Registerabbildung korrekt verwaltet werden. Darüber hinaus muss der Interpreter beim Absprung in den Interpreter wissen, welche konkrete Abbildung verwendet wird, damit er seinen Registerkontextblock im Speicher korrekt aktualisieren kann.
:::

Abbildung {ref}`ch6:fig:inkonsitenreg`  zeigt eine Situation, in der zwei verschiedene übersetzte Superblöcke (A und B) zu demselben übersetzten Superblock C verzweigen. Wenn Superblock A und B unterschiedliche Registerabbildungen verwenden (z.\;B. nutzt A das Zielregister $R1$ für das Quellregister $r1$, während B $R2$ verwendet), dann ist mindestens eine der beiden Abbildungen mit der im gemeinsamen Zielblock C verwendeten Abbildung inkonsistent. Folglich müssen am Ende von A und B zusätzliche Register-Kopiervorgänge eingefügt werden, um deren Abbildungen mit der von C in Einklang zu bringen.

Eine ähnliche Situation tritt auf, wenn Superblock B in den Interpreter springt, weil der bedingte Sprung am Ende nicht genommen wird. Beim Eintritt in den Interpreter müssen dann die Werte aus den Zielregistern in den Registerkontextblock kopiert werden, den der Interpreter im Speicher verwaltet. Wenn die Registerabbildung zwischen den Übersetzungsblöcken nicht konsistent ist, muss eine Hilfstabelle bereitgestellt werden, die dem Laufzeitsystem beim Kopieren hilft. Diese Tabelle würde die jeweilige Abbildung für jeden übersetzten Superblock angeben.

Zur Vereinfachung wird daher oft eine feste Quell-zu-Ziel-Registerabbildung an allen Blockgrenzen beibehalten, wobei innerhalb der Superblockgrenzen eine flexiblere Abbildung erlaubt ist. Dies kann in einigen Fällen dazu führen, dass beim Verlassen eines übersetzten Blocks  zusätzliche Registerkopien erforderlich werden.

Es sei jedoch angemerkt, dass eine feste Abbildung nicht zwingend erforderlich ist.  Durch sorgfältige Buchführung während der Übersetzung kann der Übersetzer (unterstützt durch Hilfstabellen) sicherstellen, dass Quell- und Zielabbildungen beim Übergang stets zueinander passen.

## Code-Umsortierung
Eine wichtige Optimierung, die in vielen virtuellen Maschinen durchgeführt wird, ist die Umsortierung von Code. In zahlreichen Mikroarchitekturen wird die Leistung davon beeinflusst, in welcher Reihenfolge die Instruktionen ausgeführt werden. Auch moderne,  dynamisch umordnende superskalarer Prozessoren können von einer Code-Umsortierung im Binärcode profitieren, insbesondere bei Unterschieden in den Latenzen der Funktionseinheiten oder den Latenzen des Cache-Zugriffs.

Aufgrund dieser Bedeutung behandeln wir die Code-Umsortierung noch vor anderen Optimierungen. Die Umsortierung ist eine vergleichsweise leicht verständliche Optimierung, anhand derer sich bereits viele zentrale Probleme diskutieren lassen, die dann auf andere Optimierungen übertragen werden können.

### Primitive Instruktions-Umsortierung

Die wichtigsten Aspekte der Code-Umsortierung lassen sich leichter erfassen, wenn man zunächst das Umsortieren von Instruktionspaaren betrachtet. Dies erlaubt es, die notwendigen Schritte für die Implementierung präziser Traps oder die Einfügung von Kompensationscode an Ein- und Austrittspunkten zu analysieren, um die Korrektheit sicherzustellen.

Die Art der erlaubten Umsortierungen und etwaiger erforderlicher Kompensationscode, also die Regeln für die Umsortierung,  hängen von den beteiligten Instruktionstypen ab. Wir unterteilen Instruktionen  in vier Kategorien:

- Register-Aktualisierungs-Instruktionen ("reg"), die einen Wert in einem Register erzeugen, d. h. den Registerteil des architektonischen Zustands verändern. Dazu zählen typischerweise Ladeoperationen sowie ALU-/Shift-Operationen, die in ein Register schreiben. Sie haben die Eigenschaft, dass ihre Zustandsveränderung *rückgängig gemacht* werden kann, z. B. durch vorheriges Sichern des alten Wertes in einem anderen Register oder im Speicher. Diese Sicherung kann nötig sein, wenn eine umsortierte Instruktion eine Ausnahme (Trap) verursacht und der Zustand der Quell-ISA exakt wiederhergestellt werden muss.
- Speicheroperationen („mem“) – Instruktionen, die einen Wert in den Speicher schreiben, also den im Hauptspeicher abgelegten architektonischen Zustand verändern. In den meisten ISAs betrifft dies nur Speicher-Schreiboperationen, einige CISC-ISAs ermöglichen es allerdings auch, Rechenergebnisse der ALU direkt in den Speicher zu schreiben. [^6] Eine wichtige Eigenschaft ist, dass Änderungen am Speicherzustand nicht ohne Weiteres rückgängig gemacht werden können. Allgemein gilt: Jede Instruktion, deren Zustandseffekt nicht rückgängig gemacht werden kann, sollte in diese Kategorie fallen.
- Sprungbefehle („br“) – Instruktionen, die den Kontrollfluss bestimmen, aber keine Register- oder Speicherwerte verändern. Sprungbefehle lösen keine Traps aus.
- Einsprungpunkte („join“) – Stellen, an denen ein Sprung oder Verzweigungsziel den Codefluss betritt (z. B. innerhalb eines Traces). Obwohl dies keine Instruktionen im eigentlichen Sinne sind, beeinflussen sie die Umsortierung, wenn Instruktionen vor oder hinter sie verschoben werden.

Wir betrachten nun Umsortierungsfälle auf Basis der oben eingeführten Instruktionskategorien. Es gibt 16 mögliche Kombinationen von Instruktionspaaren (jeweils eine von vier Kategorien).  Einige dieser Fälle haben keine Auswirkungen, etwa das Umsortieren zweier Join-Punkte. Im Fokus dieser Diskussion stehen die Anforderungen an eine konsistente Registerzuweisung und die Realisierung präziser Traps.

Zur Strukturierung betrachten wir zunächst das Verschieben von Code im Zusammenhang mit Sprüngen, anschließend das Verschieben über Join-Punkte hinweg und zuletzt die Umsortierung in geradlinigem Code (ohne Verzweigungen).

:::{figure} Bilder/Abbildung_4.31a.drawio.pdf
:label: ch6:code:moverega

Verschiebung von Zuweisungen nach einem Sprung
:::

(ch6:code:movereg)=
**Ein Beispiel für eine Registeraktualisierungsanweisung ($R4 \leftarrow  R1 	\ll 2$), die unter einen
bedingten Sprung verschoben wird; ein Duplikat wird als Kompensationscode auf dem genommenen Sprungpfad verwendet.**

| $\dots$ |  | $\dots$ |  |  |
| --- | --- | --- | --- | --- |
| $R1 \leftarrow$ mem(R6) |  | $R1 \leftarrow$ mem(R6) |  |  |
| $R2 \leftarrow$ mem(R6 +4) |  | $R2 \leftarrow$ mem(R6 +4) |  |  |
| $R3 \leftarrow R1 + 1$ |  | $R3 \leftarrow R1 + 1$ |  |  |
| $R4 \leftarrow R1 \ll 2$ |  | Br exit if $R7 == 0$ | $\Rightarrow$ | $R4 \leftarrow R1 \ll 2$ |
| Br exit if $R7 == 0$ |  | $R4 \leftarrow R1 \ll 2$ |  |  |
| $R7 \leftarrow R7 + 1$ |  | $R7 \leftarrow R7 + 1$ |  |  |
| mem (R6) $\leftarrow R3$ |  | mem (R6) $\leftarrow R3$ |  |  |

Die ersten beiden Fälle sind in Abbildung {ref}`ch6:code:moverega` dargestellt. Sie betreffen das Verschieben von Instruktionen unterhalb eines bedingten Sprungs, der einen Trace oder Superblock verlässt. Instruktionen, die den architektonischen Zustand verändern (egal ob durch Register- oder Speicherschreibungen), dürfen unterhalb eines solchen Sprungs verschoben werden. Wird dies getan, so muss Kompensationscode am Sprungziel eingefügt werden, der die ursprünglich verschobene Instruktion dupliziert. Dadurch wird sichergestellt, dass beim Verlassen des Blocks der gleiche Zustand entsteht wie in der ursprünglichen Reihenfolge. Zum Beispiel wird in Abbildung {ref}`ch6:code:movereg` eine Shift-Instruktion hinter einen bedingten Sprung verschoben. Für den Fall, dass der Sprung tatsächlich genommen wird, wird die verschobene Instruktion am Zielpfad als Kompensationscode erneut ausgeführt.

:::{figure} Bilder/Abbildung_4.32a.drawio.pdf
:width: 80%
:label: ch6:code:movereg2a

Verschiebung von Instruktionen oberhalb eines Sprungs
:::

(ch6:code:movereg2)=
**Ein Beispiel,
bei dem eine Multiplikationsanweisung ($R6 \leftarrow R7 * R2$) über eine bedingte Verzweigung verschoben wird.**

| $\dots$ |  | $\dots$ |  | $\dots$ |
| --- | --- | --- | --- | --- |
| $R2 \leftarrow R1 \ll 2$ |  | $R2 \leftarrow R1 \ll 2$ |  | $R2 \leftarrow R1 \ll 2$ |
| Br exit if $R 8 == 0$ |  | $T1 \leftarrow R7 * R2$ |  | $T1 \leftarrow R7 * R2$ |
| $R6 \leftarrow R7 * R2$ |  | Br exit if $R 8 == 0$ |  | Br exit if $R 8 == 0$ |
| mem (R6) $\leftarrow R3$ |  | $R6 \leftarrow T1$ |  | mem (T1) $\leftarrow R3$ |
| $R6 \leftarrow R2 +2$ |  | mem (T1) $\leftarrow R3$ |  | $R6 \leftarrow R2 +2$ |
|  |  | $R6 \leftarrow R2 +2$ |  |  |

Die nächsten Fälle betreffen das Verschieben von Instruktionen oberhalb eines bedingten Sprungs, wie in Abbildung {ref}`ch6:code:movereg2a` gezeigt. Eine Register-Aktualisierungs-Instruktion kann grundsätzlich vor einen bedingten Sprung verschoben werden. Es müssen jedoch besondere Vorkehrungen getroffen werden, um präzise Traps zu unterstützen. Wenn eine solche Instruktion beispielsweise in das Register $R$ schreibt, muss der alte Wert von $R$ so lange erhalten bleiben, bis die Programmausführung den Punkt erreicht, an dem $R$ ursprünglich überschrieben worden wäre (also nach dem Sprung). Eine Möglichkeit besteht darin, den neuen Wert zunächst in ein temporäres Register $T$ zu schreiben und diesen später in $R$ zu kopieren. Dies ist in Abbildung {ref}`ch6:code:movereg2`  dargestellt: Eine Multiplikationsinstruktion wird vor den Sprung verschoben, das Ergebnis zunächst in T1 geschrieben und nach dem Sprung in R6 kopiert.

In vielen Fällen kann die explizite Kopie später entfallen, wenn der ursprüngliche Wert in $R6$ nicht mehr benötigt wird. In der rechten Spalte von Abbildung {ref}`ch6:code:movereg2` wird das explizite Kopieren daher weggelassen. $T1$ wird jedoch weiterhin benötigt, um das Überschreiben von $R6$ zu verhindern, falls der Sprung genommen wird. Entscheidend ist, dass der korrekte Wert von $R6$ zu jedem Zeitpunkt im Ablauf verfügbar ist, sei es in $R6$ selbst oder in einem temporären Register. Das bedeutet, dass im Zielcode die Lebensspanne des ursprünglichen Werts in $R6$ so lange verlängert wird, bis er im ursprünglichen Ablauf überschrieben worden wäre.

Ein wichtiges Gegenbeispiel von Codeumordnung, die nicht erlaubt ist: Wie in der rechten Spalte von Abbildung {ref}`ch6:code:movereg2a` gezeigt, darf eine Speicher-Schreiboperation nicht vor den Sprung verschoben werden, da wir annehmen, dass Speicheränderungen nicht rückgängig gemacht werden können. Anders als bei Registeroperationen ist es also nicht möglich, den vorherigen Zustand bei einem Trap wiederherzustellen.

Nun wenden wir uns dem Fall zu, dass eine Instruktion vor einen Join-Punkt verschoben wird. Dies tritt in Traces auf, aber nicht in Superblöcken, da Superblöcke nur einen Einstiegspunkt haben. Dies ist die analoge Situation zum vorherigen Fall, in dem Instruktionen hinter einen Sprungpunkt verschoben wurden.

:::{figure} Bilder/Abbildung_4.33a.drawio.pdf
:label: ch6:lst:mvjoina

Verschiebung von Instruktionen vor einen Join-Punkt
:::

(ch6:lst:mvjoin)=
**Ein Beispiel, in dem eine load-Instruktion vor einen Join-Punkt bewegt wird**

|  | $\dots$ |  |  |  | $\dots$ |
| --- | --- | --- | --- | --- | --- |
|  | $R1 \leftarrow R1 +1$ |  |  |  | $R1 \leftarrow R1 +1$ |
| $\Rightarrow$ | $ R7 \leftarrow$ mem (R6) |  |  |  | $R7 \leftarrow mem (R6)$ |
|  | $R7 \leftarrow R7+1 $ |  | $R7 \leftarrow$ mem (R6) | $\Rightarrow$ | $R7 \leftarrow R7+1 $ |
|  | $\dots$ |  |  |  | $\dots$ |

Wie in Abbildung {ref}`ch6:lst:mvjoina` gezeigt, können sowohl Register-Aktualisierungen als auch Speicher-Schreiboperationen vor einen Join-Punkt verschoben werden. Auch hier wird Kompensationscode eingefügt. Die verschobene Instruktion wird an jedem alternativen Einstiegspfad dupliziert. Dies stellt sicher, dass der Zustand korrekt aktualisiert wird, unabhängig davon, auf welchem Weg der Code erreicht wurde.

Dabei ist zu beachten, dass die verschobene Instruktion eigentlich der Join-Punkt ist. Der Join-Punkt selbst wird um eine Position nach unten verschoben. Insofern findet keine tatsächliche Codeverschiebung statt,  nur das Einsprungziel wird geändert. Diese Art der Umordnung ist nur sinnvoll, wenn dadurch weitere Instruktionen nach oben verschoben werden können. Abbildung {ref}`ch6:lst:mvjoin` zeigt ein Beispiel, in dem eine Ladeoperation an einem Join-Punkt über den Join verschoben wird. Der Fall einer Speicher-Schreiboperation ist analog.

Das Verschieben von Register- oder Speicherupdates nach einem Join-Punkt führt hingegen dazu, dass der Zustand immer aktualisiert wird, unabhängig davon, ob dieser Pfad tatsächlich genommen wurde. In fast allen Fällen führt dies zu einem inkorrekten Zustand, wenn der Join-Pfad verwendet wird. Daher wird diese Art der Umsortierung im Folgenden nicht weiter betrachtet.

:::{figure} Bilder/Abbildung_4.34a.drawio.pdf
:width: 90%
:label: ch6:fig:gradla

Verschiebung innerhalb von gradlinigen Coderegionen
:::

(ch6:fig:gradl)=
**Instruktionen, die Register aktualisieren, können vor potenziell auslösenden (trapping) Instruktionen nach oben verschoben werden; der berechnete Wert wird dabei jedoch in einem temporären Register gehalten, falls tatsächlich eine Trap auftritt.**

| $\dots$ |  | $\dots$ |
| --- | --- | --- |
| $R1 \leftarrow R1 * 3$ |  | $R1 \leftarrow R1 * 3$ |
| $mem(R6) \leftarrow R1$ |  | $T1 \leftarrow R7 \ll 3$ |
| $R7 \leftarrow R7 \ll 3$ |  | $mem(R6) \leftarrow R1$ |
| $R9 \leftarrow R7 + R2$ |  | $R7 \leftarrow R1$ |
| $\dots$ |  | $R9 \leftarrow T1 + R2$ |
| $\dots$ |  | $\dots$ |

Nun  betrachten wir die Umsortierung innerhalb geradliniger Codebereiche. Zunächst geht es um Instruktionen, die Register aktualisieren (siehe Abbildung {ref}`ch6:fig:gradla`). Dieser Fall ähnelt dem Verschieben von Registeroperationen vor einen Sprung. Die verschobene Instruktion schreibt zunächst in ein temporäres Register $T$. Später, an der ursprünglichen Position, kann der Wert aus $T$ in das Zielregister kopiert werden. Wie schon zuvor bei der Verschiebung vor einen Sprung entfällt das Kopieren, wenn der Wert vor Ende des übersetzten Blocks sowieso überschrieben wird. Ein Beispiel hierfür ist in Abbildung {ref}`ch6:fig:gradl` dargestellt.

Falls eine Speicheroperation innerhalb des Blocks zu einem Trap führt, kann der Zustand zum Zeitpunkt vor der Speicheroperation wiederhergestellt werden. Die Ausführung kann dann durch Interpretation in der ursprünglichen Reihenfolge fortgesetzt werden. Der Trap tritt dann erneut auf – aber diesmal im korrekt rekonstruierten Zustand.

Andere Arten von Umsortierung in geradlinigem Code führen jedoch zu Problemen, insbesondere das Verschieben einer Speicher-Schreiboperation vor eine andere zustandsverändernde Instruktion. Da eine Speicheroperation nicht rückgängig gemacht werden kann, lässt sich bei einem nachfolgenden Trap der präzise Zustand nicht wiederherstellen. Aus diesem Grund werden diese Umortierungen nicht betrachtet.

### Superblöcke versus Traces
Wie bereits erwähnt, verwenden die meisten dynamischen Übersetzungssysteme Superblöcke anstelle der allgemeineren Traces. Um zu verstehen, warum dies der Fall ist, müssen verschiedene Aspekte betrachtet werden. Zunächst betrachten wir die Leistung in Bezug auf den Instruktions-Cache und  die Sprungvorhersage, anschließend die Herausforderungen bei der dynamischen Bildung und Optimierung von Superblöcken und Traces.

Ein naheliegender Aspekt in Bezug auf den Instruktions-Cache ist, dass Superblöcke durch die Endblock-Duplizierung redundanten Code erzeugen können. Dadurch vergrößert sich die Datenmenge des Caches, was dessen Effizienz beeinträchtigen kann. Allerdings wird dieser Effekt abgeschwächt, da nur stark genutzte Codebereiche in Superblöcke umgewandelt werden. Zudem führt die Struktur von Superblöcken zu längeren, linearen Pfaden, was die Effizienz des Holens von Instruktionen verbessert. Wird bei der Bildung von Superblöcken beobachtet, dass der durch Endblock-Duplizierung verursachte Codezuwachs zu groß wird, lassen sich zusätzliche Beschränkungen setzen. Dies kann etwa eine Begrenzung der maximalen Länge von Superblöcken sein.

Hinsichtlich der Sprungvorhersage ergibt sich eine ähnliche Situation wie beim Instruktions-Cache: Auch hier wirkt sich die größere Arbeitsmenge negativ aus. Beispielsweise wird in Abbildung {ref}`fig:ch6:superblock2` der Block G dreifach dupliziert, sodass der Sprung am Ende von G in einer Sprungvorhersagetabelle dreifach auftaucht. Andererseits können Superblöcke hier auch Vorteile bieten: Ein Superblock kodiert implizit einen Teil der globalen Verlaufshistorie von Sprüngen. Die drei Kopien von Block G am Ende verschiedener Pfade enthalten jeweils unterschiedliche Verlaufsinformationen. Dadurch entsteht ein eingebetteter Verlaufskontext, sodass eventuell ein einfacherer Prädiktor ausreicht oder ein bestehender Prädiktor besser arbeiten kann.

Was Optimierungen betrifft, so erschweren, wie wir zuvor gesehen haben, sowohl Seitenausgänge als auch Join-Punkte interblockbezogene Optimierungen, insbesondere bei der Code-Umsortierung. Der Grund dafür ist, dass oft kein Kompensationscode hinzugefügt werden kann, da der vollständige Ablauf noch nicht bekannt ist. Insbesondere kann Code häufig nicht hinter einen Join-Punkt verschoben werden. Durch das Entfernen von Join-Punkten werden also bestimmte Restriktionen bei der Umsortierung aufgehoben.

Ein weiterer Vorteil des Entfernens von Join-Punkten zeigt sich beim Bildungs- und Optimierungsprozess von Superblöcken und Traces. Dabei muss berücksichtigt werden, dass die betrachteten Basisblöcke dynamische und keine statischen Blöcke sind. Das bedeutet: Beim Bilden von Traces ist nicht a priori bekannt, ob ein bestimmter Punkt im Code später als Join-Punkt wiederverwendet werden wird. Das erschwert die Nachverfolgung, ob ein Ziel bereits Teil eines bestehenden Traces ist, und macht die Bildung komplexer.

Konkret heißt das: Da nur dynamische Blöcke beobachtet werden, kann die Mitte eines Blocks später als Join-Punkt identifiziert werden, was bei der ursprünglichen Bildung nicht bekannt war. Daher muss der Trace-Builder zur Laufzeit bekannte Sprungziele prüfen. Zusätzlich muss er auch Adressbereiche innerhalb bereits übersetzter Blöcke verwalten und durchsuchen, um potenzielle Konflikte zu erkennen.

Ein damit verbundenes Problem besteht darin, dass bereits übersetzte Traces bereits optimiert wurden, allerdings ohne Wissen, dass später ein Join-Punkt in der Mitte auftauchen könnte. Diese nachträgliche Entdeckung eines Join-Punktes kann die ursprüngliche Optimierung ungültig machen oder gefährden. In solchen Fällen muss die Optimierung eventuell rückgängig gemacht oder angepasst werden, was zusätzliche Komplexität in die VM bringt.

Es sei angemerkt, dass die Technik des Trace Scheduling ursprünglich in statischen Compilern eingeführt wurde. Dort war beim Erzeugen der Traces der gesamte Kontrollflussgraph bekannt und Optimierungen mussten nur mit dem Quellprogramm (z. B. in einer Hochsprache) kompatibel bleiben,  nicht aber mit einem existierenden Binärprogramm. Das reduziert viele der Einschränkungen, mit denen virtuelle Maschinen im dynamischen Kontext umgehen müssen.

Aus einem anderen Blickwinkel betrachtet ergibt sich der Hauptvorteil von Superblöcken daraus, dass Kompensationscode ausschließlich an Ausstiegspunkten notwendig ist, was relativ einfach umzusetzen ist. Zudem gibt es nur einen Einstiegspunkt (am Anfang des Superblocks), sodass der Zustand der Register an dieser Stelle leicht definiert werden kann. Man kann die bei Superblöcken erforderliche Endblock-Duplizierung auch als eine Art von „vorweggenommenem Kompensationscode“ interpretieren. Die Analyse, ob Join-Punkte existieren, wird vollständig übersprungen, da durch die Duplikation alle möglichen Pfade explizit abgedeckt werden. Der Code bleibt dabei Hauptpfad-Code und muss nicht speziell als Kompensationscode behandelt werden.

### Code-Optimierungen
Es gibt eine Reihe von Optimierungen, die innerhalb von übersetzten Blöcken angewendet werden können, um die Ausführungszeit zu verringern. Selbst wenn der ursprüngliche Binärcode bereits bei der Übersetzung optimiert wurde, ergeben sich im dynamischen Kontext oft zusätzliche Optimierungsmöglichkeiten. So entfernt zum Beispiel die Bildung von Superblöcken Join-Punkte und erzeugt damit einen lokal veränderten Kontrollfluss im Vergleich zum Originalcode. Das teilweise Einbetten von Prozeduren verwandelt ursprünglich interprozedurale Analysen in intrablock-Analysen.

Wir konzentrieren uns im Folgenden auf solche Optimierungen, die typischerweise im Rahmen dynamischer Optimierung auftreten. Häufig führt die Anwendung einer Optimierung dazu, dass weitere Optimierungen möglich werden.

[4] Die Beispiele sind so strukturiert, dass genau dieser Effekt deutlich wird.

(ch6:fig:constantPop)=
**Konstantenweitergabe und Konstantenfaltung (a) zu (b). Gefolgt von einer  Stärkereduktion von (b) nach (c)**

| $R1 \leftarrow 6$ | $R1 \leftarrow 6$ | $R1 \leftarrow 6$ |
| --- | --- | --- |
| $R5 \leftarrow R1 +2 $ | $R5 \leftarrow 8$ | $R5 \leftarrow 8$ |
| $R6 \leftarrow R7 * R5$ | R6 $\leftarrow R7 * R5$ | $R6 \leftarrow R7 \ll 3$ |
| (a) | (b) | (c) |

(ch6:fig:badjoinn)=
**Ein Join, welches die Optimierung verhindert**

:::{note}
Diese Grafik ist nur in der PDF-Version des Kurstextes enthalten.
:::

### Grundlegende Optimierungen

Abbildung {ref}`ch6:fig:constantPop` zeigt eine Kombination häufiger Optimierungen. Die erste ist die Konstantenweitergabe (*constant propagation*). Hier wird dem Registe $R1$ der konstante Wert $6$ zugewiesen; anschließend wird $R1$ in der nächsten Instruktion verwendet. Daher kann die Konstante $6$ direkt in die folgende Instruktion übernommen werden (was effektiv zu $R5 \leftarrow 6 + 2$ führt). Danach wird eine Konstantenfaltung (*constant folding*) durchgeführt. Die beiden Konstanten $2$ und $6$ werden zu $8$ kombiniert, und die Additionsinstruktion wird durch eine direkte Zuweisung des Werts $8$ an das Register $R5$ ersetzt. Im nächsten Schritt wird die Multiplikation in der dritten Instruktion mittels Stärkereduktion (*strength reduction*) in eine einfache Shift-Operation umgewandelt (z. B. ein Links-Shift um 3 Stellen).

Dieses Beispiel mag zunächst konstruiert erscheinen, denn welcher Compiler würde solch nicht-optimierten Code überhaupt erzeugen? Tatsächlich illustriert das Beispiel einen bereits zuvor angesprochenen Punkt. Abbildung {ref}`ch6:fig:badjoinn` zeigt den ursprünglichen Quellcode. Er entspricht dem aus Abbildung{ref}`ch6:fig:constantPop`a, mit dem Unterschied, dass die Zuweisung an $R5$ ursprünglich an einem Kontrollfluss-Join-Punkt lag. Aus diesem Grund konnte der Compiler keine Konstantenweitergabe vornehmen. Erst durch die Entfernung des Join-Punktes bei der Bildung eines Superblocks wurde die Konstantenweitergabe und damit auch die nachfolgenden Optimierungen, möglich.

Ein weiteres Beispiel, bei dem Superblockbildung eine Optimierung ermöglicht, ist in Abbildung {ref}`ch6:fig:sinking` zu sehen. Häufig ist eine Zuweisung teilweise toter Code (partially dead), d. h. sie ist auf einem Kontrollflusspfad tot, auf einem anderen jedoch nicht. Dies wird in Abbildung {ref}`ch6:fig:sinking`a illustriert: Die Zuweisung an $R3$ vor der Sprung-Instruktion `Br` ist tot, wenn der Sprung nicht genommen wird, aber nicht tot, wenn der Sprung (zu $L1$) genommen wird. Dies führt zu einer Optimierung namens Codeversenkung (*code sinking*). Wird die Zuweisung an $R3$ unterhalb des Sprungs verschoben und am Ziel $L1$ durch eine Kopie kompensiert (Abbildung  {ref}`ch6:fig:sinking`b), wird der teilweise tote Code auf dem Nicht-Sprungpfad zu vollständig totem Code. Die Zuweisung auf dem häufigeren Pfad kann somit entfernt werden (Abbildung {ref}`ch6:fig:sinking`c).

(ch6:fig:sinking)=
**Beispiel für Codeversenkung. Die Zuweisung $R3 \leftarrow R3+R2$ ist teilweise tot. Nach der Verschiebung der Sprunginstruktion ist sie vollständig tot und kann in (c) gelöscht werden**

| $R1 \leftarrow 1$ |  |  |
| --- | --- | --- |
| $R3 \leftarrow R3 + R2$ |  |  |
| Br $L1$ if $R7!=0$ |  |  |
| $R3 \leftarrow R7 + 1$ | L1: | $R3\leftarrow R3 +1$ |
| (a) |  |  |
|  |  |  |
| $R1 \leftarrow 1$ |  |  |
| Br $L1$ if $R7!=0$ |  |  |
| $R3 \leftarrow R3 + R2$ |  |  |
| $R3 \leftarrow R7 + 1$ | L1: | $R3\leftarrow R3 +R2$ |
|  |  | $R3 \leftarrow R3+1$ |
| (b) |  |  |
|  |  |  |
| $R1 \leftarrow 1$ |  |  |
| Br $L1$ if $R7!=0$ |  |  |
| $R3 \leftarrow R7 +1$ | L1: | $R3\leftarrow R3 +R2$ |
|  |  | $R3 \leftarrow R3+1$ |
| (c) |  |  |

Im Kontext der Superblockoptimierung kann die Folge von Instruktionen auf dem Nicht-Sprungpfad Teil des Superblocks sein, die Codeversenkung ist dann einfach eine Reorganisation mit zusätzlichem Kompensationscode am Superblock-Ausgang.

(ch6:fig:copyPop)=
**Kopierweitergabe von (a) nach (b), gefolgt von der Löschung einer toten Instruktion in  (c)**

| $R1 \leftarrow R2 + R3$ | $R1 \leftarrow R2 + R3$ | $R1 \leftarrow R2 + R3$ |
| --- | --- | --- |
| $R4 \leftarrow R1$ | $R4 \leftarrow R1$ |  |
| $R5\leftarrow R5 * R4$ | $R5\leftarrow R5 * R1$ | $R5\leftarrow R5 * R1$ |
| . | . | . |
| . | . | . |
| . | . | . |
| $R4\leftarrow R7 + R8$ | $R4\leftarrow R7 +R8$ | $R4\leftarrow R7 + R8$ |
| (a) | (b) | (c) |

Abbildung {ref}`ch6:fig:copyPop` zeigt ein weiteres Optimierungspaar. In der ursprünglichen Sequenz wird der Wert aus R1 in R4 kopiert. Eine Kopierweitergabe (*copy propagation*) ersetzt $R4$ in der Multiplikation durch $R1$. Dies reduziert zwar nicht die Anzahl der Instruktionen, erhöht aber die Parallelität auf einem superskalaren Prozessor, da die Kopie und die Multiplikation nun unabhängig voneinander ausgeführt werden können. Nach der Kopierweitergabe ist der Wert in $R4$ jedoch tot, d. h. er wird vor seiner nächsten Überschreibung nicht mehr gelesen. Daher kann als zweite Optimierung eine tote Zuweisung entfernt werden.

(ch6:fig:copyExt)=
**Kopierweitergabe von (a) nach (b), gefolgt von einer Unterausdrucksoptimierung (c)**

| $R1 \leftarrow R2 + R3$ | $R1 \leftarrow R2 + R3$ | $R1 \leftarrow R2 + R3$ |
| --- | --- | --- |
| $R5 \leftarrow R2$ | $R5 \leftarrow R2$ | $R5 \leftarrow R2$ |
| $R6\leftarrow R5 + R3$ | $R6\leftarrow R2 + R3$ | $R6\leftarrow R1$ |
| (a) | (b) | (c) |

Ein weiteres Beispiel, bei dem Kopierweitergabe eine Optimierung ermöglicht, ist in Abbildung {ref}`ch6:fig:copyExt` dargestellt. Hier wird eine Kopie von $R2$ nach $R5$ in eine nachfolgende Additionsinstruktion weitergegeben. Dadurch entsteht $R2 + R3$ zweimal, was als gemeinsame Unterausdrucksoptimierung (*common subexpression elimination*) erkannt und eliminiert werden kann. In diesem Fall wird die Kopie nach $R5$ möglicherweise zu einer toten Zuweisung und kann entfernt werden (nicht in der Abbildung dargestellt).

Das letzte Beispiel betrifft das Herausziehen einer invarianten Berechnung aus einer Schleife (*loop-invariant code motion*, auch bekannt als *hoisting*), dargestellt in Abbildung {ref}`ch6:fig:Hoist`. Wenn weder $R2$ noch $R3$ innerhalb der Schleife verändert werden, bleibt der Ausdruck $R1 \leftarrow R2 + R3$ während der gesamten Schleifenlaufzeit konstant. Die Addition kann daher einmalig vor dem Eintritt in die Schleife durchgeführt werden.

Damit ist unser Überblick über häufige Optimierungen abgeschlossen: Redundante Sprungentfernung, Konstantenweitergabe, Kopierweitergabe, Konstantenfaltung, Codeversenkung, Stärke-Reduktion, tote-Zuweisung-Elimination und Schleifeninvarianten-Herausziehen. Auch wenn all diese Optimierungen (und viele weitere) prinzipiell anwendbar sind, haben sie unterschiedliche Auswirkungen auf die Binärkompatibilität. Dies ist oft ein entscheidender Faktor bei der Entscheidung, ob eine Optimierung tatsächlich durchgeführt wird.

(ch6:fig:Hoist)=
**Herausheben einer schleifeninvarianten Ausdrucksberechnung.
(a) Die Berechnung von R1 erfolgt mehrfach innerhalb der Schleife und wird in (b) vor die Schleife verlagert, sodass sie nur einmalig ausgeführt werden muss.**

| L1: | $R1 \leftarrow R2+R3$ |  | $R1 \leftarrow R2+R3$ |
| --- | --- | --- | --- |
|  | mem (R4) $\leftarrow R1$ | L1: | mem (R4) $\leftarrow R1$ |
|  | $R4 \leftarrow R4 + 4$ |  | $R4 \leftarrow R4 + 4$ |
|  | . |  | . |
|  | . |  | . |
|  | . |  | . |
|  | Br L1 if $R7!=0$ |  | Br L1 if $R7!=0$ |
| (a) |  | (b) |  |

### Kompatibilitätsprobleme
Wir wiederholen noch einmal, was wir bereits im Hinblick auf Traps vorher festgehalten haben:

Eine Optimierung gilt im Hinblick auf Traps als sicher, wenn nach ihrer Durchführung jeder Trap im ursprünglichen Quellcode auch im übersetzten Zielcode erkannt wird und entweder einen Trap-Handler im Laufzeitsystem auslöst oder direkt in die Laufzeitumgebung verzweigt. Darüber hinaus muss, zu diesem Zeitpunkt, der präzise architektonische Zustand rekonstruierbar sein.

Es gibt keine strikten Regeln, anhand derer sich in jedem Fall eindeutig bestimmen lässt, welche Optimierungen trap-kompatibel sind. Allerdings gelten Optimierungen, die keine trap-auslösenden Operationen entfernen, in der Regel als sicher. Beispiele hierfür sind:
- Kopierweitergabe
- Konstantenweitergabe
- Konstantenfaltung

Es gibt jedoch Randfälle, in denen selbst diese Optimierungen zu Kompatibilitätsproblemen führen können. Dies ist zum Beispiel der Fall, wenn bei einer Konstantenfaltung ein Überlauf auftritt. Solche Fälle lassen sich meist schon zur Optimierungszeit erkennen und in den entsprechenden Sonderfällen deaktivieren.

Auf der anderen Seite existieren mehrere Optimierungen, die nicht immer sicher sind. Ein Beispiel ist die Eliminierung toter Zuweisungen. Wird dabei eine Instruktion entfernt, die potenziell einen Trap auslösen könnte, ist die Optimierung nicht trap-kompatibel. Der Grund dafür ist, dass im ursprünglichen Quellcode  möglicherweise ein Trap ausgelöst worden wäre. Wird hingegen eine nicht trap-auslösende tote Zuweisung entfernt, ist die Optimierung wahrscheinlich sicher. In solchen Fällen kann es jedoch notwendig sein, die Lebensdauer der Eingabewerte zu verlängern, um sicherzustellen, dass bei einem späteren Trap der präzise Zustand korrekt rekonstruiert werden kann.

Ähnlich problematisch ist das Herausziehen von Instruktionen aus Schleifen, da dies die Trap-Kompatibilität verletzen kann. So wird etwa in Abbildung {ref}`ch6:fig:Hoist` eine potenziell trap-auslösende Instruktion aus der Schleife gezogen. Aus statischer Sicht wurde die Instruktion nicht entfernt, aber aus dynamischer Sicht wurde sie reduziert, denn im Originalcode wurde die Addition in jeder Schleifeniteration ausgeführt, im optimierten Code jedoch nur einmal vor der Schleife.

Auch die Stärkereduktion kann in manchen Fällen sicher sein, in anderen nicht. Beispielsweise ist die Reduktion einer Multiplikation auf eine Shift-Operation, wie in Abbildung {ref}`ch6:fig:constantPop`, vermutlich nicht sicher, da ein möglicher Überlauf bei der Multiplikation beim Shift nicht mehr auftreten würde. Dagegen ist das Ersetzen von $R1*2$ durch $R1+R1$ in der Regel sicher, da ein Überlauf auch beim Addieren erkannt wird.

## Gleiche-ISA-Optimierungssysteme: Spezialfall prozessbasierter virtueller Maschinen
Einige prozessbasierte virtuelle Maschinen führen dynamische Optimierungen durch, ohne eine Binärübersetzung vorzunehmen. Das bedeutet, dass solche dynamischen Optimierer dieselbe ISA für Quell- und Zielarchitektur verwenden. Auch wenn sie üblicherweise nicht als virtuelle Maschinen bezeichnet werden, stellen sie dennoch eine leistungsoptimierte Ausführungsumgebung für Prozesse bereit und sie verwenden viele der gleichen Techniken wie binärübersetzende Prozess-VMs.

Aufgrund dieser Ähnlichkeiten finden viele der für binärübersetzende VMs entwickelten Verfahren auch in den dynamischen Gleiche-ISA-Binär-Optimierern Anwendung, wenn auch in vereinfachter Form. Andererseits eröffnen sich dadurch, dass  Quell- und Ziel-ISA identisch sind,  auch spezielle Optimierungsmöglichkeiten:
- Schnelle Erst-Ausführung *(Emulation)* ist einfacher: Der Quell-Binärcode kann direkt in einen Basisblock-Cache kopiert werden, wobei lediglich Profilierungsinstruktionen eingefügt werden. Sobald sogenannte heiße Coderegionen  identifiziert werden, können diese in einen optimierten Superblock-Cache verschoben werden. Ein Argument für Interpretation ist allerdings, dass sie das Sichern und Wiederherstellen zahlreicher Register beim Wechsel zwischen übersetztem Cache-Code und der Laufzeitumgebung vermeiden kann.
- Dynamische Optimierung ist nicht zwingend notwendig: Wenn sich herausstellt, dass die Optimierung keinen Leistungsgewinn bringt (oder diesen sogar verschlechtert), kann der Optimierer einfach „aussteigen“ (bail out) und den Originalcode direkt ausführen. Dies ist z. B. dann sinnvoll, wenn der Instruktions-Arbeitsbereich sehr groß ist und es aufgrund häufiger Neuübersetzungen zu  einer ungünstigen Nutzung der Caches kommt.
- Stichproben-basierte Profilierung wird attraktiver: Da die Ausführung des Originalcodes keinen messbaren Performanceverlust für den Benutzer bedeutet, kann dieser über längere Zeiträume stichprobenbasiert beobachtet werden, bevor mit der Optimierung begonnen wird.
- Softwareinstrumentierte Profilierung kann dupliziert werden: Eine bewährte Technik besteht darin, den zu profilierenden Code zu duplizieren: eine Kopie wird vollständig instrumentiert, während die Originalkopie bedingte Sprünge zur instrumentierten Version enthält. Wenn Profildaten erhoben werden sollen (dies wird über die Sprünge gesteuert), verzweigt der Originalcode zur instrumentierten Kopie. Nach Abschluss der Profilierung springt die instrumentierte Kopie zurück in den Originalcode.
- Keine semantischen Unterschiede bei Instruktionen: Da Quell- und Zielarchitektur identisch sind, gibt es keine Unterschiede bei den Instruktionssemantiken. Beispielsweise stimmen auch die Semantiken der Bedingungsregister überein, sodass kein zusätzlicher Aufwand für die Emulation von Spezialfällen notwendig ist.

Trotz dieser Vorteile gibt es auch spezifische Probleme bei Gleiche-ISA-Optimierern: Da Quell- und Zielarchitektur dieselbe Speicher- und Registerstruktur verwenden, ergeben sich enge Einschränkungen in Bezug auf Kompatibilität und Ressourcen. Besonders problematisch ist, dass keine temporären (Scratch-)Register zur Verfügung stehen – denn Quell- und Zielregistersatz sind identisch groß. Das kann bestimmte Optimierungen einschränken, insbesondere solche, die temporäre Register benötigen.

Auch beim Sichern und Wiederherstellen von Registerwerten durch die Laufzeitumgebung ergeben sich Schwierigkeiten: Um einen Registerwert auf den Speicher zu schreiben oder von dort zu laden, wird bereits ein freies Register benötigt,  was in dieser Architektur nicht selbstverständlich ist.

Zusätzlich müssen Gleiche-ISA-Systeme auch auf große Binärprogramme vorbereitet sein, die nahezu den gesamten Adressraum belegen. Wie bereits in einem früheren Abschnitt diskutiert, kann es in solchen Fällen erforderlich sein, dass das Laufzeitsystem aussteigt, seinen eigenen Adressraum freigibt und in den Normalmodus der Programmausführung zurückkehrt, um die volle Adressierung durch das Gastprogramm zu ermöglichen.

Obwohl Optimierung für funktional korrekte VM-Implementierungen nicht erforderlich ist, spielt sie eine wichtige Rolle für die Praxis, da Virtualisierung zusätzliche Leistungskosten verursacht. Optimierungstechniken können dazu beitragen, diese Verluste zu minimieren.

## Zusammenfassung
Eine gängige Struktur für eine VM-Implementierung besteht darin, eine gestufte Emulation mit Interpretation oder einfacher Übersetzung zu verwenden, gefolgt von optimierter binärer Übersetzung. Profiling wird typischerweise in den frühen Phasen und manchmal auch für optimierten Code eingesetzt, um den Optimierungsprozess zu leiten. Die größten Leistungssteigerungen kommen in der Regel durch die Bildung von Übersetzungsblöcken mit guten Lokalitätseigenschaften, wie z. B. Inline-Prozeduren und Superblöcken. Sobald übersetzte Superblöcke miteinander verbunden sind, kann die Leistung oft die native Ausführung des Hosts erreichen.

Ein bedeutendes Problem bei der Optimierung ist die Notwendigkeit, den richtigen Zustand im Falle eines Traps oder Interrupts wiederherzustellen. Wie streng diese Anforderung sein muss, hängt vom VM-Typ und den Benutzeranforderungen ab. Wenn eine hohe Kompatibilität erforderlich ist, sind Optimierungen in VMs meist auf einfache Code-Neuanordnungen beschränkt, die keine Instruktionen entfernen. Weitere Herausforderungen ergeben sich aus den unterschiedlichen Größen der Register- und Speicherbereiche von Gast- und Hostsystem. Hat der Host mehr Register und größeren Speicher, ist die Optimierung einfacher, während sie bei weniger oder gleich großen Ressourcen auf dem Host komplexer und langsamer werden kann.

Schließlich werden dynamische Optimierungen oft mit Prozess-VMs und ISA-Übersetzungen in Verbindung gebracht, können jedoch auch auf andere Arten von VMs angewendet werden.

[^1]: Wie auch in den übrigen Beispielen dieses Kapitels verwenden wir eine Register-Transfer-Notation anstelle klassischer Assemblersyntax, um die Darstellung zu vereinfachen.
[^2]: Ein Prefetcher ist eine Hardware- oder Softwareeinheit (typisch im Cache-Subsystem), die Speicherzugriffe vorab vorhersagt und die entsprechenden Daten frühzeitig in den Cache lädt, noch bevor das Programm sie tatsächlich benötigt. Ziel ist es, Cache-Misses zu reduzieren und die effektive Speicherlatenz zu verbergen.
[^3]: Auf Superblöcke werden wir in diesem Kapitel noch ausführlich eingehen
[^4]: Ein Spannbaum eines Kontrollflussgraphen ist eine zyklusfreie Teilmenge der Kanten, die alle Knoten des Programms verbindet.
[^5]: Ein Single Assignment Format (häufig auch Static Single Assignment Form, kurz SSA) ist eine Zwischendarstellung in Compilern und Optimierern, bei der jede Variable nur genau einmal zugewiesen wird. Das bedeutet: Eine Variable wird nicht überschrieben, sondern bei jeder neuen Zuweisung wird eine neue Version dieser Variable erzeugt.
[^6]: Obwohl das auch nur die halbe Wahrheit ist: Die x86-ISA hat zwar einige Instruktionen, die direkt auf den Speicher schreiben, z.B. `INC [mem]`, allerdings führt die CPU intern immer eine Load–ALU–Store-Mikrosequenz aus. Aus ISA-Sicht schreiben wir hier jedoch direkt in den Speicher.
