# Hochsprachen-Virtuelle Maschinen

Im abschließenden Kapitel dieses Kurses befassen wir uns mit Virtuellen Maschinen für Hochsprachen (High-Level Language VMs). Bevor wir ins Detail gehen, motivieren wir diesen Ansatz und ordnen ihn in den Kontext virtueller Maschinen ein.

Ein Computersystem implementiert eine spezifische Befehlssatzarchitektur (ISA) und führt ein darauf abgestimmtes Betriebssystem aus. Beides ist jedoch nur Mittel zum Zweck; entscheidend ist die produktive Arbeit, die durch die eigentlichen Anwendungsprogramme geleistet wird.

In klassischen Systemen ist eine Anwendung fest an das Betriebssystem und die ISA gebunden, wie wir in den vergangenen Kapiteln gesehen haben. Soll eine Anwendung auf einer anderen Plattform laufen, muss sie portiert werden. Dies erfordert mindestens eine Neukompilierung, oft aber auch die Anpassung von Bibliotheken oder die Übersetzung von Betriebssystemaufrufen. Dieser Aufwand fällt für jedes Programm individuell an, und spätere Änderungen oder Fehlerbehebungen müssen erneut in jede portierte Version eingepflegt werden.

Die bereits besprochenen Prozess-VMs stellen hier eine pragmatische Lösung dar. Sie schaffen eine virtuelle Ausführungsumgebung für einen Gastprozess und emulieren ISA sowie Betriebssystemaufrufe. Ein einmal entwickelter Emulator erlaubt theoretisch, beliebige Programme einer Plattform auf einer anderen auszuführen. In der Praxis ist dies jedoch herausfordernd: Betriebssystemschnittstellen sind komplex und konventionelle ISAs weisen viele Eigenheiten auf. Ein schneller und zugleich exakter Emulator ist daher schwer zu realisieren. Prozess-VMs sind somit eher eine *nachträgliche* Lösung, da weder Gastprogramm noch Hostsystem ursprünglich für diese gemeinsame Ausführung konzipiert wurden.

Ein alternativer Ansatz besteht darin, eine *virtuelle* ISA (V-ISA) von Anfang an so zu entwerfen, dass Portabilität über verschiedene Plattformen hinweg gewährleistet ist. Eine solche V-ISA ist frei von architekturspezifischen Eigenheiten und bietet eine höhere Abstraktionsebene. Ergänzend werden häufige Betriebssystemfunktionen in Form einheitlicher Bibliotheken (APIs) bereitgestellt. Diese Abstraktion erlaubt eine einfache Unterstützung durch alle gängigen Betriebssysteme.

Darüber hinaus kann die V-ISA so gestaltet werden, dass sie zentrale Eigenschaften bestimmter Hochsprachen widerspiegelt. Ein Beispiel ist hier die Objektorientierung.  Da maschinenunabhängige und -abhängige Teile klar getrennt werden können kann der Compilerbau vereinfacht werden.  Zudem werden Informationen über Objekte – sogenannte Metadaten – direkt mit übergeben. Virtuelle Maschinen, die speziell auf Hochsprachen ausgerichtet sind, werden daher Hochsprachen-VMs *(High Level Language VMs, HLL-VMs)* genannt.

Eine HLL-VM unterscheidet sich von einer klassischen Prozess-VM vor allem darin, dass ihre ISA nicht für *reale* Prozessoren gedacht ist, sondern ausschließlich für einen virtuellen Prozessor. Für Zugriffe auf das Betriebssystem interagiert das Programm mit *standardisierten APIs* (z. B. für Dateioperationen, Netzwerkzugriffe oder Grafik), die für jedes Betriebssystem effizient implementiert werden können. Ziel ist die Lauffähigkeit derselben HLL-VM auf möglichst vielen Betriebssystemen und Hardwareplattformen. Da diese ISA nur virtuell existiert, spricht man von einer V-ISA.

Ein entscheidender Aspekt moderner V-ISAs ist die Rolle von *Metadaten*. Sie machen oft den größten Teil der Spezifikation aus, während die eigentlichen Instruktionen bewusst einfach gehalten sind. Man könnte daher fast von einer *Datensatzarchitektur* statt einer klassischen *Befehlssatzarchitektur* sprechen.

:::{figure} Bilder/KE7_HllCompile.drawio.pdf
:width: 80%
:label: ch7:fig:CompilerLoader

Beziehung zwischen a) einem konventionellen Compiler und Loader und b) einem Compiler und Loader in einer HLL-VM.
:::

Aus Sicht des Compilers stellt sich der Unterschied zu klassischen Systemen wie folgt dar (siehe Abbildung {ref}`ch7:fig:CompilerLoader`):

In konventionellen Systemen übersetzt der Compiler ein HLL-Programm zunächst in eine Zwischenrepräsentation und anschließend in den Maschinencode für eine konkrete ISA. Dieser Code ist *plattformspezifisch* und nur auf kompatibler Hardware ausführbar.

Bei einer HLL-VM hingegen übersetzt der Compiler das Programm in V-ISA-Code. Dieser wird verteilt und zur Laufzeit von der VM geladen. Die Ausführung erfolgt entweder interpretativ oder durch Binärübersetzung (JIT-Compilation) auf die Host-ISA.

Bekannte Beispiele für HLL-VMs sind:
- P-Code für die Sprache Pascal (eine frühe Form einer HLL-VM),
- die Java Virtual Machine (JVM), ursprünglich für Java entworfen, unterstützt inzwischen jedoch diverse Sprachen,
- die Common Language Infrastructure (CLI) des Microsoft .NET Frameworks, die als Zielplattform für eine ganze Klasse von Hochsprachen dient.

Java und CLI sind heute die wichtigsten Vertreter dieser VM-Klasse. Während Java und die JVM allgemein bekannt sind, wird der Begriff CLI im Sprachgebrauch seltener verwendet; stattdessen steht der Begriff *.NET* im Vordergrund.

Das ursprüngliche .NET Framework (Windows-exklusiv) wurde durch .NET Core und schließlich durch das plattformübergreifende .NET (ab Version 5) abgelöst. Technisch basieren alle Varianten auf den CLI-Prinzipien: Mehrere Hochsprachen (wie `C#, F#, VB.NET`) werden in die Common Intermediate Language (CIL) übersetzt, welche dann von der Common Language Runtime (CLR) ausgeführt wird.

## Exkurs: Die Python Virtual Machine

Ein weiteres prominentes Beispiel ist Python, auch wenn es sich hierbei nicht um eine klassische HLL-VM im Sinne von Java oder CLI handelt. Python-Programme werden zunächst in sogenannten Bytecode übersetzt, der in Dateien mit der Endung *.pyc* zwischengespeichert werden kann. Dieser Bytecode wird anschließend von der Python Virtual Machine (PVM) interpretiert.

Die PVM arbeitet als Bytecode-Maschine, die Instruktionen in einer Interpreter-Schleife („Eval-Loop“) sequenziell ausführt. Anders als Java oder CLI, die stark auf Portabilität, Performance und statische Typsicherheit ausgelegt sind, stehen bei Python dynamische Typisierung und Flexibilität im Fokus.

Im Gegensatz zu Java-Bytecode ist Python-Bytecode nicht plattformübergreifend standardisiert. Er ist primär an die jeweilige Interpreter-Implementierung (meist CPython) gebunden und variiert stark zwischen verschiedenen Python-Versionen, oft ohne Abwärtskompatibilität. Aus diesem Grund werden Python-Anwendungen meist als Quelltext-Skripte (*.py*) verteilt, während Java-Programme oft als kompilierte Binärdateien (.class/.jar) ausgeliefert werden.

In den folgenden Abschnitten werden wir den Aufbau von HLL-Virtuellen Maschinen genauer betrachten.

## Die Pascal-P-Code-Virtuelle Maschine
Bevor wir uns den modernen, objektorientierten Hochsprachen-VMs widmen, lohnt sich ein Blick auf ein wichtiges historisches Beispiel: die Pascal-P-Code-VM. Sie zeigt eindrücklich, wie Plattformunabhängigkeit bereits früh erfolgreich umgesetzt wurde. Die P-Code-VM war maßgeblich für die weite Verbreitung der Programmiersprache Pascal verantwortlich. Ihr entscheidender Vorteil lag in der Vereinfachung des Compiler-Portierens: Ein Compiler musste nur einmal entwickelt werden, um P-Code zu erzeugen, einen einfachen, stackbasierten Zwischencode. Die Ausführung übernahm anschließend eine P-Code-VM, die spezifisch für die Zielplattform implementiert wurde. Um Pascal auf eine neue Architektur zu bringen, musste somit lediglich die VM portiert werden, anstatt einen vollständig neuen Compiler zu schreiben.

### Aufbau einer P-Code-VM
Eine P-Code-VM besteht im Wesentlichen aus zwei Komponenten:
- einem P-Code-Interpreter (oft als Emulator bezeichnet), der den Zwischencode ausführt,
- einer Bibliothek standardisierter Routinen, die den Zugriff auf Betriebssystemfunktionen (z. B. Ein- und Ausgabe) ermöglichen.

Die Bibliotheksroutinen wurden üblicherweise im Maschinencode der Hostplattform implementiert und stellten das Bindeglied zum jeweiligen Betriebssystem dar. Dies erleichterte die Portierung erheblich: Für jedes Betriebssystem mussten lediglich die wichtigsten API-Aufrufe definiert werden, anstatt eine komplexe Kompatibilität auf ABI-Ebene  zu gewährleisten.

### Speicherarchitektur

:::{figure} Bilder/P_Memory.drawio.pdf
:width: 90%
:label: ch7:fig:Pmemmory

P-Code Speicherarchitektur
:::

Die virtuelle ISA des P-Codes basiert auf einem klar strukturierten Speichermodell, das in Abbildung {ref}`ch7:fig:Pmemmory` dargestellt ist:

- **Programmbereich:** Enthält die Instruktionen, die über den Program Counter (PC) adressiert und geladen werden.
- **Konstantenbereich:** Wird vom Compiler gefüllt und enthält unveränderliche Werte (z. B. unmittelbare Operanden).
- **Stack:** Dient sowohl als Operandenstack (für die Ausführung von Instruktionen) als auch zur Verwaltung von Prozedurrahmen (Activation Records).
- **Heap:** Liegt oberhalb des Konstantenbereichs und wird für dynamisch angelegte Datenstrukturen genutzt.

Zur Verwaltung dieses Speichers kommen spezielle Zeiger (Pointer) zum Einsatz:
- **MP (Mark Pointer):** Zeigt auf den Beginn des aktuellen Prozedurrahmens.
- **EP (Extreme Pointer):** Markiert die maximale Ausdehnung des aktuellen Prozedurrahmens (wichtig für Stack-Überlaufschutz).
- **NP (New Pointer):** Kennzeichnet die aktuelle Ausdehnung des Heaps.
- **SP (Stack Pointer):** Zeigt auf das oberste Element des Operandenstacks.

Die Prozedurrahmen im Stack enthalten dabei:
- einen Funktionsrückgabewert (falls vorhanden),
- statische und dynamische Links (zur Verwaltung von verschachtelten Prozeduren und der Aufrufhierarchie),
- die Rücksprungadresse,
- Parameter und lokale Variablen,
- den lokalen Operandenstack.

Besonders wichtig sind die *statischen Links*: Da Pascal lexikalisch verschachtelte Prozeduren erlaubt, muss eine innere Prozedur auf Variablen der sie äußeren Prozeduren zugreifen können. Der statische Link ermöglicht diese Referenzierung.

### Instruktionssatz
Der P-Code-Instruktionssatz (die V-ISA) ist minimalistisch gestaltet. Er umfasst nur wenige Instruktionsarten:
- **Stackoperationen:** Laden und Speichern von Werten zwischen Speicher (Variablen) und dem Operandenstack.
- **Arithmetische und logische Operationen:** Arbeiten direkt auf dem Stack (z. B. `adi` für die Addition von Integern, `adr` für Fließkommazahlen/Reals).

Neben Integer- und Fließkommazahlen werden auch Booleans, Zeichen (Char), Mengen (Sets) und Zeiger unterstützt. Eine Instruktion besteht meist aus einem Opcode und Parametern, wie etwa einem Offset, der eine relative Position im Speicher angibt.

<!– footnotesize –>
```{code-block} c
:label: ch7:fig:Byte
:caption: Ein Beispiel für P-Code
lodi 0 3    // Lade Variable aus dem aktuellen Prozedurrahmen
            // (0 = aktuelle Ebene) bei Offset 3 auf den Stack
ldci 1      // Pushe Konstante 1 auf den Operandenstack
addi        // Addiere die beiden obersten Werte des Stacks
stri 0 3    // Speichere das Ergebnis (vom Stack) zurück in
            // den aktuellen Rahmen an Offset 3
```

<!– end footnotesize –>

Ein Beispiel ist in Abbildung {ref}`ch7:fig:Byte` dargestellt. Hier wird eine lokale Variable inkrementiert. Die Variable befindet sich an Offset 3 im aktuellen Prozedurrahmen (markiert durch den MP-Zeiger; die "0" steht für die aktuelle Verschachtelungsebene). Zunächst wird der Wert der Variable auf den Operandenstack geladen. Danach wird die Konstante $1$ auf den Stack gelegt, die Addition ausgeführt und das Ergebnis an die ursprüngliche Speicherposition zurückgeschrieben.

### Bedeutung und Eigenschaften
Obwohl die P-Code-VM im Vergleich zu heutigen Systemen sehr einfach aufgebaut war, setzte sie Maßstäbe für spätere HLL-VMs, insbesondere für die Java-VM. Sie etablierte zentrale Konzepte, die bis heute Bestand haben:

- **Stackbasierte Architektur:** Die P-Code V-ISA benötigt nur minimale Registerunterstützung und lässt sich leicht auf verschiedene Host-ISAs abbilden. Zudem führt der Stack-Ansatz zu sehr kompaktem Binärcode, was angesichts der damaligen Speicherknappheit ein entscheidender Vorteil war.
- **Abstraktion von Speicherzellen:** Größe und Struktur einer Speicherzelle werden von der VM verborgen, was die Portabilität über Wortbreiten hinweg sichert.
- **Abstraktes Speicherlayout:** Stack und Heap werden unabhängig von der konkreten Hostarchitektur verwaltet; absolute physische Speicheradressen spielen für das Programm keine Rolle.
- **Betriebssystemschnittstelle über Bibliotheken:** Programme interagieren nicht direkt, sondern über standardisierte Routinen mit dem OS. Zwar führte dies bei P-Code oft zu eingeschränkten I/O-Fähigkeiten (da nur ein „kleinster gemeinsamer Nenner“ realisiert wurde), doch die Grundidee der Abstraktionsschicht ist für moderne HLL-VMs essenziell.

Viele dieser Konzepte werden Ihnen im weiteren Verlauf des Kapitels bei der Betrachtung moderner VMs erneut begegnen.

## Moderne, objektorientierte Hochsprachen-VMs

Die ursprüngliche P-Code-Architektur wurde konzipiert, um eine eigenständige Umgebung bereitzustellen, in der Nutzer Programme lokal kompilieren und ausführen konnten. Dabei vereinfachte der Einsatz von P-Code vor allem die Portierung von *Pascal-Compilern* auf neue Zielplattformen: Sobald ein P-Code-Emulator (Interpreter) implementiert war, ließen sich Programme auf der neuen Architektur kompilieren und ausführen. Dieser Ansatz bewährte sich, weshalb zahlreiche Compiler für Hochsprachen auf virtuelle Maschinen als Zwischenschicht setzten.

In modernen, vernetzten Umgebungen ist die Situation jedoch deutlich komplexer. Die  IT-Landschaft ist geprägt von einer  Heterogenität an Prozessorarchitekturen (ARM, x86, RISC-V), Betriebssystemen (Windows, Linux, macOS, Android), Speicherhierarchien und Peripheriegeräten. Software für jede denkbare Kombination dieser Faktoren separat zu kompilieren, zu verteilen und zu warten, wäre ökonomisch und technisch kaum realisierbar. An dieser Stelle bieten Hochsprachen-VMs (HLL-VMs) entscheidende Vorteile: Für jede Plattform wird einmalig eine VM implementiert. Programme, die in die entsprechende virtuelle Instruktionssatzarchitektur (V-ISA) kompiliert wurden, können anschließend plattformunabhängig verteilt und ausgeführt werden. Der Fokus verschiebt sich somit von der Portierbarkeit des Compilers hin zur plattformunabhängigen Distribution der Anwendungssoftware („Write Once, Run Anywhere“).

Moderne HLL-VMs gehen dabei weit über die reine Instruktionsabstraktion hinaus: Sie abstrahieren auch die Datenhaltung und Metadaten vom zugrunde liegenden System. Während ältere P-Code-Konzepte Datenstrukturen oft implizit (durch Speicheroffsets) kodierten, nutzen heutige VMs eine explizite *Metadatenbeschreibung*. Die Programmdateien (Binaries) enthalten neben dem plattformunabhängigen Code auch umfangreiche Metadaten, welche die Objekte, ihre Attribute sowie ihre Beziehungen zueinander definieren.
Die Laufzeitumgebung der VM besteht typischerweise aus einer Emulations-Engine, die den Code entweder interpretiert oder Just-in-Time (JIT) in nativen Maschinencode übersetzt, sowie einem Loader. Letzterer überführt die plattformunabhängigen Metadaten beim Laden in interne, plattformspezifische Speicherstrukturen. Dieser Prozess ist in Abbildung {ref}`ch7:fig:hllArchitket` dargestellt.

