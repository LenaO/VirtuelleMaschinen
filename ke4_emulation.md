# Emulation
In den letzten beiden Kapiteln haben wir uns mit systembasierten virtuellen Maschinen und Containern beschäftigt. Diese Technologien sind Ihnen höchstwahrscheinlich aus Ihrem Arbeitsalltag bekannt oder sind Ihnen zumindest schon begegnet. Viele Diskussionen über virtuelle Maschinen enden an diesem Punkt. Allerdings geht das Thema noch viel weiter.

Bisher haben wir angenommen, dass unsere virtuelle Maschine denselben Befehlssatz (ISA) verwendet wie das Host-System. Wenn dies jedoch nicht der Fall ist – oder wenn bestimmte Komponenten nicht *direkt* abgebildet werden können – benötigt man Emulation. In diesem Kapitel werden wir uns deshalb mit Emulation beschäftigen.

Dieses und die folgenden zwei Kapitel zum Thema Prozess-Virtuelle Maschinen und Binäroptimierung mögen Ihnen theoretischer erscheinen und weiter von dem entfernt sein, was Sie aus der Praxis kennen oder erwartet haben. Ich hoffe jedoch, dass sich spätestens im letzten Kapitel, in dem wir über Hochsprachen-VMs sprechen, der Kreis schließt und Sie die Bedeutung von Emulatoren – auch außerhalb der Forschung – erkennen und besser verstehen.

> **Definition von Emulation**

Viele Implementierungen von virtuellen Maschinen basieren auf Emulation. Wir definieren Emulation als *den Prozess, bei dem die Schnittstelle und Funktionalität eines Systems oder Teilsystems auf einem anderen System oder Teilsystem mit einer unterschiedlichen Schnittstelle und Funktionalität nachgebildet werden*.

:::{figure} Bilder/Emulation.drawio.pdf
:width: 50%
:label: fig:ch4:Emulation

Emulation: Verwendete Begriffe
:::

Ein Beispiel dafür ist ein Spielkonsolen-Emulator, wie zum Beispiel ein Nintendo-Switch-Emulator, der auf einem PC läuft. In diesem Fall emuliert der PC die Schnittstelle und Funktionalität der Nintendo-Switch-Konsole, sodass Benutzer Switch-Spiele auf ihrem PC spielen können, obwohl die Architekturen des PCs und der Konsole grundlegend unterschiedlich sind.

In diesem allgemeinen Sinn könnte man argumentieren, dass Virtualisierung selbst eine Form der Emulation ist. In diesem Kapitel geben wir dem Begriff Emulation jedoch eine engere Bedeutung, indem wir sie speziell auf *Befehlssätze* anwenden.

Die Emulation von Befehlssätzen ist ein zentraler Aspekt vieler Implementierungen von virtuellen Maschinen, da die virtuelle Maschine ein Programm ausführen muss, das für einen anderen Befehlssatz kompiliert wurde als den, den der Host-Prozessor implementiert.

In Bezug auf Befehlssätze ermöglicht Emulation einer Maschine, die einen Befehlssatz implementiert (den Ziel-Befehlssatz), das Verhalten von Software nachzubilden, die für einen anderen Befehlssatz (den Quell-Befehlssatz) kompiliert wurde. Dies wird in Abbildung {ref}`fig:ch4:Emulation` veranschaulicht. Beachten Sie, dass wir die Begriffe Quelle und Ziel speziell für die Emulation von Befehlssätzen verwenden, während wir die Begriffe Gast und Host verwenden, wenn wir uns auf vollständige virtuelle Maschinenumgebungen und unterstützende Plattformen beziehen (die oft mehr als nur Befehlssätze beinhalten).

Eine vollständige ISA  besteht aus vielen Teilen, darunter der Registersatz und die Speicherarchitektur, die Befehle sowie die Architektur für Ausnahmen (Traps)  und Interrupts. Die Implementierung einer virtuellen Maschine ist normalerweise mit allen Aspekten der Emulation einer ISA befasst. In diesem Kapitel konzentrieren wir uns jedoch in erster Linie auf die Emulation von Befehlen auf Benutzerebene (*eng. Userspace*) ohne Ausnahmen (Traps und Interrupts). Die Emulation der Speicheradressierungsarchitektur, Traps, Interrupts und anderer Funktionen wird in diesem Kapitel nur insoweit behandelt, wie es zum Verständnis der Befehls-Emulation notwendig ist. Auf die weiteren Punkte werden wir in den folgenden Kapiteln ausführlicher eingehen.

Auch wenn wir uns primär auf den Fall konzentrieren, in dem die Quell- und Ziel-Befehlssätze unterschiedlich sind, gibt es einige Anwendungen von virtuellen Maschinen, bei denen die Befehlssätze gleich sind und Emulation verwendet wird.  In diesen Situationen wird möglicherweise keine Emulation im engeren Sinne durchgeführt, aber ähnliche Techniken werden dennoch für andere Zwecke eingesetzt. Ein solches Beispiel ist die dynamische Binäroptimierung innerhalb derselben ISA bei der das Binärprogramm, zur Laufzeit auf der Plattform optimiert wird, für die es ursprünglich kompiliert wurde. Ein weiteres Beispiel findet sich in System-VMs, bei denen der VMM  die Ausführung bestimmter privilegierter Befehle des Gast-Betriebssystems steuern und verwalten muss, wobei ähnliche Techniken wie bei der Emulation zum Einsatz kommen.

## Interpretation

Interpreter spielen eine bedeutende Rolle in der Geschichte der Informatik. Viele Programmiersprachen, wie die funktionale Sprache LISP, setzen auf interpretierte Implementierungen. Moderne Programmiersprachen wie Python werden ebenfalls häufig interpretiert, und JavaScript-Engines in Browsern nutzen eine Kombination aus Interpretation und Just-in-Time-Kompilierung (JIT). Auch die Sprache Lua, die oft in eingebetteten Systemen und Spiele-Engines eingesetzt wird, wird meist interpretiert. In diesem Kapitel konzentrieren wir uns jedoch darauf, wie Interpretationstechniken auf Maschinencode (Programmbinärdateien) angewendet werden, anstatt auf Hochsprachen.

In diesem Kontext emuliert ein Interpreter den vollständigen architekturspezifischen Zustand einer Maschine, welche die Quell-ISA implementiert. Dazu gehören alle architektonischen Register sowie der Hauptspeicher. Das Abbild des Gast-Speichers, das sowohl den Programmbinärcode als auch die Programmdaten enthält, wird in einem vom Interpreter verwalteten Speicherbereich gespeichert. Zusätzlich enthält der Speicher des Interpreters eine Tabelle, die wir als *Kontextblock* bezeichnen. Dieser Kontextblock umfasst die verschiedenen Komponenten des architektonischen Zustands der Quellmaschine, wie z.B. allgemeine Register, den Programmzähler (*Program Counter* PC), Statusregister und weitere Steuerregister. Der Aufbau ist auch in Abbildung {ref}`ch4:fig:Interpreter` dargestellt.

:::{figure} Bilder/InterPreterAufbau.drawio.pdf
:width: 68%
:label: ch4:fig:Interpreter

Aufbau eines Interpreters
:::

### Decode-and-Dispatch-Interpreter

Ein einfacher Interpreter arbeitet, indem er das Quellprogramm schrittweise, Anweisung für Anweisung, durchläuft und den emulierten Zustand der Quellmaschine gemäß den Anweisungen modifiziert. Dieser Typ Interpreter wird oft als *Decode-and-Dispatch-Interpreter* bezeichnet. Die zentrale Schleife dieses Interpreters dekodiert zunächst eine Anweisung und leitet sie dann an eine entsprechende Interpretationsroutine weiter, die basierend auf dem Typ der Anweisung ausgeführt wird (Dispatch). Die Struktur eines solchen Interpreters ist in Abbildung {ref}`fig:ch4:DaD` für die RISC-V-Architektur dargestellt.

:::{figure} Bilder/ablaufdiagramm_decode_and_dispatch_interpreter.tikz.pdf
:label: fig:ch4:DaD

Ablaufdiagramm eines Decode-and-Dispatch-Interpreter
:::

Auf der linken Seite dieser Abbildung befindet sich der Quellcode. In der Mitte sehen wir die *Decode-and-Dispatch-Schleife* und auf der rechten Seite die spezifischen Interpreter-Routinen für die verschiedenen Anweisungen. In der zentralen, unendlichen Schleife wird zunächst die nächste Instruktion aus dem Quellprogramm geladen und dekodiert. Dies geschieht in der Routine `fetch_decode_inst`, auf die wir später noch näher eingehen.

Diese Routine erhält als Parameter den *Programmzähler* (PC), der den aktuellen Ort im Quellprogramm angibt, an dem sich der Interpreter gerade befindet, mit anderen Worten: die Adresse der nächsten Instruktion.  In unserem Beispiel, das in Abbildung {ref}`fig:ch4:DaD` dargestellt ist, steht der Programmzähler auf `0x400430`. An dieser Stelle befindet sich im Quellcode die Instruktion `ADDI a0, a0, 0x0008`.
[^1]

Die Funktion `fetch_decode_inst` zerlegt diese Instruktion in ihre Bestandteile. In diesem Fall lautet die Instruktion `ADDI`, und die Parameter sind `a0`, `a0` und `0x0008`. Anschließend wird in die entsprechende Interpretationsroutine gesprungen (in diesem Fall die `ADDI`-Routine), welche die `ADDI`-Instruktion ausführt (auf der rechten Seite der Abbildung). Bevor die Routine zurückkehrt, wird der Programmzähler um vier erhöht. Dies ist notwendig, damit im nächsten Schleifendurchlauf die nächste Instruktion ausgeführt werden kann. Die meisten RISC-V-Instruktion, wie die ADDI- Instruktion, sind  32 Bit (also 4 Byte) lang. Daher muss der Programmzähler um 4 Byte erhöht werden. Damit wird die Adresse der nächsten Instruktion, also `0x400434`,  bestimmt.

In unserem Beispiel ist die nächste Instruktion wieder eine `ADDI`-Instruktion, die auf ähnliche Weise verarbeitet wird. Darauf folgt die Instruktion `BNE a0, a2, 0xffe`. [^2]  In diesem Befehl wird ein bedingter Sprung ausgeführt. Die Implementierung ist in der Abbildung {ref}`fig:ch4:DaD` unten  rechts dargestellt. Für diese Instruktion wird der Programmzähler nur um vier erhöht, wenn der Sprung nicht genommen wird. Ansonsten wird der Programmzähler um den Wert erhöht, welcher der Funktion als Immediate übergeben wird. Dieser Wert wird noch mit zwei Multipliziert bevor er erhöht wird. Wie bereits oben gesagt sind Instruktionen in RISC-V meist 4 Byte groß, allerdings gibt es auch eine Erweiterung mit komprimierten Befehlen, die dann nur 16 Bit groß sind. Um auch diese zu unterstützen, wird die Sprungadresse nur mit zwei multipliziert. [^3].

Ein wichtiger Baustein des Decode-und-Dispatch Interpreters ist die *fetch_decode-Funktion* und das Auffinden der richtigen Interpreter-Routine. Um das zu verstehen, wollen wir dies auch wieder an einem Interpreter für RISC-V Befehle verdeutlichen. Dazu betrachten wir die beiden Befehle aus dem Beispiel oben etwas genauer und werfen auch einen Blick auf den RISC-V Befehlssatz und Binärcode.
> **Binär-Code**
Dieser Exkurs soll dabei nicht zu tief gehen – aber um die Funktionsweise eines Binär-Interpreters zu erläutern ist es hilfreich, den Aufbau der binären Instruktionen besser zu verstehen.  Die Befehle des RISC-V *Basis-Befehlssatz* sind – wie bereits erläutert – immer 32 Bit, also 4 Byte lang. Wir ignorieren der Einfachheit wegen hier einmal alle möglichen Erweiterungen, die auch andere Befehlslängen zulassen.  Wie sich  Befehle in Operationen und Operanden aufteilen, hängt von den verschiedenen Befehlen ab. Wichtig ist, dass der `opcode` immer 7 Bit lang ist und die niedrigsten Bits eines Befehls diesen speichern.

Schauen wir uns zunächst den Befehl `ADDI a0, a0, 0x0008` an. Hier handelt es sich um einen Befehl des I-Typs. Das I steht dabei für "Immediate", was bedeutet, dass der Befehl einen unmittelbaren Wert (immediate) hat.

Das Format für eine I-Typ Instruktion besteht aus folgenden Feldern:

| **Field** | imm[11:0] | rs1 | funct3 | rd | opcode |
| --- | --- | --- | --- | --- | --- |
| **Bitposition** | 31–20 | 19–15 | 14–12 | 11–7 | 6–0 |