:::{figure} Bilder/Aufbau_HLLVM.drawio.pdf
:width: 90%
:label: ch7:fig:hllArchitket

Transformation einer maschinenunabhängigen Programmdatei in maschinenabhängigen Code und Daten. Die gestrichelten Linien zeigen die Transformation von Code und Daten beim Ladevorgang; die durchgezogenen Linien visualisieren den Zugriff bzw. die Verarbeitung während der Emulation.
:::

Im Folgenden werden wir uns primär mit der Java Virtual Machine (JVM) befassen, da sie den bekanntesten und am weitesten verbreiteten Vertreter moderner Hochsprachen-VMs darstellt.

## Die Java Virtual Machine (Spezifikation)
Die folgenden Abschnitte, welche die Spezifikation der Java Virtual Machine (JVM) beschreiben, basieren maßgeblich auf der Java SE 24 Spezifikation {cite}`JVMSE24`, die unter anderem über die Webseite von Oracle zugänglich ist. Obwohl die Spezifikation regelmäßigen Aktualisierungen unterliegt, bleiben viele grundlegende Prinzipien über alle Versionen hinweg konstant.

### Datentypen in der JVM

Analog zur Programmiersprache Java unterscheidet die JVM zwei grundlegende Typkategorien:
- **Primitive Typen**: Einfache Werte wie Ganzzahlen, Gleitkommazahlen oder boolesche Werte.
- **Referenztypen**: Verweise auf Objekte oder Arrays.

Diese Werte können in Variablen gespeichert, als Argumente übergeben oder von Methoden zurückgegeben werden.

Ein entscheidendes Merkmal der JVM-Architektur ist, dass die Typprüfung weitgehend vom Compiler zur Übersetzungszeit übernommen wird. Die JVM muss daher zur Laufzeit nicht explizit bei jedem Zugriff prüfen, welche Typen vorliegen. Stattdessen spiegelt sich der Datentyp im Instruktionssatz der JVM wider: Es existieren spezifische Opcodes für verschiedene Datentypen. Dies lässt sich am Beispiel der Additionsoperation verdeutlichen:
- `iadd`: Addition von zwei `int`-Werten
- `ladd`: Addition von zwei `long`-Werten
- `fadd`: Addition von zwei `float`-Werten
- `dadd`: Addition von zwei `double`-Werten

### Primitive Typen und Werte

Die von der JVM unterstützten primitiven Datentypen umfassen die *numerischen Typen*, den Typ *boolean* sowie den internen Typ *returnAddress*.

Die numerischen Typen unterteilen sich wiederum in ganzzahlige Typen und Gleitkommatypen.

Die *Ganzzahltypen* sind:
- `byte`: 8-Bit vorzeichenbehaftete Zweierkomplement-Ganzzahlen. Standardwert: $0$. Wertebereich: $-128$ bis $127$ ($-2^7$ bis $2^{7}-1$).
- `short`: 16-Bit vorzeichenbehaftete Zweierkomplement-Ganzzahlen. Standardwert: $0$. Wertebereich: $-32\,768$ bis $32\,767$ ($-2^{15}$ bis $2^{15}-1$).
- `int`: 32-Bit vorzeichenbehaftete Zweierkomplement-Ganzzahlen. Standardwert: $0$. Wertebereich: $-2\,147\,483\,648$ bis $2\,147\,483\,647$ ($-2^{31}$ bis $2^{31}-1$).
- `long`: 64-Bit vorzeichenbehaftete Zweierkomplement-Ganzzahlen. Standardwert: $0$. Wertebereich: $-2^{63}$ bis $2^{63}-1$.
- `char`: 16-Bit vorzeichenlose Ganzzahlen zur Codierung von Unicode-Zeichen (UTF-16 Code Units). Wertebereich: $0$ bis $65\,535$. Da Unicode mehr Zeichen umfasst, als in 16 Bit passen, entspricht ein `char` nicht immer einem vollständigen Zeichen; manche Zeichen (z. B. Emojis) benötigen zwei aufeinanderfolgende `char`-Werte

Die *Gleitkommatypen* sind:
- `float`: Entspricht exakt den im 32-Bit-IEEE-754-binary32-Format darstellbaren Werten. Standardwert: $+0.0$.
- `double`: Entspricht exakt den im 64-Bit-IEEE-754-binary64-Format darstellbaren Werten. Standardwert: $+0.0$.

Seit Java SE 15 referenziert die JVM die IEEE-754-Version von 2019. In früheren Versionen (vor Java SE 15) wurde der Standard von 1985 verwendet, in dem `binary32` noch als `single` und `binary64` als `double` bezeichnet wurden.

Die Werte des Typs *boolean* kodieren die logischen Wahrheitswerte `true` (wahr) und `false` (falsch), wobei der Standardwert `false` ist.

Historisch betrachtet wurde `boolean` in der ersten Ausgabe der JVM-Spezifikation nicht als eigenständiger Typ geführt, genoss aber dennoch eingeschränkte Unterstützung. Erst mit der zweiten Ausgabe wurde `boolean` formal als Typ definiert. Trotz dieser Definition ist die Unterstützung auf Instruktionsebene limitiert: Es gibt keine JVM-Instruktionen, die ausschließlich auf einzelnen `boolean`-Werten operieren (wie etwa eine hypothetische `addb`-Operation). Stattdessen werden Ausdrücke der Programmiersprache Java, die auf `boolean` operieren, vom Compiler in Operationen übersetzt, die auf `int`-Werten arbeiten.[^1]

Eine Ausnahme bilden Arrays: Die JVM unterstützt `boolean`-Arrays direkt. Mit der Instruktion `newarray` können solche Arrays erzeugt und mittels spezialisierter Instruktionen manipuliert werden. In der JVM-Implementierung von Oracle werden `boolean`-Arrays intern  als `byte`-Arrays kodiert, wobei jedes Element 8 Bit belegt.

### returnAddress
Werte des Typs *returnAddress* sind Zeiger auf Opcodes von JVM-Instruktionen. Dieser Typ ist ein technisches Relikt: Er wurde primär für die Instruktionen `jsr` (jump subroutine) und `ret` konzipiert, um `finally`-Blöcke in älteren Java-Versionen zu implementieren. Moderne Java-Compiler (ab Java 6/7) erzeugen diese Befehle nicht mehr, sondern duplizieren den Bytecode für Ausnahmebehandlungen, womit dieser Typ in der Praxis kaum noch Relevanz besitzt.

### Referenztypen
Neben den primitiven Datentypen unterstützt die Java Virtual Machine Referenztypen. Im Gegensatz zu Zeigern in Sprachen wie C/C++ erlauben JVM-Referenzen keine Zeigerarithmetik; sie fungieren als abstrakte „Handles“ auf Objekte, deren physische Speicheradresse sich durch die Garbage Collection zur Laufzeit ändern kann.
- **Klassentypen**: Verweisen auf Instanzen einer Klasse.
- **Arraytypen**: Verweisen auf Arrays.
- **Schnittstellentypen** *Interface Type*: Verweisen auf Objekte oder Arrays, die eine spezifische Schnittstelle implementieren.

Ein Arraytyp wird durch seinen *Komponententyp* (component type) definiert. Ein Array enthält dabei Elemente genau dieses Typs. Besonders bei mehrdimensionalen Arrays zeigt sich die rekursive Natur des Typsystems: Der Komponententyp eines Arrays kann selbst wiederum ein Arraytyp sein. Löst man diese Struktur rekursiv auf, gelangt man schließlich zum sogenannten *Elementtyp*. Dieser muss zwingend ein primitiver Typ, ein Klassentyp oder ein Schnittstellentyp sein.

Jede Referenz in der JVM kann zudem den speziellen Wert `null` annehmen, der eine Referenz ohne assoziiertes Objekt kennzeichnet. `null` besitzt keinen Laufzeittyp, ist aber zu jedem Referenztyp kompatibel. Da `null` den Standardwert aller Referenztypen darstellt, werden Referenzvariablen standardmäßig damit initialisiert. Die konkrete binäre Repräsentation von `null` ist in der Spezifikation nicht vorgeschrieben.
### Laufzeitdatenbereiche

:::{figure} Bilder/java_data_area.drawio.pdf
:label: fig:ch7:javadata

Laufzeitdatenbereiche der JVM
:::

Um Java-Programme auszuführen, organisiert die JVM verschiedene Laufzeitdatenbereiche, die entweder pro Thread oder für die gesamte virtuelle Maschine existieren. Einige davon werden beim Start der JVM angelegt und erst bei ihrer Beendigung wieder freigegeben, andere entstehen und verschwinden mit den einzelnen Threads. Ein Überblick ist in Abbildung {ref}`fig:ch7:javadata` beispielhaft für ein Java-Programm mit drei Threads dargestellt.

:::{figure} Bilder/KE7JavaFrame.drawio.pdf
:width: 50%
:label: ch7:fig:frame

Java Stack Architektur
:::

### Thread-eigene Strukturen

Jeder Thread verfügt zunächst über ein eigenes Programm-Zähler-Register (*PC-Register*). Dieses Register speichert die Adresse der aktuell auszuführenden Bytecode-Instruktion, solange keine native Methode ausgeführt wird (in diesem Fall ist der Wert undefiniert). Damit hat jeder Thread stets die Information, an welcher Stelle er sich gerade im Bytecode befindet.

Zusätzlich erhält jeder Thread einen eigenen JVM-Stack, der beim Start des Threads erzeugt wird. Dieser Stack dient der Speicherung von sogenannten *Frames*, welche die lokalen Variablen, Zwischenergebnisse und Kontrollinformationen für Methodenaufrufe enthalten. Für jeden Methodenaufruf wird ein neuer Frame erzeugt, was zu einer Stack-Struktur führt, wie sie in Abbildung {ref}`ch7:fig:frame` dargestellt ist. Arrays oder Objekte können nicht direkt im Stack platziert werden, sondern nur Referenzen auf sie. Auf den Aufbau eines Frames gehen wir gleich noch detaillierter ein.

Abhängig von der Implementierung kann ein JVM-Stack eine feste Größe besitzen oder dynamisch wachsen und wieder schrumpfen.

### Der Heap-Speicher
Alle Threads teilen sich den *Heap-Speicher* der JVM. In diesem Bereich werden sämtliche Objekte und Arrays dynamisch alloziert. Die Verwaltung dieses Speichers übernimmt ein automatisches Speicherverwaltungssystem, das unter dem Begriff *Garbage Collector* bekannt ist. Der Heap kann, wie der Stack, entweder eine feste Größe haben oder dynamisch angepasst werden.

### Der Methodenbereich
Neben dem Heap existiert der sogenannte Methodenbereich (*Method Area*). Er ist ebenfalls für alle Threads sichtbar und enthält die Strukturen, die für Klassen benötigt werden: den *Pool der Laufzeit-Konstanten* (auch *Konstantenpool* genannt), Feld- und Methodendaten sowie den Bytecode der Methoden und Konstruktoren.   Obwohl der Methodenbereich laut Spezifikation logisch Teil des Heaps ist, verwalten moderne JVM-Implementierungen (wie Oracle HotSpot ab Java 8) diesen Speicher oft separat im sogenannten *Native Memory* unter der Bezeichnung **Metaspace**{cite}`OracleJava8GCTuning`.
Damit übernimmt er eine Rolle, die in nativen Architekturen dem Textsegment eines laufenden Prozesses entspricht. Auch dieser Bereich kann fest oder variabel dimensioniert sein.

### Laufzeit-Konstantenpool
Der Laufzeit-Konstantenpool (*run-time constant pool*) ist eine zentrale Datenstruktur jeder Java Virtual Machine. Er wird für jede geladene Klasse und jede Schnittstelle erzeugt. Er dient als Symboltabelle und enthält alle Informationen, die zur Ausführung des Bytecodes benötigt werden: von symbolischen Referenzen auf Methoden oder Felder bis hin zu konkreten Zahlen- und Zeichenkettenwerten.
Dieser Pool ist entscheidend für das Konzept des *Dynamic Linking* in Java: Da Referenzen auf andere Klassen und Methoden symbolisch gespeichert sind, kann die JVM die konkreten Speicheradressen erst zur Laufzeit auflösen. Dies ermöglicht es, einzelne Klassen auszutauschen, ohne das gesamte Programm neu kompilieren zu müssen.

Beim Laden einer Klasse oder einer Schnittstellenklasse wird der Laufzeit-Konstantenpool aus der in der `.class`-Datei enthaltenen `constant_pool table` aufgebaut (die `.class`-Datei besprechen wir später noch genauer). Dabei werden symbolische Referenzen und statische Konstanten in eine Form überführt, die zur Laufzeit effizient verwendet werden kann.

Schließlich können Implementierungen der JVM auch sogenannte *Native-Method-Stacks* bereitstellen, welche zur Ausführung nativer Methoden in Sprachen wie C oder C++ genutzt werden. Sie werden typischerweise pro Thread angelegt und können, je nach Implementierung, entweder fest oder dynamisch dimensioniert sein.

### Frames

Die Ausführung einer Methode in der Java Virtual Machine ist eng mit der Datenstruktur eines sogenannten *Frames* verknüpft. Ein Frame speichert nicht nur Variablen und Zwischenergebnisse, sondern steuert auch den Ablauf von Methodenaufrufen, das dynamische Binden (Dynamic Linking), die Rückgabe von Werten und die Weitergabe von Ausnahmen.

Jedes Mal, wenn eine Methode aufgerufen wird, legt die JVM einen neuen Frame auf dem Stack des aufrufenden Threads an. Dieser Frame bleibt so lange aktiv, bis die Methode endet – sei es durch eine reguläre Rückkehr oder durch das Auftreten einer unbehandelten Ausnahme. Sobald die Methode abgeschlossen ist, wird der zugehörige Frame zerstört. Da Frames stets auf dem Stack des Threads angelegt werden, der die Methode aufruft, ist ihre Lebensdauer strikt an diesen Thread gebunden; ein Frame kann niemals von einem anderen Thread referenziert werden.

Ein Frame besteht im Wesentlichen aus drei Bereichen:
1. einem *Array für die lokalen Variablen*,
2. einem *Operanden-Stack*[^2] und
3. einer Referenz auf den *Laufzeit-Konstantenpool* der Klasse, zu der die Methode gehört.

Die Größe des Variablenarrays und die maximale Tiefe des Operanden-Stacks sind bereits zur Kompilierzeit festgelegt und werden zusammen mit dem Bytecode der Methode gespeichert. Damit ist der Speicherbedarf für einen Frame im Voraus bekannt, und die JVM kann beim Methodenaufruf die benötigten Strukturen effizient allozieren. Zusätzlich können Implementierungen der VM eigene Informationen in einem Frame ablegen, etwa für Debugging oder Optimierung.

Es ist immer nur ein einziger Frame pro Thread zu einem bestimmten Zeitpunkt aktiv: derjenige der gerade ausgeführten Methode. Dieser wird als *aktueller Frame* bezeichnet, und die darin enthaltene Methode ist die *aktuelle Methode*. Mit jedem Methodenaufruf wird ein neuer Frame angelegt, der die Kontrolle übernimmt. Kehrt die Methode zurück, übergibt dieser Frame das Ergebnis an den aufrufenden Frame und wird anschließend verworfen. Auf diese Weise wechseln Frames nach dem Stapelprinzip (LIFO) zwischen aktiv und inaktiv.

### Lokale Variablen
Die *lokalen Variablen* eines Frames sind in einem Array organisiert, dessen Länge durch den Compiler bestimmt wird. Jede Variable (Slot) kann Werte vom Typ `int`, `float`, `reference` oder `returnAddress` aufnehmen. Größere Werte wie `long` oder `double` benötigen zwei aufeinanderfolgende Slots (Category 2 Types). Die Variablen sind über Indizes adressierbar, beginnend bei $0$.
Der Compiler optimiert den Speicherbedarf der lokalen Variablen: Da nicht alle Variablen einer Methode gleichzeitig benötigt werden, führt der Compiler eine Lebensdaueranalyse (*Liveness Analysis*) durch. Variablen, deren Lebenszyklen sich nicht überschneiden, können denselben Slot im Array der lokalen Variablen (Slot Reuse) verwenden, was die Größe des Frames minimiert.

Bei *Instanzmethoden*[^3] wird im ersten Slot (Index 0) automatisch die Referenz auf das aktuelle Objekt gespeichert (das `this` der Methode), während die eigentlichen Methodenparameter in den darauffolgenden Slots liegen.

### Der Operanden-Stack
Das zweite zentrale Element ist der *Operanden-Stack*. Er funktioniert ebenfalls nach dem LIFO-Prinzip (Last-In, First-Out). Die JVM ist eine stack-basierte Architektur: Sie besitzt keine Register für Berechnungen. Stattdessen werden Werte durch bestimmte Bytecode-Instruktionen auf den Operanden-Stack geladen und auch wieder entnommen.

Ein Beispiel verdeutlicht dies: Eine Addition zweier Ganzzahlen mit der Instruktion `iadd` entnimmt die obersten zwei Werte (`int`) vom Stack, addiert sie und legt das Ergebnis zurück auf den Stack.
Da jeder Slot des Operanden-Stacks einen Wert beliebigen JVM-Typs aufnehmen kann, variiert der Platzbedarf: Während `int` oder `float` einen Slot benötigen, belegen `long` und `double` auch auf dem Operanden-Stack zwei Slots.

Der Operanden-Stack ist streng typisiert. Es ist nicht erlaubt, etwa zwei `int`-Werte auf den Stack zu legen und sie als `long` weiterzuverarbeiten. Nur wenige spezielle Anweisungen wie `dup` (Duplizieren) oder `swap` (Vertauschen) operieren auf Rohwerten. Die Einhaltung dieser Typ-Sicherheit überprüft die JVM bereits beim Laden der Klassen durch die sogenannte *Bytecode-Verifikation*.

### Referenz auf den Konstantenpool
Ein weiteres wesentliches Element jedes Frames ist die Referenz auf den Laufzeit-Konstantenpool der zugehörigen Klasse. Diese Referenz erlaubt das *dynamische Binden* von Methoden und Variablen während der Ausführung. Symbolische Verweise im Bytecode – etwa Namen von aufzurufenden Methoden – werden dadurch zur Laufzeit in konkrete Speicheradressen aufgelöst.

### Methodenabschluss
Schließt eine Methode regulär ab, so gibt ihr Frame gegebenenfalls ein Ergebnis zurück und stellt den Ausführungszustand des *aufrufenden* Frames wieder her. Dies umfasst die Wiederherstellung von lokalen Variablen, Operanden-Stack und dem Programmzähler (PC). Der Programmzähler des Aufrufers wird dabei auf die *nächste* Instruktion nach dem Methodenaufruf gesetzt. Das Ergebnis der beendeten Methode wird oben auf den Operanden-Stack des aufrufenden Frames gelegt, sodass dieser nahtlos weiterarbeiten kann.

### Ausnahmen (Exceptions)
Die JVM definiert eine Reihe von Ausnahmen (*Exceptions*), die während der Ausführung auftreten können. Eine grundlegende Regel ist: Jede Ausnahme muss behandelt werden – sei es durch den Programmcode oder ultimativ durch die JVM selbst (Abbruch).

In der JVM werden Ausnahmen durch Instanzen der Klasse `Throwable` (oder deren Unterklassen) repräsentiert. Wird eine solche Ausnahme ausgelöst (*geworfen*), kommt es zu einem sofortigen, nicht-lokalen Kontrollflusswechsel: Die normale Programmausführung an der Fehlerstelle bricht ab, und die Kontrolle sucht nach einer passenden Behandlungsroutine.

Man unterscheidet zwei Arten von Ausnahmen:
- **Synchrone Ausnahmen**: Sie treten als direkte Folge einer Bytecode-Instruktion des laufenden Threads auf.
  Beispiele:
  - Zugriff außerhalb der Array-Grenzen\ (`ArrayIndexOutOfBoundsException`).
- Division durch Null (`ArithmeticException`).
- Fehler beim Laden oder Linken einer Klasse.
- **Asynchrone Ausnahmen**: Diese können jederzeit auftreten und resultieren meist aus externen Ereignissen oder internen Fehlern der JVM (z. B. `InternalError` oder veraltete Mechanismen wie `Thread.stop()`). Um die Komplexität zu begrenzen, prüft die JVM nur an definierten Punkten im Code (sogenannten *Safepoints*, oft bei Sprüngen oder Rückkehrbefehlen) auf solche Ausnahmen.

> ****Präzision von Ausnahmen****

Ein wichtiges Prinzip der JVM ist, dass Ausnahmen *präzise* sind. Das bedeutet: Wenn eine Ausnahme geworfen wird, müssen alle Instruktionen *vor* der Fehlerstelle vollständig abgeschlossen sein, und keine Instruktion *nach* der Fehlerstelle darf bereits sichtbare Effekte haben. Selbst wenn der JIT-Compiler Befehle zur Optimierung umordnet oder spekulativ ausführt, muss er im Fehlerfall den exakten Zustand an der Fehlerstelle rekonstruieren können (De-Optimization).

### Exception Handler
Jede Methode kann eine Tabelle mit Ausnahme-Behandlungsroutinen (*Exception Table*) besitzen. Ein Eintrag definiert:
- den Bereich des Bytecodes (Start- und End-Offset), für den der Handler gilt,
- den Typ der Ausnahme, die abgefangen wird,
- die Zieladresse (Handler-PC), an der der Behandlungscode beginnt.

Ein Beispiel für einen solchen Eintrag zeigt Abbildung {ref}`ch7:tab:exception`. Er besagt: Tritt im Code-Bereich von Offset 8 bis 12 eine `ArithmeticException` auf, springe zu Offset 96.

(ch7:tab:exception)=
**Beispielhafter Eintrag in der Exception-Tabelle**

| **Von** | **Bis** | **Ziel** | **Typ** |
| --- | --- | --- | --- |
| 8 | 12 | 96 | ArithmeticException |

Wird eine Ausnahme geworfen, durchsucht die JVM die Tabelle der aktuellen Methode von oben nach unten. Ein Handler *passt*, wenn:
1. der aktuelle Programmzähler (PC) im definierten Bereich liegt, und
2. der geworfene Ausnahmetyp dem Typ des Handlers entspricht (oder eine Unterklasse ist).

### Unwinding the Stack
Findet sich kein passender Handler in der aktuellen Methode, geschieht Folgendes:
1. Der aktuelle Frame wird verworfen (Stack Unwinding).
2. Die Ausnahme wird an den aufrufenden Frame (den vorherigen Frame auf dem Stack) weitergereicht.
3. Dieser Prozess wiederholt sich entlang der Aufrufkette.

Wird bis zum obersten Frame des Threads kein Handler gefunden, terminiert der Thread. Zuvor greift jedoch noch ein letzter Sicherheitsmechanismus:
1. Hat der Thread einen expliziten *Uncaught Exception Handler* gesetzt, wird dieser ausgeführt.
2. Falls nicht, wird die Methode `uncaughtException` der zugehörigen `ThreadGroup` aufgerufen.
3. Standardmäßig gibt die JVM dann den Stacktrace auf der Konsole aus und beendet den Thread.

### Java Instruktionen
Die Java-V-ISA ist Stack-basiert. Jede Instruktion der JVM besteht aus einem Opcode (einem einzelnen Byte) und, abhängig vom Befehl, aus weiteren Bytes, die Operanden darstellen.
Manche Instruktionen bestehen nur aus dem Opcode (ein Byte).
Andere bestehen aus Opcode und einem oder mehreren Index-Bytes. Diese Indizes verweisen entweder auf Einträge im Konstantenpool oder auf lokale Variablen.

:::{figure} Bilder/KE7_JavaOpcode.drawio.pdf
:width: 80%
:label: ch7:fig:JavaOpcode

Typischer Aufbau von Bytecode-Instruktionen in Java
:::

Eine dritte Gruppe enthält neben dem Opcode ein oder mehrere Datenbytes, z. B. unmittelbare Konstanten oder Sprungdistanzen (Offsets für PC-relative Verzweigungen).

Da die Instruktionen als Abfolge von Bytes (Opcode, Index, Daten) vorliegen, spricht man von einem Bytecode-Befehlssatz oder einfach von Bytecodes.

Eine wichtige Eigenschaft der Java-V-ISA ist, dass es für jeden primitiven Datentyp spezifische Instruktionen gibt. So arbeitet etwa `iadd` ausschließlich mit Ganzzahlen `(int)` auf dem Operanden-Stack. Für andere Typen `(long, float, double)` existieren eigene Varianten.

Da die Opcodes jedoch jeweils nur mit einem Byte kodiert sind, gibt es höchstens 256 verschiedene Befehle. Würde die JVM für jede Operation und jeden Datentyp (`int, long, float, double, byte, short, char, boolean` usw.) eine eigene Instruktion bereitstellen, wäre die Menge der Opcodes schnell erschöpft.

Die JVM verfolgt daher bewusst ein nicht-orthogonales Design:
Nicht jede Operation ist für alle Datentypen verfügbar.
Stattdessen gibt es eine kleinere Menge an Instruktionen, die auf den wichtigen primitiven Typen arbeiten.
Viele der damit verbundenen Einschränkungen werden implizit gelöst:
- `byte` und `short` werden beim Laden auf den Operanden-Stack automatisch zu `int` erweitert (mittels Vorzeichenerweiterung).
- `boolean` und `char` werden beim Laden automatisch zu `int` erweitert (mittels Nullerweiterung).

Dadurch können viele Instruktionen gemeinsam genutzt werden, was die Anzahl der nötigen Opcodes stark reduziert.

### Datenbewegungs-Instruktionen

Der Kern des JVM-Bytecodes ist die Arbeit mit dem Operanden-Stack. Alle Lade- (*load*) und Speicher- (*store*) Instruktionen zwischen globalen und lokalen Speichern arbeiten über Werte in diesem Stack.

Wir betrachten zunächst die Befehle zum Laden von Konstanten.
Hierbei, wie auch bei anderen Befehlsgruppen, gibt es bewusst eine gewisse Redundanz: Dieselbe Konstante kann durch verschiedene Befehle auf den Stack gebracht werden.
- `iconst_1`: Ein einzelner Bytecode, der die Ganzzahl 1 auf den Stack legt.
- `bipush data`: Nimmt einen Byte-Wert als Operand und legt ihn (als `int`) auf den Stack. Der Befehl `bipush 1` wirkt also wie `iconst_1`, benötigt jedoch zwei Byte (Opcode + Datenbyte).
- `sipush data1 data2`: Legt einen Short-Wert auf den Stack, der wie üblich zu `int` erweitert wird. Dieser Befehl benötigt drei Bytes, da er ein zwei Byte großes `short` als Parameter übergibt.

Weitere Befehle dienen dem Zweck, Daten aus dem Konstantenpool zu laden. Dafür wird immer ein Index angegeben, den der Wert innerhalb des Konstantenpools hat.
- `ldc index`: Lädt eine Konstante aus dem Konstantenpool. Der Index ist ein Byte lang.
- `ldc_w index1 index2`: Variante mit zwei Index-Bytes, erlaubt Zugriff auf bis zu 65.536 Einträge im Konstantenpool ($index = (index1 \ll 8 \mid index2)$).

Eine zweite Gruppe von Befehlen verändert direkt den Operanden-Stack:
- `pop` entfernt das oberste Element.
- `dup` dupliziert das oberste Element.
- `swap` vertauscht die beiden obersten Elemente.

Diese Befehle werden benötigt, um Zwischenergebnisse effizient anzuordnen oder überflüssige Werte zu entfernen.

Die dritte Gruppe verschiebt Daten zwischen den lokalen Variablen eines Frames und dem Operanden-Stack:
- `iload_1`: Lädt den Wert der lokalen Variablen an Position 1 (Typ `int`) auf den Stack.
- `iload index`: Variante mit explizitem Index; `iload 1` entspricht dabei `iload_1`.
- `istore_2`: Nimmt den obersten Stackwert und speichert ihn in der lokalen Variablen an der Position 2.
- `istore index`: Nimmt den obersten Stackwert und speichert ihn in der lokalen Variablen an der Stelle `index`.

:::{figure} Bilder/jStack1.drawio.pdf
:label: fig:ch7:Stack1

Veränderung des Stacks bei verschiedenen Lade- und Schreiboperationen
:::

Abbildung {ref}`fig:ch7:Stack1` zeigt ein Beispiel dafür, wie sich der Stack bei verschiedenen dieser Befehle verhält. In diesem Beispiel wird zunächst die Konstante $1$ auf den Stack geladen, dann die lokale Variable an Index $1$. Anschließend wird der oberste Stackwert an Index $1$ im lokalen Speicher des Frames gespeichert.

Die vierte Gruppe betrifft den Zugriff auf globale Speicherstrukturen im Heap, wie Objekte und Arrays:

So wird mit `new index1 index2` eine neue Instanz einer Klasse erzeugt.[^4] Die Referenz auf das neue Objekt wird auf den Stack gelegt. Der Index (bestehend aus den Bytes `index1` und `index2`) wird verwendet, um auf den Konstantenpool zuzugreifen, der das Objekt spezifiziert.
Mit `newarray type` wird ein neues Array für einen primitiven Typ erstellt. Für Arrays von Referenztypen – also Arrays von Objekten oder von anderen Arrays – existiert mit `anewarray index1 index2` eine eigene Instruktion, die den Elementtyp über einen Index in den Konstantenpool bestimmt. Mehrdimensionale Arrays lassen sich mit `multianewarray index1 index2 dimensions` in einem einzigen Schritt erzeugen: Die Längen der einzelnen Dimensionen müssen zuvor auf den Operanden-Stack gelegt werden, während das Datenbyte `dimensions` angibt, wie viele davon tatsächlich alloziert werden sollen.

Zugriffe auf Daten innerhalb von Objekten erfolgen über `getfield index1 index2` und `putfield index1 index2` für Instanzfelder. Mit den beiden Indexwerten wird ein Index in den Laufzeit-Konstantenpool der aktuellen Klasse konstruiert ($index=(indexbyte1 \ll 8 \mid indexbyte2)$).

Der Eintrag im Konstantenpool an diesem Index verweist auf eine symbolische Referenz.

Wenn die entsprechende Bytecode-Instruktion (z. B. `getfield`) ausgeführt wird, läuft der folgende Prozess ab:
1. Auflösen der Referenz:

Die JVM sucht anhand der symbolischen Angaben das tatsächliche Feld in der geladenen Klasse und ersetzt die symbolische Referenz durch eine konkrete interne Referenz auf dieses Feld.
2. Zugriff auf das Objekt:

Auf dem Operanden-Stack befindet sich zu diesem Zeitpunkt eine Referenz auf das Objekt, dessen Feld gelesen werden soll.
3. Lesen des Feldwerts:

Die JVM liest den aktuellen Wert des angegebenen Feldes aus dem Objekt. Da das Objekt im Heap abgelegt wird, wird also nun ein Wert von dort geladen.
4. Die Objektreferenz wird vom Operanden-Stack entfernt, und stattdessen wird der gelesene Feldwert auf den Stack gelegt.

Damit steht der Feldwert nun zur weiteren Verarbeitung (z. B. für eine Berechnung) bereit.

Der Zugriff auf einzelne Array-Elemente erfolgt dagegen nicht über den Konstantenpool, sondern direkt über den Operanden-Stack: Instruktionen wie `iaload` oder `aaload` entnehmen eine Array-Referenz sowie einen Ganzzahl-Index vom Stack und legen den entsprechenden Wert zurück auf den Stack; die Gegenstücke `iastore` und `aastore` entnehmen zusätzlich einen zu schreibenden Wert und speichern ihn an der angegebenen Position im Array. Wie bei den arithmetischen Instruktionen existiert für jeden primitiven Elementtyp (`int`, `long`, `float`, `double`, `byte`, `char`, `short`, `boolean`) sowie für Referenztypen eine eigene Variante dieser Lade- und Speicherinstruktionen. Die JVM prüft dabei bei jedem Zugriff automatisch, ob der Index innerhalb der Array-Grenzen liegt; ein ungültiger Index löst eine `ArrayIndexOutOfBoundsException` aus (vgl. den Abschnitt zu den Ausnahmen). Die Länge eines Arrays lässt sich schließlich mit der Instruktion `arraylength` ermitteln, die eine Array-Referenz vom Stack nimmt und deren Länge als `int`-Wert zurücklegt.

### Arithmetische Operationen

Die arithmetischen Befehle der JVM dienen dazu, Berechnungen mit Zahlen durchzuführen. Typischerweise nehmen sie zwei Werte vom Operanden-Stack, führen die gewünschte Operation aus und legen das Ergebnis wieder auf den Stack zurück.

Man unterscheidet zwischen Ganzzahl- und Gleitkommaoperationen. Ganzzahloperationen stehen für die Typen `int` und `long` zur Verfügung, während für `byte`, `short`, `char` und `boolean` keine eigenen Befehle existieren, wie oben schon erläutert. Diese Werte werden intern automatisch in `int` konvertiert und dann mit den entsprechenden `int`-Befehlen verarbeitet. Gleitkommaoperationen gibt es sowohl für den einfachen (`float`) als auch für den doppelten (`double`) Genauigkeitstyp.

Die grundlegenden Rechenoperationen wie Addition, Subtraktion, Multiplikation und Division existieren für alle vier Typen. Ergänzend kommen Operationen zur Negation von Werten, zur Berechnung des Rests bei Divisionen sowie bitweise Operationen für Ganzzahlen hinzu. Darüber hinaus unterstützt die JVM spezielle Befehle wie das Inkrementieren von lokalen Integer-Variablen oder das Vergleichen von Zahlen.