- **imm[11:0]**: 12-bit unmittelbarer Wert (hier `0x008` oder `0b0000 0000 1000` in Binär).
- **rs1**: Quellregister (hier `a0`, also Register `x10`, das binär `01010` entspricht).[^4]
- **funct3**: Funktionscode (für `ADDI` ist `funct3` immer `000`).
- **rd**: Zielregister (hier ebenfalls `a0`, also `x10 = 01010`).
- **opcode**: Der Opcode für `ADDI` ist `0010011`.

Für unseren konkreten Befehl bedeutet das:

| **Feld** | **Wert** | **Binär** |
| --- | --- | --- |
| imm[11:0] | 0x008 | 0000 0000 1000 |
| rs1 | x10 | 01010 |
| funct3 | 000 | 000 |
| rd | x10 | 01010 |
| opcode | 0010011 | 0010011 |

Die Instruktion lautet in Binärform:

$$
\texttt{0000 0000 1000 01010 000 01010 0010011}
$$

Das entspricht als Maschinenwort in Hexadezimal der 32-Bit Instruktion:

$$
\texttt{0x00850513}
$$

Ein Binär-Emulator arbeitet mit dieser Darstellung der Instruktionen und nicht mit gut lesbarem Assemblercode.
Die Fetch-Instruktion muss daher aus diesem Binärwort zunächst die richtige Funktion dekodieren. Der erste Hinweis ist hier der Opcode, `0010011`. Allerdings gibt es mehrere Befehle, die denselben Opcode `0010011` haben, daher wird zusätzlich das `funct3`-Feld benötigt. In unserem Beispiel ist es `000`, weswegen der Befehl als `ADDI` dekodiert werden kann. Wäre der Wert hier zum Beispiel `010`, dann hätten wir den Befehl `SLTI` (Set Less Than Immediate) [^5] und nicht `ADDI`.

Bei einigen R-(Register-Register)-Instruktionen [^6] wird zusätzlich das `funct7`-Feld (7 Bits) verwendet, um weitere Varianten zu unterscheiden. Dieses Feld wird beispielsweise benötigt, um zwischen unterschiedlichen arithmetischen Operationen zu unterscheiden, die denselben `funct3`-Wert und Opcode haben.

Der Befehl `ADD` und der Befehl `SUB` haben beide den gleichen Opcode `0110011` und denselben `funct3`-Wert `000`. Hier wird das `funct7`-Feld verwendet, um zu unterscheiden:
- `funct7` für `ADD`: `0000000`
- `funct7` für `SUB`: `0100000`

Dies alles muss beim Decodieren beachtet werden.

Es gibt verschiedene Möglichkeiten, das Dekodieren zu implementieren. Eine Möglichkeit wäre, eine große `if`- oder `switch`-Fallunterscheidung zu implementieren, die zunächst den richtigen Opcode filtert und dann nach den jeweiligen `funcN-`Werten  unterscheidet. Die ist zum Beispiel in Abbildung {ref}`ch4:fig:decodierung` dargestellt. [^7].

```{code-block} c
:label: ch4:fig:decodierung
:caption: Beispiel zur Dekodierung der Funktionen mit `if`- und `switch` Anweisungen. Um alle möglichen Instruktionen abzufragen, sind sehr viele Verschachtelte Abfragen notwendig. `ADDI, SLLI, (.. )` sind Zeiger auf die entsprechende Routine
switch(opcode)
    ...
    case 0x13:
    // entspricht Binär 0010011
        if funct3 == 0:
            inst = ADDI
        else if funct3 == 1:
            inst = SLLI
        else if funct3 == 2:
            inst = SLTI
        ...
        params = {...}
        break
    ...
    case 0x33:
    // entspricht Binär 0110011
        if funct3 == 0:
            if funct7 == 0x0:
                inst = ADD
            else if funct7 == 0x20:
            // 0x20 entspricht Binär 0100000
                inst = SUB
        ...
        params = {...}
        break
    ...

```

Eine alternative Implementierung könnte darin bestehen, dass in der Funktion `fetch_decode_inst` zunächst nur der Opcode aufgelöst wird. Die tatsächliche Interpretation der `funct`-Felder könnte dann in der jeweiligen Interpreter-Routine des Opcodes stattfinden. Statt eine spezifische Funktion wie `ADDI` zu implementieren, wie im Beispiel in Abbildung {ref}`fig:ch4:DaD`, würde man dann z.B. eine allgemeine `Immediate-Instruktionen`-Funktion implementieren. [^8] Für diese Befehle sind die Parameter alle gleich, was das Extrahieren der Werte erleichtert. Eine mögliche Implementierung ist in Abbildung {ref}`ch4:fig:imm` dargestellt.

```{code-block} c
:label: ch4:fig:imm
:caption: Beispiel einer Immediate-Interpreter-Funktion. PC entspricht dem Programmzähler. `Params` sind hier die verbleibenden 25 Bit des Befehls, wenn der Opcode abzogen wurde. Mit `extract_bits` werden die entsprechenden Bits (inklusive der übergebenen Werte) extrahiert. Über `regs[index]` kann dann auf die im Kontextblock gespeicherten Registerwerte zugegriffen werden.
function IMMEDIATE(params, pc)
  // params entpricht hier den Bits[7:32] der Instruktion
    // rd (Zielregister) = Bits 0 bis 4 vom Rest
    rd = extract_bits(params, 0, 4)

    // funct3 = Bits 5 bis 7
    funct3 = extract_bits(params, 5, 7)

    // rs1 (Quellregister) = Bits 8 bis 12
    rs1 = extract_bits(params, 8, 12)
    source1 = regs [rs1]
    // Immediate = Bits 13 bis 24 (12-Bit Immediate)
    immediate = extract_bits(params, 13, 24)

    if funct3 == 0x00 then
        regs[rd] = source1 + immediate
    if funct3 == 0x01 then
        regs[rd] = source << immediate
    if funct3 = 0x02 then
        if source1 < immediate then
            regs[rd] = 1
        else
            regs[rd] = 0
    // weitere Anweisungen
        ...
    end if
end function
```

Eine solche Implementierung hat den Vorteil, dass für das Auffinden der richtigen Interpreter-Routine eine einfache Mapping-Tabelle verwendet werden kann, wie sie z.B. in Abbildung {ref}`ch4:fig:map` dargestellt ist. In einer solchen Tabelle würde dann für jeden Opcode ein Zeiger auf die entsprechende Interpreter-Routine stehen.

```{code-block} python
:label: ch4:fig:map
:caption: Beispiel einer Tabelle, welche einen Opcode auf einen Funktionspointer Abbildet. Wir haben hier die Python-Darstellung verwendet, um die Idee verständlich zu machen. In einer Sprache wie C würde man wahrscheinlich ein Array aus Funktionszeigern und eine ENUM-Struktur zum Auffinden der richtigen Funktion verwenden.
opcode_mapping = {
    '0010011': IMMEDIATE,  # Opcode für Immediate-Arithmetik
    '0000011': LOAD,      # Opcode für Load-Instruktionen
    '0100011': STORE,      # Opcode für Store-Instruktionen
    '1100011': BRANCH,     # Opcode für Branch-Instruktionen
     ...
}
```

Die `fetch_decode_inst` könnte in diesem Fall sehr einfach durch eine Abfrage in der Abbildungstabelle implementiert werden, wie in Abbildung {ref}`ch4:fig:fetch2` dargestellt.

```{code-block} python
:label: ch4:fig:fetch2
:caption: Beispiel Abfragen des in der Lookup-Tabelle
...
opcode = extract_bits(instruction, 0, 6)
routine = opcode_mapping[opcode]
...
```

### Threaded Interpretation
Obwohl ein Decode-und-Dispatch-Interpreter einfach zu schreiben und zu verstehen ist, kann er recht langsam sein. In diesem und den folgenden Abschnitten werden wir Techniken vorstellen, um einige  Ineffizienzen zu reduzieren oder zu beseitigen. Zunächst wollen wir aber analysieren, was ihn besonders langsam macht.

Die zentrale Dispatch-Schleife eines Decode- und-Dispatch-Interpreters enthält eine Reihe von Sprunganweisungen, sowohl direkte als auch indirekte. Je nach Hardware-Implementierung neigen diese Sprünge dazu, die Leistung zu verringern, insbesondere wenn sie schwer vorherzusagen sind.

Je nachdem, wie die `fetch_decode_inst` Anweisung oben implementiert wird, gibt es eine unterschiedliche Anzahl von Sprüngen. Die Implementierung mit den vielen `if`-Anweisungen kann zu sehr vielen Sprüngen führen, da jede  `if`-Anweisung zu einem potentiellen Sprung führen kann.  Es gibt jedoch immer einen Sprung zur Interpreter-Routine und einen  *Register-indirekten* Sprung [^9], um von der Interpreter-Routine zurückzukehren und einen Sprung, der die Schleife beendet und wieder an den Start der `while`-Schleife zurückkehrt.

Durch das Anhängen eines Teils des Dispatch-Codes an das Ende jeder Interpretationsroutine, wie in Abbildung {ref}`fig:ch4:IT` gezeigt, ist es möglich, einige dieser Sprünge zu vermeiden. Insbesondere der Register-indirekte Sprung, welcher Zurück in die `while`-Schleife führt, wird vermieden.

:::{figure} Bilder/ablaufdiagramm_indirect_threaded_interpreter.tikz.pdf
:label: fig:ch4:IT

Ablaufdiagramm eines Indirekt Threaded Interpreters.
:::

Abbildung {ref}`fig:ch4:threaded1`  zeigt die Unterschiede im Daten- und Kontrollfluss zwischen dem Decode-und-Dispatch-Methode und der gerade beschriebenen *Threaded Interpretation*-Technik. Abbildung {ref}`fig:ch4:threaded1`(a) zeigt die native Ausführung auf der Quell-ISA, Abbildung {ref}`fig:ch4:threaded1`(b) zeigt die Decode-und-Dispatch-Methode, und Abbildung {ref}`fig:ch4:threaded1`(c) veranschaulicht die *Threaded Interpretation*. Die zentralisierte Natur der Dispatch-Schleife ist deutlich zu erkennen. Der Kontrollfluss verlässt ständig die zentrale Dispatch-Schleife und kehrt zu ihr zurück. Bei der *Threaded Interpretation* hingegen werden die Aktionen der Dispatch-Schleife beim Laden und Dekodieren der nächsten Anweisung in jeder der Interpreter-Routinen repliziert. Die Interpreter-Routinen sind keine Unterroutinen im üblichen Sinne; sie sind einfach Codeblöcke, die *zusammengefügt* werden.

:::{figure} Bilder/decode_vs_threaded.drawio.pdf
:width: 50%
:label: fig:ch4:threaded1

Normaler Ablauf vs. Decode-und Dispatch vs. Threaded Interpreter
:::

Wenn wir die Dekodierung unseres Befehls mit dem Auffinden der richtigen Instruktion in einer Tabelle, wie oben beschrieben, kombinieren, spricht man von einer *Indirect Threaded* Interpretation, da diese Tabellenabfrage eine weitere Indirektion bedeutet. Diese Indirektion kann auch zu einer Verlangsamung führen, da sie häufig einen zusätzlichen Zugriff auf den Speicher bedeutet.  Die (verschachtelten) `if`-Abfragen, die wir als eine andere Möglichkeit vorgestellt haben die Instruktion zu dekodieren, sind hier nicht unbedingt besser, da sie auch zu vielen schwer vorhersagbaren Sprüngen führen können.

Neben dem bereits erwähnten Aufwand, die richtige Instruktion zu finden, fällt auf, dass bei jeden Aufruf einer Instruktion eine Interpreter-Routine aufgerufen wird. Wenn also dieselbe Quell-Instruktion mehrfach interpretiert wird, muss der Prozess des
Untersuchens der Instruktion und das Extrahieren der verschiedenen Felder für jedes dynamische Vorkommen der Instruktion wiederholt werden.

Zum Beispiel erfordert das Extrahieren der Felder einer ADDI-Instruktion– wie in Abbildung {ref}`ch4:fig:imm`
gezeigt – mehrere Interpreter-Instruktionen. Würde dann die BNE-Instruktion zu einem Sprung führen, müssten alle diese Instruktionen bei dem erneuten Aufrufen der Funktion wiederholt werden.  Es wäre effizienter, diese wiederkehrenden Operationen nur einmal durchzuführen und die extrahierten Informationen in einer Zwischenform zu speichern. Dann können sie  bei jeder Emulation der Instruktion wiederverwendet werden.

Dieser Prozess wird als *Prädekodierung* bezeichnet und in den folgenden Unterabschnitten näher erläutert.
> **Prädekodierung**
Es wird gezeigt, dass Prädekodierung eine effizientere Technik der *Threaded Interpretation* ermöglicht, die sogenannte *Direct Threaded Interpretation*.

> **Direct Threaded Interpretation**