Zur besseren Übersicht zeigt Tabelle {ref}`tab:arith_ops` die wichtigsten arithmetischen Befehle der JVM, jeweils getrennt nach den unterstützten Datentypen:

(tab:arith_ops)=
**Arithmetische Befehle der JVM**

| **Operation** | **int** | **long** | **float** | **double** |
| --- | --- | --- | --- | --- |
| Addition | `iadd` | `ladd` | `fadd` | `dadd` |
| Subtraktion | `isub` | `lsub` | `fsub` | `dsub` |
| Multiplikation | `imul` | `lmul` | `fmul` | `dmul` |
| Division | `idiv` | `ldiv` | `fdiv` | `ddiv` |
| Modulo | `irem` | `lrem` | `frem` | `drem` |
| Negation | `ineg` | `lneg` | `fneg` | `dneg` |
| Bitverschiebungen | `ishl`, `ishr`, `iushr` | `lshl`, `lshr`, `lushr` | – | – |
| Bitweise Verknüpfungen | `iand`, `ior`, `ixor` | `land`, `lor`, `lxor` | – | – |
| Inkrement | `iinc` | – | – | – |
| Vergleiche | – | `lcmp` | `fcmpg`, `fcmpl` | `dcmpg`, `dcmpl` |

:::{figure} Bilder/jStack2.drawio.pdf
:label: fig:ch7:stack2

Eine Addition mit Hilfe des Operanden-Stacks
:::

In Abbildung {ref}`fig:ch7:stack2` haben wir das Beispiel aus {ref}`fig:ch7:Stack1` soweit abgeändert, dass im letzten Schritt eine Addition erfolgt, bei der die beiden oberen Werte auf dem Operandenstack addiert werden. Das Ergebnis bleibt dann auf dem Stack zurück.

### Typkonvertierungen

Neben den arithmetischen Operationen spielt auch die Konvertierung zwischen unterschiedlichen Zahlentypen eine wichtige Rolle. Diese Konvertierungen werden entweder vom Compiler eingefügt, um unterschiedliche Typen zusammenzuführen, oder stammen direkt aus dem Programmcode, wenn dort eine explizite Typumwandlung vorgenommen wird. Die JVM kennt hierzu eigene Befehle, die systematisch benannt sind, etwa `i2d` für eine Umwandlung von `int` nach `double`.

### Kontrollfluss-Instruktionen

Die Kontrollfluss-Instruktionen der JVM (z. B. Verzweigungen und Sprünge) sind so gestaltet, dass alle möglichen Kontrollflusspfade innerhalb einer Methode sichtbar werden. Dies hat zwei wichtige Konsequenzen:
- Bereits beim ersten Aufruf einer Methode kann die JVM den gesamten Code der Methode erfassen.
- Gleichzeitig kann sie zur Ladezeit nachverfolgen, welche Typen in den lokalen Variablen gespeichert sind.

Eine wichtige Gruppe von Befehlen sind die bedingten Verzweigungen. Wir betrachten als Beispiel die Instruktion `ifeq data1 data2`. Diese Operation hat den folgenden Ablauf:
- Nimmt den obersten Wert vom Operanden-Stack (ein `int`).
- Vergleicht ihn mit $0$.
- Falls gleich, erfolgt ein Sprung zu einer neuen Position, die durch die beiden Datenbytes (`data1`, `data2`) als relativer Offset angegeben ist.

Einen ähnlichen Aufbau hat die Instruktion `if_icmpeq data1 data2`, welche zwei Werte vergleicht:
- Nimmt die obersten *beiden* Ganzzahlen `(int)` vom Stack.
- Vergleicht den ersten mit dem zweiten Wert.
- Falls sie gleich sind, erfolgt ein Sprung zu einer neuen Position, die durch die beiden Datenbytes (`data1`, `data2`) als relativer Offset angegeben ist.

Andere Operationen erlauben auch das Testen von Referenzen, zum Beispiel `ifnull data1 data2`:
- Nimmt eine Referenz vom Stack.
- Prüft, ob sie null ist.
- Falls ja, erfolgt ein Sprung zu einer neuen Position, die durch die beiden Datenbytes (`data1`, `data2`) als relativer Offset angegeben ist.

Dabei ist bei allen Instruktionen wichtig, dass der aus `data1` und `data2` bestimmte Offset innerhalb der gleichen Funktion liegt.

Neben diesen vergleichsweise einfachen Instruktionen gibt es auch noch etwas kompliziertere, wie z. B. die `lookupswitch`-Instruktion, die verwendet werden kann, um eine `switch`-Anweisung zu implementieren.

Obwohl sie aus vielen Datenfeldern besteht, handelt es sich stets um eine einzige Instruktion, deren Aufbau nur zur besseren Lesbarkeit in Teile gegliedert wird.

Nach dem Opcode `lookupswitch` folgt eine variabel lange Sequenz:
- Padding (0–3 Bytes):

Sorgt dafür, dass der folgende Wert an einer Adresse liegt, die durch 4 teilbar ist (4-Byte-Alignment).
- default (4 Bytes):

Hier ist der Offset für einen Sprung hinterlegt. Dieses Offset wird genutzt, wenn kein Vergleichswert passt.
- npairs (4 Bytes):

Gibt an, wie viele match/offset-Paare folgen. Dieser Wert sollte größer oder gleich $0$ sein.
- npairs Paare, jeweils 8 Byte, die sich aufteilen in:
  - match (4 Bytes): Ein Vergleichswert (int).
- offset (4 Bytes): Ein Sprungziel relativ zur Adresse des `lookupswitch`-Opcodes.

Die match-Werte müssen streng aufsteigend sortiert sein.

Die Ausführung des Befehls ist wie folgt definiert:
Ein `int`-Wert (Schlüssel) wird vom Operanden-Stack genommen. Dieser Schlüssel wird mit jedem `match` verglichen. Gibt es einen Treffer, erfolgt ein PC-relativer Sprung zum zugehörigen Offset.
Gibt es keinen Treffer, erfolgt ein PC-relativer Sprung zum default-Offset.

### Methodenaufruf-Instruktionen

Eine der zentralen Operationen einer objektorientierten V-ISA ist der Aufruf einer Methode. Anders als die bisher betrachteten Instruktionen, die direkt auf Werten des Operanden-Stacks arbeiten, übertragen Methodenaufruf-Instruktionen die Kontrolle an eine andere Methode und lassen dafür einen neuen Frame entstehen (vgl. den Abschnitt zu Frames weiter oben). Die JVM unterscheidet dabei fünf Aufrufarten, die sich vor allem in ihrem Bindungsverfahren unterscheiden:

- `invokevirtual`: Ruft eine Instanzmethode auf und nutzt dabei *virtuelles* (dynamisches) Binden. Die tatsächlich ausgeführte Methode wird zur Laufzeit anhand der konkreten Klasse des Objekts bestimmt, auf das die Referenz zeigt – dies ist der Standardfall für gewöhnliche, überschreibbare Instanzmethoden und damit die Grundlage für Polymorphie in Java.
- `invokespecial`: Ruft eine Methode auf, deren Bindung bereits zur Übersetzungszeit feststeht, z. B. Konstruktoren, private Methoden oder ein expliziter Aufruf einer Methode der Oberklasse (`super.methode()`).
- `invokestatic`: Ruft eine statische (Klassen-)Methode auf. Da statische Methoden nicht an eine Objektinstanz gebunden sind, muss auf dem Operanden-Stack kein Zielobjekt bereitgestellt werden.
- `invokeinterface`: Ruft eine Methode über eine Schnittstellenreferenz auf. Da zur Übersetzungszeit nicht feststeht, welche konkrete Klasse die Schnittstelle implementiert, ist die Methodensuche hier potenziell aufwendiger als bei `invokevirtual`.
- `invokedynamic`: Seit Java 7 verfügbar, delegiert diese Instruktion die Bindung an eine benutzerdefinierte *Bootstrap-Methode*, die beim ersten Aufruf zur Laufzeit entscheidet, welcher konkrete Code ausgeführt werden soll. `invokedynamic` bildet damit die Grundlage für Lambda-Ausdrücke, die effiziente Zeichenketten-Verkettung (seit Java 9) sowie die Unterstützung dynamischer Sprachen auf der JVM (z. B. JRuby oder Jython), die von Haus aus kein statisches Bindungsmodell besitzen.

Alle Aufrufinstruktionen adressieren, analog zu `getfield` und `putfield`, einen Eintrag im Laufzeit-Konstantenpool über zwei Indexbytes, der die aufzurufende Methode symbolisch beschreibt (Klasse, Methodenname, Signatur). Beim ersten Aufruf löst die JVM diese symbolische Referenz auf und ersetzt sie durch eine konkrete interne Referenz, ganz analog zu dem oben für `getfield` beschriebenen Vorgehen.

> **Inline Caching**

Die naive Implementierung von `invokevirtual` erfordert bei jedem Aufruf eine Suche in der sogenannten *virtuellen Methodentabelle* (vtable) der tatsächlichen Laufzeitklasse des Objekts – letztlich ein indirekter Sprung, wie er bereits im Kapitel zur dynamischen Binäroptimierung als potenziell teuer identifiziert wurde. Da an einer gegebenen Aufrufstelle in der Praxis jedoch meist immer dieselbe Zielklasse auftritt (*monomorpher* Aufruf), nutzen moderne JVMs wie HotSpot die Technik des *Inline Caching*: An der Aufrufstelle wird die zuletzt aufgelöste Zielmethode zwischengespeichert und bei einem erneuten Aufruf zunächst direkt geprüft, ob die Klasse des Objekts unverändert ist. Nur bei einem Wechsel der Zielklasse (*polymorpher* Aufruf) muss erneut in der vtable nachgeschlagen werden. Dies ist ein direktes Beispiel für die im Kapitel zur Binäroptimierung vorgestellte Software-Sprungvorhersage, angewendet auf das konkrete Problem des virtuellen Methodenaufrufs.

### Synchronisation
Da JVM-Programme, wie im Abschnitt zu den Laufzeitdatenbereichen beschrieben, typischerweise mehrere Threads verwenden, die sich Heap und Methodenbereich teilen, benötigt die Java-V-ISA auch Instruktionen zur Synchronisation des Zugriffs auf gemeinsam genutzte Objekte.

Jedes Objekt in der JVM besitzt implizit einen zugehörigen *Monitor* (auch Lock genannt). Ein Thread kann diesen Monitor mit der Instruktion `monitorenter` betreten; alle weiteren Threads, die denselben Monitor betreten wollen, werden solange blockiert, bis der aktuelle Besitzer ihn mit `monitorexit` wieder freigibt. Dieses Verhalten entspricht in der Programmiersprache Java einem `synchronized`-Block.

Für vollständig als `synchronized` deklarierte Methoden verzichtet die JVM auf explizite `monitorenter`/`monitorexit`-Instruktionen im Bytecode. Stattdessen wird die Methode über ein Flag im Methodenbereich (`ACC_SYNCHRONIZED`) markiert, sodass die Laufzeitumgebung beim Betreten bzw. Verlassen der Methode implizit den Monitor des zugehörigen Objekts (bei Instanzmethoden) bzw. der `Class`-Instanz (bei statischen Methoden) sperrt und wieder freigibt.

Eine besondere Herausforderung besteht darin, den Monitor sowohl bei einem regulären Rücksprung als auch bei einer nicht abgefangenen Ausnahme zuverlässig wieder freizugeben. Für Bytecode mit expliziten `monitorenter`/`monitorexit`-Instruktionen erzeugt der Compiler daher zusätzliche Exception-Handler, die im Fehlerfall sicherstellen, dass `monitorexit` auch bei einem vorzeitigen Verlassen des synchronisierten Bereichs ausgeführt wird.

### Operanden-Stack-Tracking

Die Java-V-ISA legt nicht nur das Verhalten einzelner Instruktionen fest, sondern schreibt auch globale Regeln vor, die jede gültige Bytecode-Sequenz erfüllen muss. Eine dieser Regeln betrifft die Konsistenz des Operanden-Stacks. An jedem Punkt im Programm muss der Stack unabhängig vom gewählten Kontrollpfad immer dieselbe Anzahl von Operanden desselben Typs in derselben Reihenfolge enthalten.

Diese Eigenschaft ist ein zentraler Unterschied zwischen High-Level-V-ISAs wie der JVM und klassischen Hardware-ISAs. Während eine Hardware-ISA im Prinzip jede Art von Befehlskombination zulässt und Fehler häufig erst zur Laufzeit auftreten, ermöglicht die JVM bereits beim Laden des Bytecodes eine statische Analyse.
Diese Aufgabe übernimmt der sogenannte *Bytecode Verifier*. Als Teil des Ladevorgangs überprüft er, welche Typen zwischen Operanden-Stack und Speicher verschoben werden, und stellt sicher, dass sich die Typen konsistent verhalten. Dadurch entfällt eine teure dynamische Laufzeitprüfung bei jeder Instruktion, und gleichzeitig kann die maximale benötigte Stacktiefe pro Methode bereits vor der Ausführung bestimmt werden.

```{code-block} x86asm
:label: ch7:validCode
:caption: Valide Code-Sequenz
            iload   A       ; Stack: [A]
            iload   B       ; Stack: [A, B]
            ifne    else1   ; pop B, jump if B != 0
            iload   C       ; Stack: [A, C]
            goto    endelse1
else1:      iload   F       ; Stack: [A, F]
endelse1:   iadd            ; pop 2, push (A+C) or (A+F)
            istore  D

```

Ein einfaches Beispiel, dargestellt in Abbildung {ref}`ch7:validCode`, verdeutlicht dies: Die Methode legt zuerst einen Wert $A$ auf den Operanden-Stack und verzweigt dann, abhängig von einer Bedingung $B$, die auch zunächst auf den Stack gelegt wird. In einem Fall wird der Wert $C$, im anderen Fall der Wert $F$ auf den Stack gelegt. Danach treffen die Kontrollflüsse wieder zusammen, und auf dem Stack befinden sich unabhängig vom Pfad zwei Integer. Diese werden addiert und anschließend in einer Variablen gespeichert. Der entscheidende Punkt ist, dass der Stack an der Zusammenführung immer dieselbe Form hat, sodass das Programm gültig ist.

```{code-block} x86asm
:label: ch7:invalidCode1
:caption: Invalide Code-Sequenz, da je nach Pfad eine unterschiedliche Anzahl von Parametern auf dem Stack liegt
            iload   B
            ifne    skip1   ; Jump if B != 0
            iload   C       ; Stack path 1: [C]
skip1:      iload   D       ; Stack path 1: [C, D], Path 2: [D]
            iload   E
            ifne    skip2
            iadd            ; Error: Stack depth mismatch!
skip2:      istore  F

```

Anders verhält es sich im Beispiel in Abbildung {ref}`ch7:invalidCode1`, wenn die Stackkonfiguration an einer Zusammenführung nicht eindeutig ist. Man stelle sich vor, dass im Fall $B == 0$ zunächst $C$ und danach $D$ auf den Stack gelegt werden, während bei $B \neq 0$ nur $D$ abgelegt wird. Danach hängt die weitere Ausführung von einer weiteren Bedingung $E$ ab, die entweder dafür sorgt, dass die oberen Werte addiert werden, oder direkt zum Speichern springt. Hier ergibt sich eine Situation, in der für den Zustand des Stacks an der Verzweigung zwei Möglichkeiten bestehen: Dieser kann zwei oder nur ein Element enthalten. Selbst wenn man zur Laufzeit sicherstellen könnte, dass $E$ und $B$ immer gekoppelt sind, lässt sich dies nicht durch statische Analyse belegen. Die JVM kann also nicht garantieren, dass die Stackstruktur an diesem Punkt konsistent ist, weshalb das Programm als ungültig eingestuft wird.

```{code-block} x86asm
:label: ch7:invalidCode12
:caption: Invalide Code-Sequenz, da abhängig vom Pfad unterschiedliche Datentypen auf dem Stack liegen
            iload   A
            ifne    else1
            aload   B       ; Load Reference
            goto    endelse1
else1:      iload   C       ; Load Int
endelse1:   iload   D
            ifne    else2
            astore  E       ; Error: Expects Reference
            goto    endelse2
else2:      istore  F       ; Error: Expects Int
endelse2:   ...

```

Ein ähnliches Problem entsteht, wenn nicht die Stackhöhe, sondern die enthaltenen Datentypen variieren, wie in Abbildung {ref}`ch7:invalidCode12` dargestellt. Hier wird bei $A == 0$ eine Referenz auf den Stack gelegt, bei $A \neq 0$ jedoch eine Ganzzahl (`int`), sodass sich nach dieser Verzweigung unterschiedliche Typen auf dem Stack befinden. Wenn anschließend abhängig von einer weiteren Bedingung $D$ wieder Werte vom Stack entfernt werden, ergibt sich je nach Pfad, dass entweder eine Referenz oder eine Ganzzahl geschrieben werden soll. Selbst wenn zur Laufzeit immer die *richtige* Kombination auftritt, bleibt das Verhalten für die statische Analyse uneindeutig. Auch dieser Code ist deshalb ungültig.

Die JVM kann dank ihrer klaren Kontrollflussdefinitionen relativ einfach prüfen, ob die Stackdisziplin eingehalten wird. Alle Sprünge erfolgen nämlich zu konstanten Positionen innerhalb derselben Methode, sodass sämtliche Kontrollflüsse einer Methode im Voraus bekannt sind. Zudem ist bei jedem Methodenaufruf definiert, dass der Operanden-Stack des Aufrufers unangetastet bleibt, abgesehen von einem möglichen Rückgabewert. Die statische Analyse verfolgt also alle Kontrollflusspfade, simuliert den Operanden-Stack symbolisch und prüft an jedem Zusammenführungspunkt, ob sich die Stackinhalte exakt decken. Sobald Unterschiede in Länge oder Typen auftreten, gilt das Programm als fehlerhaft und wird von der JVM zurückgewiesen.

Dieses Operanden-Stack-Tracking stellt sicher, dass Programme, die von der JVM ausgeführt werden, stets eine konsistente Stackstruktur aufweisen. Es verhindert nicht nur Typfehler, sondern ermöglicht auch eine exakte Vorhersage des Ressourcenbedarfs. Damit ist es ein wesentliches Merkmal der JVM, das sie von klassischen Prozessorarchitekturen unterscheidet und zu einer besonders robusten und sicheren Ausführungsumgebung macht.

### Aufbau von `.class`-Dateien

Wenn ein Programm für eine High-Level-Language Virtual Machine verteilt wird, enthält es nicht nur den eigentlichen Code, sondern auch eine detaillierte Beschreibung der Datenstrukturen und ihrer Beziehungen, also die Metadaten. In der Java-Terminologie bezeichnet man die Kombination aus Code und Metadaten als Binärklasse, die in einer `.class`-Datei gespeichert wird (im Microsoft-CLI-Umfeld spricht man dagegen von einem Modul).

Das Format dieser Binärklasse stellt sozusagen die offizielle Schnittstelle dar, die von der virtuellen Maschine unterstützt wird. Es übernimmt dieselbe Spezifikationsrolle wie ein Maschinenbefehlssatz in einer konventionellen ISA, und in einigen Punkten auch der ABI: Während bei einer physischen Prozessorarchitektur das Instruktionsset definiert, wie Programme mit der Hardware interagieren, beschreibt das Binärklassenformat die Schnittstelle zwischen Programmen und der virtuellen Maschine.

Beim Start müssen nicht alle Binärklassen, die ein vollständiges Java-Programm bilden, sofort geladen werden (auch wenn dies möglich wäre). Stattdessen werden sie bedarfsorientiert nachgeladen, also genau in dem Moment, in dem das Programm sie benötigt. Dieses Verfahren hat mehrere Vorteile:
- Es werden keine Klassendateien geladen, die später gar nicht verwendet werden.
- Der Bandbreitenbedarf sinkt beim Laden.
- Ein Java-Programm kann besonders schnell starten, indem es zunächst nur die notwendigsten Klassen einliest.

:::{figure} Bilder/JKlasse.drawio.pdf
:width: 50%
:label: fig:ch7:class

Aufbau einer Klassendatei in Java
:::

### Allgemeines Format
Wird eine Klasse zum ersten Mal benötigt, so wird ihre Binärdarstellung analysiert und im Methodenspeicher abgelegt. Bei weiteren Zugriffen können dann die dort gespeicherten, bereits aufbereiteten Informationen genutzt werden, was die Ausführung erheblich beschleunigt.

Das Format einer Binärklasse ist so organisiert, dass es sich leicht sequenziell parsen lässt. Entweder ist die Größe jedes Bestandteils festgelegt, oder sie wird unmittelbar vor dem Inhalt angegeben. So kann der Loader die gesamte Datei Schritt für Schritt durchlaufen und jede Komponente eindeutig erkennen.

Am Anfang jeder Klassendatei steht ein Header mit grundlegenden Informationen. Dazu gehört als Erstes eine *Magic Number*, eine spezielle Byte-Sequenz, die bei allen Java-Klassendateien identisch ist ($0\text{xCAFEBABE}$). Sie dient als einfacher erster Test: Wenn ein Loader eine Datei öffnet, die angeblich eine `.Class`-Datei enthält, kann er anhand der *Magic Number* prüfen, ob es sich tatsächlich um ein gültiges Java-Bytecode-Format handelt. Zusätzlich enthält der Header eine Versionsnummer, die Auskunft über die Zielversion der JVM gibt. Da sich die JVM weiterentwickelt und es regelmäßige Änderungen gibt, kann der Loader anhand dieser Angabe prüfen, ob er die Datei korrekt interpretieren kann.

Nach dem Header folgen mehrere große Datenstrukturen, die jeweils durch eine Größenangabe oder die Anzahl der enthaltenen Elemente eingeleitet werden. Zu den wichtigsten gehören:
- **Konstantenpool**: Eine zentrale Tabelle mit symbolischen Referenzen (z. B. auf Methoden, Klassen oder Literale).
- **Schnittstellen (*Interfaces*)**: Eine Tabelle, welche die Schnittstellen beschreibt, die eine Klasse implementiert.
- **Felder**: Eine Tabelle, die alle Instanz- und Klassenfelder beschreibt.
- **Methoden**: Eine Tabelle, die die Methoden einer Klasse enthält, inklusive Bytecode.
- **Attribute**: Eine flexible Tabelle, die weitere Detailinformationen zu den anderen Strukturen bereithält (z. B. Debug-Informationen, Anmerkungen, generische Typinformationen).

Diese Komponenten bilden gemeinsam die komplette Beschreibung einer Klasse. In den folgenden Abschnitten werden wir die einzelnen Strukturen im Detail vorstellen.

- ****Konstantenpool**** Der Konstantenpool ist eine zentrale Tabelle, die symbolische Referenzen enthält. Die Anzahl der Einträge ist in `constant_pool_count` angegeben, wobei der Zähler stets um eins größer ist als die tatsächliche Zahl der Einträge (da der Index 0 reserviert ist). Jeder Eintrag beginnt mit einem Tag-Byte, das den Typ des Eintrags bestimmt (z. B. `CONSTANT_Integer`). Da fast alle Strukturen in der Klassendatei nur über Indizes auf den Konstantenpool verweisen, ist dieser die *Drehscheibe* für alle symbolischen Informationen.
- ****Zugriffs- und Modifikationsflags**** Das Feld `access_flags` enthält eine Bitmaske von Zugriffsrechten und Modifikatoren, die die Klasse oder die Schnittstellenklasse beschreiben. Beispiele sind:
  - `ACC_PUBLIC` (öffentlich sichtbar),
- `ACC_FINAL` (nicht vererbbar),
- `ACC_ABSTRACT` (abstrakte Klasse, nicht instanziierbar),
- `ACC_INTERFACE` (Schnittstelle/Interface),
- `ACC_ENUM` (Aufzählungstyp),
- `ACC_MODULE` (Modul statt Klasse/Schnittstellenklasse).
  Es gibt klare Regeln, welche Flags miteinander kombiniert werden dürfen und welche sich gegenseitig ausschließen. So muss etwa eine Schnittstellenklasse auch als `abstract` markiert sein, darf aber nicht gleichzeitig `final` oder `enum` sein.
:::{figure} Bilder/JKlasse-this.drawio.pdf
:width: 80%
:label: fig:ch7:jclassthis
Verweis des This-Elements einer Klasse auf den Konstantenpool
:::
- ****Referenzen auf die Klasse und ihre Oberklasse**** Das Feld `this_class` verweist auf einen Eintrag im Konstantenpool, der die aktuelle Klasse oder Schnittstellenklasse repräsentiert. Ein Beispiel ist in Abbildung {ref}`fig:ch7:jclassthis` dargestellt.
  Das Feld `this_class` besitzt den Wert $0\text{x}0007$, also einen Index in den Konstantenpool.
  Der Eintrag, auf den durch `Constant_pool[this_class]` verwiesen wird, besteht aus zwei Teilen:
  - Der erste Teil ist das ein Byte große Tag-Feld, das den Typ des Eintrags im Konstantenpool kennzeichnet. In diesem Fall handelt es sich um einen Eintrag des Typs Class (bzw. Interface). Im Diagramm ist dieses Byte in Orange dargestellt.
- Der zweite Teil ist ein zwei Byte großer Wert, der wiederum einen Index in den Konstantenpool enthält. In unserem Beispiel trägt dieser den Hexadezimalwert $0\text{x}0004$.
  Damit verweist der Eintrag `Constant_pool[0x0007]` auf den Eintrag `Constant_pool[0x0004]`, der ein String-Literal enthält, genauer gesagt den Namen der Klasse oder der Schnittstellenklasse, auf das sich `this_class` bezieht.
  Das Feld `super_class` verweist auf den direkten Vorfahren: Bei gewöhnlichen Klassen handelt es sich meist um die direkte Oberklasse. Ist der Wert Null, handelt es sich um die Klasse *Object*, die keine Oberklasse hat. Bei Schnittstellenklassen muss `super_class` immer auf *Object* verweisen.
- ****Schnittstellen (*Interfaces*)**** Mit `interfaces_count` und dem Array `interfaces[]` werden die direkten Superschnittstellen angegeben, die die Klasse oder die Schnittstellenklasse implementiert. Jeder Eintrag verweist dabei auf eine `CONSTANT_Class_info`-Struktur im Konstantenpool.
- ****Felder**** Das Feld `fields_count` und die Tabelle `fields[]` enthalten die vollständige Beschreibung aller in der Klasse deklarierten Variablen, sowohl Instanzvariablen als auch statische Felder. Nicht aufgeführt sind geerbte Felder aus Oberklassen oder Schnittstellen. Jeder Eintrag wird durch eine `field_info`-Struktur repräsentiert.
- ****Methoden**** Analog enthält `methods_count` die Zahl der Methoden, und `methods[]` listet sie als `method_info`-Strukturen auf. Hier finden sich alle Methoden, inklusive Konstruktoren und statischer Initialisierungsmethoden.
  Wenn eine Methode nicht als `abstract` oder `native` markiert ist, enthält sie auch die Bytecode-Instruktionen ihrer Implementierung.
- ****Attribute**** Schließlich enthält jede Klassendatei eine Attributtabelle. Die Zahl der Einträge ist in `attributes_count` angegeben, die Inhalte in `attributes[]`.
  Die Attribute ergänzen die anderen Strukturen um zusätzliche Informationen, zum Beispiel Debug-Informationen (SourceFile, LineNumberTable), Annotationen oder spezielle Informationen für Module.

### Das Java Native Interface

Das Java Native Interface (JNI) stellt eine Schnittstelle bereit, über die Java-Code mit nativ kompiliertem Code zusammenarbeiten kann. Typischerweise bedeutet das, dass Java-Programme Funktionen aufrufen können, die beispielsweise in `C` implementiert und als Maschinencode für eine bestimmte Plattform kompiliert wurden. Auch der umgekehrte Weg, also der Aufruf von Java aus nativem Code, ist möglich, steht hier aber weniger im Vordergrund.

Damit erlaubt es JNI, die beiden Welten zu verbinden: Auf der Java-Seite liegt der Code in Form standardisierter Bytecode-Klassen vor, die von der JVM interpretiert oder Just-in-Time kompiliert werden. Die Daten sind als Objekte und Arrays auf dem Heap oder als Variablen auf dem Stack organisiert. Auf der nativen Seite hingegen hängt die Speicherorganisation vom jeweiligen Compiler ab, was bedeutet, dass dort keine feste Standardstruktur existiert.

Um eine native Methode von Java aus aufzurufen, muss diese Methode zunächst in der entsprechenden Java-Klasse als `native` deklariert werden. Zur Erzeugung der zugehörigen C-Header-Datei wird in aktuellen Java-Versionen direkt der Compiler `javac` (mit der Option `-h`) verwendet; in älteren Versionen kam hierfür das separate Tool `javah` zum Einsatz. Mit dieser Header-Datei lässt sich dann der eigentliche native Code implementieren und in eine Bibliothek übersetzen, die anschließend von Java geladen werden kann. Auf diese Weise wird die Brücke zwischen beiden Umgebungen geschlagen.

Die Struktur des JNI ist in besonderer Weise organisiert: Native Methoden erhalten beim Aufruf einen sogenannten `Interface Pointer`. Dieser Zeiger ist nicht einfach ein direkter Funktionszeiger, sondern verweist auf ein Array von Funktionszeigern, ähnlich wie eine virtuelle Funktionstabelle in C++. Jeder Eintrag in dieser Tabelle verweist auf eine bestimmte JNI-Funktion, die an einer festen Position in der Tabelle liegt. Der Vorteil dieser Organisation besteht darin, dass die Namensräume von Java und nativem Code sauber getrennt bleiben und die JVM sogar mehrere Versionen solcher Tabellen bereitstellen kann, etwa eine Variante mit umfangreichen Prüfungen zur Fehlersuche und eine besonders effiziente Variante mit minimalen Prüfungen für den Produktionseinsatz.

Ein wichtiger Aspekt ist, dass der Interface Pointer nur für den Thread gültig ist, in dem er übergeben wurde. JNI ist also strikt Thread-lokal: Eine native Methode darf diesen Zeiger nicht an einen anderen Thread weiterreichen. Wenn dieselbe native Methode mehrfach vom gleichen Java-Thread aufgerufen wird, garantiert die JVM, dass immer derselbe Interface Pointer übergeben wird. Wird sie jedoch aus unterschiedlichen Threads aufgerufen, können unterschiedliche Zeiger auftreten.

Der Datenaustausch zwischen Java und nativen Methoden ist nicht auf einfache Parameterübergabe und Rückgabewerte beschränkt. JNI erlaubt auch, dass native Methoden Java-Objekte erzeugen oder deren Felder manipulieren. Dazu stellt die Schnittstelle verschiedene Hilfsfunktionen bereit, wie etwa `GetArrayLength` zum Ermitteln der Länge eines Arrays oder `GetIntArrayElements`, mit dem sich ein Zeiger auf die Elemente eines Java-Arrays im nativen Code anfordern lässt. Ebenso ist es möglich, Ausnahmen zu werfen oder abzufangen, sodass die Fehlerbehandlung in beiden Welten ineinandergreifen kann.

Beim Kompilieren und Binden nativer Bibliotheken muss zudem berücksichtigt werden, dass die Java Virtual Machine selbst mit mehreren Threads arbeitet. Entsprechend sollten die nativen Bibliotheken mit Compilereinstellungen erzeugt werden, die Thread-Sicherheit gewährleisten.

Schließlich müssen die erzeugten nativen Bibliotheken zur Laufzeit geladen werden. Dies geschieht in Java mit der Methode `System.loadLibrary`, die eine plattformspezifische Bibliothek einbindet. Typischerweise wird dieser Aufruf in einem statischen Initialisierungsblock der Java-Klasse platziert, sodass beim Laden der Klasse automatisch auch die benötigte native Bibliothek verfügbar gemacht wird.

### Sicherheit in der Java-Plattform

Die Java-Plattform legt seit jeher großen Wert auf Sicherheit. Auf unterster Ebene sorgt die Sprache zusammen mit der virtuellen Maschine für Integrität der Daten: Variablen müssen initialisiert werden, bevor sie benutzt werden, Array-Grenzen werden überprüft, und die Speicherfreigabe erfolgt automatisch.

Damit werden viele klassische Programmierfehler, die zu Sicherheitslücken führen könnten, von vornherein ausgeschlossen. Für die Vertraulichkeit sensibler Daten stehen zudem moderne kryptographische Verfahren und Protokolle bereit, die in den Standardbibliotheken vertrauenswürdig implementiert sind – etwa SHA-3, EdDSA oder TLS 1.3. Da IT-Sicherheit ein dynamisches Feld ist, wird die Java-Plattform regelmäßig angepasst: Schwache Algorithmen oder Protokolle werden entfernt, neue Industriestandards übernommen.

Ein zentrales Sicherheitskonzept, das Java seit Version 1.0 begleitete, war der *Security Manager*, welcher in einer früheren Version dieses Kurses auch noch ausführlich vorgestellt wurde, weswegen wir hier kurz auf ihn eingehen wollen. In der Ära der Applets, die im Browser aus dem Internet nachgeladen wurden, erfüllte er eine wichtige Aufgabe: Er isolierte den fremden Code in einer „Sandbox“ und verhinderte damit, dass Applets auf lokale Ressourcen wie Dateisystem oder Netzwerk zugreifen konnten. Die Java-Bibliotheken waren zu dieser Zeit noch sehr überschaubar, sodass es praktikabel war, jede sicherheitsrelevante Operation mit einer Abfrage beim Security Manager zu verknüpfen. Dabei war die Trennung zwischen vertrauenswürdigem Code vom lokalen System und unvertrauenswürdigem, heruntergeladenen Code, noch klar.