Kommen wir  zurück zu unserem Beispiel mit den drei Instruktionen aus Abbildung {ref}`fig:ch4:DaD`. Der Binärcode dieser Instruktionen ist in Abbildung {ref}`fig:ch4:predecoding1` dargestellt.

Im ersten Schritt der Prädekodierung könnte man die Instruktionen in eine lesbare Form umschreiben. Der oben beschriebene Aufwand zur Dekodierung der eigentlichen Instruktion aus dem Opcode und dem funct3-Parameter für die Immediate-Addition sowie die Dekodierung der einzelnen Parameter kann auch vor der eigentlichen Interpretation erfolgen. Man könnte den Code also zunächst in eine Form bringen, die dem –von Menschen lesbaren – Assembler von RISC-V ähnelt. Dies ist im zweiten Schritt von Abbildung {ref}`fig:ch4:predecoding1`  dargestellt.

:::{figure} Bilder/predecoding.drawio.pdf
:width: 90%
:label: fig:ch4:predecoding1

:::

Wenn der Code einmal in dieser Form vorliegt, können wir noch weiter gehen.
Die Instruktion `ADDI` könnte direkt durch die Adresse der Interpreter-Routine, welche die Addition durchführt, ersetzt werden. Dies erspart bei der späteren Interpretation das Nachschlagen in der Tabelle, um die Zuordnung zwischen Instruktion und Interpreter-Routine herzustellen. In den ersten Bytes ist die Adresse der Routine gespeichert, in den folgenden die dekodierten Parameter. Der predkodierte Code wird dadurch zwar deutlich größer ist aber einfacher zu interpretieren. Eine mögliche Codierung der Daten ist in Abbildung {ref}`ch4:fig:predecode` dargestellt.

```{code-block} c
:label: ch4:fig:predecode
:caption: Mögliches Format für Prädekodierung von RISC-V. Wir haben, auch wenn wir versuchen mit Pseudo-Code zu arbeiten, uns hier aber für C entschieden. Eine `struct` ist ein benutzerdefinierter Datentyp, der es ermöglicht, verschiedene Datentypen zusammenzufassen. Jedes Feld in einer `struct` belegt seinen eigenen Speicherbereich, und alle Felder existieren gleichzeitig. Eine `union` ähnelt einer `struct`, hat aber eine entscheidende Unterscheidung: Bei einer `union` teilen sich alle Felder denselben Speicherplatz. Das bedeutet, dass zu einem bestimmten Zeitpunkt nur eines der Felder gültig ist, in diesem Beispiel je nach Befehl B oder I. Die Größe der `union` entspricht der Größe des größten Feldes. Wir gehen von einem System aus, in dem die Adressen in 64 Bit Feldern gespeichert werden.
struct Code {
    uint64_t addr; // Enthält die Addresse für die Routine

    // Union, um zwischen den verschiedenen
    // Befehlsformaten zu wählen
    union {
        // B-Typ (Branch)
        struct B_Format {
            int8_t rs1;     // Quellregister 1 (5 Bit)
            int8_t rs2;     // Quellregister 2 (5 Bit)
            int16_t imm;    // Immediate-Wert (12 Bit)
        } B;

        // I-Typ (Immediate)
        struct I_Format {
            int8_t rs1;     // Quellregister 1 (5 Bit)
            int8_t rd;      // Zielregister (5 Bit)
            int16_t imm;    // Immediate-Wert (12 Bit)
        } I;
...
        // Weitere Formate wie S, U und R-Typ
        //könnten hinzugefügt werden
    } params;
};
```

Eine mögliche Implementierung der ADDI-Routine, welche auf die Code-Darstellung von {ref}`ch4:fig:predecode`  zu greift, ist in Abbildung {ref}`ch4:fig:addi` dargestellt. Wie wir sehen, ist in diesem Fall kein Nachschlagen  in einer Tabelle mehr notwendig und die Interpreterroutine wird deutlich einfacher zu implementieren. Am Ende der Routine wird die folgende Routine geholt und die Funktion direkt aufgerufen.

```{code-block} c
:label: ch4:fig:addi
:caption: ADDI Instruktion in der Direct Threaded Interpretation. Mit "next" wird die nächste Routine bezeichnet, die dann direkt aufgerufen wird, PC der Programmzähler
function ADDI(params, pc)
    val1 = regs[params.I.rs]
    regs[params.I.rd] = val1 + params.I.imm
    pc += 4
    next = code[pc].addr
    next(code[pc.params], pc)

```

### Interpretation eines Komplexeren Befehlssatz
In dem bisher betrachteten Beispiel haben wir uns den RISC-V-Befehlssatz angesehen, der – wie der Name schon sagt – ein RISC-Befehlssatz ist. Das bedeutet, dass die Befehle relativ einfach und im Basis-Befehlssatz alle gleich lang sind. Dies macht die Interpretation vergleichsweise einfach und leicht umsetzbar. Viele Architekturen jedoch – allen voran die x86-Architektur, welche in den meisten Laptops und PCs verwendet wird [^10] – sind hingegen CISC-Architekturen, was die Interpretation aus verschiedenen Gründen erschwert. Im Folgenden wollen wir auf einige Beispiele eingehen und Ansätze vorstellen, wie die Interpretation optimiert werden kann.

Betrachten wir zunächst den x86-Befehlssatz. Wie viele CISC-Befehlssätze verfügt er über eine Reihe unterschiedlicher Befehlsformate, die jeweils eine unterschiedliche Länge haben können. Während RISC-V –wie die meisten RISC-Befehlssätze– Instruktionen wie `ADD` nur auf Registern erlaubt, können bei x86 auch Speicheradressen (die in der Regel in einem Register stehen) als Quelle oder Ziel einer Addition verwendet werden. Zusätzlich kann durch das Setzen von Flags entschieden werden, mit welcher Bytelänge ein Befehl ausgeführt
wird oder ob weitere Modifikationen vorgenommen werden. Ein Befehl in x86 kann daher bis zu 15 Bytes lang sein.

:::{figure} Bilder/x86.drawio.pdf
:label: ch4:fig:x86

Aufbau eines x86 Befehls
:::

In Abbildung {ref}`ch4:fig:x86` ist das allgemeine Format eines x86-Befehls dargestellt. Dabei gilt für die Bestandteile eines Befehls: Ein Befehl kann mit  bis zu vier Präfix-Bytes beginnen. Danach folgt ein Opcode-Byte, das je nach Wert des ersten Opcodes von einem zweiten, dritten oder vierten Byte gefolgt sein kann. Anschließend kommt ein optionaler Adressierungsform-Spezifizierer, das sogenannte ModR/M-Byte. Dieses Byte ist optional, da es nur bei bestimmten Opcodes vorhanden ist und in der Regel einen Adressierungsmodus sowie ein Register angibt. Das SIB-Byte (Scale-Index-Base) ist nur für bestimmte ModR/M-Kodierungen vorhanden und gibt ein Basisregister, ein Indexregister sowie einen Skalierungsfaktor für die Indizierung an. Das optionale, variabel lange Displacement-Feld (Versatz) wird bei bestimmten Speicheradressierungsmodi verwendet und gibt einen möglichen Offset zu einer Adresse an. Das letzte Feld ist ein variabel langer immediate Operand, falls dieser vom Opcode gefordert wird.

Obwohl es den Anschein hat, dass ein Befehl länger als 15 Bytes sein könnte, können nicht alle Felder gleichzeitig verwendet werden. Außerdem kann eine einzelne Instruktion aufgrund der Kombination von Flags und Modifikationen in unterschiedliche Binärformate übersetzt werden. Wie Sie sehen ist der Befehlssatz also sehr kompliziert und eine Interpretation ist deutlich komplizierter, als wir es in den ersten Beispielen gesehen haben.

Aufgrund der vielen Variationen der Befehlsformate sowie der Anwesenheit oder Abwesenheit bestimmter Felder (je nach den Werten in anderen Feldern) kann ein einfacher Ansatz zur Interpretation einer CISC-ISA, insbesondere der x86-64 ISA (und des Vorgängers IA-32), darin bestehen, die  Interpretation in zwei Hauptphasen zu unterteilen: In der ersten Phase werden die verschiedenen Instruktionsfelder gescannt und dekodiert. Dabei werden die Felder in einer allgemeinen Instruktionschablone ausgefüllt, die im Wesentlichen eine Obermenge der möglichen Instruktionsoptionen abbildet. Anschließend erfolgt ein Dispatch-Schritt, der zu jeweils den Routinen springt, die auf den jeweiligen Instruktionstyp spezialisiert sind. Diese Routinen emulieren die spezifizierte Instruktion, indem sie bei Bedarf Werte aus den relevanten Feldern der Instruktionsschablone lesen. In Abbildung {ref}`ch4:lst:structx86` ist eine mögliche Schablone für einen x86 Befehl gezeigt.

```{code-block} c
:label: ch4:lst:structx86
:caption: Struktur, um einen x86-Befehl zu speichern
struct x86_instr {
    uint32_t opcode; //bis zu vier Byte = 32 Bit Opcode
    uint32_t prefixmask; // 4 Byte Prefixe
    char ilen; // Länge der Instruktion

    InterpreterFunctionPointer execute;
        // Pointer auf die Routine.

    struct {
    // Adressberechnung:
    // [Rbase + (Rindex << shmt) + displacement]
        char mode;     // addressing mode, incl.
        char Rbase;    // base address register
        char Rindex;   // index register
        char shmt;     // index scale factor
        uint64_t  displacement; //bis zu 8 Byte Displacement
    } operandRM;

    struct {
        char mode;     //  register oder immediate.
        char regname;  // Registernummer
        uint64_t immediate;// immediate wert
    }    operandRI;
};
```

Ein grundlegender Decode-and-Dispatch-Interpreter, wie zuvor beschrieben,  ist so recht einfach zu implementieren. Das Schema ist in Abbildung {ref}`ch4:fig:CISCSlow` dargestellt.  Allerdings ist er auch ziemlich langsam. Ein Hauptgrund für diese Langsamkeit ist seine allgemeine Struktur: Der Interpreter dekodiert zunächst alle möglichen Instruktionsfälle sequentiell, bevor er zur eigentlichen Interpretation übergeht.

:::{figure} Bilder/CISC_SLOW.drawio.pdf
:width: 70%
:label: ch4:fig:CISCSlow

Aufbau eines möglichen CISC-Interpreters, der alle Instruktionen gleich behandelt.
:::

Ein effizienterer Interpreter kann nach dem Prinzip *den häufigsten Fall beschleunigen* entwickelt werden. Für die x86-ISA ist der häufigste Fall: (1) keine Präfix-Bytes, (2) ein einzelnes Opcode-Byte, (3) einfache Operanden, oft nur Register. Basierend auf diesen Beobachtungen kann die Interpreterstruktur optimiert werden, wie in Abbildung {ref}`ch4:fig:CISCFAST` dargestellt.

:::{figure} Bilder/CISC_FAST.drawio.pdf
:width: 85%
:label: ch4:fig:CISCFAST

Aufbau eines optimierten CISC-Interpreters. Häufige, einfache Routinen haben einen schnellen Ablauf. Werden Prefixe verwendet, wird die Schleife zwei mal durchlaufen: Einmal, um passende Flags zu setzen, einmal um die  enstprechende Instruktion zu decodieren
:::

Dieser optimierte Interpreter leitet zunächst basierend auf dem ersten Instruktionsbyte an eine spezialisierte Routine weiter (alternativ könnten auch zwei Bytes verwendet werden, was eine größere Sprungtabelle erfordert). Die häufigsten und einfacheren Instruktionen werden dann direkt durch spezialisierte Routinen dekodiert. Für komplexere Fälle gibt es separate Interpretationsroutinen, die teilweise gemeinsame Dekodierungslogik für kompliziertere Operationen nutzen.

Sollten die ersten Bytes Präfixe sein, werden die Werte durch den Interpreter zwischengespeichert und die Kontrolle kehrt zur Dispatch-Logik zurück. Später werden die Präfixe für die Interpretation der Befehle ausgewertet. Durch diese Implementierung kann eine Sequenz einfacher x86-Instruktionen effizient emuliert werden – ähnlich wie eine äquivalente Sequenz von RISC-Instruktionen.

### Threaded Interpretation für CISC-Architekturen

Erinnern wir uns daran, dass bei der *Threaded Interpretation* der Dekodierungs- und Dispatch-Code am Ende jeder Instruktionsinterpretationsroutine angefügt wird. Bei einer *RISC-Architektur* führt dies zu einer relativ kleinen Menge an zusätzlichem Code und reduziert die Anzahl der Sprungbefehle.