Mit der wachsenden Popularität von Java kamen neue Möglichkeiten hinzu: Applets konnten signiert werden, sodass der Security Manager auch entferntem Code vertrauen durfte. Gleichzeitig wuchs die Standardbibliothek rasant. In Java 1.2 wurde der Security Manager daher umgestellt: Nicht mehr nur Applets, sondern jeglicher Code war zunächst als unvertrauenswürdig anzusehen und erhielt nur nach ausdrücklicher Genehmigung bestimmte Rechte.

Theoretisch konnte damit nicht nur böswilliger Code kontrolliert werden, sondern auch versehentlich unsichere lokale Anwendungen. Praktisch aber zeigte sich, dass der Ansatz zunehmend unpraktikabel war. Das Applet-Modell verschwand endgültig aus Java, womit der ursprüngliche Hauptanwendungsfall des Security Managers entfiel. Hinzu kam, dass viele aktuelle Bedrohungen durch den Security Manager gar nicht adressiert werden konnten.

Gleichzeitig stellte sich die Architektur des Security Managers als schwerfällig heraus. Jede API im JDK musste so entwickelt werden, dass sie im Zusammenspiel mit den Rechte-Prüfungen korrekt funktioniert. Mit dem massiven Anwachsen der Standardbibliothek führte das zu Dutzenden von Berechtigungsarten und Hunderten von Prüfungen. Darüber hinaus war das Berechtigungsmodell für Entwickler äußerst brüchig: Es war kaum möglich, granulare Rechte sinnvoll zu vergeben. Selbst kleine Anwendungen benötigten zahlreiche Berechtigungen, und ein versehentlich fehlendes Recht führte oft dazu, dass Programme gar nicht lauffähig waren. Viele Entwickler wichen daher auf den einfachsten Weg aus und vergaben gleich alle möglichen Rechte, was das ursprüngliche Sicherheitsziel ad absurdum führte. Zusätzlich belastete der Security Manager die Laufzeit durch seine aufwändigen Prüfungen, weshalb er für normale Java-Programme ohnehin nie standardmäßig aktiv war. In der Praxis nutzten daher nur wenige Projekte den Security Manager produktiv.

Insgesamt ist der Security Manager damit aus der Zeit gefallen. Der Aufwand, ihn zu pflegen, stand in keinem Verhältnis zu seinem Nutzen. Die moderne Java-Sicherheitsstrategie setzt stattdessen auf andere Säulen: Die Stärkung der Modulsystemgrenzen, die Härtung der JDK-Implementierung gegen Angriffe und die Isolation von Anwendungen durch externe Mittel wie Container oder Hypervisoren. Das führt zu einem Sicherheitsmodell, das einfacher, effizienter und besser auf heutige Bedrohungen zugeschnitten ist.

Die logische Konsequenz war daher die Entfernung des Security Managers. Seit Java 17 ist er zur Entfernung markiert, mit Java 24 wurde er endgültig deaktiviert und soll in einer zukünftigen Version vollständig verschwinden {cite}`JEP411`.

## Java-APIs als Schnittstelle zur Laufzeitumgebung

Die Java-APIs bilden die zentrale Schnittstelle zwischen einem Java-Programm, der Java Virtual Machine (JVM) und dem zugrundeliegenden Betriebssystem. Über diese Programmierschnittstellen werden alle systemnahen Dienste, vom Zugriff auf Dateien über Prozess- und Thread-Verwaltung bis hin zu Netzwerk- und GUI-Operationen, bereitgestellt.

Damit stellen die Java-APIs die *abstrakte Plattform-Schnittstelle* dar, die Programmcode von den jeweiligen nativen Systemaufrufen isoliert. Ein Java-Programm interagiert also nie direkt mit dem Kernel oder den Systembibliotheken, sondern immer über die standardisierte API der JVM, deren Implementierung wiederum auf native Funktionen (z. B. über das Java Native Interface, JNI) zugreift.

### Zentrale API-Pakete
Es würde den Rahmen des Kurses sprengen, alle (wichtigen) Java-APIs vorzustellen, daher soll es hier nur einen kurzen Überblick geben.

**java.lang**
Das Paket `java.lang` enthält fundamentale Klassen, die das Herzstück der Java-Programmiersprache bilden. Dazu zählen die Klasse `Object` (Superklasse aller Klassen), Wrapper-Klassen für primitive Datentypen (`Integer`, `Double`, `Character`) sowie Klassen wie `System`, `Runtime` oder `Thread`, die direkten Zugriff auf grundlegende Laufzeitsystem-Funktionen bieten.

**java.util**
Dieses Paket stellt grundlegende Datenstrukturen und Hilfsklassen bereit, etwa die Collections-Framework-Klassen (`List`, `Set`, `Map`), Zufallszahlengeneratoren, Datums- und Zeit-APIs sowie Komprimierungs- und Archivierungsfunktionen (`java.util.zip`, `java.util.jar`).

**java.nio.file**
Das Paket `java.nio.file` (seit Java 7) bietet eine moderne, objektorientierte Schnittstelle zum *Dateisystem*. Es erlaubt das Lesen, Schreiben, Überwachen und Verwalten von Dateien und Verzeichnissen, einschließlich symbolischer Links, Dateiattribute und Dateisystem-Events. Damit stellt es eine der direktesten Schnittstellen der Java-API zum Betriebssystem dar.

**java.awt**
Das Paket `java.awt` (Abstract Window Toolkit) enthält Klassen zur Erstellung grafischer Benutzeroberflächen. Es abstrahiert die nativen Fenstersystem-APIs der jeweiligen Plattform (z. B. Windows, macOS, X11) und ermöglicht eine einheitliche GUI-Programmierung über alle Systeme hinweg.

**java.security**
Das Paket `java.security` und die dazugehörigen Pakete (wie `javax.crypto`, `java.security.cert`) bilden die Grundlage des Sicherheitsmodells von Java. Sie stellen Funktionen zur Kryptographie, Schlüsselverwaltung, digitalen Signatur, Zugriffskontrolle und Integritätsprüfung bereit.
Damit abstrahiert `java.security` die sicherheitsrelevanten Mechanismen des Betriebssystems und bietet eine plattformübergreifende API für sichere Kommunikation und Codeausführung.

## Zusammenfassung: Eigenschaften Virtueller Befehlssatzarchitekturen
Bevor wir uns mit einigen konkreten Implementierungsdetails von Hochsprachen-VMs befassen, wollen wir in diesem Abschnitt noch einmal zusammenfassen, welche besonderen Eigenschaften V-ISAs häufig haben, um eine Emulation einfach zu ermöglichen.

### Metadaten
Konventionelle ISAs enthalten keine Metadaten: Der Compiler verwirft nach der Codegenerierung sämtliche Typ- und Strukturinformationen, die dann nur noch implizit im Binärcode enthalten sind.
In einer virtuellen ISA hingegen bleiben diese Informationen als *Metadaten* zusammen mit dem Bytecode erhalten.

Diese Metadaten ermöglichen:
- Typüberprüfung und Codeverifikation beim Laden und zur Laufzeit (z. B. Sicherheitsprüfung in der JVM),
- Interoperabilität zwischen Programmiersprachen (z. B. in der CLI),
- potenzielle Performanceoptimierungen bei Emulation und JIT-Kompilierung, da Strukturinformationen zur Laufzeit bekannt sind.

### Speicherarchitektur
In konventionellen ISAs ist der logische Adressraum meist festgelegt, Adressen sind explizit sichtbar und programmierbar. Prozesse arbeiten mit konkreten Speicheradressen, die über Systemaufrufe wie `sbrk()` oder `mmap()` ermittelt werden.
Diese feste Sicht auf Speicher führt bei der Emulation häufig zu Kompatibilitätsproblemen, etwa wenn Gast- und Host-Seitengrößen unterschiedlich sind.

V-ISAs abstrahieren die Speicherarchitektur vollständig:
- Speicherbereiche (z. B. Objekte oder Stackframes) werden logisch angefordert und als *Referenzen* verwaltet.
- Die tatsächlichen Adressen dieser Referenzen sind weder sichtbar noch manipulierbar.
- Der Adressraum gilt als unbegrenzt, auch wenn er physisch natürlich begrenzt ist. Bei Ressourcenmangel wird eine Ausnahme ausgelöst.

Diese Abstraktion führt zu einer rein logischen Sicht auf Speicher; physische Adressen und Seitengrenzen spielen auf der Ebene der V-ISA keine Rolle.

### Adressbildung
Während konventionelle ISAs beliebige Adressarithmetik erlauben, schränken virtuelle ISAs diese gezielt ein.
Arithmetische Operationen auf Referenzen sind nicht erlaubt, und Speicherzugriffe erfolgen ausschließlich über typsichere Referenzobjekte.
Dadurch lassen sich Adressfehler vermeiden und Sicherheitsgarantien (z. B. Speicherisolation) formal durchsetzen.
Zusätzlich kann die Gültigkeit eines Speicherzugriffs durch statische oder dynamische Typüberprüfung validiert werden.

### Ausnahmebehandlung
In konventionellen ISAs müssen bei Interrupts oder Traps sämtliche Prozessorzustände exakt gesichert sein, sogenannte *präzise Ausnahmen*.
Das erschwert die Implementierung von Prozess-VMs erheblich.

In V-ISAs ist das Ausnahmeverhalten stärker formalisiert und vereinfacht:
- Nur bestimmte Instruktionen können Ausnahmen auslösen.
- Es existieren keine globalen Maskenbits, die das Verhalten zur Laufzeit ändern.
- Die Stack- und Framezustände müssen bei Ausnahmen nicht präzise erhalten bleiben (z. B. wird in Java der Operandenstack bei einer Exception verworfen).

Dadurch wird die VM-Implementierung einfacher und deterministischer.

### Befehlssatzorganisation
Ein klassischer Befehlssatz mit vielen Registern und Statusbits erschwert die Emulation auf Plattformen mit abweichenden Ressourcen.
V-ISAs vermeiden diese Probleme, indem sie:
- auf explizite Register verzichten und stattdessen eine *Stack-orientierte Architektur* verwenden,
- keine Condition-Codes nutzen, sondern Vergleiche explizit als Operationen abbilden.

Diese Entscheidungen erhöhen die Portabilität und vereinfachen die Implementierung von Interpreter und JIT-Compiler.

### Instruktionsentdeckung und Kontrollfluss
Bei konventionellen ISAs sind indirekte Sprünge und variable Befehlslängen problematisch, weil sie statische Codeanalyse erschweren.
V-ISAs begrenzen diese Freiheitsgrade:
- Indirekte Sprünge sind nur als Methodenaufrufe oder -rücksprünge erlaubt.
- Rücksprungadressen sind geschützt und nicht modifizierbar.
- Kontrollflussziele sind stets explizit und konstant.

Dadurch ist der gesamte Kontrollfluss eines Programms bereits zur Ladezeit statisch bekannt.

### Selbstmodifizierender Code
Selbstmodifizierender oder selbstreferenzierender Code ist in V-ISAs grundsätzlich nicht vorgesehen.
Dies erhöht Stabilität und Sicherheit, schließt aber bestimmte dynamische Optimierungstechniken auf Anwendungsebene ein.
Interessanterweise verwendet jedoch die VM selbst (z. B. bei JIT-Kompilierung) intern selbstmodifizierenden Code, etwa beim Schreiben von übersetztem Code in einen Code-Cache.

### Betriebssystemabhängigkeiten
Während konventionelle ISAs meist eng mit den Systemaufrufen eines bestimmten Betriebssystems verbunden sind, versuchen V-ISAs, diese Abhängigkeiten zu minimieren.
Die Anbindung an das Betriebssystem erfolgt über *Standardbibliotheken*, die plattformunabhängige Schnittstellen (z. B. Datei-, Netzwerk-, Thread- oder Grafikfunktionen) anbieten.
Diese Bibliotheken müssen für jede Zielplattform portiert werden, wodurch ein konsistentes Laufzeitverhalten erreicht wird, auch wenn die zugrunde liegenden Systemfunktionen variieren.

## Implementierung einer virtuellen Maschine für Hochsprachen am Beispiel der Java HotSpot VM

Die Menge an kompilierten Klassen oder Modulen eines Programms definiert dessen Verhalten auf Basis einer abstrakten Hochsprachen-VM-Architektur. Die Aufgabe einer konkreten VM-Implementierung ist es, die in diesem Bytecode spezifizierten Operationen auf der realen Hardware auszuführen.

In diesem Kapitel betrachten wir die Implementierung solcher HLL-VMs am Beispiel der *Java HotSpot Virtual Machine* (JVM), der bekanntesten und am weitesten verbreiteten Vertreterin dieser Kategorie. Viele der hier vorgestellten Konzepte lassen sich auch auf andere HLL-VMs übertragen, beispielsweise die *Common Language Infrastructure (CLI)* von .NET.

In diesem Abschnitt betrachten wir die wesentlichen Komponenten einer HotSpot-Implementierung: vom Class Loader über den Interpreter und die JIT-Compiler bis hin zur Speicherverwaltung und Garbage Collection.

### Class Loader Subsystem

Das *Class Loader Subsystem* der HotSpot-VM ist dafür verantwortlich, Java-Klassen in die Laufzeitumgebung zu laden, zu verknüpfen (linken) und für die Ausführung vorzubereiten. Der Prozess der Klasseneinbindung durchläuft drei wesentliche Phasen: *Loading*, *Linking* und *Initialization*. Dieses Subsystem ist ein zentrales Element der Laufzeitarchitektur, da es die Brücke zwischen der statischen Programmdarstellung (dem Bytecode auf der Festplatte) und der dynamischen Ausführungsumgebung (im Arbeitsspeicher) bildet.

Im Folgenden betrachten wir die Details dieser Phasen:

1. **Loading:**
   In dieser Phase werden die binären Daten der Klasse (meist aus `.class`-Dateien) gesucht, gelesen und in den Arbeitsspeicher geladen. Der Class Loader analysiert den Bytecode und erstellt in der *Method Area* der VM die internen Laufzeitstrukturen zur Repräsentation der Klasse (z. B. Methodentabelle, Konstantenpool, Metadaten).
2. **Linking:**
   Die geladene Klasse wird in die Laufzeitumgebung integriert. Dieser Schritt umfasst drei Teilschritte:
   - *Verification:* Prüfung des Bytecodes auf Einhaltung der Typ- und Sicherheitsregeln (z. B. keine ungültigen Sprünge, korrekte Stack-Nutzung).
- *Preparation:* Allokation von Speicher für statische Felder und Zuweisung von Standardwerten (Null/Zero-Initialisierung).
- *Resolution:* Auflösen symbolischer Referenzen im Konstantenpool (z. B. auf andere Klassen, Methoden oder Felder) in direkte, interne Referenzen.
3. **Initialization:**
   In dieser letzten Phase werden die statischen Initialisierungsblöcke (`<clinit>`) ausgeführt und statische Felder mit ihren expliziten Startwerten belegt. Erst danach gilt die Klasse als vollständig initialisiert und ist für die Nutzung durch Interpreter oder JIT-Compiler bereit.

Das Class-Loading-System der JVM folgt dem *Delegation Model* (Delegationsmodell): Jeder Class Loader (mit Ausnahme des Bootstrap Loaders, der die Wurzel bildet) besitzt einen übergeordneten *Parent Loader*. Eine Ladeanfrage wird zunächst immer an den Parent delegiert. Nur wenn der Parent die Klasse nicht finden kann, versucht der aktuelle Loader, sie selbst zu laden. Dieser Mechanismus stellt sicher, dass zentrale Plattformklassen (z. B. `java.lang.Object`) nur einmal und stets aus der vertrauenswürdigsten Quelle geladen werden.

Die Class-Loader-Hierarchie der HotSpot-VM umfasst typischerweise folgende Ebenen:

- **Bootstrap Class Loader:** Lädt die Kernklassen der Java-Plattform (z. B. `java.lang`, `java.util`, `java.io`) aus den Laufzeitmodulen (`$JAVA_HOME/lib/modules`).
- **Platform Class Loader** (früher: Extension Class Loader): Lädt weitere Plattform- und Standardbibliotheken (z. B. `java.sql`, `java.xml`) aus dem Modulpfad.
- **Application Class Loader:** Lädt anwendungsspezifische Klassen aus dem definierten Klassen- oder Modulpfad des Programms. Dies ist der Standard-Loader für benutzerdefinierten Code.
- **Benutzerdefinierte Class Loader:** Entwickler können eigene Loader implementieren (durch Ableiten von `java.lang.ClassLoader`), um Klassen dynamisch aus alternativen Quellen zu laden, z. B. aus Datenbanken, verschlüsselten Archiven oder über das Netzwerk. Dies wird häufig in Applikationsservern oder Plugin-Systemen genutzt.