Bei einer *CISC-Architektur* wie **x86** ist die Dekodierung jedoch deutlich komplexer. Würde die aufwendige Dekodierungsroutine  an jede Instruktionsroutine angefügt werden, würde der Interpreter extrem groß werden, ohne einen signifikanten Performancegewinn zu erzielen. Daher sollte eine *Threaded Interpretation für eine CISC-ISA* eine vereinfachte *Decode-and-Dispatch-Routine* – wie oben beschrieben –  für die häufigsten Fälle direkt an jede Instruktionsroutine anhängen. Für komplexe Instruktionen sollte dagegen eine *zentrale Dekodierungsroutine* verwendet werden. Dies führt dazu, dass einfache Instruktionen  direkt miteinander verkettet werden, während komplexe Instruktionen eine zentrale Dekodierung durchlaufen, bevor sie interpretiert werden. Damit entsteht eine *hybride Methode* zwischen der klassischen *Decode-and-Dispatch-Interpretation* und der *Threaded Interpretation*.

> **Herausforderungen bei der Prädekodierung und Direct-Threaded Interpretation für CISC**

Die Kombination aus *Prädekodierung* und *Direct-Threaded Interpretation* für eine CISC-ISA bringt zwei wesentliche Probleme mit sich:
1. **Speicherbedarf des Predecoded-Formats:** Ein allgemeines, festes *Predecoded-Format* würde stark der *X86 Instruktionsvorlage* aus der klassischen *Decode-and-Dispatch-Interpretation* ähneln (vgl. Abbildung {ref}`ch4:lst:structx86`). Dies würde zu einem enorm großen Predecoded-Programm führen, bei dem jede Instruktion etwa sechs 32-Bit-Wörter belegt.
   Eine Lösung hier ist die Nutzung weniger, aber spezialisierter *Intermediate-Predecoded-Formate*, die für bestimmte Instruktionstypen optimiert sind.  Alternativ kann eine einzelne *CISC-Instruktion* in mehrere kleinere, einfachere Predecoded-Formen umgewandelt werden – ähnlich der *Binärübersetzung* (Binary Translation) zu einer *RISC-ISA* (dies wird im nächsten Abschnitt behandelt).
2. **Code-Discovery-Problem:**
   Ein weiteres wesentliches Problem der Prädekodierung in *CISC-Architekturen* ist die *Erkennung von Instruktionsgrenzen* (*Code Discovery*).
   Normalerweise erfolgt die Prädekodierung auf einem Programmbinary, bevor die Instruktionen interpretiert werden.    Bei *variabler Instruktionslänge*, wie sie in x86 vorkommt, ist es jedoch nicht immer möglich, das gesamte Binary vorab korrekt zu analysieren und alle Instruktionsgrenzen zu bestimmen. Zudem kann es schwierig sein, *Daten von tatsächlichem Code* zu unterscheiden.

Das *Code-Discovery-Problem* tritt auch bei der *Binärübersetzung* auf und wird im folgenden Abschnitt detaillierter beschrieben. Aufgrund dieser Herausforderung erfolgt die Prädekodierung einer klassischen *CISC-ISA* in einem iterativen **Zweistufenprozess**:
1. **Einfache Decode-and-Dispatch-Interpretation**, um Instruktionen zu entdecken.
2. **Prädekodierung in eine Intermediate-Form** und anschließende **Direct-Threaded Interpretation**.

Dieser Ansatz ähnelt den *stufenweisen Emulationsmethoden* mit *Binärübersetzung*, die im nächste Kapitel behandelt werden.

## Binärübersetzung
Mit Prädekodierung werden alle Quellinstruktionen desselben Typs mit derselben Interpretationsroutine ausgeführt. Beispielsweise werden alle Immediate-Addition-Instruktionen, unabhängig von den verwendeten Registern, mit dem Code aus Abbildung {ref}`ch4:fig:addi` ausgeführt. Die Leistung kann erheblich gesteigert werden, indem jeder einzelne Quellbefehl in eine eigene, optimierte Zielcode-Sequenz übersetzt wird. Dieser Prozess der Umwandlung eines Quell-Binärprogramms in ein Ziel-Binärprogramm wird als Binärübersetzung (binary translation) bezeichnet. Abbildung {ref}`ch4:fig:binary1` zeigt ein Beispiel für die binäre Übersetzung einer kurzen x86-64-Programmsequenz in die RISC-V 64 Bit ISA.

(ch4:fig:binary1)=
**Binärübersetzung von x86-64 in RISC-V I64, dargestellt in Assembler X86 erlaubt eine Addition direkt von Speicheradressen, in RISC-V müssen die Operanden in Registern liegen. Dies führt zu mehr Instruktionen. Außerdem müssen zunächst die Werte aus dem Register-Kontextblock in die RISC-V Register geladen werden. In diesem Beispiel liegen die meisten Register im Register-Kontext-Block. Das RISC-V Register s1 zeigt auf diesen Kontext-Block. Mit dem Befehl `ld s4, 0(s1)` wird der erste in diesem Kontextblock geladen, welcher dem X86 Register `rax` entspricht. `ld s4, 24(s1)` dagegen lädt den Wert an dem Offset 24, der `rdx` entspricht (8 Byte pro Register). Das Speicherabbild beginnt an `s2`. Bei RISC-V ist es nicht möglich, den Offset für Speicherbefehl direkt aus einem Register zu lesen. Daher wird, z.B. mit `add s6, s5, s2` zunächst die Speicheradresse berechnet (in S6) und dann direkt darauf zugegriffen.**

```{code-block} x86asm
addq %rdx, 4(%rax)  # Addiere den Wert von %rdx
                    # zu der Speicherstelle [rax + 4]
movq 4(%rax), %rdx  # Lade den Wert von [rax + 4]
                    # in das Register %rdx
addq $4, %rax       # Erhöhe %rax um 4
```

```{code-block} mipsasm
s1: Zeigt auf den X86- Register Context Block
s2: Zeigt auf das x86- Speicher- abblild
s3: Speichert den X86 Programmcounter

ld s4, 0(s1)    # Lädt  %rax aus dem Register Block
addi s5, s4, 4  # Addiere vier zu %rax
add s6, s5, s2  # Berechne Addresse für den Speicher
ld s5, 0(s6)    # lade wert aus dem Speicher
ld s4, 24(s1)   # Lade %rdx aus Register Block
add s5, s4,s5   # Führe die Addition aus
sd s5, 0(s6)    # Speichere das Ergebnis im Speicher
addi s3, s3, 4  # Aktualisiere den X86-Programmzähler

ld s4, 0(s1)    # Lädt  %rax aus dem Register Block
addi s5, s4, 4  # Addiere vier zu %rax
add s6, s5, s2  # Berechne Addresse für den Speicher
ld s5, 0(s6)    # lade wert aus dem Speicher
sd s5, 24(s1)   # Speichert den Wert im Register-Block
addi s3, s3, 4  # Aktualisiere den X86-Programmzähler

ld s4, 0(s1)    # Läd  %rax aus dem Register Block
addi s4, s4, 4  # Addiert 4 zu dem Wert von %rax
sd s4, 0(s1)    # Speichere den Wert in der Register Map
addi s3, s3, 4  # Aktualisiere den X86-Programmzähler
```

:::{figure} Bilder/Interpretvspredecode.drawio.pdf
:width: 50%
:label: ch4:fig:prevsueb

Ablauf von Prädekodierung vs. Binärübersetzung
:::

Die architekturspezifischen Registerwerte der x86-Quellinstruktionen werden in einem Register-Kontextblock im Speicher abgelegt und in die Register der Zielarchitektur (RISC-V) geladen. Einige der Zielregister sind dauerhaft bestimmten wichtigen und häufig genutzten Ressourcen der Quellarchitektur zugewiesen. Beispielsweise zeigt s1 auf den Register-Kontextblock, s2 auf das Speicherabbild der Quellarchitektur, und der Programmzähler wird in s3 gehalten. Die Zuordnung von Quellregistern zu Zielregistern, wie im Fall des Programmzählers, ist ein anschauliches Beispiel für das Abbilden vom einem  Gast- in den Host-Zustand, ein grundlegendes Element der Virtualisierung.

Abbildung {ref}`ch4:fig:prevsueb` vergleicht Prädekodierung(mit Threaded Interpretation) mit Binärübersetzung. In beiden Fällen wird der Original-Quellcode in eine andere Form überführt. Bei der Prädekodierung sind jedoch weiterhin Interpreter-Routinen erforderlich, während bei der binären Übersetzung der konvertierte Code direkt ausgeführt wird.

Wie in Abbildung {ref}`ch4:fig:binary1`  und {ref}`ch4:fig:Registerabbildungen`   gezeigt, kann der binär übersetzte Code die Zielregister in einem Register-Kontextblock im Speicher behalten, genau wie bei der Interpretation. Allerdings kann durch die individualisierte Übersetzung jeder Befehl gezielt angepasst werden, sodass Register direkt aus der Quell-ISA in die Ziel-ISA übernommen werden. Dadurch wird der Zugriff auf den Register-Kontextblock im Speicher vermieden. Solch eine Zustandsabbildung (State Mapping), insbesondere für allgemeine Register, wird bei Interpretern meist nicht eingesetzt – mit Ausnahme spezieller Register – die direkt durch den Opcode impliziert sind, wie der Programmzähler oder das Bedingungsregister.

:::{figure} Bilder/RegisterMapping.drawio.pdf
:width: 50%
:label: ch4:fig:Registerabbildungen

Mögliches Registermapping
:::

Abbildung {ref}`ch4:fig:binary2` illustriert ein erweiterte Status-Abbildung und die dadurch erzielbare Verbesserung der binären Übersetzung für unser Beispiel.  Hier zeigen einige Ziel-ISA-Register wie zuvor auf das Speicherabbild und den Registerblock der Quell-ISA . Darüber hinaus werden einige der Zielregister direkt bestimmten Quellregistern zugeordnet, d. h., Quellwerte werden direkt in Zielregistern gespeichert. Andere Bestandteile des Quellzustands, wie der Programmzähler und der Stack-Pointer, können ebenfalls in Zielregistern gehalten werden. Nach der Zustandsabbildung sollten außerdem einige Zielregister für die Ausführung des Emulationscodes frei bleiben. Eine detailliertere Diskussion zur Register-Zustandsabbildung findet sich am Ende dieses Kapitels.

Die binäre Übersetzung mit Register-Zustandsabbildung wie in Abbildung {ref}`ch4:fig:binary2` dargestellt, ermöglicht es, die drei x86-64-Befehle aus Abbildung {ref}`ch4:fig:binary1` in neun RISC-V-Befehle zu übersetzen,  von denen nur einer die Aktualisierung des Quell-Programmzählers betrifft. Die Geschwindigkeit der Ausführung des übersetzten Codes nähert sich nun der des ursprünglichen Quellcodes an. Darüber hinaus kann diese Sequenz durch Optimierungen weiter verkürzt werden, so kann die zweite Ausführung von `addi t1,s4,4` und das anschließende berechnen der Adresse entfernt werden.

```{code-block} mipsasm
:label: ch4:fig:binary2
:caption: Optimierte Binäre Übersetzung. Durch das Abbilden der Register rax und rdx auf RISC-V Architektur-Register kann das Laden der Registerwerte aus dem Speicher entfallen. Außerdem werden nun alle drei Befehle gemeinsam übersetzt, so dass der Programcounter nur einmal erhöht werden muss.
s1: Zeigt auf den X86- Register Context Block
s2: Zeigt auf das x86- SpeicherAbblild
s3: Speichert den X86 Programmcounter
s4: Speichert den Wert von %rax
s7: Speichert den Wert von %rdx

addi t1, s4, 4  # Addiert 4 zu s4 (rax)
add t1, t1,s2   # Addiert s2 und t1 (rax+4)
ld   t2, 0(t1)  # Lädt den Wert an t1 in t2
add s7, s7,t2   # Addiert den gelesene Wert zu rdx
addi t1, s4, 4  # Addiert erneut 4 zu s4 (rax)
add t1, t1, s2  # Addiert s2 und t1 (rax+4)
sd s7, 0(t1)    # speichert den Wert an der Adresse t1
addi s4,s4,4    # addiert 4 zu s4 (rax)
addi s3,s3,12   # erhöht den Programmzähler
```

### Das Code-Discovery Problem

> **Statische Prädekodierung und Übersetzen**

Aus der vorangegangenen Diskussion könnte man ableiten, dass es einfach möglich ist, ein Programm vollständig zu prädekodieren oder binär zu übersetzen, bevor die Emulation beginnt. Dies wird als statische Prädekodierung oder statische Übersetzung bezeichnet, da nur statische (vor der Ausführung bekannte) Programminformationen verwendet werden. In vielen Fällen ist eine solche statische Methode jedoch schwierig oder sogar unmöglich umzusetzen.