Ein typischer Ladeablauf für eine Anwendungsklasse gestaltet sich wie folgt:
1. Der Application Class Loader erhält die Anfrage, die Klasse `MyApp.Main` zu laden.
2. Er delegiert die Anfrage an seinen Parent, den Platform Loader, welcher sie wiederum an den Bootstrap Loader weiterleitet.
3. Der Bootstrap Loader prüft, ob er die Klasse bereitstellen kann (d. h. ob sie Teil der Kernplattform ist). Ist dies nicht der Fall, gibt er die Kontrolle zurück.
4. (Angenommen, auch der Platform Loader findet die Klasse nicht:) Der Application Loader übernimmt nun selbst und sucht die Klasse im Klassenpfad der Anwendung und lädt sie.
5. Nach erfolgreichem Laden durchläuft die Klasse die Phasen Linking und Initialization und steht anschließend zur Ausführung bereit.

### Ausführung in der HotSpot Virtual Machine

Die HotSpot-VM verwendet ein mehrstufiges Ausführungsmodell. Das Ziel ist eine Balance zwischen schneller Startzeit (durch sofortige Ausführung) und hoher Spitzenleistung (durch spätere Optimierung). Die VM beginnt mit der Interpretation des Bytecodes und wandelt häufig genutzte Teile zur Laufzeit schrittweise in hochoptimierten Maschinencode um.
Dazu kombiniert die HotSpot-Architektur zentrale Mechanismen:

- einen **Interpreter**, der Bytecode direkt ausführt, um die Startlatenz zu minimieren,
- ein adaptives **Profiling-System**, das das Laufzeitverhalten beobachtet und häufig ausgeführte (*heiße*) Methoden identifiziert,
- den **C1-Compiler** (auch Client Compiler genannt), der für schnelle Kompilierung mit grundlegenden Optimierungen zuständig ist,
- und den **C2-Compiler** (auch Server Compiler genannt), der auf Basis detaillierter Profiling-Daten aggressive, zeitintensive Optimierungen für maximale Spitzenleistung durchführt.

Dieses Zusammenspiel wird als *Tiered Compilation* (gestufte Kompilierung) bezeichnet, eine spezifische Form der adaptiven Optimierung. Die VM beginnt im Interpreter (Tier 0), kompiliert bei häufiger Nutzung schnell mit dem C1-Compiler (Tier 1–3) und nutzt für die heißesten Methoden schließlich den C2-Compiler (Tier 4). So investiert die VM Rechenzeit für aufwendige Optimierungen nur dort, wo sich der Aufwand aufgrund häufiger Ausführung tatsächlich lohnt.

### Der Interpreter der HotSpot Virtual Machine

Bevor der Just-in-Time-Compiler aktiv wird, führt die HotSpot-VM Java-Bytecode zunächst im *Interpreter* aus. Der Interpreter stellt sicher, dass Programme unmittelbar nach dem Laden ausgeführt werden können, ohne dass eine vorherige Kompilierung erforderlich ist.

Die HotSpot-VM implementiert einen **template-basierten Interpreter** {cite}`openjdk:hotspot-runtimeoverview`. Beim Start der VM erzeugt der sogenannte *InterpreterGenerator* aus einer vordefinierten *TemplateTable* für jede Bytecode-Instruktion ein Fragment nativen Maschinencodes. Jedes Template enthält den plattformspezifischen Code, der die semantische Bedeutung einer Bytecode-Instruktion umsetzt.

Dieses Konzept unterscheidet sich deutlich von klassischen *switch-based* Interpretern, bei denen für jede Instruktion ein zentraler Verteiler (Switch-Anweisung) angesprungen wird, der dann die entsprechende Funktion aufruft. Durch die Vorabgenerierung nativer Instruktionsfolgen wird der Overhead beim Interpretieren deutlich reduziert. Der Interpreter führt jede Methode sequenziell aus, indem er die Bytecodes nacheinander dekodiert und direkt das passende Template anspringt.

Neben der Ausführung ist der Interpreter auch die primäre Quelle für Laufzeitinformationen. Während der Interpretation sammelt die VM Daten über Methodenaufrufhäufigkeiten, Schleifeniterationen, Typverteilungen an Aufrufstellen und Verzweigungswahrscheinlichkeiten. Diese Informationen werden in internen Strukturen gespeichert und bilden die Grundlage für die adaptive Optimierung durch die JIT-Compiler.

Erreicht eine Methode eine bestimmte Ausführungsschwelle, wird sie als *heiß* (*hot*) markiert und an das Kompilierungssystem übergeben. Damit fungiert der Interpreter nicht nur als Ausführungsmaschine, sondern auch als Messinstrument für dynamische Programmoptimierung. Die JVM arbeitet hierbei primär auf *Methodenebene*. Ergänzend existiert jedoch der Mechanismus des *On-Stack Replacement* (OSR). OSR erlaubt es der VM, eine Methode, die eine langlaufende Schleife enthält, noch während ihrer Ausführung im Interpreter zu kompilieren und „im Flug“ von der Interpretation in den optimierten Maschinencode zu wechseln.

### Just-in-Time-Kompilierung (JIT)

HotSpot verfügt über zwei JIT-Compiler, die unterschiedliche Zielsetzungen verfolgen:

**Der Client-Compiler (C1)**

Der *Java HotSpot Client Compiler* (*C1*) ist auf schnelle Übersetzungszeiten und eine kurze Startphase optimiert. Er eignet sich besonders für interaktive oder kurzlebige Programme (z. B. Desktop-Anwendungen).

Der Compiler arbeitet in drei Phasen {cite}`Paleczny2001HotSpot`:

1. **High-Level Intermediate Representation (HIR):**
   Der Bytecode wird in eine plattformunabhängige Zwischendarstellung überführt. Diese verwendet die *Static Single Assignment* (SSA)-Form, wodurch sich lokale Optimierungen (z. B. Konstantenfaltung, Copy Propagation, einfache Common Subexpression Elimination) effizient durchführen lassen.
2. **Low-Level Intermediate Representation (LIR):**
   Anschließend erzeugt der Compiler eine plattformspezifische Darstellung, die den Maschinencode-Strukturen des Zielprozessors entspricht.
3. **Codegenerierung:**
   Der LIR wird durch lineare Registerallokation (ein vereinfachter Linear-Scan-Algorithmus) und lokale Optimierungen (Peephole-Optimierungen) in finalen Maschinencode überführt.

Der Client-Compiler konzentriert sich auf schnelle, lokale Optimierungen und verzichtet weitgehend auf teure globale Analysen, um kurze Kompilierzeiten zu gewährleisten.

**Der Server-Compiler (C2)**

Der *Java HotSpot Server Compiler* (*C2*) zielt auf maximale Laufzeitleistung (Peak Performance) ab und wird vor allem in langlaufenden Serveranwendungen eingesetzt. Er nutzt eine eigene, erweiterte SSA-basierte Zwischendarstellung und implementiert eine Vielzahl klassischer und Java-spezifischer Optimierungen.

Der Registerallokator des C2-Compilers verwendet ein globales *Graph Coloring*-Verfahren und nutzt die großen Registersätze moderner RISC- und CISC-Prozessoren effizient aus. Die Codegenerierung stützt sich auf abstrakte *Maschinenbeschreibungsdateien*, wodurch die Portierung auf neue Architekturen vereinfacht wird.

Zu den aufwendigen Techniken, die C2 anwendet, gehören:
- **Aggressives Inlining:** Das Einbetten von Methodenrümpfen in die aufrufende Methode, oft über viele Ebenen und auch bei polymorphen Aufrufen (basierend auf Profiling-Daten).
- **Escape Analysis:** Die Analyse, ob der Sichtbarkeitsbereich eines Objekts auf eine Methode beschränkt bleibt. Falls ja, kann die teure Heap-Allokation durch Stack-Allokation ersetzt oder das Objekt ganz eliminiert werden (Scalar Replacement).
- **Schleifenoptimierungen:** Techniken wie Loop Unrolling und die automatische Vektorisierung (Nutzung von SIMD-Befehlen moderner CPUs).

Obwohl der C2-Compiler im Vergleich zum C1-Compiler deutlich mehr Übersetzungszeit benötigt, amortisiert sich dieser initiale Aufwand bei langlaufenden Anwendungen durch den wesentlich schnelleren, stärker optimierten Code.

**Tiered Compilation und Deoptimierung**

Seit Java 7 kombiniert die HotSpot-VM beide Compiler im Verfahren der *Tiered Compilation*. Methoden werden zunächst interpretiert und bei Bedarf schnell mit C1 übersetzt, während gleichzeitig weiter Profiling-Daten gesammelt werden. Sobald genügend Informationen vorliegen und die Methode weiterhin häufig genutzt wird, kann sie erneut – nun durch den C2-Compiler – kompiliert und durch den hochoptimierten Code ersetzt werden. Dieses Verfahren verbindet die schnellen Startzeiten des Client-Compilers mit der hohen Performance des Server-Compilers.{cite}`oracle2002HotSpotVM`

Ein entscheidender Aspekt dieses Systems, insbesondere bei der Arbeit des C2-Compilers, ist die Fähigkeit zur **spekulativen Optimierung**. Der Compiler trifft Annahmen basierend auf den bisherigen Profiling-Daten (z. B., dass eine bestimmte Verzweigung nie genommen wird oder ein virtueller Methodenaufruf immer denselben Empfängertyp hat). Sollte sich eine solche Annahme zur Laufzeit als falsch erweisen (z. B. durch das Laden einer neuen Klasse, die die Typhierarchie ändert), muss die VM reagieren. Sie verwirft den optimierten Maschinencode und führt die Ausführung sicher an der korrekten Stelle im Interpreter fort. Dieser Vorgang wird als *Deoptimierung* (Deoptimization) bezeichnet und ist ein wesentliches Merkmal dynamischer VMs, das ihnen Optimierungen ermöglicht, die statischen Compilern verwehrt bleiben.

### Speicherverwaltung und Garbage Collection

Die bisher betrachteten Komponenten der HotSpot Virtual Machine – Loader, Interpreter und Just-in-Time-Compiler – bestimmen maßgeblich, *wie* Java-Bytecode ausgeführt wird. Ebenso entscheidend für die Gesamtleistung und Zuverlässigkeit einer Hochsprachen-VM ist jedoch, *wo* und *wie* die ausgeführten Programme ihre Daten verwalten.

Da Java-Programme keine explizite Speicherfreigabe erlauben, übernimmt die HotSpot-VM die vollständige Verwaltung des dynamischen Speichers. Objekte werden auf dem Heap angelegt, wenn sie mit `new` erzeugt werden, und verbleiben dort, bis das System erkennt, dass sie nicht mehr erreichbar sind. Die automatische Rückgewinnung dieses Speichers, die sogenannte *Garbage Collection (GC)*, ist daher eine der zentralen Aufgaben der Laufzeitumgebung.

Ein Garbage Collector ist Bestandteil nahezu jeder Implementierung der Java Virtual Machine, auch wenn die JVM-Spezifikation ihn nicht explizit vorschreibt. Seine Aufgabe besteht darin, Speicherbereiche wieder freizugeben, die von keinem Programmteil mehr verwendet werden.

Immer dann, wenn die JVM feststellt, dass der verfügbare Speicher knapp wird, oder in regelmäßigen Intervallen, wird der Garbage Collector aktiv. Er durchsucht den Speicher nach Objekten, auf die keine Referenz mehr verweist, und gibt deren belegten Speicher zur Wiederverwendung frei.

:::{figure} Bilder/KE7_RootSet.drawio.pdf
:width: 98%
:label: ch7:fig:rootSet

Beispiel für einen Heap während der Garbage Collection. Die Objekte G, D und H sind nicht mehr erreichbar (Garbage).
:::

Abbildung {ref}`ch7:fig:rootSet` illustriert die typische Situation: Eine Wurzelmenge (Root Set) von Referenzen verweist auf Objekte im globalen Heap. Einige dieser Objekte enthalten wiederum Referenzen auf weitere Objekte und bilden damit eine Kette erreichbarer Strukturen. Andere Objekte sind jedoch über keine solche Referenzkette mehr erreichbar; sie gelten als Garbage.

### Ermittlung der Wurzelmenge

Bevor eine Garbage-Collection-Phase beginnen kann, muss die Laufzeitumgebung zunächst alle Wurzelreferenzen identifizieren. Zur Wurzelmenge gehören typischerweise:

- Referenzen auf dem Stack (sowohl in lokalen Variablen als auch auf dem Operandenstack),
- Referenzen in der Konstantenpool-Tabelle,
- sowie alle Referenzen, die in statischen Feldern von Klassen gespeichert sind.

Ausgehend von dieser Wurzelmenge werden alle Objekte ermittelt, die direkt oder indirekt erreichbar sind. Ein Objekt, das über keine solche Referenzkette erreicht werden kann, ist für das laufende Programm nicht mehr nutzbar. Diese Objekte werden vom Garbage Collector als nicht mehr lebend (*dead* oder *unreachable*) klassifiziert, und ihr Speicher wird freigegeben.

Garbage Collection ist ein zentraler Bestandteil der Speicherverwaltung einer JVM, verursacht aber auch Laufzeit-Overhead, da Zeit, die für die Speicherbereinigung aufgewendet wird, nicht für die eigentliche Programmausführung zur Verfügung steht. Unterschiedliche Garbage-Collection-Verfahren differenzieren sich darin, wie sie den Heap organisieren, wie sie freien Speicher verwalten und wie sie Objekt-Referenzen behandeln.

### Referenzzählung vs. Tracing

Frühe Garbage-Collector-Ansätze zählten für jedes Objekt die Anzahl der Referenzen, die darauf zeigen. Sobald dieser Referenzzähler auf null fiel, konnte das Objekt gelöscht werden. Dieses Verfahren, das *Reference Counting*, ist in modernen JVMs jedoch unüblich, da es permanente Verwaltungskosten bei jeder Referenzänderung verursacht und zirkuläre Referenzstrukturen nicht zuverlässig erkennt.

Die meisten JVM-Implementierungen verwenden stattdessen Tracing-Collector-Verfahren: Sie beginnen bei der Wurzelmenge und folgen den Referenzen im Heap, um alle erreichbaren (lebenden) Objekte zu markieren. Alle übrigen, nicht markierten Objekte gelten als Garbage und können anschließend wiederverwendet werden. Im Folgenden werden die wichtigsten Klassen solcher Tracing Collectoren vorgestellt.

### Mark-and-Sweep-Verfahren
Das Mark-and-Sweep-Verfahren ist der konzeptionell einfachste Tracing-Collector. Es besteht aus zwei Phasen:
1. **Mark-Phase:**
   Ausgehend von den Wurzelreferenzen wird der gesamte Objektgraph durchlaufen. Jedes erreichte Objekt wird als lebend markiert, typischerweise durch Setzen eines Flag-Bits im Objekt-Header oder in einer separaten Markierungstabelle (Bitmap). Wird ein bereits markiertes Objekt erneut erreicht, endet die Verfolgung dieses Pfads.
2. **Sweep-Phase:**
   Anschließend wird der gesamte Heap sequenziell durchsucht. Alle nicht markierten Objekte gelten als Garbage und werden freigegeben. Diese freien Speicherbereiche werden meist in einer verketteten Liste (Free-List) verwaltet.

Das Verfahren ist effizient beim Auffinden und Freigeben von Speicher, führt jedoch zur Fragmentierung des Heaps, da die freigegebenen Speicherblöcke unterschiedlich groß und über den Speicher verstreut sind. Beim Anlegen neuer Objekte muss der Allokator dann in der Free-List nach einem ausreichend großen, zusammenhängenden Block suchen, ein potenziell zeitaufwändiger Prozess. Wird der Heap zu stark fragmentiert, ist eine explizite Speicherkompaktierung erforderlich.

### Kompaktierende Garbage-Collectoren

Ein kompaktierender Collector verfolgt das Ziel, alle lebenden Objekte in eine zusammenhängende Region am Anfang des Heaps zu verschieben und den restlichen Speicher als einen einzigen großen, freien Bereich bereitzustellen. Das Verfahren läuft typischerweise in mehreren Durchläufen ab:

1. Markieren der lebenden Objekte (wie beim Mark-and-Sweep-Verfahren).
2. Berechnung der neuen Zieladressen für alle lebenden Objekte.
3. Verschieben der Objekte an ihre neuen Positionen und Aktualisierung aller Referenzen, die auf diese Objekte zeigen.

:::{figure} Bilder/copy_collect.drawio.pdf
:width: 50%
:label: ch7:fig:compact

Funktionsweise eines kompaktierenden Garbage-Collectors: Lebende Objekte werden zusammengeschoben, um Fragmentierung zu beseitigen.
:::

Abbildung {ref}`ch7:fig:compact` illustriert diesen Vorgang: Die blau markierten (lebenden) Objekte werden an den Beginn des Speicherbereichs verschoben, während die roten (nicht lebenden) Bereiche zu einem einzigen freien Segment zusammengefasst werden.

Das Verfahren beseitigt Fragmentierung vollständig, ist aber aufgrund der notwendigen Mehrfachdurchläufe und Kopieroperationen langsamer als ein reines Mark-and-Sweep-Verfahren. Um die Zahl der teuren Kompaktierungsläufe zu verringern, nutzen moderne Implementierungen häufig inkrementelle oder generationale Ansätze, auf die wir gleich eingehen werden.

### Indirekte Referenzen über einen Übersetzungspool