Man könnte annehmen, dass Compiler und Linker Instruktionen stets zusammenhängend und getrennt von Daten platzieren. Dies ist jedoch nicht immer der Fall. Manche Compiler (und auch Assembler-Programmiererinnen und Programmierer) mischen Daten mit Code. Beispielsweise kann ein Compiler eine (schreibgeschützte) Maske einbetten, die speichert, welche Register für einen Prozeduraufrufer gesichert wurden.  Zudem können Compiler ungenutzte Bytes in den Instruktionsstrom einfügen, um Sprungziele auf Wort- oder Cachezeilengrenzen auszurichten und so die Leistung zu optimieren. Unabhängig vom Grund für die Vermischung von Code und Daten erschwert dies die statische Identifikation aller Startpunkte von Instruktionssequenzen in einem Speicherbereich.

Betrachten wir dazu folgendes Szenario: Eine Sequenz von Instruktionen wird übersetzt und eine (Register-)indirekte Sprunganweisung tritt auf. Das Ziel eines solchen Sprungs wird in einem Register gehalten. Mit statischer Prädekodierung oder statischer Übersetzung ist es problematisch (oder praktisch unmöglich), den Registerinhalt und somit das Ziel des Sprungs zu bestimmen, da das Register seinen Wert erst zur Laufzeit erhält. Wird dennoch versucht, die direkt nach dem Sprung liegenden Instruktionen zu prädekodieren oder zu übersetzen, gibt es keine Garantie, dass sich an diesen Speicherstellen tatsächlich gültige Instruktionen befinden. In manchen Fällen kann eine weitergehende Analyse des Codes zeigen, dass eine bestimmte Speicherstelle eine gültige Instruktion enthält, doch solche Analysen sind nicht immer möglich oder verfügbar.

Dazu kommt ein weiteres Problem  für CISC-ISAs wie IA-32 oder x86-64. Bei diesen haben Instruktionen variable Längen. Dadurch können Instruktionssequenzen an beliebigen Byte-Grenzen beginnen, anstatt an Wortgrenzen wie in typischen RISC-Architekturen. Selbst wenn feststeht, dass eine Speicherstelle Teil eines Codebereichs ist, ist es in einer CISC-ISA oft schwierig zu bestimmen, ob ein bestimmtes Byte den Beginn einer neuen Instruktion darstellt.

In Abbildung {ref}`ch4:ciscdouble` ist beispielsweise nicht sofort ersichtlich, ob das Byte 89 eine neue movl-Instruktion beginnt oder das Ende einer vorherigen Instruktion darstellt, mit B5 als Anfang einer neuen mov-Instruktion.

Zusammenfassend lässt sich sagen, dass in realem Code mit konventionellen ISAs, insbesondere CISC-ISAs, das *Code Discovery* Problem auftritt. Dies liegt an:
- Variablen Instruktionslängen
- Indirekten Sprüngen
- Vermischung von Code und Daten
- Auffüllbytes zur Ausrichtung von Instruktionen auf Speichergrenzen.

(ch4:ciscdouble)=
**Bytestrom mit unklarem Befehlsbeginn**

|  |  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  |  | movl %esi, 0x08030000(%ebp) |  |  |  |  |  |  |
| 3C | 04 | 89 | B5 | 00 | 00 | 03 | 08 | 00 |
|  |  |  | mov ch, 0x00 |  |  |  |  |  |

### Das Code-Location Problem

Übersetzter Code wird mit einem sogenannten Zielprogrammzähler (*Target Program Counter (TPC)* ausgeführt, der sich vom Quellprogrammzähler (*Source Program Counter (SPC)* unterscheidet. Der Zielprogrammzähler entspricht der Adresse der übersetzten Befehle.  Dies führt zu einem Problem bei indirekten Kontrollflussübertragungen (Verzweigungen oder Sprünge) im Quellcode. Die Zieladresse eines solchen Kontrollflusswechsels wird in einem Register gespeichert und entspricht einer Source-Adresse, selbst wenn der Sprung im übersetzten Code erfolgt. Während der Emulation muss daher eine Möglichkeit existieren, eine SPC-Adresse in eine TPC-Adresse zu übersetzen. Der Code in Abbildung  {ref}`ch4:code:codelocation` würde in diesem Fall nicht korrekt funktionieren, da der Zielcode nicht direkt zu einer Quellcode-Adresse springen kann. Dieses Problem wird als Code-Location Problem bezeichnet.

(ch4:code:codelocation)=
**Übersetzung von X86-64 nach RISC-V, diese Übersetzung funktioniert nicht, da der Wert an dem Sprung die SPC und nicht der TPC ist**

```{code-block} x86asm
movq 8(%rsp), %rax  # Lade die Adresse in %rax (aus dem Speicher)
jmp  %rax           # Springe an die Adresse

```

```{code-block} mipsasm
addi t2, s1, 8  # Berechne die Addresse in t1
ld t1, 0(t2)    # Lade den wert an t2 in t1
jr t1           # Springe zu der Addresse in t1


```

Allgemein erfordern die Code-Discovery- und Code-Location Probleme ausgefeilte Lösungen, die im nächsten Abschnitt besprochen werden. Es gibt jedoch spezielle Situationen, in denen einfachere Lösungen ausreichen. Eine solche Situation haben wir bereits kennengelernt: Instruktionssätze mit fester Befehlslänge (typischerweise 32-Bit), die immer auf festen Speichergrenzen ausgerichtet sind, wie es in typischen RISC-ISAs der Fall ist. Eine weitere spezielle Situation tritt bei Quell-Instruktionssätzen auf, die explizit zur Emulation entworfen wurden, wie beispielsweise Java-Bytecode. Diese virtuellen Instruktionssätze erlauben es nicht, Daten mit Code zu vermischen (außer unmittelbaren Werten, die zu Instruktionen gehören) und enthalten stark eingeschränkte Kontrollflussbefehle (Verzweigungen und Sprünge), die eine einfache Code-Identifikation ermöglichen. Für klassische ISAs trifft dies jedoch häufig nicht zu.

:::{figure} Bilder/Uebersetzer.drawio.pdf
:width: 90%
:label: fig:ch4:translation_proces

Beispiel eines dynamischen Binärübersetzers. In diesem Beispiel sind A, C, D und G bereits übersetzt. Wird nun erneut der Block A ausgeführt, kann als nächstes der Block B oder der Block C folgen. Wenn Block C folgt, ist dieser bereits übersetzt, was zu einem Hit führen würde. Würde nun aber Block B folgen, gibt es einen Miss und Block B muss zunächst übersetzt werden
:::

> **Dynamische Übersetzung**
Eine allgemeine Lösung besteht darin, den Code während der Programmausführung *dynamisch* zu übersetzen und neue Codeabschnitte schrittweise zu verarbeiten. Da sich der Ablauf in beiden Fällen, Übersetzung und Prädekodierung , ähnlich gestaltet, sprechen wir zusammenfassend  von *Übersetzung*. Abbildung {ref}`fig:ch4:translation_proces` zeigt diesen Prozess schematisch.

> **Der Emulation Manager**

Die Übersetzung wird von einem *Emulation Manager (EM)* gesteuert, der als Laufzeitkomponente fungiert. Zu den wichtigsten Bestandteilen gehören:
- Ein *Interpreter*, der den Originalcode ausführt (z. B. als Decode-and-Dispatch oder Threaded Interpreter).
- Ein *Binärübersetzer*, der den Code schrittweise in das Ziel-ISA-Format übersetzt.

Der Interpreter wird hier benötigt um nachzuvollziehen, was die Instruktionen erreichen sollen.

Die Ausgabe des Interpreters dient als Eingabe für den Übersetzer. Um das zu verstehen, wollen wir uns noch einmal das Beispiel {ref}`ch4:fig:binary1` vom Beginn dieses Abschnitts betrachten.
Die erste Instruktion lautet dort `addq %rdx, 4(%rax)`. Dieser x86-64 Befehl wird verwendet, um eine Addition durchzuführen. Er arbeitet mit Quad-Wörtern (64 Bit).  Der Befehl existiert in verschiedenen Varianten, je nachdem ob der Befehl nur auf Registern oder auch im Speicher arbeitet. Bei der im Beispiel verwendeten Variante handelt es sich um die *Register + Speicher* Variante, welche zu einem Wert im Speicher einen Wert aus einem Register addiert. Würde man für diese Instruktion eine Interpreter-Routine in RISC-V Assembler schreiben, sähe diese ungefähr so aus, wie in Abbildung {ref}`ch4:x86Interpreter` dargestellt:

```{code-block} mipsasm
:label: ch4:x86Interpreter
:caption: Interpreterroutine für den `addq` Befehl mit Register+Speicher in RISC-V Assembler.
s1: Zeigt auf den X86- Register Context Block
s2: Zeigt auf das x86- Speicher- abblild
s3: Speichert den X86 Programmcounter
def addq_Register_Speicher(rds, rdi, offset)
    // rds: Offset im Registercontext für das Register
    // rdi: Offset im Registercontextblock für das Register,
    // in dem die Speicheraddresse steht
    // offset: offset im Speicher
        ld s4, rdi(s1)      # Lädt  rdi aus dem Register Block
        addi s5, s4, offset # Addiere offset zu %rdi
        add s6, s5, s2      # Berechne Addresse für den Speicher
        ld s5, 0(s6)        # lade wert aus dem Speicher
        ld s4, rds(s1)      # Lade rds aus Register Block
        add s5, s4,s5       # Führe die Addition aus
        sd s5, 0(s6)        # Speichere das Ergebnis im Speicher
        addi s3, s3, 4      # Aktualisiere den Programmzähler
```

Vergleicht man diese Routine nun mit der Routine der naiven Übersetzung in Abbildung {ref}`ch4:fig:binary1` fällt auf, dass diese Interpreter-Routine fast genau so aussieht wie der erste Teil des übersetzten Codes. Nur an den Stellen, an denen die Parameter `rds, rdi` und `offset` verwendet werden, müssen diese durch die entsprechenden Werte des Aufrufs (`addq %rdx, 4(%rax)`). ersetzt werden. Wenn man nun diese Werte in der Interpreter-Routine einsetzt, kommt man genau auf den Übersetzten Code, welcher dann dem Übersetzer als Eingabe dient.

Beim Übersetzen von Codeblöcken werden diese in einem speziellen Speicherbereich abgelegt. Um den Speicherverbrauch für selten genutzten Code zu minimieren, wird dieser Bereich als *Code Cache* organisiert. Der Code Cache enthält die zuletzt verwendeten bereits übersetzten Codeblöcke, die somit wiederverwendet werden können. Details zur Verwaltung des Code Caches folgen im nächsten Kapitel.

Ein zentrales Element der Übersetzung ist die *Übersetzungstabelle*, die jedem Quellprogrammzähler (SPC) den entsprechenden Zielprogrammzähler (TPC) zuordnet. Diese Tabelle ermöglicht die schnelle Lokalisierung bereits übersetzter Codeblöcke im Code Cache. Sie wird typischerweise als *Hashtabelle* implementiert:
- Falls ein Codeblock bereits übersetzt wurde (*Treffer in der Übersetzungstabelle*), gibt die Tabelle die entsprechende Zielprogrammzähler-Adresse zurück.
- Falls der Codeblock noch nicht übersetzt wurde (*Fehlermeldung aus der Übersetzungstabelle*), wird die Übersetzung fortgesetzt.

Im folgenden wollen wir besprechen,  wie diese Blöcke, die übersetzt werden sollen, am besten aufgebaut sein sollen. In der Abbildung {ref}`fig:ch4:translation_proces` sieht man ja bereits, dass es verschiedene Blöcke im Quellprogramm gibt und zwischen diesen Blöcken gibt es Wechsel – d. h. die Blöcke bilden den Programmablauf ab.

> **Dynamische und statische Basisblöcke**

Die Übersetzung erfolgt in der Regel blockweise, wobei als natürliche Übersetzungseinheit der *dynamische Basisblock* dient. Im Gegensatz zu *statischen Basisblöcke*, die sich an Sprungzielen und Sprunganweisungen orientieren, wird ein dynamischer Basisblock durch den tatsächlichen Kontrollfluss eines Programms während der Ausführung bestimmt:
- Ein dynamischer Basisblock beginnt mit der *ersten Instruktion* nach einem Sprung oder einer Verzweigung.
- Er fährt fort, bis die *nächste Verzweigung* oder ein Sprung erreicht wird.

Dies klingt zunächst sehr ähnlich,  das Beispiel in den Abbildungen {ref}`ch4:code:staticB` und {ref}`ch4:code:dynamicB`
veranschaulicht den Unterschied.

```{code-block} mipsasm
:label: ch4:code:staticB
:caption: Aufteilung in statische Basisblöcke
        add t0, t1, t2
        ld  t3, 0(a0)       Block 1
        sd  t3, 8(a1)
------------------------------------
loop:   ld  t4, 16(a2)
        add t5, t4, t3      Block 2
        sd  t5, 24(a3)
        bne t5, zero, skip
------------------------------------
        ld  t6, 32(a4)      Block 3
        sub s1, t6, t3
------------------------------------
skip:   add s2, s1, t5      Block 4
        sd  s2, 40(a5)
        bne s2, zero, loop
------------------------------------
        add a0, a1, a2
        ld  a3, 48(a6)
        sd  a3, 56(a7)
        jr  t0
```

Dynamische Basisblöcke sind in der Regel größer als statische Basisblöcke. Dieselbe statische Instruktion kann in mehreren dynamischen Basisblöcken enthalten sein.  Dabei sollte klar sein, dass diese Darstellung nur der Veranschaulichung dient. Bei der tatsächlichen Übersetzung haben wir es nicht mit Assembler-Code zu tun in dem Label angegeben sind,  sondern mit einem Binärprogramm, also einer Sammlung von Bytes. Die in Abbildung {ref}`ch4:code:staticB` und {ref}`ch4:code:dynamicB` dargestellten Sprungziele (`loop, skip`) existieren in einem Binärcode nicht in dieser Form, sie werden im Binärcode in den Sprüngen (z.B. `bne t5, zero, skip` durch die entrechtenden Adressen der Befehle ersetzt. Daher kennen wir die möglichen Sprungziele zu Beginn der  Übersetzung nicht, was eine Verwendung von statischen Basisblöcken erschweren würde. Wenn wir im folgenden über Basisblöcke sprechen, meinen wir daher dynamische Basisblöcke.

```{code-block} mipsasm
:label: ch4:code:dynamicB
:caption: Aufteilung in dynamische Basisblöcke. Wie man sieht, kommt es hier zu Code-Duplizierung, z.B. ist die `ld` Instruktion an dem Sprungziel `loop` sowohl in Block 1 als auch in Block 3
        add t0, t1, t2
        ld  t3, 0(a0)       Block 1
        sd  t3, 8(a1)
loop:   ld  t4, 16(a2)
        add t5, t4, t3
        sd  t5, 24(a3)
        bne t5, zero, skip
------------------------------------
        ld  t6, 32(a4)      Block 2
        sub s1, t6, t3
skip:   add s2, s1, t5
        sd  s2, 40(a5)
        bne s2, zero, loop
------------------------------------
loop:   ld  t4, 16(a2)      Block 3
        add t5, t4, t3
        sd  t5, 24(a3)
        bne t5, zero, skip
------------------------------------
skip:   add s2, s1, t5      Block 4
        sd  s2, 40(a5)
        bne s2, zero, loop
--------------------------------
.......
```

Nach dem Laden des Quellprogramms beginnt der EM mit der Interpretation des Binärcodes. Während der Interpretation:
1. wird der Code dynamisch übersetzt und schrittweise in den Zielcode übersetzt,
2. wird der übersetzte Code im *Code Cache* gespeichert,
3. wird die *Übersetzungstabelle* aktualisiert, so dass der Quellprogrammzähler mit der entsprechenden Zielprogrammzähler-Adresse verknüpft ist.

Sobald eine Verzweigung oder ein Sprung auftritt, prüft der EM:
1. Falls der Zielcode bereits übersetzt wurde (*Treffer in der Übersetzungstabelle*), wird er direkt ausgeführt.
2. Falls der Zielcode noch nicht übersetzt wurde (*Fehlermeldung aus der Übersetzungstabelle*), beginnt die Übersetzung des neuen dynamischen Basisblocks.

Durch dieses inkrementelle Verfahren wird schrittweise mehr und mehr Code entdeckt und übersetzt, bis fast ausschließlich übersetzter Code ausgeführt wird, sofern der Code-Cache große genug ist. Eine Ausnahme bildet der *Emulation Manager*, der weiterhin den Kontrollfluss zwischen den übersetzten Blöcken steuert.

:::{figure} Bilder/UerbestzerFlowchart.drawio.pdf
:width: 80%
:label: fig:translation_summary

Ablaufdiagramm für die dynamische Übersetzung
:::

Ein potenzielles Problem bei statischen Basisblöcken entsteht, wenn ein Sprung in die Mitte eines bereits übersetzten Blocks führt. In diesem Fall müsste der Block an dieser Stelle geteilt werden. Eine Möglichkeit, dies zu handhaben, wäre eine zusätzliche Datenstruktur, die den Adressbereich aller übersetzten Codeblöcke verwaltet.

Dieses Problem tritt jedoch bei der Verwendung von *dynamischen Basisblöcken* eben nicht auf, da immer eine neue Übersetzung bei einem Fehlschlag in der Übersetzungstabelle beginnt – selbst wenn dadurch Codeabschnitte mehrfach übersetzt werden. Dies ist ein entscheidender Vorteil des dynamischen Basisblock-Ansatzes.

Die gesamte Übersetzungsstrategie wird in Abbildung {ref}`fig:translation_summary` als Ablaufdiagramm zusammengefasst.

### Optimierungen bei der Übersetzung
Mit der bisher beschriebenen einfachen Übersetzungsmethode muss nach der Ausführung jedes Übersetzungsblocks der EM erneut aufgerufen werden, um eine Zuordnung zwischen dem  Quellprogrammzähler und dem  Zielprogrammzähler vorzunehmen. Es gibt jedoch verschiedene Optimierungen, die diesen Overhead reduzieren, indem sie die Notwendigkeit eliminieren, nach jedem Übersetzungsblock durch den EM zu gehen.

> **Chaining: Verkettung von Übersetzungsblöcken**

Die Verkettung (Chaining) in binären Übersetzern ist das Gegenstück zum Threading in Interpretern. Anstatt am Ende jedes übersetzten Blocks zum EM zu springen, können die Blöcke direkt miteinander verknüpft werden.
In diesem Schema werden Blöcke einzeln übersetzt, aber anschließend zu Ketten verknüpft. Die Verknüpfung erfolgt, indem ein ursprünglich vorhandener Sprung am Ende eines übersetzten Blocks zum EM  durch einen direkten Sprung zum nachfolgend übersetzten Block ersetzt wird. Durch die Übersetzungstabelle kann diese Adresse abgefragt werden, wenn der Nachfolgeblock bereits übersetzt ist.

Falls der Nachfolgeblock noch nicht übersetzt wurde, wird an dieser Stelle der normale Code eingefügt, um zum EM zurückzuspringen. Später, wenn der Nachfolgeblock übersetzt wurde und der vorhergehende Block erneut ausgeführt worden ist und zur EM zurückkehrt, kann die EM die Zuordnungstabelle abfragen, den Eintrag in der Tabelle finden und den TPC des Nachfolgeblocks abrufen. Zu diesem Zeitpunkt kann der EM eine direkte Verbindung zum Nachfolgeblock herstellen.

Eine Verkettung funktioniert in Situationen, in denen der Quellprogrammzähler  des Ziels am Ende eines übersetzten Blocks  eingefügt werden kann.  Dies gilt insbesondere für Situationen, in denen das Ziel eines Sprungs oder Verzweigung nie verändert wird. Bei indirekten Sprünge über Register, insbesondere bei Prozedurrücksprüngen, kann sich das Ziel jedoch von einer Ausführung des Sprungs zur nächsten ändern. Da ein einzelner Quellprogrammzähler  nicht eindeutig einem Übersetzungsblock zugeordnet werden kann, der mit einem registerindirekten Sprung endet, ist die Verkettung in diesen Fällen nicht praktikabel. Die einfachste Lösung für indirekte Sprünge besteht darin, immer über diesen EM zu gehen und den EM die korrekte Zielprogrammzähler -Zuordnung über die Zuordnungstabelle nachschlagen zu lassen.

> **Software-Sprungvorhersage**

Wie bereits erwähnt, ist die Implementierung indirekter Sprünge über eine Zuordnungstabelle sehr zeitaufwendig. Es sind mehrere Befehle erforderlich, um den  Quellprogrammzähler-Wert in einen Index für die Tabelle zu hashen, einen passenden Eintrag zu finden und letztendlich den  Zielprogrammzähler zu laden und dorthin zu springen. In vielen Fällen ändert sich das Sprungziel jedoch nur selten oder gar nicht. In diesen Fällen kann eine Form der *Software-Sprungvorhersage* angewendet werden, um den Overhead indirekter Sprünge zu reduzieren.
Eine mögliche Implementierung ist in Abbildung {ref}`ch4:code:branchP` dargestellt.

```{code-block} c
:label: ch4:code:branchP
:caption: Mögliche Implementierung einer Software-Sprungvorhersage
if(Rx == addr_1) goto target_1;
else if (Rx == addr_2) goto target_2;
else if (Rx == addr_3) goto target_3;
else table_lookup(Rx);
```

In diesem Ansatz symbolisiert das Register `Rx` einen Wert, der das Ziel eines indirekten Sprungs speichert. Eine Reihe von Bedingungsanweisungen kodiert die häufigsten  Quellprogrammzähler-Adressen mit ihren zugehörigen  Zielprogrammzähler-Adressen direkt in den übersetzten Code. Der Wert im Register wird dann mit dem  Quellprogrammzähler verglichen; bei Übereinstimmung erfolgt ein direkter Sprung zum Ziel. Normalerweise sind die Vergleiche in einer Reihenfolge angeordnet, bei der die häufigsten  Quellprogrammzähler-Ziele zuerst überprüft werden. Sollte keine der Vorhersagen zutreffen, wird  eine reguläre Abfrage in der Zuordnungstabelle durchgeführt. Diese Technik kann mit einer Profilierung gekoppelt werden, um genaue Informationen über die Ziele indirekter Sprünge zu gewinnen (siehe übernächstes Kapitel).

Der EM führt eine Nebentabelle, die verfolgt, welche übersetzten Blöcke durch solche Software-Vorhersagen erreicht werden können. Falls ein übersetzter Nachfolgeblock aus dem Code-Cache entfernt wird, muss auch der Software-Vorhersage-Code im Vorgängerblock entfernt oder modifiziert werden, sodass stattdessen eine reguläre Abfrage in der Übersetzungstabelle durchgeführt wird.

## Emulieren der gleichen ISA

Obwohl es auf den ersten Blick ungewöhnlich erscheint, gibt es wichtige Anwendungsfälle für virtuelle Maschinen, bei denen *Quell- und Ziel-ISA identisch* sind und dennoch die in diesem Kapitel beschriebenen Emulationstechniken zum Einsatz kommen. Theoretisch spricht nichts dagegen, dass eine Befehlssatzarchitektur zur Emulation ihrer selbst verwendet wird. Beispielsweise können mithilfe von Interpretationstechniken Instruktionen aus einem Quellprogramm entdeckt, analysiert und emuliert werden – unabhängig davon, ob Quell- und Ziel-ISA gleich oder verschieden sind. Auch die *Binärübersetzung* wird in einem solchen Fall erheblich vereinfacht, da keine ISA-Übersetzung erforderlich ist.

Ein entscheidender Vorteil der Emulation innerhalb derselben ISA ist, dass der *Emulation Manager* jederzeit die volle Kontrolle über den emulierten Code behält. Während der Emulation werden sämtliche Instruktionen analysiert und verarbeitet, wodurch eine detaillierte Überwachung der Programmausführung möglich ist. Dies bildet die Grundlage für verschiedene wichtige Anwendungsbereiche:

- *Simulation*: Während der Simulation eines Programms können dynamische Laufzeitcharakteristika erfasst und ausgewertet werden.
- *Systemaufruf-Emulation*: In virtuellen Maschinen mit gleicher ISA, aber unterschiedlichen Betriebssystemen, können Systemaufrufe des Gastes erkannt und in äquivalente Aufrufe des Host-Betriebssystems übersetzt werden.
- *Verwaltung privilegierter Instruktionen*: Wie im Kapitel über Systembasierte virtuelle Maschinen erläutert, benötigen einige privilegierte Befehle  in bestimmten System-VMs eine spezielle Behandlung. Dies kann durch Emulation realisiert werden.
- *Program Shepherding*: In sicherheitskritischen Umgebungen kann der Emulation Manager gezielt Kontrollflussziele überwachen, um sicherzustellen, dass keine unerwarteten Befehle ausgeführt werden.
- *Dynamische binäre Optimierung innerhalb derselben ISA*: Hierbei wird während der Laufzeit auf Basis von Profildaten der Binärcode optimiert, ohne dass eine ISA-Übersetzung stattfindet. Diese Technik kann sowohl zur direkten Leistungssteigerung als auch zur Minimierung der Performance-Kosten anderer Emulationsanwendungen genutzt werden. Wir werden im  Kapitel über Optimierung darauf noch genauer eingehen.

Die Implementierung einer *Interpretation innerhalb derselben ISA* erfordert keine speziellen Anpassungen; die Techniken entsprechen denen aus den vorherigen Abschnitten. Bei einer binären Übersetzung ohne Optimierung ist der einfachste Ansatz, den Code *direkt zu kopieren* – mit Ausnahme von Systemaufrufen oder speziellen Instruktionen, die eine besondere Behandlung benötigen.

## Probleme bei der Emulation aufgrund des Befehlssatzes
Bislang haben wir mehrere, allerdings kleine Beispiele zur Emulation von Befehlssätzen gezeigt. Bei der vollständigen Übersetzung und Interpretation eines Befehlssatzes sind jedoch viele weitere Details zu beachten. Einige dieser Aspekte werden wir in den folgenden Abschnitten besprechen.
- **Registerarchitekturen:**
  Nahezu jede ISA verwendet Register in irgendeiner Form. Register befinden sich an der Spitze der Speicherhierarchie und sind für die Performance entscheidend. Daher ist die Art und Weise, wie Register in der Emulation behandelt werden, ein zentraler Aspekt. Die allgemeinen Register der Ziel-ISA erfüllen dabei mehrere Funktionen:

> **Registernutzung bei der Emulation**

1. Speicherung der allgemeinen Register der Quell-ISA
2. Speicherung spezieller Register der Quell-ISA
3. Zeiger auf den Registerkontextblock und das Speicherabbild der Quell-ISA
4. Nutzung als temporäre Register für Zwischenergebnisse der Emulation
   Wenn die Ziel-ISA über signifikant mehr Register als die Quell-ISA verfügt, können all diese Funktionen problemlos abgedeckt werden. Beispielsweise können beim Emulieren einer IA-32-Architektur auf einer RISC-Architektur mit 32 Registern, wie dem PowerPC oder RISC-V, sämtliche allgemeinen Register der IA-32 sowie einige Spezialregister (z. B. der Program Counter), direkt auf Zielregister abgebildet werden. Zudem bleiben genügend Register frei, um auf den Registerkontextblock und das Speicherabbild zu verweisen sowie temporäre Berechnungen durchzuführen.
   In anderen Fällen kann es vorkommen, dass nicht genügend Register in der Ziel-ISA vorhanden sind, um alle oben genannten Funktionen zu erfüllen. So verfügt der x86-64 Befehlssatz über acht zusätzliche allgemein verwendbare Register, was eine Abbildung auf RISC-V schon schwieriger macht. Es wird besonders dann problematisch, wenn die Quell- und Ziel-ISA eine ähnliche Anzahl an allgemeinen Registern besitzen. In solchen Situationen muss die Nutzung der Zielregister besonders sorgfältig verwaltet werden:
- Zwei Register werden benötigt, um auf den Registerkontextblock und das Speicherabbild zu zeigen, da diese während der Emulation häufig verwendet werden.
- Ein weiteres Zielregister sollte dem Program Counter zugewiesen werden. Falls Interpretation verwendet wird, sollte das Zielregister als Speicher für den aktuellen Programmzähler der Quell-ISA  dienen.  Falls binäre Übersetzung oder Prädekodierung genutzt wird, kann ein weiteres Register den Zielprogrammzähler speichern.
- Falls die Quell-ISA einen Stack-Zeiger, Status-Register oder andere häufig genutzte Spezialregister besitzt, sollten auch dafür Zielregister reserviert werden.
  Nach der Zuweisung von Zielregistern für die wichtigsten oder leistungskritischen Ressourcen der Quell-ISA muss der Emulationsmanager die verbleibenden allgemeinen Zielregister verwalten:
- Falls *Interpretation* genutzt wird, können die verbleibenden Register als temporäre Register für den Interpreter verwendet werden.
- Falls *Übersetzung* genutzt wird, können Quellregister blockweise auf Zielregister abgebildet werden. Alle benötigten Register werden beim Eintritt in einen Übersetzungsblock aus dem Kontextblock in Zielregister geladen. Alle veränderten Register werden beim Verlassen des Blocks zurück in den Kontextblock geschrieben. Falls der Übersetzungsblock sehr groß ist, kann es notwendig sein, einige Quellregister in den Kontextblock auszulagern (*Register Spilling*).
- **Statusregister**
  Ein Statusregister, Flag-Register oder Condition Code Register (CCR) ist eine Sammlung von Status-Flag-Bits eines Prozessors. Beispiele für solche Register sind das `FLAGS`-Register in der x86-64 Architektur oder  das Application Program Status Register (APSR) in der ARM Cortex-A-Architektur.  Bei RISC-V werden durch die Zicsr-Erweiterung  bis zu 4096  Kontroll- und Statusregister (CSRs) zur Verfügung gestellt.
  Das Statusregister ist ein Hardware-Register, das Informationen über den Zustand des Prozessors enthält. Einzelne Bits werden durch Maschinenbefehle entweder implizit oder explizit gelesen und/oder beschrieben. Das Statusregister ermöglicht es einer Instruktion, bedingt auf das Ergebnis einer vorherigen Instruktion zu reagieren.
  Typischerweise werden Flags im Statusregister als Ergebnis arithmetischer und bitweiser Manipulationsinstruktionen verändert. Beispielsweise kann ein Z-Flag gesetzt werden, wenn das Ergebnis einer Operation Null ist, und gelöscht werden, wenn es ungleich Null ist. Andere Instruktionen können ebenfalls Flags verändern. Ein Beispiel dafür sind Zeichenkettenoperationen, die Flags setzen können, um anzuzeigen, ob eine Operation aufgrund eines Treffers/Nichttreffers oder aufgrund des Endes der Zeichenkette beendet wurde. Nachfolgende bedingte Instruktionen lesen diese Flags, um eine bestimmte Aktion auszuführen, beispielsweise einen Sprung.
  Einige CPU-Architekturen, wie MIPS und Alpha oder der Basis RISC-V Befehlssatz, verwenden kein dediziertes Flag-Register. Andere setzen und/oder lesen Flags nicht implizit. Solche Architekturen übertragen entweder keine Statusinformationen zwischen Instruktionen oder speichern sie explizit in einem allgemeinen Register.

> **Emulation von Statusregistern**

Die Emulationskomplexität hängt stark davon ab, ob eine oder beide ISAs (Quell-ISA, Ziel-ISA ) Statusregister verwenden. Am einfachsten ist die Emulation, wenn weder die Quell- noch die Ziel-ISA Statusregister nutzt. Falls die Quell-ISA keine Statusregister besitzt, aber die Ziel-ISA welche verwendet, sind lediglich zusätzliche Zielinstruktionen erforderlich, um die notwendigen Bedingungswerte zu generieren.
Falls die Ziel-ISA keine Statusregister besitzt, müssen die Quell-Statusregister  emuliert werden, was aufwendig sein kann.
Während der binären Übersetzung kann ein Übersetzer analysieren, ob implizit gesetzte Bedingungsbits tatsächlich verwendet werden.
Eine weitere Technik ist die *Lazy Evaluation*, bei der die Berechnung von Statusregisterbits aufgeschoben wird. Statt die Werte direkt zu setzen, speichert das System die Operanden und den Opcode der letzten Instruktion,  welche die Register modifiziert hätte. Falls später eine bedingte Anweisung einen Status benötigt, wird er erst dann aus den gespeicherten Werten berechnet.
Probleme entstehen, wenn während der Emulation ein Ausnahmefehler auftritt, da dann der Zustand der Quell-ISA präzise wiederhergestellt werden muss. Ein Speicherzugriffsfehler während eines `add`-Befehls bedeutet beispielsweise, dass der exakte Zustand der Statusbits zu diesem Zeitpunkt verfügbar sein muss. Methoden zur exakten Rekonstruktion dieser Zustände werden im Kapitel über Optimierung  behandelt, wo die Emulation von Interrupts und Traps im optimierten Code diskutiert werden wird..
Auch wenn beide ISAs über Statusregister verfügen, muss das nicht bedeuten, dass diese auch kompatibel sind. Auch in diesem Fall muss das Verhalten der Register gegebenenfalls aufwendig emuliert werden
- **Datenformate und Arithmetik**
  Die Emulation der meisten Instruktionen zur Datenmanipulation (z. B. Addition, logische Operationen, Schiebeoperationen) ist relativ unkompliziert. Dieses Problem wird dadurch vereinfacht, dass sich Datenformate und Arithmetik im Laufe der Jahre mehr oder weniger standardisiert haben.

> **Herausforderungen bei Fließkomma-Zahlen**
Für Ganzzahlen hat sich die Zweierkomplementdarstellung universell durchgesetzt, und für Fließkommazahlen wird häufig der IEEE-Standard verwendet. Falls sowohl die Quell- als auch die Ziel-ISA die Zweierkomplement-Arithmetik implementieren, ist die Emulation von arithmetischen Operationen einfach, insbesondere wenn beide ISAs identische Datenbreiten unterstützen. Die meisten ISAs bieten eine grundlegende Menge an Schiebe- und logischen Befehlen, mit denen verschiedene Varianten dieser Befehle aus einer anderen ISA nachgebildet werden können.
Obwohl das IEEE-Fließkommaformat weit verbreitet ist, gibt es Unterschiede in der Art und Weise, wie Fließkomma-Arithmetik implementiert wird.
Ein  Beispiel ist die Implementierung des "Fused Multiply-Add" (FMA) Befehls. Dieser Befehl führt eine Multiplikation und eine Addition in einem Schritt durch und kann zu genaueren Ergebnissen führen, da er die Rundungsfehler minimiert, die bei separaten Multiplikations- und Additionsoperationen auftreten können. Einige Prozessoren unterstützen diesen Befehl in Hardware, während andere ihn durch separate Operationen emulieren, was zu Unterschieden in der Genauigkeit und Leistung führen kann.
Ein weiteres Problem entsteht, wenn die Quell-ISA eine Funktionalität erfordert, die in der Ziel-ISA nicht verfügbar ist. Manche ISAs bieten beispielsweise Befehle zur ganzzahligen Division, während andere stattdessen primitive Shift-Subtraktionsbefehle oder Fließkomma-Divisionsbefehle bereitstellen.Der RISC-V Basisbefehlssatz unterstützt gar keine Fließkomma-Operationen, hier sind Erweiterungen  oder eine (teure) Emulation der Instruktionen notwendig.
- **Speicheradressauflösung**
  Verschiedene ISAs können unterschiedliche Speicherzugriffsmodi unterstützen. Beispielsweise erlaubt eine ISA den Zugriff auf Bytes, Halbwörter (16 Bit) und ganze Wörter, während eine andere ISA nur Byte- und Wortzugriffe unterstützt. In diesen Fällen kann die weniger leistungsfähige ISA mehrere Befehle verwenden, um eine einzelne Speicherzugriffsoperation der leistungsfähigeren ISA zu emulieren.
  Obwohl die meisten modernen ISAs Speicher auf Bytebene adressieren können, gibt es einige Ausnahmen. Falls eine Ziel-ISA keine Byteadressierung bietet, erfordert die Emulation einer Byte-auf-Wort-ISA zusätzliche Operationen wie Bitverschiebungen und Maskierungen.
- **Speicher-Datenausrichtung **
  Einige ISAs erfordern ein natürliches Speicherausrichtung, d. h. Wortzugriffe müssen auf Adressen mit den niederwertigen Bits $00$ ausgerichtet sein, während Halbwortzugriffe auf Adressen mit dem niederwertigen Bit $0$ ausgerichtet sein müssen. Falls eine ISA unausrichtete -Zugriffe nicht unterstützt, kann dies entweder durch Aufteilung der Zugriffe in mehrere Bytezugriffe oder durch spezielle Befehle gelöst werden.
- **Byte-Reihenfolge**
  Einige ISAs speichern Bytes innerhalb eines Wortes in der Big-Endian-Byte-Reihenfolge (das höchstwertige Byte hat die kleinste Adresse), während andere die Little-Endian-Byte-Reihenfolge nutzen. Falls eine Big-Endian-ISA auf einer Little-Endian-ISA emuliert wird oder umgekehrt, muss die Emulation Adressen und Daten entsprechend modifizieren.
  Ein praktisches Beispiel ist die Speicherung eines 32-Bit-Wertes wie `0x12345678` ab der Adresse `0x1000`. In Big-Endian-Reihenfolge steht das höchstwertige Byte (`0x12`) an der niedrigsten Adresse, in Little-Endian-Reihenfolge steht dort das niedrigstwertige Byte (`0x78`):
| **Adresse** | `0x1000` | `0x1001` | `0x1002` | `0x1003` |
| --- | --- | --- | --- | --- |
| **Big-Endian** | `0x12` | `0x34` | `0x56` | `0x78` |
| **Little-Endian** | `0x78` | `0x56` | `0x34` | `0x12` |
Wird ein solcher Wert von einer Big-Endian- auf eine Little-Endian-Architektur (oder umgekehrt) emuliert, muss die Emulation beim Lesen und Schreiben von Mehrbyte-Werten die Byte-Reihenfolge entsprechend umkehren. Dieser Effekt betrifft dabei nur Mehrbyte-Werte, die als ein einzelner Wert interpretiert werden, wie etwa Ganzzahlen oder Adressen. Eine Folge einzelner Bytes, wie zum Beispiel eine Zeichenkette, ist von der Byte-Reihenfolge hingegen nicht betroffen, da jedes Byte unabhängig von seiner Position gespeichert wird und nicht als Teil eines größeren Wortes interpretiert wird.
Einige ISAs unterstützen beide Byte-Reihenfolgen über ein Modusbit, was die Emulation erheblich erleichtern kann. Byte-Reihenfolgen müssen auch bei Betriebssystemaufrufen beachtet werden, insbesondere wenn Gastdaten vom Host-Betriebssystem verarbeitet werden.
- **Speicheradressierung**
  Die Speicheradressierung ist ein zentraler Bestandteil einer ISA und kann erhebliche Herausforderungen bei der Emulation vollständiger Anwendungen darstellen. Die Größe des Adressraums, die Seitengrößen oder die Privilegienstufen können sich zwischen Quell- und Ziel-ISA unterscheiden. Diese Herausforderungen sind oft zu komplex, um allein durch Instruktions-Emulation gelöst zu werden, sodass die gesamte virtuelle Maschinenarchitektur berücksichtigt werden muss.

## Ein Beispiel: QEMU
Zum Abschluss dieses Kapitels wollen wir uns noch einmal ein Beispiel aus der Praxis ansehen, welches viel in Forschung und Entwicklung verwendet wird.

QEMU (Quick Emulator) ist ein freier OpenSource Emulator, welcher dynamische Übersetzung verwendet. Qemu hat sehr viele Funktionalitäten. Wir wollen in diesem Abschnitt im Schwerpunkt die Prozessor-Emulation betrachten.

QEMU unterstützt dabei sehr viele verschiedene CPU-Architekturen (sowohl als Gast als auch als Host).  Für die Emulation unterstützt er z. B. x86, ARM, PowerPC und RISC-V. Normalerweise sind dynamische Übersetzer sehr komplex und stark von der CPU abhängig, da man für jede Zielarchitektur eine eigene Übersetzung entwickeln muss.  QEMU verwendet jedoch einige Tricks, die es relativ leicht portierbar und einfach machen, während es dennoch eine gute Leistung erzielt.

Das dynamische Übersetzungs-Backend von QEMU heißt TCG (Tiny Code Generator). Der Tiny Code Generator wandelt die Instruktionen der zu emulierenden Zielarchitektur in eine *zwischengeschaltete, architekturunabhängige Repräsentation* um, die anschließend in die Maschinenbefehle der Host-CPU übersetzt wird. Auch dieser Teil der Übersetzung wird durch den TCG erledigt.  Das bedeutet, dass man nicht für jede mögliche Host-Target Kombination einen Übersetzer implementieren muss, sondern immer über diesen Zwischencode gehen kann.
TCG wurde ursprünglich als generisches Backend für einen C-Compiler entwickelt und später für die Nutzung in QEMU vereinfacht.{cite}`qemu_tcg_translator_2025`

### Einige  Details zum TCG

> **Basisblöcke**

Ein *TCG-Basisblock* ist ein Codeabschnitt mit einem einzigen Einstiegspunkt, jedoch mehreren möglichen Ausstiegspunkten. Er besteht aus einer Liste von Anweisungen, die entweder mit einem Label oder einer Sprunganweisung enden. Im Gegensatz zu klassischen Basisblöcken sind also mehre Ausstiege möglich.

Ein *erweiterter TCG-Basisblock* (extended basic block) ist ebenfalls ein Codeabschnitt mit einem einzigen Einstiegspunkt und mehreren möglichen Ausstiegen. Er endet entweder mit einem Label oder einem bedingungslosen Sprung. Ein erweiterter Basisblock besteht also aus einer Sequenz von normalen Basisblöcken, die über sogenannte *Fall-Through-Pfade* durch eine oder mehrere bedingte Sprünge miteinander verbunden sind. Dies passt zu der Definition von Superblöcken, auf die wir im  Kapitel über optimeierung eingehen werden.

> **Operationen**

TCG-Anweisungen (auch *Ops* genannt) arbeiten mit *TCG-Variablen*, die stark typisiert sind. Jede Anweisung besitzt eine festgelegte Anzahl von Operanden, die entweder *Ausgabevariablen*, *Eingabevariablen* oder *Konstanten* sein können.

Vektoroperationen [^11] haben zusätzlich ein Feld, das die *Elementgröße innerhalb des Vektors* angibt. Diese werden verwendet, um Vektoroperationen, z.B. AVX512 oder SVE zu unterstützen.  Eine besondere Ausnahme bildet die `Call`-Anweisung, da sie eine variable Anzahl von Ein- und Ausgabeoperanden besitzt. Diese wird verwendet, um eine Funktion aufzurufen.

In der textuellen Darstellung stehen die *Ausgabeoperanden* in der Regel an erster Stelle, gefolgt von den *Eingabeoperanden* und anschließend den *Konstanten*. Der Typ der Ausgabe wird im Namen der Anweisung angegeben, während Konstanten mit einem `$`-Symbol gekennzeichnet sind.

```{code-block} c
:label: fig:enter-label
:caption: Ein Beispiel für die TCG-Zwischensprache
/* Beispiel für eine Addition in TCG */
add_i32 t0, t1, t2    /* (t0 <- t1 + t2) */
```

Hierbei wird `t1` und `t2` addiert und das Ergebnis in `t0` gespeichert. Diese Zwischencode wird dann in einem letzten Schritt in den Ziel-Maschinencode umgesetzt.

TCG hat noch weitere Optimierungen, die eine schnelle Übersetzung unterstützen.

### Optimierung des CPU-Zustands
Ziel-CPUs besitzen zahlreiche interne Zustände, die beeinflussen, wie sie Instruktionen ausführen. Einige Beispiele haben wir oben schon mit den sogenannten Stautsregistern besprochen. Andere Dinge, die für QEMU wichtig sind, sind zum Beispiel der aktuelle Stack-Pointer. Um eine hohe Geschwindigkeit zu gewährleisten, betrachtet der Übersetzungsprozess bestimmte Teile des virtuellen CPU-Zustands als unveränderlich. Diese Informationen werden im sogenannten *Translation Block* (TB) gespeichert.

Falls sich der Zustand während der Ausführung ändert (z. B. durch einen Wechsel des Privilegienlevels), wird ein neuer TB generiert. Der vorherige TB bleibt solange ungenutzt, bis der CPU-Zustand wieder mit dem zuvor gespeicherten übereinstimmt. Dies macht einen schnellen Wechsel zwischen den den Zuständen möglich. Wichtige Werte werden dabei von QEMU direkt auf die Register des Hosts abgebildet.

Ein Beispiel für  x86-Architekturen wo dies ebenfalls zu einer Optimierung führt: Falls die SS, DS und ES-Segmente [^12] eine Basisadresse von Null haben, wird in der Übersetzung keine zusätzliche Addition für die Segmentbasis generiert.

### Direkte Verkettung von Code-Blöcken (Direct Block Chaining)
Nach der Ausführung eines übersetzten Basisblocks bestimmt QEMU anhand des  Quellprogrammzähler sowie weiterer CPU-Zustandsinformationen (z. B. dem Basiswert des CS-Segments) den nächsten auszuführenden  Basisblock, wie es oben bei der Beschreibung der Binärübersetzung diskutiert wurde.

In einer weniger optimierten Version läuft dieser Prozess folgendermaßen ab:
- Verlassen des aktuellen übersetzten Blocks durch den Block-Epilog.
- Rückkehr zur Hauptschleife von QEMU.
- Suche nach dem nächsten Basisblock und ggf. dessen Übersetzung. (Wie oben beschrieben)
- Start der Ausführung des neuen Basisblocks

Dieser Ablauf verursacht jedoch eine unnötige Verzögerung, wie wir oben bereits diskutiert haben, da stets ein Sprung zur Hauptschleife notwendig ist. Daher unterstützt QEMU Chaining, welches wie folgt funktioniert:

Am Ende eines Basisblocks werden folgende Funktionen ergänzt: Die Funktion `tcg_gen_lookup_and_goto_ptr()` ruft die Funktion `helper_lookup_tb_ptr` auf, um nach einem bereits existierenden übersetzen Basisblock mit dem passenden CPU-Zustand zu suchen.
Falls ein passender passender Basisblock  gefunden wird, gibt die Funktion seine Code-Adresse zurück.
Falls nicht, wird die Adresse des eigentlichen Epilogs zurückgegeben. Anschließend springt der
der Befehl `tcg_goto_ptr` zur ermittelten Adresse.

Dies lässt sich jedoch nur mit folgenden Einschränkungen realisieren:
Der CPU-Zustand muss konstant bleiben (z. B. ein direkter Sprung, kein indirekter Sprung) und der direkte Sprung darf nicht über eine Speicherseiten-Grenze hinausgehen, da sich Speicherzuordnungen ändern können.

### Interpretation in QEMU
Auch wenn QEMU vor allem mit Binärübersetzung arbeitet, gibt es auch einen Interpreter. Dieser kann dann eingesetzt werden, wenn es für eine Host-Architektur noch keinen Übersetzer von TCG in diese Zielarchitektur gibt. In diese Fall kann der *tiny code interpreter* (TCI) verwendet werden, um diesem Code zu interpretieren. Allerdings muss es in diesem Fall möglich sein, den C-Code, in dem  TCG und TCI geschrieben sind, auf die Zielarchitektur zu kompilieren. Man kann in diesem Fall also von einer Prädekodierung in die TCG Zwischensprache Sprechen.

Nach diesem Kapitel sollten sie Grundlegend verstehen, wie eine Emulation abläuft. Eine Emulation alleine genügt aber noch nicht, um ein Gast-Programm vollständig auf einem anderen Host laufen zu lassen. Hier sind weitere Bestandteile notwendig, die wir im nächsten Kapitel diskutieren werden.

[^1]: ADDI steht für "Add Immediate" und ist eine Instruktion vom I-Typ (Immediate-Typ). Es wird der Wert `0x008` zum Register `a0` (welches dem RISC-V ISA Register `x10` entspricht) addiert, und das Ergebnis wird in `a0` gespeichert.
[^2]: BNE steht für "Branch if Not Equal" und ist eine Instruktion vom B-Typ (Branch-Typ, dt. Verzweigungs-Typ). Sie prüft, ob die Register `a0` (x10) und `a2` (x12) ungleich sind. Wenn dies der Fall ist, springt sie zur angegebenen Zieladresse, die durch den unmittelbaren Wert `0xffe` relativ zur aktuellen Programmzähler-Position bestimmt wird.
[^3]: Die Immediate Adressen werden  im 2-er Komplement angegeben, `0xffe` entspricht $-2$. Wenn der Sprung genommen wird, geht der Programmzähler zurück auf den Befehl an der Adresse `0x400434`
[^4]: Die RISC-V Architektur hat 32 Register. Für die ABI werden die Register x10-x17 als Argumente verwendet und in der ABI mit a0-a7 bezeichnet
[^5]: SLTI- steht für Set Less Than Immediate.
Dieser Befehl vergleicht den Wert eines Registers mit einem unmittelbaren (immediate) Wert und setzt das Zielregister auf 1, wenn der Registerwert kleiner ist als der immediate Wert. Andernfalls wird das Zielregister auf 0 gesetzt.
[^6]: Register-Instruktionen haben i.d.R. als Parameter drei Register, zwei Quellregister und ein Zielregister.
[^7]: nicht alle Opcodes sind im Basis-RISC-V Satz vergeben
[^8]: Tatsächlich verbergen sich hinter dem Opcode `0x13` im Basisbefehlssatz von RISC-V alle Immediate-Instruktionen.
[^9]: Unter einem Register indirekten Sprung versteht man einen Sprung, dessen Ziel in einem Register steht. Bei Funktionsaufrufen wird die Rücksprungadresse i.d.R. in einem speziellen Register gespeichert
[^10]: Auch wenn ARM -- eine andere RISC-Architektur-- in Mobilgeräten und zunehmend auch in PCs zu finden ist
[^11]: Mit Vektoroperationen sind sogenannte SIMD-Instruktionen bei neuen Prozessoren gemeint, bei denen eine Instruktion auf viele Daten angewendet wird,
[^12]: In X86 werden/wurden diese Register bei Speichersegementierung verwendet, um die tatsächliche Speicheradresse zu berechnen. SS steht dabei für Stack Segment, DS für Data Segment und ES für Extra Segment, das vom Programm gesetzt werden kann. Da heute Segmentierung nicht mehr oft verwendet wird, sind diese Register oft auf Null gesetzt.