:::{figure} Bilder/handle_pool.drawio.pdf
:width: 98%
:label: ch7:fig:handle-pool

Übersetzungspool: Die Nutzung einer zusätzlichen Indirektion (über ein Handle) kann das Aktualisieren von Zeigern vereinfachen, wenn ein Objekt während der Garbage Collection verschoben wird.
:::

Ein praktisches Problem beim Verschieben von Objekten ist die Aktualisierung aller Referenzen, die auf das bewegte Objekt zeigen. Wenn ein Objekt im Speicher eine neue Adresse erhält, müssen sämtliche Zeiger darauf angepasst werden. Um diesen Aufwand zu reduzieren, verwenden einige Systeme einen Übersetzungspool (*Handle-Pool*, vgl. Abbildung {ref}`ch7:fig:handle-pool`).

Dabei verweist jede Objekt-Referenz im Programm nicht direkt auf das Objekt im Heap, sondern auf einen festen Eintrag im Übersetzungspool. Dieser Eintrag enthält wiederum den tatsächlichen, aktuellen Zeiger auf das Objekt. Beim Verschieben eines Objekts muss lediglich der eine Eintrag im Übersetzungspool aktualisiert werden. Alle Referenzen im Programmcode bleiben gültig.

Der Nachteil dieser Methode liegt in der zusätzlichen Indirektion: Jeder Objektzugriff erfordert einen weiteren Speicherzugriff über den Übersetzungspool, was die Zugriffszeit erhöht. Moderne JVMs wie HotSpot verwenden daher meist direkte Zeiger und nehmen den Aufwand der Referenzaktualisierung während der GC-Pausen in Kauf, um die Ausführungsgeschwindigkeit zur Laufzeit zu maximieren.

### Copying Collectors

Ein Copying Collector (Kopierender Garbage Collector) verfolgt ein einfaches, aber sehr effizientes Prinzip zur Speicherverwaltung und Defragmentierung: Der Heap wird in zwei gleich große Bereiche unterteilt, oft als *from-space* und *to-space* bezeichnet.

Zu Beginn befindet sich der gesamte aktive Speicher im *from-space*. Wenn eine Garbage Collection ausgelöst wird, durchläuft der Collector die lebenden Objekte im *from-space* und kopiert sie direkt, dicht an dicht, in den *to-space*. Nach Abschluss des Kopiervorgangs werden die Rollen der beiden Bereiche vertauscht: Der bisherige *to-space* wird zum neuen aktiven *from-space*, und der alte, nun leere Bereich steht für den nächsten Zyklus als *to-space* bereit.

Durch dieses Vorgehen wird Fragmentierung vollständig vermieden, da nach jeder Sammlung alle lebenden Objekte im Speicher zusammenhängend angeordnet sind. Das Verfahren ermöglicht zudem besonders schnelle Allokationszeiten, da neue Objekte durch einfaches Erhöhen eines Zeigers im freien Bereich angelegt werden können ("Bump-the-pointer"-Allokation).

Nachteile sind die effektive Halbierung des nutzbaren Speichers, da stets nur eine Hälfte des Heaps für Anwendungen zur Verfügung steht, sowie der Kopieraufwand, der linear mit der Menge der lebenden Objekte steigt. Zudem müssen auch hier alle Objektverweise beim Kopieren angepasst werden.

Trotz des erhöhten Speicherbedarfs sind Copying Collectors besonders effizient, wenn die Lebensdauer der meisten Objekte kurz ist. Das ist ein Szenario, welches für viele Anwendungen typisch ist.

### Generationen-Kollektoren

Der Generationale Garbage Collector (auch Generational Collector) basiert auf der empirischen Beobachtung, dass die meisten Objekte in Programmen nur eine sehr kurze Lebensdauer haben ("Weak Generational Hypothesis").

Anstatt den gesamten Heap bei jeder Sammlung zu durchsuchen, wird der Speicher in mehrere Generationen unterteilt, die unterschiedliche Objektlebensdauern repräsentieren:

- **Young Generation:** Enthält neu angelegte Objekte. Hier treten häufige, aber sehr schnelle, Kollektions-Zyklen auf (Minor GCs).
- **Old Generation (Tenured Generation):** Enthält Objekte, die mehrere Zyklen in der Young Generation überlebt haben. Sie werden seltener, aber mit aufwändigeren Verfahren, gesammelt (Major/Full GCs).
- **Permanent Generation (oder Metaspace ab Java 8):** Enthält Metadaten der JVM wie Klassenstrukturen, Methodenbytecodes und Laufzeitkonstanten.

Neue Objekte werden zunächst in der Young Generation angelegt. Überleben sie eine bestimmte Anzahl von Sammlungen, werden sie in die Old Generation *befördert* (promoted). Da die meisten Objekte früh sterben, müssen in der Regel nur kleine Speicherbereiche (die Young Generation) häufig bereinigt werden, was den durchschnittlichen Zeitaufwand pro GC-Zyklus erheblich reduziert.

Viele Implementierungen kombinieren das Generationenkonzept mit unterschiedlichen Strategien für die Bereiche: Ein effizienter Copying Collector kommt oft in der Young Generation zum Einsatz, während für die Old Generation ein Mark-and-Sweep- oder Compacting-Collector verwendet wird.

### Garbage Collection in der HotSpot Virtual Machine

Die *Java HotSpot Virtual Machine* setzt die oben beschriebenen Strategien in einer mehrstufigen, adaptiven Speicherverwaltung um. Ihr Heap ist *generational* aufgebaut und unterteilt sich klassisch in Young und Old Generation (sowie den Metaspace für Klassendaten).

Die Young Generation ist weiter unterteilt in einen *Eden-Bereich*, in dem neue Objekte initial angelegt werden, und zwei kleinere *Survivor-Bereiche*. Bei einer Minor GC werden lebende Objekte aus Eden und dem aktiven Survivor-Bereich in den zweiten, leeren Survivor-Bereich kopiert (Copying-Verfahren). Objekte, die lange genug in den Survivor-Bereichen überleben, werden schließlich in die Old Generation verschoben.

Die Old Generation wird in längeren Abständen durch ein Mark-and-Sweep-Verfahren bereinigt, das meist mit einer Kompaktierungsphase kombiniert wird, um Fragmentierung zu beheben (Major/Full GC). Dadurch entstehen zusammenhängende freie Speicherbereiche, die neue Allokationen beschleunigen.

Zur weiteren Verbesserung der Performance nutzt HotSpot *Thread-Local Allocation Buffers (TLABs)*. Diese erlauben es jedem Anwendungs-Thread, einen kleinen Speicherblock exklusiv zu reservieren und dort neue Objekte ohne teure Synchronisation durch einfaches Zeiger-Inkrement anzulegen.

Neben dieser Standardkonfiguration unterstützt HotSpot verschiedene Collector-Varianten für unterschiedliche Anforderungen:
- Der **Serial Collector** arbeitet mit nur einem Thread und blockiert die Programmausführung während der Sammlung vollständig ("Stop-the-World"). Er eignet sich für kleine Anwendungen auf Einzelprozessorsystemen.
- Der **Parallel Collector (Throughput Collector)** führt die GC-Operationen parallel über mehrere Threads aus, um den Durchsatz auf Mehrkernsystemen zu maximieren. Auch er arbeitet nach dem Stop-the-World-Prinzip.
- Der **Concurrent Mark-Sweep (CMS) Collector** (seit Java 14 aus dem JDK entfernt) versuchte, die Pausenzeiten zu verkürzen, indem er Markierungs- und Sweep-Phasen weitgehend nebenläufig zur Programmausführung durchführte. Da er die Old Generation nicht standardmäßig kompaktierte, konnte langfristig Fragmentierung entstehen.

Die Wahl des Collectors erfolgt in der Regel automatisch auf Basis der verfügbaren Hardware und der Heapgröße ("Ergonomics"), kann aber auch manuell konfiguriert werden {cite}`oracle2006`.

### Moderne Collector-Designs: G1, ZGC und Shenandoah

Mit zunehmenden Heapgrößen (bis in den Terabyte-Bereich) und steigenden Anforderungen an geringe Latenzzeiten wurden in den letzten Jahren neue Garbage-Collector-Konzepte in die HotSpot-VM integriert. Alle modernen Verfahren verfolgen das Ziel, die GC-Pausenzeiten weitgehend unabhängig von der Heapgröße zu halten ("Low-Latency Collectors").

Der **Garbage-First (G1) Collector** ersetzt die starre physische Trennung von Young und Old Generation durch ein flexibles System aus vielen gleich großen Speicherregionen. Er unterteilt diese Regionen logisch in Young- und Old-Bereiche. G1 wählt bei jedem Zyklus gezielt diejenigen Regionen zur Bereinigung aus, die den meisten Garbage enthalten ("Garbage First"), und kopiert die lebenden Objekte in leere Regionen (evakuierende Kompaktierung). Dadurch kann G1 den Reinigungsaufwand steuern und eine vom Benutzer vorgegebene maximale Pausenzeit anstreben.

Der **Z Garbage Collector (ZGC)** und der **Shenandoah Collector** gehen noch einen Schritt weiter und führen nicht nur die Markierung, sondern auch die Verschiebung (Relocation) von Objekten und die Aktualisierung von Referenzen weitgehend *konkurrent* zur laufenden Anwendung aus. Dies ermöglicht extrem kurze Pausenzeiten (oft unter 10 ms), selbst bei sehr großen Heaps.

Beide Collectoren erreichen dies durch den Einsatz von *Load Barriers* (Ladebarrieren). Dies sind kleine Code-Fragmente, die der JIT-Compiler bei jedem Lesezugriff auf eine Objektreferenz einfügt. Die Barriere prüft, ob das referenzierte Objekt gerade vom GC verschoben wurde oder wird, und korrigiert den Zeiger bei Bedarf automatisch, bevor der Zugriff erfolgt.

Diese modernen Verfahren zeigen, wie sich die Garbage Collection von einer einfachen Hintergrundaufgabe zu einem hochkomplexen, eng mit dem JIT-Compiler und dem Speichersystem verzahnten Subsystem entwickelt hat, das entscheidend für die Skalierbarkeit und Responsivität moderner Java-Anwendungen ist.

## Ein Blick über Java hinaus

Zum Abschluss dieses Kapitels weiten wir den Blick noch einmal über die Java Virtual Machine hinaus. Auch wenn die JVM heute die bekannteste und verbreitetste Hochsprachen-VM darstellt, existieren zahlreiche alternative Ansätze, die ähnliche Ziele verfolgen – oft jedoch mit anderen architektonischen Schwerpunkten. Diese Vielfalt unterstreicht, dass das Konzept der virtuellen Maschine für Hochsprachen eine Bedeutung hat, die weit über das Java-Ökosystem hinausreicht.

### Die Common Language Infrastructure (CLI)

Ein besonders einflussreiches Pendant zur JVM, das wir bereits zu Beginn dieses Kapitels kurz erwähnt haben, ist die *Common Language Infrastructure (CLI)*, die technische Grundlage des .NET-Frameworks von Microsoft. Sie verfolgt dasselbe Grundprinzip: Programme werden nicht direkt in nativen Maschinencode, sondern in eine virtuelle Instruktionssprache übersetzt – die *Common Intermediate Language (CIL)*. Die Ausführung übernimmt die *Common Language Runtime (CLR)*, die analog zur JVM einen Just-in-Time-Compiler und eine automatische Speicherverwaltung bereitstellt.

Im Gegensatz zur JVM wurde die CLI jedoch von Beginn an explizit **sprachneutral** konzipiert. Über das *Common Type System (CTS)* und die *Common Language Specification (CLS)* können verschiedene Hochsprachen – etwa C#, F# oder VB.NET – denselben Bytecode erzeugen und nahtlos miteinander interagieren. Dadurch fungiert die CLI als plattformübergreifende Laufzeitumgebung für ganze Sprachfamilien.

Auch im Sicherheitsmodell zeigen sich Parallelen: Beide Systeme prüfen geladenen Code vor der Ausführung und isolieren Programme voneinander. Während die JVM traditionell stark auf Bytecode-Verifikation und Sandboxing innerhalb der VM setzt, nutzte die CLI zeitweise ein *evidenzbasiertes* Berechtigungsmodell (Code Access Security, CAS). Dieses wurde inzwischen – ähnlich wie der Java Security Manager – weitgehend zugunsten moderner Isolationsmechanismen auf Ebene von Containern und Betriebssystemen abgelöst.

### WebAssembly als universelle VM des Webs

Ein jüngerer Vertreter dieser VM-Familie ist **WebAssembly (WASM)**. Ursprünglich für performante Browseranwendungen konzipiert, hat sich WebAssembly zu einer universellen, leichtgewichtigen Hochsprachen-VM entwickelt, die auf nahezu allen Plattformen lauffähig ist. WASM definiert eine stackbasierte virtuelle Befehlssatzarchitektur, deren Binärformat plattformunabhängig, deterministisch und kompakt ist. Programme, die in Sprachen wie C, Rust, Go oder Python geschrieben wurden, können in WebAssembly-Bytecode übersetzt und direkt im Browser oder auf Servern ausgeführt werden.

Das Sicherheitsmodell von WebAssembly ist besonders strikt ausgelegt: Alle Module laufen in einer rigiden **Sandbox**, die standardmäßig keinen Zugriff auf Betriebssystemressourcen gewährt. Interaktionen mit der Außenwelt erfolgen ausschließlich über wohldefinierte Schnittstellen wie das *WebAssembly System Interface (WASI)*. Damit führt WebAssembly viele Prinzipien klassischer Hochsprachen-VMs fort – jedoch in einer wesentlich kompakteren Form, die konsequent auf Sicherheit und Portabilität optimiert ist. In modernen Ausführungsumgebungen (z. B. V8 oder Wasmtime) wird der Bytecode zudem JIT-kompiliert, sodass WebAssembly-Programme nahezu native Ausführungsgeschwindigkeit erreichen.

### Stack-basierte vs. Register-basierte Architekturen

Unabhängig von der konkreten Plattform lassen sich virtuelle Maschinen auch anhand ihres grundlegenden **Ausführungsmodells** unterscheiden. Die meisten prominenten Hochsprachen-VMs, darunter JVM, CLI und WebAssembly, sind *stackbasiert*. Operanden werden implizit auf einem Operandenstack verwaltet; jede Instruktion entnimmt ihre Eingabewerte von dort und legt das Ergebnis wieder dort ab. Dieser Ansatz führt zu sehr kompaktem Bytecode und erleichtert die Portabilität, da keine Annahmen über die Anzahl oder Art von Registern der Zielhardware getroffen werden müssen.

Alternativ existieren *registerbasierte virtuelle Maschinen*, wie die frühere Dalvik-VM (Android) oder die Lua-VM. Hier referenzieren Instruktionen explizit virtuelle Register, ähnlich der Arbeitsweise realer Prozessoren.

Dies reduziert die Gesamtanzahl der benötigten Instruktionen für eine Operation und kann bestimmte Optimierungen vereinfachen, geht jedoch oft zulasten der Einfachheit des Bytecode-Formats und der Portabilität.

Viele moderne Laufzeitumgebungen kombinieren beide Ansätze hybrid: Sie verwenden ein stackbasiertes Format für den portablen Bytecode, wandeln diesen jedoch intern vor der Optimierung und JIT-Kompilierung in eine registerbasierte Zwischendarstellung (oft in SSA-Form) um. Genau diesen Weg beschreitet, wie wir gesehen haben, auch der HotSpot-JIT-Compiler, um aus dem stackbasierten Java-Bytecode hochoptimierten Maschinencode zu generieren.

## Zusammenfassung

Die Evolution der Hochsprachen-Virtuellen Maschinen demonstriert die Vielseitigkeit und Beständigkeit des Konzepts der *virtuellen Instruktionsarchitektur*. Ob Java, .NET oder WebAssembly – sie alle verfolgen das übergeordnete Ziel, eine portierbare, sichere und effiziente Ausführungsumgebung für Software bereitzustellen, die von den Details der zugrunde liegenden Hardware abstrahiert. Damit hat sich das historische Prinzip, das einst mit der Pascal-P-Code-Maschine begann, zu einem universellen Architekturparadigma der modernen Informatik entwickelt – von der lokalen Ausführung einzelner Anwendungen bis hin zu globalen Plattformen für Cloud-, Web- und Mobile-Computing.

[^1]: Hier ist es wichtig, zwischen der Programmiersprache Java und der JVM zu unterscheiden. In der Programmiersprache existieren `boolean`-Werte als starker Typ und Methoden können diese explizit als Eingabe erwarten.
[^2]: An dieser Stelle sollte man den Operanden-Stack innerhalb eines Frames NICHT mit dem allgemeinen Java Virtual Machine Stack verwechseln, auf welchem die Frames selbst gestapelt werden.
[^3]: Methoden, die nicht statisch sind, sondern einem bestimmten Objekt zugeordnet werden.
[^4]: Hier sei angemerkt, dass damit die Instanz des Objektes noch nicht vollständig erzeugt wird; dafür muss die Initialisierungsmethode aufgerufen werden.
