# Container
Nachdem wir uns im letzten Kapitel mit systembasierten virtuellen Maschinen befasst haben, geht es in diesem Kapitel um Container. Container haben in den letzten Jahren zunehmend an Bedeutung gewonnen, gerade im Bereich Cloud-Computing ersetzen sie an vielen Stellen mehr und mehr klassische Virtualisierungstechniken. Der Grund dafür ist, dass Container deutlich leichtgewichtiger sind und weniger Overhead haben, was sie skalierbarer und performanter macht. Wie bei klassischen systembasierten virtuellen Maschinen gibt es viele Einsatzgebiete und Gründe, Container zu verwenden.

> **Warum Container?**

- *Entwicklungs- und Testumgebungen:*
  Container ermöglichen es Entwicklerinnen und Entwicklern, konsistente Entwicklungsumgebungen zu erstellen, die unabhängig vom System sind (zumindest bezogen auf Bibliotheks- und Softwareversionen). Dies reduziert die *"funktioniert-nur-auf-meinem-Rechner"*-Problematik und beschleunigt den Entwicklungszyklus.
- *Microservices-Architekturen:*
  Container sind ideal für die Bereitstellung von Microservices, da sie leichtgewichtig sind, sowie schnell gestartet und gestoppt werden können. Jeder Microservice kann in einem eigenen Container laufen, was die Isolation und Skalierbarkeit verbessert.
- *Continuous Integration und Continuous Deployment (CI/CD):*
  Container bieten eine konsistente Umgebung für das Bauen, Testen, Verteilen und Ausführen von Anwendungen. Sie können einfach in CI/CD-Pipelines integriert werden, um den gesamten Prozess zu automatisieren und die Qualitätssicherung zu verbessern.
- *Cloud-native Anwendungen:*
  Viele moderne Cloud-Plattformen wie Kubernetes basieren auf Containern. Container ermöglichen es, Anwendungen effizient in der Cloud zu betreiben, Ressourcen besser zu nutzen und die Portabilität zwischen verschiedenen Cloud-Umgebungen zu gewährleisten.
- *Ressourcenschonung und Effizienzsteigerung:*
  Container verfügen über deutlich weniger Abstraktion als klassische virtuelle Maschinen. Dadurch werden weniger Ressourcen für die Virtualisierung, z.B. die Emulation, verwendet.

[4]
- *Plattformunabhängigkeit:*
  Container enthalten, zumindest auf der Softwareebene alle Abhängigkeiten, die eine Anwendung benötigt, um zu laufen. Dies macht sie plattformunabhängiger als einfache Prozesse und stellt sicher, dass Anwendungen konsistent auf verschiedenen Umgebungen laufen. Allerdings gibt es hier, wenn es um Hardware-Schnittstellen geht, auch Einschränkungen, auf die wir im Weiteren eingehen werden.
- *Isolierung und Sicherheit:*
  Container bieten eine starke Isolation zwischen Anwendungen, was die Sicherheit erhöht. Falls ein Container kompromittiert wird, bleiben andere Container und das Host-System geschützt. Allerdings ist bei klassischen Containern dieser Schutz geringer als bei vollwertigen systembasierten virtuellen Maschinen. Darauf werden wir in einem späteren Abschnitt noch genauer eingehen.
- *Edge Computing und IoT:*
  Container sind leichtgewichtig und können auf ressourcenbeschränkten Geräten wie Edge-Computing-Geräten und IoT (Internet of Things)-Geräten effizient betrieben werden. Dies ermöglicht die Verarbeitung und Analyse von Daten näher an der Quelle.

> **Übersicht über dieses Kapitel**

In diesem Kapitel  werden wir zunächst Container-Virtualisierung einordnen. Danach werden wir auf die wichtigsten Linux-Werkzeuge für Container Virtualisierung eingehen, Namespaces und CGroups. Anschließend werden wir uns den Linux-Capabilities, der Rechteverwaltung des Linux Kernels, widmen, welche auch wichtig für Container ist. Abschließend werden wir ein Beispiel für einen Container mit `runc` vorstellen und einen Blick auf *sichere/secure* Container werfen.

## Was ist Container-Virtualisierung?

:::{figure} Bilder/system_mit_mehreren_containern.drawio.pdf
:width: 50%
:label: fig:ch3:container2

Ein System mit mehreren Containern
:::

:::{figure} Bilder/zugriff_von_containern_auf_system.drawio.pdf
:width: 50%
:label: fig:ch3:container3

Zugriff von Containern auf das System
:::

Wie im ersten Kapitel beschrieben, bieten Container keine Hardware-Virtualisierung. Das bedeutet, dass Container (ohne eine zusätzliche Virtualisierungsschicht) nur auf der Hardware laufen können, für die sie entwickelt wurden. Dasselbe gilt auch für das Betriebssystem. Da Container das Betriebssystem des Hosts nutzen, müssen sie mit diesem kompatibel sein. Der Begriff *Betriebssystemvirtualisierung*, der oft im Zusammenhang mit Containern verwendet wird, kann in diesem Zusammenhang etwas irreführend sein. Er bedeutet nicht, dass das Betriebssystem selbst virtualisiert wird, sondern dass die Virtualisierung *auf Ebene des Betriebssystems* stattfindet. Wenn Sie daher klassische Linux-Container auf einem Windows-System verwenden, funktioniert dies nur, weil es hier noch eine weitere Virtualisierungsschicht, nämlich in der Regel WSL2, gibt.

Mehrere Container können gleichzeitig oberhalb des Betriebssystemkernels  laufen, wie in Abbildung {ref}`fig:ch3:container2` dargestellt. Häufig wird eine spezielle *Container-Software* benötigt, um das Starten und Stoppen der Container zu steuern.

Ein laufender Container führt alle Nutzerprozesse direkt auf der Hardware aus. Betriebssystemaufrufe werden direkt an den Host-Kernel weitergeleitet, wie in Abbildung {ref}`fig:ch3:container3` dargestellt. Ein Container greift also direkt auf das Betriebssystem des Hosts zu. Es ist  kein Hypervisor als Schnittstelle zwischen dem Container und dem Host erforderlich. Einige Funktionen können jedoch zunächst von der Container-Software übernommen werden. Insgesamt laufen Container auf der gleichen Ebene wie normale Host-Prozesse und sind daher in der Regel sehr performant.

> **Unterschiede zwischen Containern und Prozessen**

Was unterscheidet einen Container nun von einem einfachen Prozess, der auf demselben Rechner läuft? Diese Frage werden wir in den folgenden Abschnitten genauer beleuchten.

> **Isolation**

Ein entscheidender Punkt ist die stärkere *Isolation* der Prozesse voneinander. Linux-Container nutzen Techniken des Linux-Kernels, um Zugriffspfade für unterschiedliche Ressourcen zu isolieren. Dadurch entstehen logische Grenzen innerhalb des  Betriebssystems. So haben Container beispielsweise ihr eigenes Root-Dateisystem, einen eigenen Prozessbaum und ein eigenes Netzwerk-System. Auf diese Punkte werden wir später noch genauer eingehen. Die Ressourcen von Containern, die oft auch mehrere Prozesse umfassen, können gemeinsam verwaltet und damit auch beschränkt werden. Im Folgenden werden wir die verschiedenen Techniken und Werkzeuge von Linux erläutern, die dies ermöglichen.

> **Sandboxing**

In einem Linux-System können auf einem einzigen Kernel viele Nutzeranwendungen und Container parallel ausgeführt werden. Um eine effektive Isolierung zwischen diesen Anwendungen zu gewährleisten, sind Mechanismen erforderlich, die *Linux Application Sandboxing* realisieren. Dieses Sandboxing sorgt dafür, dass bestimmte Ressourcen auf die jeweilige Anwendung beschränkt sind und Prozesse in einer Sandbox von denen in anderen Sandboxen isoliert bleiben.
## Linux Werkzeuge für Container
In diesem Abschnitt wollen wir die wichtigsten Werkzeuge vorstellen, welche zur Isolierung und Rechteverwaltung von Containern verwendet werden.

### Change Root
Der Wechseln des Root-Dateisystems ist ein wichtiges Werkzeug, welches viele Container verwenden. Um dies zu verstehen, ist es notwendig, ein grundlegendes Verständnis des Linux-Dateisystems zu haben.

**Das Linux-Dateisystem** ist hierarchisch organisiert und bildet eine Baumstruktur, die mit dem sogenannten Root-Verzeichnis `/` beginnt.[^1] Alle anderen Dateien und Verzeichnisse befinden sich in dieser Baumstruktur, die vom Root-Verzeichnis ausgeht. Das Konzept des Dateisystems ist zentral für den Betrieb von Linux und die Verwaltung von Dateien und Berechtigungen.
Im Linux-Dateisystem werden daher nicht  nur Dateien dargestellt [^2], sondern auch einige andere wichtige Funktionen. Wir wollen kurz auf die wichtigsten Verzeichnisse eingehen.

- `/bin`: Enthält wesentliche Binärdateien und Programme, die für den Betrieb von Linux notwendig sind (z.B. `bash`, `ls`, `cp`). Diese Programme müssen auch dann verfügbar sein, wenn das System im Wartungsmodus läuft.
- `/sbin`: Beinhaltet Werkzeuge für die Systemadministration, die hauptsächlich vom Root-Benutzer genutzt werden (z.B. `reboot`, `ifconfig`).
- `/etc`: Speichert Konfigurationsdateien des Systems und verschiedener Programme. Es enthält keine ausführbaren Dateien, sondern Einstellungen und Konfigurationsdateien für Dienste und das gesamte System.
- `/home`: Hier befinden sich die Home-Verzeichnisse der Benutzer. Jeder Benutzer hat sein eigenes Verzeichnis unter `/home`, in dem er persönliche Dateien speichern kann.
- `/lib`: Enthält wichtige Bibliotheken, die von Programmen und vom Kernel verwendet werden, um grundlegende Funktionen auszuführen.
- `/var`: Speichert veränderliche (variable) Dateien, wie Logs, Spool-Dateien und temporäre Dateien von Anwendungen.
- `/tmp`: Ein temporäres Verzeichnis, das von Programmen genutzt wird, um kurzfristig benötigte Dateien abzulegen. Die Inhalte werden oft beim Neustart des Systems gelöscht.
- `/usr`: Enthält Programme und Daten, die nicht zwingend für das Funktionieren des Systems benötigt werden, aber zusätzliche Funktionalität bereitstellen. Es umfasst Unterverzeichnisse wie unter anderem `/usr/bin`, `/usr/lib`, und `/usr/share`.
- `/boot`: Speichert Dateien, die für den Bootvorgang des Systems notwendig sind, wie den Kernel und Bootloader-Konfigurationsdateien.
- `/dev`: Dieses Verzeichnis enthält spezielle Dateitypen, sogenannte Gerätedateien, die als Schnittstellen zu Hardwarekomponenten wie Festplatten, Netzwerkadaptern und USB-Geräten dienen.
- `/mnt` und `/media`: Diese Verzeichnisse werden genutzt, um temporär Dateisysteme wie USB-Sticks oder externe Festplatten zu mounten.
- `/proc`: Ein virtuelles Dateisystem, das Informationen über laufende Prozesse und den Zustand des Kernels bereitstellt. Es wird dynamisch generiert, wenn auf diese Informationen zugegriffen wird.
- `/sys`: Ebenfalls ein virtuelles Dateisystem, das Schnittstellen für Kernel-Komponenten bereitstellt und Einblicke in die Hardware und den Kernel-Status ermöglicht.

> **Mount-Punkte**

Das Linux-Dateisystem verwendet sogenannte *Mount-Punkte*, um verschiedene Dateisysteme in das Root-Dateisystem einzubinden. Beispielsweise könnte eine externe Festplatte unter `/mnt/ext_drv` eingehängt werden, sodass sie in das Linux-Dateisystem integriert wird.

> **Das Root-Verzeichnis in Containern**

In einem Container-basierten System dient das Root-Dateisystem als Grundlage für den isolierten Arbeitsbereich eines Containers. Jeder Container hat sein eigenes Root-Dateisystem, das ihm eine isolierte Umgebung bietet.
Die Verwaltung des Root-Dateisystems in Containern muss dann sicher stellen, dass Container sicher voneinander isoliert sind und nicht auf das Host-Dateisystem außerhalb des eigenen Root-Systems zugreifen können.

**Das Chroot-Dienstprogramm** in Linux ermöglicht es, das Verzeichnis, welches ein Prozess betrachtet, zu ändern und dabei den Zugriff auf den Rest des Dateisystems einzuschränken.

Diese Technik wird in der Regel aus Sicherheitsgründen, zur Containerisierung oder für Testzwecke eingesetzt und wird oft als *Chroot-Jail*[^3] bezeichnet {cite}`cheswick1992evening`.

In einem *Chroot-Jail* hat der Prozess nur Zugriff auf die Dateien und Verzeichnisse, die innerhalb dieses eingeschränkten Verzeichnisses liegen. Dies trägt zur Verringerung des Risikos von Sicherheitsproblemen bei, da der Prozess nicht auf andere Teile des Systems zugreifen kann. Es ist wichtig zu beachten, dass *Chroot* keine vollständige Sicherheitslösung darstellt und am besten in Kombination mit anderen Sicherheitsmaßnahmen, wie den Namespaces, verwendet wird, auf die wir im Weiteren noch eingehen werden.

> **Pivot Root**

**Der Systemaufruf `pivot_root`** wird in der Praxis von modernen Container-Laufzeiten wie `runc` heute meist anstelle von `chroot` verwendet, um das Root-Dateisystem eines Containers zu setzen. Der Unterschied ist grundlegend: `chroot` ändert lediglich, welches Verzeichnis ein Prozess als `/` wahrnimmt. Das ursprüngliche Root-Dateisystem bleibt dabei weiterhin eingehängt und ist unter Umständen, etwa über bereits geöffnete Dateideskriptoren oder mit der Capability `CAP_SYS_CHROOT`, noch erreichbar, was einen Ausbruch aus dem Chroot-Jail ermöglichen kann.

`pivot_root` setzt hingegen am Mount-Namespace selbst an: Es vertauscht das aktuelle Root-Dateisystem des aufrufenden Mount-Namespaces mit einem anderen, bereits eingehängten Verzeichnis und hängt das alte Root-Dateisystem an einen Ort innerhalb des neuen Root ein. Dieses kann anschließend mit `umount` vollständig ausgehängt werden, sodass es für Prozesse im Container tatsächlich nicht mehr erreichbar ist. Da `pivot_root` den Root-Mountpunkt selbst ersetzt statt nur die Sicht eines einzelnen Prozesses zu ändern, setzt es dabei einen eigenen Mount-Namespace voraus, den wir in Abschnitt {ref}`ch3:sec:mountns` gleich noch genauer erläutern. Container-Laufzeiten greifen nur dann auf `chroot` zurück, wenn `pivot_root` nicht verfügbar ist, etwa weil das Root-Dateisystem des Containers mit dem des Hosts identisch ist.

### Linux Namespaces
Linux bietet mit den *Namespaces* unter anderem eine Möglichkeit,  Prozess-Isolierung zu realisieren. Ein Namespace ist eine Datenstruktur im Linux-Kernel, die eine logische Isolierung darstellt. Er regelt die Sichtbarkeit von Ressourcen innerhalb des Kernels auf Prozessebene. Das bedeutet, dass ein Namespace bestimmt, welche Kernelressourcen *ein Prozess* sehen und auf welche er zugreifen kann. Anwendungen greifen  in der Regel über *Systemaufrufe* auf diese Ressourcen zu. Bei einem Systemaufruf übernimmt  der Kernel die Kontrolle, und führt die Anweisungen im Namen der Anwendung aus. Der Kernel kann dabei auch die Rechte des Prozesses überprüfen und entsprechend des aktuellen Namespaces reagieren. Durch Namespaces können so also Zugriffsrechte auf Ressourcen definiert und eingeschränkt werden.

Ein Beispiel für die Anwendung von Namespaces ist die Isolierung des Dateisystems. Innerhalb einer Sandbox kann eine eigene Sicht auf Dateien etabliert werden, ohne dass alle Dateien des Systems sichtbar sind. Dies ermöglicht es, dass mehrere Sandboxen auf denselben Linux-Kernel laufen, ohne einander zu beeinträchtigen. Container können so über ihr eigenes Root-Dateisystem verfügen, während dieses Dateisystem für andere Container unsichtbar bleibt.

> **Teil des Kernels**

Namespaces sind keine separate Funktion oder Bibliothek, sondern werden direkt vom Linux-Kernel bereitgestellt und sind für die Ausführung jedes Prozesses im System erforderlich. Jeder Prozess gehört zu jeder Zeit genau einer Instanz jedes Namespace-Typs an.

Container können als gewöhnliche Prozesse betrachtet werden, die sich durch ihren eigenen Namespace (und Root-Filesystem)  von anderen Prozessen unterscheiden. Es ist jedoch nicht zwingend erforderlich, dass ein Container für jeden Namespace-Typ eine eigene Instanz besitzt; einige Namespaces können auch zwischen Containern geteilt werden.

Derzeit unterstützt der Linux-Kernel acht verschiedene Namespace-Typen, zwei weitere sind in Planung:

- **mount:** Mountpunkte, Dateisysteme
- **pid:** Prozesse/Prozess-IDs (PIDs)
- **net:** Netzwerkstack
- **ipc:** Interprozesskommunikation
- **uts:** Hostname
- **user:** Benutzer-IDs (UIDs)
- **cgroup:** Control Groups
- **time:** Zeit-Namespace

Auf die verschiedenen Namespace-Typen werden wir später noch genauer eingehen.

> **Implementierung**

**Die Implementierung** von Namespaces ist tief im Linux-Kernel verankert. Der erste Namespace, der eingeführt wurde, war der *Mount Namespace*, implementiert in der Kernel-Version 2.4.19 im Jahr 2002. Das Flag `CLONE_NEWNS` wurde damals eingeführt, da zu diesem Zeitpunkt keine weiteren Namespaces existierten. Dieses Flag wird auch heute noch für den Mount-Namespace verwendet. Für die anderen Namespaces wurden zusätzliche Flags hinzugefügt, die im Linux-Kernel-Code unter `linux/include/uapi/linux/sched.h` eingesehen werden können. Ein Ausschnitt davon ist in Abbildung {ref}`ch3:fig:flags` dargestellt.

```{code-block} text
:label: ch3:fig:flags
:caption: Namespace Flags im Linux-Kernel
#define CLONE_NEWNS
...
#define CLONE_NEWCGROUP
#define CLONE_NEWUTS
#define CLONE_NEWIPC
#define CLONE_NEWUSER
#define CLONE_NEWPID
#define CLONE_NEWNET
...
#define CLONE_NEWTIME
```

Diese Flags können einzeln oder in Kombination bei den Systemaufrufen `clone()` und `unshare()` verwendet werden, um einen neuen Namespace zu erstellen und einen (neuen) Prozess diesem Namespace zuzuweisen. Es gibt drei Hauptsystemaufrufe zur Verwaltung von Namespaces:

```{code-block} text
:label: ch3:lst:nsproxy
:caption: Die `nsproxy` Struktur
struct nsproxy {
refcount_t count;
struct uts_namespace *uts_ns;
struct ipc_namespace *ipc_ns;
struct mnt_namespace *mnt_ns;
struct pid_namespace\
    *pid_ns_for_children;
struct net 	     *net_ns;
struct time_namespace *
    time_ns;
struct time_namespace\
    *time_ns_for_children;
struct cgroup_namespace
    *cgroup_ns;
};

```

- `clone()`: Erzeugt einen neuen Prozess und einen neuen Namespace, wobei der Prozess dem neuen Namespace zugeordnet wird.
- `unshare()`: Erstellt keinen neuen Prozess, sondern einen neuen Namespace. Je nach Namespace wird entweder der aktuelle Prozess diesem Namespace hinzugefügt (z.B. der Mount-Namespace) oder aber die Kinder dieses Prozesses (z.B. der PID-Namespace)
- `setns()`: Ermöglicht es einem Prozess, einem bestehenden Namespace beizutreten.

Im Linux-Kernel wurde der Datenstruktur `task_struct`, welche einen Prozess beschreibt, eine weitere Datenstruktur namens `nsproxy` hinzugefügt, welche sieben der Namespaces umfasst.  Diese ist in Abbildung {ref}`ch3:lst:nsproxy` dargestellt.  Der User-Namespace ist Teil des `cred`-Objekts, das ebenfalls zur `task_struct` Datenstruktur gehört. Wie wir sehen, gibt es sowohl für den PID-Namespace als auch den Time-Namespace einen Struct, welcher den Namespace für die Kinder speichert. Dies sind genau die Namespaces, welche bei einem Aufruf von `unshare()` selbst nicht in einen neuen Namespace wechseln, sondern diesen nur an die Kinder vergeben.

Jeder Systemaufruf, der in den Kernel wechselt, kann nun diese Strukturen abfragen, um die Zugriffsrechte zu überprüfen.

Zusammenfassend ermöglichen Namespaces dem Linux-Kernel, die Isolation von Prozessen zu gewährleisten, indem bei einem Systemaufruf auf diese Strukturen zugegriffen wird. Damit kann überprüft werden, zu welchen Namespaces der Prozess gehört und welche Rechte er damit hat.

> **Beispiel: UTS Namespace**

**Wir wollen am einfachen Beispiel des UTS-Namespaces** zeigen, wie diese Implementierung aussehen kann. Der UTS-Namespace ermöglicht unter anderem die Isolierung des Hostnamens. Das bedeutet, dass der Hostname innerhalb eines Namespaces anders sein kann als in einem anderen Namespace.

```{code-block} text
:label: ch3:fig:hostname
:caption: Implementierung des System-Calls `gethostname` im Kernel 2.6.11.5
 asmlinkage long sys_gethostname(char __user *name, int len)
{
 ...
 if (copy_to_user(name, system_utsname.nodename, i))
    errno = -EFAULT;
 ...
}
```

In Abbildung {ref}`ch3:fig:hostname` ist die Implementierung der Funktion `gethostname()` vor der Einführung von Linux Namespaces dargestellt. Zu dieser Zeit war der Hostname eine globale Variable mit dem Namen `system_utsname.nodename`. Das bedeutet, die Funktion hat immer den gleichen Wert zurückgegeben.  Mit der Einführung des UTS-Namespaces änderte sich dies, und eine neue Funktion namens `utsname()` wurde eingeführt. Die neue Implementierung des Systemaufrufs ist in Abbildung {ref}`ch3:fig:hostname2`  dargestellt. Wie man sieht, ist der Hostname jetzt keine globale Variable mehr. Stattdessen hat der aktuelle Prozess (`current`) in der `nsproxy`-Struktur den UTS-Namespace (`uts_ns`), der den Hostnamen speichert, der für diesen Namespace gültig ist.

Ähnliche Ansätze wurden bei anderen Systemaufrufen wie `uname()` verwendet.

```{code-block} text
:label: ch3:fig:hostname2
:caption: Implementierung des System-Calls `gethostname` in aktuellem Kernel
static inline struct new_utsname *utsname(void)
{
   return &current->nsproxy->uts_ns->name;
}
...
SYSCALL_DEFINE2(gethostname, char __user *, name, int, len)
{
 struct new_utsname *u;
 ...
 u = utsname();
 if (copy_to_user(name, u->nodename, i))
     errno = -EFAULT;
 ...
}
```

Im Folgenden werden wir die praktische Anwendung der einzelnen Namespaces anhand von Beispielen betrachten.

### Der PID-Namespace
Jedes Mal, wenn ein Computer mit Linux hochfährt, beginnt er zunächst mit einem einzigen Prozess, der die Prozesskennung (PID) $1$ hat.[^4] Dieser Prozess, oft als *init* bezeichnet, ist die Wurzel des Prozessbaums und initiiert den Rest des Systems, indem er die entsprechenden Wartungsarbeiten durchführt und die benötigten Daemons/Dienste startet.[^5] Alle anderen Prozesse sind diesem initialen Prozess hierarchisch untergeordnet.

Historisch gesehen hatte der Linux-Kernel nur einen einzigen Prozessbaum, der jeden laufenden Prozess in einer Eltern-Kind-Hierarchie abbildete. Ein privilegierter Prozess konnte andere Prozesse untersuchen, indem er einen Tracer [^6] an sie hängte oder – unter bestimmten Bedingungen – sie sogar beenden.

Der PID-Namespace ermöglicht es nun, einen neuen Prozessbaum mit einem eigenen PID-1-Prozess zu erstellen. Der Prozess, der diesen neuen Namespace initiiert, bleibt im übergeordneten Namespace und macht das neu erstellte Kind zur Wurzel seines eigenen Prozessbaums. Dies wird auch in Abbildung {ref}`fig:ch3:pid` veranschaulicht.

Durch die PID-Namespace-Isolation können Prozesse im neuen Namespace die Existenz von Prozessen im übergeordneten Namespace nicht wahrnehmen. Hingegen haben die Prozesse im übergeordneten Namespace vollen Einblick in die Prozesse des neuen Namespaces, als wären diese reguläre Prozesse des übergeordneten Namespaces. Dadurch können Host-Prozesse die Container-Prozesse sehen, aber umgekehrt ist dies nicht der Fall.

:::{figure} Bilder/pid_namespace.drawio.pdf
:width: 80%
:label: fig:ch3:pid

Der PID-Namespace
:::

Wird ein neuer Prozess mit dem `clone()`- Systemaufruf neu erstellt und das `CLONE_NEWPID` Flag verwendet, gehört der neue Prozess diesem neuen Namespace an. Verwendet ein Prozess den `unshare()` Systemaufruf mit dem Flag, bleibt der aktuelle Prozess in seinem PID-Namespace. Erzeugt er jedoch neue Prozesse, werden diese einem neuen PID-Namespace zugeordnet.

(ch3:sec:mountns)=
### Der Mount-Namespace
*Mounten* beschreibt, wie oben bereits erläutert, das Einbinden eines Dateisystems in den Verzeichnisbaum des Betriebssystems. Dabei wird zum Beispiel ein Dateisystem, das auf einem Speichermedium wie einer Festplatte, einem USB-Stick oder einer CD-ROM liegt, in die bestehende Verzeichnisstruktur des Betriebssystems eingegliedert.

> **Bind Mount**
Der *Mountpoint* ist der Ort im Verzeichnisbaum, an dem das Dateisystem eingebunden wird. Zum Beispiel könnte eine externe Festplatte unter dem Verzeichnis `/mnt/external_drive` eingehängt werden. Es gibt in Linux auch die Möglichkeit eines *Bind-Mounts*, bei dem ein Verzeichnis wie ein neues Dateisystem eingehängt wird. Diese Technik wird auch bei Containern genutzt.

Wie bereits in der Einführung erwähnt, war der Mount-Namespace der erste Namespace, der im Linux-Kernel eingeführt wurde. Wird `clone()` mit dem `CLONE_NEWNS` Flag aufgerufen, wird der neue Prozess einem neuen Mount-Namespace hinzugefügt.
Ruft ein existierender Prozess `unshare()` mit dem entsprechenden Flag auf, wird für den bereits existierenden Prozess ein neuer Namespace erzeugt.

Der Mount-Namespace verhält sich nach der Erstellung, gemeinsam mit einem neuen User-Namespace, möglicherweise nicht wie erwartet. Anfangs sieht der Kindprozess *genau die gleichen Einhängepunkte* wie sein Elternprozess - und auch für einen Prozess, der `unshare()` mit dem entsprechenden Flag aufgerufen hat, ändert sich nichts.  Da er sich jedoch in einem neuen Mount-Namespace befindet, kann der Kindprozess beliebige neue Einhängepunkte ein- oder aushängen, ohne dass diese Änderungen den Namespace des Elternprozesses oder irgendeinen anderen Mount-Namespace im gesamten System beeinflussen.

> **Vorteile der Isolierung von Mount-Namespaces**

Der Vorteil der Isolierung des Mount-Namespaces wird deutlich, wenn der isolierte Prozess die *Root-Partition ändert*, was, wie bereits erläutert, mit `pivot_root` (oder, mit den zuvor genannten Einschränkungen, auch mit `chroot`) möglich ist. Diese Änderung betrifft nur den isolierten Mount-Namespace, während für den Elternprozess alles unverändert bleibt. Dies ist zum Beispiel nützlich, wenn man in einem Container einen neuen `/proc`-Punkt einhängen möchte, in dem nur die Prozesse eines bestimmten Namespaces zu sehen sind. So wird zunächst mit `pivot_root` ein neues Root-Verzeichnis festgelegt, und in diesem neuen Verzeichnis dann ein neues `/proc` Verzeichnis eingehängt.

Es ist keine gute Idee, den Ziel-Kindprozess eines Containers direkt mit dem `CLONE_NEWNS`-Flag zu starten. Ein besserer Ansatz ist, einen speziellen Initialisierungsprozess mit dem `CLONE_NEWNS`-Flag zu starten, der  dem neuen Namespace zugeordnet ist. Dieser Prozess kann dann wichtige Einhängepunkte wie `/`, `/proc` und `/dev` erzeugen. Erst danach wird der Zielprozess gestartet, der diese neuen Einhängepunkte nutzt.

> **Bind Mounts und Container**

Wenn ein sogenanntes *Volume* für einen Container erstellt wird, handelt es sich eigentlich um ein `Bind Mount` eines Host-*Verzeichnisses* auf einen Einhängepunkt im Dateisystem des Containers.  Mit anderen Worten: mit einem Bind-Mount kann ein Verzeichnis eingehängt werden. Da das Mounten innerhalb eines bestimmten Namespaces geschieht, sind die vfsmount-Strukturen auf den Mount-Namespace des Containers beschränkt. Die vfsmount-Strukturen im Kernel sind die Sturkturen, welche alle Mounts eines Namespaces speichern.  Das Erstellen eines Bind Mounts eines Host-Verzeichnisses führt dazu, dass das Volume im Container-Mount-Namespace verfügbar wird und dort wie ein Volume betrachtet wird, während der Mount im Eltern-Namespace nicht sichtbar ist.

### User-Namespace
User-Namespaces ermöglichen die individuelle Zuordnung von Benutzer-IDs (UID)[^7] und Gruppen-IDs (GID) [^8] für jeden Namespace. Das bedeutet, dass die Benutzer- und Gruppen-IDs eines Prozesses innerhalb eines User-Namespaces von den IDs außerhalb dieses Namespaces abweichen können. Insbesondere kann ein Prozess außerhalb eines Namespaces eine andere Benutzer-ID als $0$ haben, während er innerhalb des Namespaces die Benutzer-ID $0$ besitzt; mit anderen Worten, der Prozess ist außerhalb des User-Namespaces unprivilegiert, hat jedoch innerhalb des Namespaces Root-Rechte. [^9]

Der User-Namespace enthält eine Abbildungstabelle, die die UIDs aus der Sicht des Containers in die Sicht des Host-Systems umwandelt. Beispielsweise kann der Root-Benutzer im Container die UID $0$ haben, wird jedoch vom Host-System bei der Eigentümerprüfung als UID $1400000$ interpretiert. Eine ähnliche Abbildungstabelle wird für die Zuordnung von Gruppen-IDs verwendet, um Besitzverhältnisse zu überprüfen.

Um das Isolieren der Privilegien  bei administrativen Aktionen zu vereinfachen,  wird jeder (andere) Namespace-Typ als Eigentum eines User-Namespaces betrachtet. Dies ist der Namespace,  der  zum Zeitpunkt der Erstellung aktiv war. Ein Benutzer mit administrativen Rechten im entsprechenden User-Namespace darf administrative Aktionen innerhalb dieses Namespace-Typs ausführen. Beispielsweise kann ein Prozess, der die Berechtigung hat, die IP-Adresse einer Netzwerkschnittstelle zu ändern, dies tun, solange sein eigener User-Namespace derselbe ist wie der User-Namespace, dem der Network-Namespace zugeordnet ist (oder ein Vorgänger davon). Somit hat der ursprüngliche User-Namespace die administrative Kontrolle über alle Namespace-Typen im System.

Einige Funktionen des Systems können jedoch nicht vollständig in einem User-Namespace repliziert werden.  So sind zum Beispiel Operationen eingeschränkt, die spezifische Kernel-Schnittstellen (u.a. wie die Verwaltung bestimmter Netzwerkfunktionen) erfordern, wenn der Prozess nicht im globalen (Host-)Namespace ausgeführt wird.

Auch die Interaktion mit Geräten ist oft eingeschränkt, da der Zugriff auf diese normalerweise spezifische Rechte erfordert, die außerhalb des User-Namespaces liegen.
Wenn ein Prozess **clone()** mit dem Flag `CLONE_NEWUSER` aufruft, wird der Prozess einem neuen User-Namespace zugeordnet. Der Aufruf von `unshare()` mit diesem Flag sorgt dafür, dass der laufende Prozess in einen neuen User-Namespace bewegt wird.

### Network-Namespace
Ein Network-Namespace isoliert die Netzwerkschnittstellen, Routing-Tabellen, Firewall-Regeln und andere Netzwerkressourcen. Er ermöglichen es, mehrere isolierte Netzwerkstacks auf einem einzigen Host zu betreiben, als ob sie separate Geräte wären. Jede Anwendung, die in einem bestimmten Network-Namespace läuft, sieht nur die Netzwerkressourcen, die diesem Namespace zugewiesen sind, und hat keinen Zugriff auf die Netzwerkressourcen anderer Namespaces.

Bei der Erstellung enthält ein Network-Namespace nur ein *Loopback-Interface*.[^10] Damit also Container ein eigenes Netzwerk-Interface haben können, werden in Linux *virtuelle Ethernet (veth)* Geräte gebraucht. Um die Kommunikation zwischen verschiedenen Network-Namespaces zu ermöglichen, können virtuelle Ethernet-Paare verwendet werden. Ein veth-Paar besteht aus zwei virtuellen Schnittstellen, wobei jede Schnittstelle in einen anderen Network-Namespace verschoben werden kann. Pakete, die in eine der Schnittstellen gesendet werden, erscheinen automatisch auf der anderen. Wie Network-Namespaces verwendet werden, wird am besten an Beispielen klar. Sie können dies in der Übung zu dieser Kurseinheit einmal selber ausprobieren. Auch hier sorgt der Aufruf von `clone()` mit dem Flag `CLONE_NEWNET` dafür, dass ein neuer Network-Namespace erzeugt wird, während auch `unshare()` einen neuen Namespace erzeugt und den aufrufenden Prozess in diesen Namespace bewegt.

### UTS-Namespace
Der UTS-Namespace [^11] ermöglicht die Isolierung von zwei Systemidentifikatoren: dem Hostnamen und dem NIS-Domänennamen [^12]. Änderungen an diesen Bezeichnern sind für alle anderen Prozesse im gleichen UTS-Namespace sichtbar, aber nicht für Prozesse in anderen UTS-Namespaces. Wenn ein Prozess einen neuen UTS-Namespace anlegt, werden der Hostname und die Domäne des neuen UTS-Namespaces von den entsprechenden Werten im UTS-Namespace des Aufrufers übernommen.  Wie der UTS-Namespace implementiert ist, haben wir bereits oben an einem Beispiel gezeigt.
Der UTS-Namespace verhält sich bei den Aufrufen von `clone()` und `unshare()` mit dem `CLONE_NEWUTS` ähnlich wie der Network und User-Namespace.

### IPC-Namespace
Der IPC (Inter-Process-Communication) Namespace umfasst IPC-Konstrukte wie POSIX-Message Queues oder Shared-Memory. Zwischen
zwei Prozessen innerhalb desselben Namespaces ist die IPC aktiviert, aber sie wird eingeschränkt, wenn zwei Prozesse in zwei verschiedenen Namespaces versuchen, über IPC zu kommunizieren. Dadurch wird verhindert, dass Prozesse in verschiedenen IPC-Namespaces z.B. die Shared-Memory-Funktionsfamilie verwenden, um einen gemeinsamen Speicherbereich zwischen den beiden Prozessen einzurichten. Stattdessen kann jeder Prozess die gleichen Bezeichner verwenden, die aber auf unterschiedliche Speicherbereiche verweisen. Auch bei dem IPC-Namespace (Flag: `CLONE_NEWIPC`) wird mit `clone()` erzeugter Prozess einem neuen Namespace zugeordnet, während mit `unshare()` der aufrufende Prozess in einen neuen Namespace bewegt wird.

### Cgroup-Namespace
Der Namespace-Typ Cgroup verbirgt die tatsächliche Identität der Cgroup (dt. Kontrollgruppe), der ein Prozess angehört. Ein Prozess innerhalb eines solchen Namespaces sieht beim Abfragen seiner Cgroup-Zugehörigkeit einen Pfad, der relativ zu der Cgroup ist, die bei der Erstellung des Namespaces festgelegt wurde, nun aber als absoluter Pfad erscheint. Dadurch bleibt die wahre Position und Identität der Cgroup für den Prozess verborgen. Ohne diese Isolierung könnte ein Prozess über die Hierarchie in `/proc/self/cgroup` Einblick in die globalen Cgroups erhalten und damit Informationen über andere auf dem System laufende Container erlangen. Dies wäre aus Sicherheitsgründen unerwünscht.  Im nächsten Abschnitt gehen wir noch genauer auf Cgroups ein, was hoffentlich dazu beiträgt, diesen Punkt besser zu verstehen. Auch bei dem Cgroup-Namespace (Flag: `CLONE_NEWCGROUP`) wird ein mit `clone()` erzeugter Prozess einem neuen Namespace zugeordnet, während mit `unshare()` der aufrufende Prozess in einen neuen Namespace bewegt wird. Seit der Linux-Kernel Version 5.7 ist es auch möglich, einen neuen Prozess zu einem bestehenden Cgroup-Namespace hinzuzufügen, wenn bei `clone()` das Flag `CLONE_INTO_CGROUP` verwendet wird.

### Der Time-Namespace
Der Time-Namespace ist erst seit Linux 5.6 Teil des Linux-Kernels. Time-Namespaces bieten eine Virtualisierung der Werte von zwei Systemuhren, die es Prozessen ermöglicht, isolierte Zeitreferenzen zu verwenden.
In einem Time-Namespace werden die folgenden Systemuhren virtualisiert:
- **CLOCK_MONOTONIC** Diese nicht veränderbare Uhr repräsentiert die monotone Zeit seit einem nicht näher spezifizierten Zeitpunkt in der Vergangenheit, wie es von POSIX definiert wird.
- **CLOCK_BOOTTIME** Diese nicht veränderbare Uhr ist identisch mit CLOCK_MONOTONIC, berücksichtigt jedoch zusätzlich die Zeit, in der das System im Ruhezustand (Suspend-Modus) war.

Durch die Virtualisierung erscheinen die Zeitwerte für Prozesse in einem Time-Namespace unabhängig von den globalen Systemzeiten. So kann z. B. ein Prozess in einem Namespace glauben, dass der Systemstart kürzlich erfolgte, während global bereits eine längere Zeit verstrichen ist. Die Erstellung eines Time-Namespaces erfolgt derzeit ausschließlich über den Aufruf von `unshare()` mit dem Flag `CLONE_NEWTIME`. Dabei wird ein neuer Time-Namespace erstellt.
Der aufrufende Prozess selbst bleibt zunächst im aktuellen Namespace. Nachfolgend erstellte Kinderprozesse des aufrufenden Prozesses werden automatisch in den neuen Namespace platziert.

Insgesamt sieht man, dass die verschiedenen Namespaces verschiedene Aspekte der Linux-Welt isolieren. Sie bilden damit eine wichtige Grundlage für Container.

### Cgroups
Im vorherigen Abschnitt haben wir gelernt, wie die Sichtbarkeit von Linux-Prozessen mithilfe von Namespaces gesteuert wird und wie diese im Kernel umgesetzt sind. In diesem Kapitel widmen wir uns einem weiteren wichtigen Aspekt: der Ressourcenkontrolle, die es uns ermöglicht, Quoten auf verschiedene Kernel-Ressourcen anzuwenden.

Zunächst stellen wir uns die Frage, ob die bloße Einschränkung der Sichtbarkeit für eine vollständige Virtualisierung ausreicht oder ob weitere Maßnahmen erforderlich sind. Angenommen, wir haben zwei Anwender, *Nutzer1* und *Nutzer2*, die jeweils Prozesse in separaten Namespaces ausführen. Obwohl diese Prozesse keinen Zugriff auf die Ressourcen des jeweils anderen haben (wie Mountpoints, Prozessbäume usw.), erreichen wir dadurch noch keine echte Isolation.

Was hindert zum Beispiel *Nutzer1*  daran, einen Prozess zu starten, der die CPU durch eine Endlosschleife überlastet? Fehlerhafter Code kann weiterhin zu Speicherlecks führen, indem er beispielsweise einen großen Teil des Pagecaches beansprucht oder den vollständigen Speicher des Systems belegt. Ein fehlerhafter Prozess könnte durch massives Forking [^13] eine große Anzahl von Prozessen erzeugen oder sogar eine Fork-Bombe [^14] auslösen, was den Kernel zum Absturz bringen könnte. All dies steht im Widerspruch zur Idee der Isolierung!

Daher benötigen wir eine Methode, um *Ressourcenkontrollen* für Prozesse innerhalb der Namespaces durchzusetzen. Dies wird durch einen Mechanismus erreicht, der als Kontrollgruppen, allgemein bekannt als Cgroups, bezeichnet wird. Cgroups basieren auf dem Konzept der Cgroup-Controller und werden im Linux-Kernel durch ein spezielles Dateisystem namens *cgroupfs* dargestellt.

Es gibt verschiedene Arten von Cgroups, die verwendet werden können, um unterschiedliche Ressourcen zu kontrollieren, zum Beispiel CPUs, CPUsets, IO, den Speicher oder PIDs. Wir wollen uns im Folgenden  ansehen, wie die CPU-Kontrollgruppe genutzt werden kann, um die CPU-Ressourcen von Prozess(-Gruppen) in Containern zu kontrollieren.
### CPU-Cgroup
Die Grundlage für die CPU-Kontrollgruppe ist das Scheduling-System des Linux-Kernels. In diesem Zusammenhang betrachten wir den im Desktop- und Serverbereich weit verbreiteten **Completely Fair Scheduler (CFS)**.

> ****Der Completely Fair Scheduler****

Das Prinzip des CFS ist recht einfach: Er versucht, allen Prozessen einen möglichst gleichen Anteil an CPU-Zeit zur Verfügung zu stellen. Dazu verwendet er das Konzept der virtuellen Laufzeit (*vruntime*), um die Zuteilung der CPU-Zeit an die Prozesse zu steuern.

Wann immer ein Kontextwechsel stattfindet (oder bei jedem Scheduling-Punkt), wird die virtuelle Zeit des aktuell laufenden Prozesses erhöht. Die Laufzeit des Prozesses steigt daher monoton an. Zu Beginn hat jeder Prozess eine anfängliche virtuelle Zeit, die nach bestimmten Regeln berechnet wird, deren detaillierte Erklärung hier jedoch zu weit führen würde.

Anders als traditionelle Scheduler verwendet der CFS keine festen Zeit-Scheiben. Stattdessen basiert die Entscheidung, wie lange ein Prozess laufen darf, auf der Differenz der *vruntime* zwischen den Prozessen. Prozesse, die viel CPU-Zeit beansprucht haben, werden schneller verdrängt, während Prozesse mit weniger CPU-Zeit länger laufen dürfen. Auf diese Weise werden I/O-intensive Prozesse häufiger eingeplant, während CPU-intensive Prozesse in einem einzelnen Lauf mehr Zeit erhalten.

Um die *vruntime* effizient zu verwalten, verwendet der CFS eine Datenstruktur namens *Red-Black Tree* (ein selbstbalancierender binärer Suchbaum). Jeder Knoten im Baum repräsentiert einen Prozess, und die Knoten sind nach der *vruntime* sortiert. Das Finden des nächsten Prozesses, der ausgeführt werden soll (also des Prozesses mit der kleinsten *vruntime*), ist dadurch sehr effizient und hat eine logarithmische Zeitkomplexität ($O(\log n)$).

Halten wir einen Moment inne und denken über ein potenzielles Problem nach, das durch diese einfache Heuristik entstehen kann. Nehmen wir an, auf einem System laufen zwei Prozesse, $A$ und $B$, die zu verschiedenen Benutzerinnen gehören. Diese Prozesse erhalten jeweils 50% der CPU-Zeit. Angenommen, die Benutzerin von Prozess $A$ startet einen weiteren Prozess namens $A_1$. Nun würde der CFS jedem Prozess einen Anteil von 33% zuweisen. Das bedeutet, dass die Benutzerin von Prozess $A$ und $A_1$ nun 66% der CPU-Zeit erhält. Ein klassisches Beispiel hierfür ist eine Datenbank wie PostgreSQL, die bei jeder neuen Verbindung einen neuen Prozess erzeugt. Wenn die Anzahl der Verbindungen wächst, steigt auch die Anzahl der Prozesse. Wenn eine faire Planung vorhanden ist, würde jede Verbindung tendenziell den anderen Nicht-PostgreSQL-Prozessen, die auf demselben Rechner laufen, CPU-Zeit wegnehmen. Aus diesem Grund werden Prozesse in **Gruppen** geplant.

> ****Cgroups und CFS****

Die Interaktion des Completely Fair Schedulers mit Cgroups ermöglicht eine fein abgestimmte Kontrolle über die Verteilung von CPU-Ressourcen zwischen *verschiedenen Gruppen* von Prozessen. Cgroups organisieren Prozesse in einer hierarchischen Struktur, wobei jede Gruppe (und ihre Untergruppen) eigene Ressourcenzuteilungen haben kann. Der CFS berücksichtigt diese Hierarchie bei der Verteilung der CPU-Zeit. Wenn eine übergeordnete Cgroup weniger CPU-Zeit zugewiesen bekommt, erhalten auch alle untergeordneten Gruppen und Prozesse entsprechend weniger CPU-Zeit.

Innerhalb einer Cgroup verwendet der CFS weiterhin das Konzept der *vruntime*, um die Fairness zwischen den Prozessen in einer Kontrollgruppe  zu gewährleisten.

Zwischen verschiedenen Cgroups sorgt der CFS dafür, dass jede Cgroup entsprechend ihrer Priorität (Gewichtung) und der zugewiesenen CPU-Quota CPU-Zeit erhält. Dabei gibt es zwei Möglichkeiten, dieses Quota einer Cgroup zuzuweisen:

- `cpu.shares:` Dies ist eine relative Gewichtung, die angibt, wie viel CPU-Zeit eine Cgroup im Vergleich zu anderen Cgroups erhalten soll. Wenn eine Cgroup doppelt so viele `cpu.shares` hat wie eine andere, sollte sie theoretisch doppelt so viel CPU-Zeit erhalten.
- `cpu.cfs_quota_us` und `cpu.cfs_period_us:` Diese Parameter definieren ein festes Zeitbudget für eine Cgroup innerhalb eines bestimmten Zeitfensters.
  Der Parameter `cpu.cfs_quota_us` gibt die maximale Zeit in Mikrosekunden an, die eine Gruppe während einer `cfs_period_us` ausgeführt werden darf. Wenn dieser Wert beispielsweise auf die Hälfte von `cpu.cfs_period_us` gesetzt wird, darf die Gruppe nur 50% der Zeit laufen.
  Es ist zu beachten, dass dies die aggregierte Zeit über alle CPUs im System darstellt. Um die volle Auslastung von zwei CPUs zu ermöglichen, sollte dieser Wert auf das Doppelte des Werts von `cfs_period_us` gesetzt werden.

> **Cgroup v1 vs. v2**

Die hier beschriebenen Dateien `cpu.shares`, `cpu.cfs_quota_us` und `cpu.cfs_period_us` gehören zur ursprünglichen *Cgroup-v1*-Hierarchie. Die meisten aktuellen Linux-Distributionen und Container-Laufzeiten verwenden mittlerweile standardmäßig die neuere, vereinheitlichte *Cgroup-v2*-Hierarchie. Dort wurden die Konzepte umbenannt und leicht angepasst: `cpu.shares` entspricht `cpu.weight` (Wertebereich 1 bis 10000, Standardwert 100 statt vormals 1024), und `cpu.cfs_quota_us`/`cpu.cfs_period_us` werden in einer einzigen Datei `cpu.max` im Format "QUOTA PERIOD" zusammengefasst. Das zugrunde liegende Konzept – eine relative Gewichtung für die faire Verteilung sowie ein hartes Zeitbudget als Obergrenze – bleibt dabei unverändert. Je nach Cgroup-Version, die Ihr System verwendet, finden Sie unter `/sys/fs/cgroup/` also unterschiedliche Dateinamen vor.

In den Übungen werden Sie anhand einiger Beispiele lernen, wie Sie diese Werte für eine Cgroup festlegen können und welche Auswirkungen dies hat.

## Linux Capabilities und Benutzerrechte in Containern
Ein wichtiges Thema, das auftritt, wenn man mit Containern arbeitet, sind die Benutzerrechte und die Frage, ob – und wo – man Root-Rechte benötigt und welche Rechte ein Container oder ein Nutzer im Container hat.

Wie wir oben bereits erläutert haben, müssen diese Rechte innerhalb und außerhalb eines Containers nicht gleich sein. Da auch ein Root-Nutzer innerhalb eines Containers nach Möglichkeit nur eingeschränkte Rechte auf das Host-System haben sollte, wird ein feineres Rechte-Management benötigt.

Das traditionelle Modell zur Überprüfung von Rechten in Linux ist einfach, da der Kernel bei der Überprüfung von Rechten nur zwischen zwei Arten von Prozessen unterscheidet:
- Privilegierte Prozesse mit einer gültigen Benutzer-ID von 0, die oft als Superuser oder Root bezeichnet wird.
- Nicht privilegierte Prozesse, die keine gültige Benutzer-ID von 0 haben.

Privilegierte Prozesse umgehen alle Kernel-Überprüfungen direkt, während nicht privilegierte Prozesse Überprüfungen basierend auf Berechtigungsnachweisen wie der gültigen Benutzer-ID und der gültigen Gruppen-ID des Prozesses durchführen müssen.

> **Linux Capabilities **

Um komplexere Rechte zu ermöglichen, kann der Linux-Kernel ab Version 2.2 diese *Superuser-Rechte* in feiner abgestufte Einheiten, sogenannte *Capabilities*, weiter unterteilen. Beispielsweise ermöglicht die Capability `CAP_CHOWN` dem Benutzer, durch Ausführen des `chown`-Befehls beliebige Änderungen an der UID und GID einer Datei vorzunehmen. Fast alle mit dem Superuser verbundenen Rechte wurden in separate Capabilities aufgeteilt.

Capabilities können sowohl auf Dateien als auch auf Prozesse (oder Threads) angewendet werden.[^15]
Die Capabilities eines Prozesses werden durch fünf Capability-Sets gesteuert, die für jeden Prozess separat verwaltet werden. Jedes dieser Sets kann null oder mehr Capabilities enthalten:

- **Permitted:** Ein Superset von Capabilities, die der Prozess/Thread annehmen kann, wenn er danach fragt.
- **Inheritable:** Capabilities, die von neuen abgeleiteten Prozessen geerbt werden können, wenn der Prozess den `exec(3)`-Systemaufruf ausführt.
- **Effective:** Das Set, das vom Kernel verwendet wird, um Berechtigungsprüfungen für Prozesse durchzuführen.
- **Bounding:** Ein Superset des Inheritable-Sets; eine Capability muss sich im Bounding-Set befinden, um zum Inheritable-Set hinzugefügt werden zu können. Das Capability Bounding Set ist ein Mechanismus, der verwendet werden kann, um die Capabilities zu begrenzen, die während eines `execve(2)`-Aufrufs hinzugewonnen werden.
- **Ambient:** Capabilities, die von unprivilegierten Programmen beibehalten werden, wenn der `exec(3)`-Systemaufruf ausgeführt wird. Das Ambient Capability Set befolgt die Regel, dass keine Capability ambient sein kann, wenn sie nicht sowohl im Permitted- als auch im Inheritable-Set enthalten ist.

### Wirkung von Capabilities innerhalb eines User-Namespaces
Das Vorhandensein einer Capability innerhalb eines User-Namespaces erlaubt es einem Prozess, privilegierte Operationen nur   an den Ressourcen durchzuführen, die von *diesem* (User-)Namespace verwaltet werden.

Wenn ein anderer Namespace als ein User-Namespace erzeugt wird, gehört dieser dem User-Namespace an, dem der Prozess zu dem Zeitpunkt angehörte, als der andere Namespace erzeugt wurde. Wenn ein Prozess also eine Capability in seinem User-Namespace besitzt, kann er privilegierte Operationen an Ressourcen durchführen, die von *anderen* Namespaces verwaltet werden, die jedoch dem eigenem *User-Namespace* zugeordnet sind.

Wir wollen dies an dem Beispiel des Network-Namespaces und der Erstellung einer virtuellen Verbindung (*veth*) vorstellen. Damit man ein veth-Interface erstellen kann, benötigt man die Capability CAP_NET_ADMIN im eigenen Benutzer-(User-)Namespace.

Wird nun mit  `clone()` ein neuer Prozess erzeugt, ohne dass das CLONE_NEWUSER-Flag gesetzt wird, erbt der neue Prozess die Capabilities des Elternprozesses. [^16]

Nun erzeugen wir einen Prozess mit `clone()` und setzen das `CLONE_NEWNET`-Flag. Dadurch wird ein neuer Prozess mit einem neuen Network Namespace erstellt. Dieser Network Namespace gehört demselben User Namespace an wie der Network Namespace des Elternprozesses.

Alle Prozesse, die nun zu diesem User Namespace gehören, zu dem auch der Network Namespace gehört – und die in diesem die Capability CAP_NET_ADMIN im effektiven Capability-Set haben – können in diesem Network Namespace z. B. ein veth-Gerät anlegen oder andere Aktionen durchführen, die durch CAP_NET_ADMIN erlaubt sind.

Wichtig ist jedoch, dass der Prozess diese Capability auch tatsächlich in seinem effektiven Capability-Set besitzt.

Noch ein weiterer Hinweis: Wenn mit *clone()* auch ein neuer User Namespace erzeugt wird, gehört der Network Namespace ebenfalls diesem neuen User Namespace an. Allerdings kann der Elternprozess, sofern er die richtige Capability besitzt, weiterhin in diesem Network Namespace arbeiten. Denn:
Falls ein Prozess eine Capability in einem User Namespace besitzt, dann hat er diese Capability auch in allen untergeordneten (und weiter entfernten direkt vererbten) Namespaces.

In Geschwister-Namespaces allerdings nicht.
Wenn Sie nun zwei Container erzeugen, die miteinander reden sollen, dann werden diese Container i.d.R. beide ihren eigenen Network-Namespace haben – oft jedoch auch ihren eigenen User-Namespace. Ein Elternprozess, der diese beiden Container, inkl. der Namespaces, erzeugt hat, kann nun – wenn er die richtigen CAPs aktiviert, das Netzwerk der beiden erstellen und administrieren. Die Container können, wenn sie die CAPs haben, jedoch nur ihre eigenen Netzwerke administrieren.

Es gibt jedoch auch viele privilegierte Operationen, die Ressourcen betreffen, die keinem Namespace-Typ zugeordnet sind, wie zum Beispiel das Ändern der Systemzeit (d.h. Kalenderzeit, gesteuert durch `CAP_SYS_TIME`), das Laden eines Kernelmoduls (gesteuert durch `CAP_SYS_MODULE`) und das Erstellen eines Geräts (gesteuert durch `CAP_MKNOD`). Solche Operationen können nur von einem Prozess mit Privilegien im initialen User-Namespace durchgeführt werden, mit anderen Worten: der Root-User im Host System.

Viele Container werden – und erfordern dies auch – als „Root“ gestartet. Mit Hilfe von Namespaces und dem *nicht* setzen der Capabilities werden dann die Rechte innerhalb des Containers eingeschränkt.

Durch die Verwendung von Namespaces kann ein Prozess im Container als Root laufen, hat dann jedoch durch die Verwendung der Capabilities außerhalb des Containers eingeschränkte Rechte und nur eingeschränkte Rechte für den Zugriff auf den Host.

Es gibt auch sogenannte *privilegierte Container*, die (nahezu) vollständigen Zugriff auf das Host-System haben, ähnlich wie ein Root-Benutzer auf dem Host selbst. Hier sind die wichtigsten Merkmale: Ein privilegierter Container hat Zugriff auf alle Linux-Capabilities. Das bedeutet, dass er fast alle Operationen ausführen kann, die ein Root-Prozess auf dem Host ausführen könnte. Dazu gehören kritische Operationen wie das Ändern von Netzwerkschnittstellen, das Laden von Kernelmodulen oder der Zugriff auf alle Geräte im `/dev`-Verzeichnis. In der Regel wird für diesen Container dann kein neuer User-Namespace generiert.

Auf der anderen Seite des Spektrums gibt es auch *rootless Container*. Das bedeutet, dass der Container ohne Root-Berechtigungen auf dem Host-System ausgeführt wird. Insbesondere wird in diesem Fall sowohl die Container-Laufzeit (z.B. Docker Engine, Podman, runc) als auch die ausgeführten Container selbst in einem normalen, unprivilegierten Benutzerkonto laufen. Innerhalb eines Containers kann dann ein Prozess wieder Root-Rechte haben, die jedoch, wie oben beschrieben, eingeschränkt sind (z.B. können keine Treiber-Module geladen werden).

### Seccomp
Ein weiteres Werkzeug, welches Container häufig verwenden, um die Möglichkeiten von Containern einzuschränken, ist der Linux-Systemaufruf `seccomp`. Mit diesem Systemaufruf lassen sich die Systemaufrufe, die ein Thread ausführen kann, einschränken.

Wenn der Prozess versucht, einen nicht erlaubten Systemaufruf auszuführen, wird dieser Aufruf blockiert oder der Prozess beendet. Dadurch wird das Risiko minimiert, dass ein Angreifer über eine Schwachstelle Zugriff auf unerwünschte Kernel-Funktionen erhält.
Es gibt zwei Modi, unerwünschte Zugriffe auf den Kernel zu unterbinden:

- `seccomp strict mode`: In diesem Modus kann der Prozess nur eine sehr begrenzte Anzahl an Systemaufrufen ausführen, wie z.B. read, write, exit und sigreturn. Dies ist eine extrem restriktive Form der Isolation.
- `seccomp-bpf`: Mit diesem flexibleren Modus kann ein Prozess mithilfe von Berkeley Packet Filter (BPF) bestimmte Systemaufrufe zulassen oder blockieren. Entwickler können Filterregeln erstellen, um feinere Kontrollen darüber zu haben, welche Syscalls zugelassen werden.

### Linux Security Modules: AppArmor und SELinux

> **Mandatory Access Control**

Neben Capabilities und Seccomp existiert mit dem *Linux Security Module* (LSM) *Framework* noch eine weitere, unabhängige Schicht der Zugriffskontrolle, die von vielen Container-Laufzeiten zusätzlich genutzt wird. Das LSM-Framework erlaubt es, an sicherheitsrelevanten Stellen im Kernel (z. B. beim Öffnen einer Datei, beim Senden eines Signals oder beim Aufbau einer Netzwerkverbindung) zusätzliche Hooks einzuhängen, über die ein Sicherheitsmodul die Aktion erlauben oder verbieten kann. Im Gegensatz zu den bisher vorgestellten Mechanismen, die im Wesentlichen Rechte *einschränken*, die ein Prozess durch seine Benutzer-ID oder seine Capabilities eigentlich hätte (*Discretionary Access Control*, DAC), setzen LSMs eine davon unabhängige, richtliniengesteuerte Kontrolle durch (*Mandatory Access Control*, MAC). Das bedeutet: Selbst wenn ein Prozess formal über die nötige Capability oder Benutzer-ID verfügt, kann eine LSM-Richtlinie die Aktion trotzdem verbieten. Für Container ist das ein wichtiger zusätzlicher Sicherheitsbaustein, da er auch dann noch greift, wenn sich ein Angreifer bereits Root-Rechte innerhalb des Containers verschafft hat.

Es kann jeweils nur ein LSM (bzw. eine begrenzte, vom Kernel unterstützte Kombination) gleichzeitig aktiv sein. Die beiden für Container relevantesten Implementierungen sind *AppArmor* und *SELinux*.

> **AppArmor**

*AppArmor* ist *pfadbasiert*: Ein Profil listet für ein Programm oder einen Container explizit auf, auf welche Dateipfade in welcher Weise (lesend, schreibend, ausführend) zugegriffen werden darf und welche Capabilities oder Netzwerkoperationen erlaubt sind. Profile sind vergleichsweise einfach lesbar und zu schreiben, weshalb AppArmor vor allem auf Debian- und Ubuntu-basierten Systemen verbreitet ist. Docker liefert standardmäßig ein generisches AppArmor-Profil (`docker-default`) mit aus, das automatisch auf jeden Container angewendet wird, sofern kein eigenes Profil angegeben oder AppArmor explizit deaktiviert wird.

> **SELinux**

*SELinux* verfolgt einen anderen Ansatz und ist *label-basiert*: Jeder Prozess und jedes Objekt im System (Dateien, Sockets, ...) erhält einen *Sicherheitskontext* (*Label*), und eine zentrale Richtlinie legt fest, welche Label-Kombinationen miteinander interagieren dürfen (*Type Enforcement*). SELinux ist deutlich feingranularer und mächtiger als AppArmor, aber auch komplexer in der Konfiguration, und ist vor allem auf RHEL-, Fedora- und CentOS-basierten Systemen der Standard. Für Container weist SELinux typischerweise jedem Container ein eigenes, vom Host und von anderen Containern unterschiedliches Label zu, wodurch selbst ein Prozess mit Root-Rechten und allen Capabilities innerhalb seines Containers nicht auf Dateien mit einem anderen Container-Label zugreifen kann – eine zusätzliche Isolationsebene, die unabhängig von den Namespaces funktioniert.

Zusammen mit Namespaces (Sichtbarkeit), Cgroups (Ressourcenbegrenzung), Capabilities (feingranulare Privilegien) und Seccomp (Einschränkung der Systemaufrufe) bilden LSMs wie AppArmor und SELinux damit die letzte der gängigen Verteidigungsschichten, mit denen moderne Container-Laufzeiten die Isolation von Containern absichern.

Sie sollten nun die wichtigsten Details des Linux-Kernels kennen, die benötigt werden, um Container zu realisieren. Wir wollen uns nun zum Abschluss dieses Moduls damit befassen, wie diese Dinge dann in der Praxis angewendet werden.

## Open Container Initiative
Inzwischen gibt es eine  Vielzahl von Container-Lösungen, die alle für unterschiedliche Zwecke optimiert und entwickelt wurden. Um eine Möglichkeit zu schaffen, Interoperabilität und Kompatibilität zwischen verschiedenen Container-Implementierungen und -Umgebungen zu gewährleisten, wurde die Open Container Initiative (OCI) im Juni 2015 von der Linux Foundation, Docker, CoreOS und anderen ins Leben gerufen.

Dabei sind die Kernkomponenten der OCI:

- OCI Runtime Specification (runc):

Diese Spezifikation definiert, wie Container gestartet und verwaltet werden. Sie legt die Anforderungen für die Laufzeitumgebung fest, einschließlich der Isolierung, der Ressourcenkontrolle und der Sicherheit. Die Referenz-Implementierung für diese Spezifikation ist `runc`, ein leichtgewichtiges Container-Laufzeitwerkzeug.
- OCI Image Specification:

Diese Spezifikation definiert das Format für Container-Abbilder, einschließlich der Struktur der Dateien, welche diese Abbilder speichern, der Metadaten und der Distribution. Das Ziel ist es, sicherzustellen, dass Container-Abbilder, die mit einem Container-Werkzeug erstellt wurden, mit anderen Werkzeugen kompatibel sind und auf verschiedenen Plattformen ausgeführt werden können.
- OCI Distributions Specification:

Die Spezifikation standardisiert das Protokoll, das verwendet wird, um Container-Abbilder und andere Artefakte in eine Registry hochzuladen und aus einer Registry herunterzuladen. Dadurch wird sichergestellt, dass verschiedene Container-Werkzeuge und Registry-Implementierungen miteinander kompatibel sind.

### Beispiel für einen Container mit runc
Wir wollen uns nun ein konkretes Beispiel anschauen, wie man einen Container mit Hilfe von `runc`
> **<https://github.com/opencontainers/runc>**
starten kann. `runc` ist dabei ein einfaches Kommandozeilen-Programm, das es ermöglicht, OCI-konforme Container zu starten. Wir verwenden in diesem Fall dieses einfache  Werkzeug, da Sie so ein wenig besser verstehen können, was im Hintergrund passiert.

```{code-block} text
:label: ch3:fig:containerrunc
:caption: Einfaches Beispiel mit runc
## Creating an OCI Bundle
# create the top most bundle directory
mkdir mycontainer
cd mycontainer

# create the rootfs directory
mkdir rootfs

# export busybox via Docker into the rootfs directory
docker export $(docker create busybox) | tar -C rootfs -xvf -

# generate a spec in the format of a config.json
runc spec

## Running Containers
sudo runc run mycontainerid
```

```{code-block} text
:label: ch3:lst:rootfs
:caption: Das Root-Filesystem für unseren Container
drwxr-xr-x 2 root   root    12288 May 19  2023 bin
drwxr-xr-x 4 root   root     4096 Oct 31 11:10 dev
drwxr-xr-x 3 root   root     4096 Oct 31 11:10 etc
drwxr-xr-x 2 nobody nogroup  4096 May 19  2023 home
drwxr-xr-x 2 root   root     4096 May 19  2023 lib
lrwxrwxrwx 1 root   root        3 May 19  2023 lib64 -> lib
drwxr-xr-x 2 root   root     4096 Oct 31 11:10 proc
drwx------ 2 root   root     4096 May 19  2023 root
drwxr-xr-x 2 root   root     4096 Oct 31 11:10 sys
drwxrwxrwt 2 root   root     4096 May 19  2023 tmp
drwxr-xr-x 4 root   root     4096 May 19  2023 usr
drwxr-xr-x 4 root   root     4096 May 19  2023 var


```

Das Beispiel ist in Abbildung {ref}`ch3:fig:containerrunc` dargestellt. Zunächst einmal erstellen wir einen Ordner, in dem wir unseren Container starten wollen und wechseln in diesen. Als nächstes erstellen wir das root-Dateisystem. Dazu erzeugen wir einen Ordner, `rootfs`. In diesen Ordner exportieren wir mithilfe von Docker
ein `busybox`-Dateisystem. [^17]. Dieses Dateisystem hat alle wichtigen Dateien, die ein Root-Dateisystem braucht. Wenn Sie sich den Ordner nach der Erzeugung des Dateisystems ansehen, sieht er wie in Abbildung {ref}`ch3:lst:rootfs` dargestellt aus.  Im nächsten Schritt erzeugen wir eine Standard-Spezifikations-Datei (Spec-Datei), die wir uns im folgenden Abschnitt auch ansehen werden. Als letztes starten wir den Container als Root-Nutzer (daher sudo). Die Container-ID können wir dabei frei wählen. Dieser Container startet dann mit dem Befehl `sh` ein neues Terminal, in dem wir nun weitere Arbeit verrichten können.

### Die Spec-Datei
Wir wollen uns nun ein paar Ausschnitte der Spec-Datei einmal genauer ansehen. Der Anfang ist in Abbildung {ref}`ch3:lst:spec1` dargestellt. Wir zählen nun die einzelnen Punkte und ihre Bedeutung auf:
- `ociVersion`: Beschreibung der OCI-Version, für die die Spec-Datei erzeugt wurde, in diesem Beispiel `1.0.2-dev`.
- `process`: Beschreibung des Prozesses, der im Container gestartet wird:
  - Der `terminal`-Parameter steuert die Ein- und Ausgabe. Hier gibt es zwei Möglichkeiten.
    - *New Terminal*: Erstellt ein neues Pseudo-Terminal, über welches die Ein-und Ausgabe gesteuert wird.
  - *Pass-Through*: Verwendet bereits eingerichtete Dateideskriptoren für Ein- und Ausgaben. Das bedeutet dass die  Ein- und Ausgaben des Containers  direkt in Dateien auf dem Host umgeleitet werden, z.B. in Log-Dateien. Die Ein- und Ausgaben werden ohne Terminal über Pipeline und Dateiumleitung abgewickelt.
  - `user`: Setzen der Benutzer- und Gruppen-ID:
    - `uid`: Benutzer-ID, z. B. `0` (entspricht `root`).
  - `gid`: Gruppen-ID, z. B. `0`.
  - `args`: Startet den Container mit dem angegebenen Befehl, in diesem Beispiel `sh` (öffnet eine Shell-Umgebung).
  - `env`: Legt Umgebungsvariablen für den Container fest:
    - `PATH`: Pfad zu ausführbaren Dateien.
  - `TERM`: Setzt das Terminal auf `xterm`.
  - `cwd`-Argument: Setzt das Arbeitsverzeichnis des Containers auf `/` (Wurzelverzeichnis).
  - Setzen der Berechtigungen (Capabilities), wie im vorherigen Abschnitt beschrieben.
    - `CAP_AUDIT_WRITE`: Erlaubt das Schreiben in das Auditsystem.
  - `CAP_KILL`: Erlaubt das Senden von Signalen an andere Prozesse innerhalb des Containers.
  - `CAP_NET_BIND_SERVICE`: Erlaubt das Binden an Ports unter 1024.
  - `rlimits`-Argument: Setzt Limits, die vom Linux-System verwaltet werden:
    - Beispiel {RLIMIT_NOFILE}: Anzahl der gleichzeitig geöffneten Dateien wird auf 1024 beschränkt.
  - `noNewPrivileges`: Verhindert, dass der Container zusätzliche Rechte erhält oder erbt (erhöht die Sicherheit).
- `root`: Definiert Eigenschaften des Root-Dateisystems:
  - `path`: Pfad (außerhalb des Containers) zum Root-Dateisystem, z. B. `rootfs`.
- `readonly`: Setzt das Dateisystem auf schreibgeschützt (`true`).
- `hostname`: Setzt den Hostnamen des Containers, z. B. `runc`.

```{code-block} text
:label: ch3:lst:spec1
:caption: Erster Ausschnitt aus der Spec-Datei für runc
	"ociVersion": "1.0.2-dev",
	"process": {
		"terminal": true,
		"user": {
			"uid": 0,
			"gid": 0
		},
		"args": [
			"sh"
		],
		"env": [
			"PATH=/usr/local/sbin:/usr/local/bin:\...
                       /usr/sbin:/usr/bin:/sbin:/bin",
			"TERM=xterm"
		],
		"cwd": "/",
		"capabilities": {
			"bounding": [
				"CAP_AUDIT_WRITE",
				"CAP_KILL",
				"CAP_NET_BIND_SERVICE"
			],
			"effective": [
				"CAP_AUDIT_WRITE",
				"CAP_KILL",
				"CAP_NET_BIND_SERVICE"
			],
			"permitted": [
				"CAP_AUDIT_WRITE",
				"CAP_KILL",
				"CAP_NET_BIND_SERVICE"
			],
			"ambient": [
				"CAP_AUDIT_WRITE",
				"CAP_KILL",
				"CAP_NET_BIND_SERVICE"
			]
		},
		"rlimits": [
			{
				"type": "RLIMIT_NOFILE",
				"hard": 1024,
				"soft": 1024
			}
		],
		"noNewPrivileges": true
	},
	"root": {
		"path": "rootfs",
		"readonly": true
	},
	"hostname": "runc",
```

In Abbildung {ref}`ch3:lst:spec2`  ist der nächste Abschnitt der Spec-Datei dargestellt, in dem die Mounts beschrieben werden, die dem Container zur Verfügung stehen sollen.

- `/proc:` Zunächst wird das `/proc`-Dateisystem eingehängt, ein spezieller Dateisystemtyp, der System- und Prozessinformationen bereitstellt.
- `/dev` Anschließend wird ein temporäres (`"type": "tmpfs„) Dateisystem an die Position `/dev` eingehängt. Der `/dev`-Mount stellt sicher, dass dem Container ein eingeschränktes Set von Gerätedateien zur Verfügung steht, ohne Zugriff auf das Host-System zu haben. Die einzelnen Optionen bedeuten dabei:
  - `nosuid`: Setzt das "setuid"-Bit außer Kraft, um Sicherheitsrisiken zu reduzieren.
- `strictatime`: Erzwingt eine genaue Protokollierung der Zugriffszeiten auf Dateien.
- `mode=755`: Legt die Berechtigungen auf 755 fest, sodass der Besitzer volle Rechte (rwx) besitzt, während Gruppe und andere Benutzer nur Lese- und Ausführungsrechte (r-x) haben.
- `size=65536k`: Beschränkt den Speicherplatz auf 64 MB.
- `/dev/devpts`: Eine dieser temporären Gerätedateien ist der folgende `devpts` Mount, welches virtuelle Terminal-Dateien bereitstellt.

In der eigentlichen Spec-Datei folgen hier noch weitere Mount-Punkte, die jedoch aus Platzgründen nicht weiter behandelt werden – das Prinzip sollte an dieser Stelle klar sein.

```{code-block} text
:label: ch3:lst:spec2
:caption: Zweiter Ausschnitt aus der Spec-Datei für runc
	"mounts": [
		{
			"destination": "/proc",
			"type": "proc",
			"source": "proc"
		},
		{
			"destination": "/dev",
			"type": "tmpfs",
			"source": "tmpfs",
			"options": [
				"nosuid",
				"strictatime",
				"mode=755",
				"size=65536k"
			]
		},
		{
			"destination": "/dev/pts",
			"type": "devpts",
			"source": "devpts",
			"options": [
				"nosuid",
				"noexec",
				"newinstance",
				"ptmxmode=0666",
				"mode=0620",
				"gid=5"
			]
		},

	],

```

Wir wollen uns stattdessen noch den letzten Teil der Spec-Datei anschauen, da auch diese noch einige interessante Aspekte, welche sie an den vorherigen Kapiteln kennen sollten, aufgreift.   Diese Linux-Spezifischen Einstellungen sind in Abbildung {ref}`ch3:lst:spec3` dargestellt.
- `linux` Mit `linux` beginnen Linux-Spezifische Einstellungen. Die OCI-Spezifikation bietet hier auch Parameter für andere Betriebssysteme an.
- `devices`: steuert den Zugriff auf Geräte.
  - `allow:`  Da in diesem Fall `allow`  auf `false` gesetzt ist, wird der Zugriff auf alle Geräte im Container standardmäßig verweigert.
- `access:` Die Option `access` gibt an, dass Lese- (r), Schreib- (w) und Verwaltungsrechte (m) auf alle Geräte außerhalb des Containers verweigert werden.
- `namespaces` definiert die Namespaces, die für den Prozess im Container neu erzeugt werden sollen.
- `maskedPaths` definiert Pfade, die im Container maskiert sind, sodass der Zugriff darauf gesperrt ist.
- `readonlyPaths` markiert Pfade, die im Container zwar gelesen, nicht aber verändert werden können.

```{code-block} text
:label: ch3:lst:spec3
:caption: Dritter Ausschnitt aus der Spec-Datei für runc
	"linux": {
		"resources": {
			"devices": [
				{
					"allow": false,
					"access": "rwm"
				}
			]
		},
		"namespaces": [
			{
				"type": "pid"
			},
			{
				"type": "network"
			},
			{
				"type": "ipc"
			},
			{
				"type": "uts"
			},
			{
				"type": "mount"
			},
			{
				"type": "cgroup"
			}
		],
		"maskedPaths": [
			"/proc/acpi",
			"/proc/asound",
			"/proc/kcore",
			"/proc/keys",
			"/proc/latency_stats",
			"/proc/timer_list",
			"/proc/timer_stats",
			"/proc/sched_debug",
			"/sys/firmware",
			"/proc/scsi"
		],
		"readonlyPaths": [
			"/proc/bus",
			"/proc/fs",
			"/proc/irq",
			"/proc/sys",
			"/proc/sysrq-trigger"
		]
	}
}

```

Durch dieses Spec-Datei wird der Container, den Sie verwenden, definiert. Wird er gestartet, startet er eine virtuelle Konsole, in der sie weitere Befehle eingeben können.  Eine detaillierte  Beschreibung der  Spezifikation finden sie im Git-Repository der OCI Spezifikation. [^18]

## Secure Container
Zum Abschluss dieses Kapitels wollen wir uns mit sogenannten Secure-Containern befassen, die eine weitere Sicherheitsstufe auf klassische Container bringen.

Eines der größten Risiken bei Containern ist, dass sie – wie wir bereits besprochen haben– den gleichen Kernel wie die der Host (und wie alle anderen Container auf dem gleichen System) verwenden.
Dies bringt drei wesentliche Sicherheitsherausforderungen mit sich: Isolierung von Schwachstellen, Ressourceneinschränkung und Schutz sensibler Daten.

Container-Technologien sind nicht für die vollständige Abschottung (Sandboxing) konzipiert und können daher Schwachstellen nicht isolieren. Wenn der Kernel also Schwachstellen aufweist, kann ein Angreifer diese leicht aus dem Container heraus nutzen, um den Host-Kernel anzugreifen. Container, die auf einem gemeinsam genutzten Kernel laufen, sind daher anfällig für Kernel-Schwachstellen.

Container teilen sich die Hardware-Ressourcen (auch physische Ressourcen genannt) des Host-Systems. Daher ist es entscheidend, die Nutzung dieser physischen Ressourcen für jeden Container zu beschränken und zu begrenzen, wofür – wie gesagt –  Cgroups verwendet werden können. Abgesehen von physischen Ressourcen werden jedoch auch Kernel-Variablen und Datenstrukturen zwischen nativen Containern geteilt. Diese Kernel-Variablen und Datenstruktur-Instanzen werden als abstrakte Ressourcen bezeichnet. Im Vergleich zu physischen Ressourcen sind abstrakte Ressourcen weiter verbreitet, aber weniger gut geschützt.

Neben Kernel-Schwachstellen und Schwächen bei der Ressourceneinschränkung kann der gemeinsame Kernel auch sensible Informationen offenlegen, was zu Datenschutzverletzungen führen kann. So gibt der Kernel Informationen über Pseudo-Dateisysteme wie `/proc` und `/sys` preis. Basierend auf diesen Lecks konnte demonstriert werden, dass ein Angreifer einen „Synergistic Power Attack“ starten kann, der die Zuverlässigkeit von Rechenzentren beeinträchtigen könnte. {cite}`ContainerSec`

Aus diesem Grund gibt es sogenannte *sichere/secure * Container, die diesen Sicherheitsrisiko entgegenzuwirken. Wir wollen im Folgenden *gvisor*, *Kata-Container* und *Nabla-Container* vorstellen, da diese jeweils unterschiedliche Konzepte zur Lösungen bieten.

### gVisor
Googles gVisor implementiert einen *Userspace-Kernel* namens *Sentry*. Ein Userspace-Kernel bedeutet in diesem Fall, dass der Kernel in keinem privilegierten Modus läuft, sondern im Nutzermodus.  Alle Systemaufrufe, die von einer Anwendung in einem gVisor-Container gemacht werden, werden an Sentry umgeleitet, welches die meisten Systemaufruf-Funktionen selbst implementiert[^19] und nur für einen kleinen Teil direkt mit dem Kernel des Hosts interagiert. Der Aufbau ist in Abbildung {ref}`ch3:fig:gvisor` dargestellt.

Sentry verwendet dazu ohne Netzwerkfunktionalität nur ca. 53 Host-Systemaufrufe, um seine Operationen zu unterstützen; mit aktivierter Netzwerkfunktionalität werden deutlich mehr benötigt. Dies verhindert, dass die Anwendung direkt über Systemaufrufe mit dem Host interagieren kann. gVisor unterstützt dafür mehrere sogenannte *Plattformen* zur Umleitung von Systemaufrufen: Historisch wurde dafür der *ptrace*-Modus verwendet, der jedoch aufgrund seines hohen Kontextwechsel-Overheads mittlerweile als veraltet gilt und schrittweise entfernt wird. Standardmäßig verwendet gVisor seit Mitte 2023 stattdessen die Plattform *Systrap*, die mithilfe von `seccomp-bpf` Systemaufrufe per `SIGSYS`-Signal an Sentry umleitet, ohne dabei auf Hardware-Virtualisierung angewiesen zu sein. Alternativ existiert weiterhin die *KVM*-Plattform, bei der KVM genutzt wird, damit Sentry gleichzeitig als Gast-Kernel und als eigener Virtual-Machine-Monitor fungiert; diese Variante bietet auf Bare-Metal-Hosts die beste Leistung, funktioniert jedoch nicht innerhalb verschachtelter Virtualisierung oder ohne entsprechende Hardware-Unterstützung.

gVisor startet mit jedem Container auch einen *Gofer*-Prozess, der Sentry Zugriff auf die Ressourcen des Dateisystems gewährt. Wenn also aus dem Container auf eine Datei zugegriffen werden soll,  werden diese Aufrufe von Sentry an Gofer weitergeleitet. Dadurch kann ein kompromittierter *Sentry-Prozess* keine Dateien direkt lesen oder schreiben.

gVisor verfügt zusätzlich noch über einen eigenen Userspace-Netzwerkstack, der in Go geschrieben ist und `netstack` genannt wird. Sentry verwendet netstack, um fast alle Netzwerkfunktionen zu verwalten, einschließlich des TCP-Verbindungsstatus, Kontrollnachrichten und der Paketassemblierung, anstatt auf Kernel-Code zurückzugreifen.

:::{figure} Bilder/gvisor_shema.drawio.pdf
:label: ch3:fig:gvisor

Aufbau von gVisor
:::

Durch diesen Aufbau von gVisor wird verhindert, dass ein Container direkten Zugriff auf das Betriebssystem über Systemaufrufe erhält, was die Sicherheit erhöht.
### Kata-Container

:::{figure} Bilder/KataOnLinux.drawio.pdf
:width: 80%
:label: ch3:fig:kata

Kata-Container unter Linux
:::

Kata Container sind eigentlich keine Container in dem Sinne, wie wir sie hier im Kurs kennengelernt haben,  sondern eine leichtgewichtige systembasierte  virtuelle Maschine, die hochoptimiert für das Ausführen von Containern ist. Wie in Abbildung {ref}`ch3:fig:kata` dargestellt, laufen Kata-Container  in einer virtuellen Maschine.

Die einzelnen Virtuellen Maschinen und der genaue Aufbau des Kata-Systems mit seinen einzelnen Komponenten ist in Abbildung {ref}`ch3:fig:kata2` dargestellt.  Jede virtuelle Maschine führt einen Kata-Agenten und einen Container aus. Deswegen haben wir es hier eigentlich mit einer systembasierten virtuellen Maschine plus Container zu tun. Was jedoch Kata ausmacht ist, dass es OCI-kompatibel ist. Seit Version 4.0 (2025) setzt das Projekt zudem verstärkt auf eine in Rust geschriebene Runtime-Implementierung (`runtime-rs`), die die ursprüngliche Go-Implementierung schrittweise ablöst.

:::{figure} Bilder/KataShim.drawio.pdf
:label: ch3:fig:kata2

Das Kata System
:::

Die Kata-Laufzeitumgebung ist dafür verantwortlich, alle Befehle gemäß der OCI-Laufzeitspezifikation zu verarbeiten und den passenden Shim-Prozess zu starten. Ein Shim ist eine kleine Software-Komponente, die als Vermittler oder Brücke zwischen zwei Systemen oder Software-Schichten fungiert. In aktuellen Kata-Versionen übernimmt dies der sogenannte `containerd-shim-kata-v2` (kurz *shimv2*), der pro Sandbox als eine einzige Instanz läuft – anders als in frühen Kata-Versionen, die dafür separate Kata-Shim- und Kata-Proxy-Prozesse pro Container benötigten. shimv2 ist dafür verantwortlich, die Kommunikation zwischen der Kata-Runtime auf dem Host und dem Agenten innerhalb der virtuellen Maschine, in der der Container läuft, zu vermitteln. Dieser Agent läuft außerhalb des Containers, jedoch innerhalb der virtuellen Maschine.

Die Kata-Runtime auf dem Host verwendet das `ttRPC`-Protokoll – ein von Kata entwickeltes, ressourcenschonenderes Pendant zu gRPC –, um mit dem Agenten zu kommunizieren und Anweisungen an den Container in der virtuellen Maschine zu senden. Die Hot-Plugging-Funktion ermöglicht es der VM, mit minimalen Ressourcen (wie CPU, Speicher, virtio block) zu starten und bei Bedarf später weitere Ressourcen hinzuzufügen.
Da in Kata jeder Container in einer virtuellen Maschine läuft, greifen die Container nicht auf den Kernel des Host-Systems zu.

### Nabla Container

> **Historisches Projekt, nicht mehr aktiv weiterentwickelt**

Nabla-Container sind ein von IBM initiiertes Forschungsprojekt, das seit etwa 2019 nicht mehr aktiv weiterentwickelt wird. Wir stellen den Ansatz dennoch vor, da er ein drittes, eigenständiges Konzept für sichere Container illustriert. Auch Nabla-Container verwenden eine Art systembasierter virtueller Maschine, die jedoch einen sogenannten *Unikernel* verwendet.  Ein Unikernel ist ein spezialisiertes Betriebssystem, das eine Anwendung und nur die minimal notwendigen Kernel-Komponenten enthält, um diese Anwendung direkt auf einem Hypervisor auszuführen. Man spricht hier auch von "Betriebssystem-Bibliothek", da das Betriebssystem wie eine Bibliothek in die Applikation eingebunden wird und eine große Binärdatei generiert. Anstelle eines vollwertigen Betriebssystems enthält ein Unikernel nur die Teile, die für eine bestimmte Anwendung erforderlich sind, wodurch das gesamte System sehr leichtgewichtig und effizient wird.

:::{figure} Bilder/Nabla.drawio.pdf
:width: 50%
:label: ch3:fig:nabla

Nabla-Container Komponeneten
:::

Darüber hinaus kann das Ausführen von Unikernel-Prozessen in einem dedizierten virtuellen Maschinen Monitor (Nabla Tender) den Hardwarebedarf reduzieren und die Verwendung von Standardwerkzeuge für Prozess-Debugging und -Management ermöglichen. Tender fängt die Hypercalls ab, die von den Unikernels an den Hypervisor gesendet werden, und konvertiert diese in Systemaufrufe. Die Linux Seccomp-Policy verhindert dabei alle anderen Systemaufrufe, die Tender nicht benötigt.

Nabla setzt dabei, wie in Abbildung {ref}`ch3:fig:nabla` dargestellt, auf Solo5 auf. Solo5 bietet eine öffentliche API, die speziell darauf ausgelegt ist, Unikernel-native Anwendungen einfach zu unterstützen. Diese API erleichtert es, bestehende und neue Unikernels an Solo5 anzupassen, so dass sich Nabla in der Theorie einfach um weitere Unikernel erweitern lassen sollte.

Nabla stellt außerdem die Nabla-Runtime RunNC bereit, die dem Open Container Initiative (OCI)-Standard entspricht. Aufgrund der unterschiedlichen Dateisysteme zwischen Unikernels und traditionellen Containern entsprechen Nabla-Images jedoch nicht der OCI-Imagespezifikation, sodass z.B. andere OCI-Images nicht mit RunNC kompatibel sind.

## Abschließendes Beispiel: LXC
Zum Abschluss dieses Kapitels wollen wir die bisher einzeln vorgestellten Bausteine – Namespaces, Cgroups, Capabilities, Seccomp und LSMs – noch einmal im Zusammenspiel betrachten. Dazu eignet sich *LXC (Linux Containers)*
> **<https://linuxcontainers.org/lxc/>**
besonders gut: Es ist eines der ältesten Container-Werkzeuge für Linux und setzt, anders als das zuvor gezeigte `runc`-Beispiel mit seiner einzelnen `config.json`, sehr unmittelbar auf den einzelnen von uns besprochenen Kernel-Mechanismen auf, die über mehrere separate Konfigurationsoptionen gesteuert werden. Statt eines einzelnen Anwendungsprozesses (*Application-Container*, wie bei `runc` oder Docker) startet LXC dabei meist einen vollständigen Init-Prozess im Container und wird daher oft als *System-Container* bezeichnet – historisch war LXC übrigens auch die ursprüngliche Grundlage, auf der Docker aufgebaut war, bevor Docker auf `libcontainer`/`runc` wechselte.

> **Grundlegende Kommandos**

```{code-block} text
:label: ch3:fig:lxccommands
:caption: Grundlegende LXC-Kommandos
# Erzeugt einen neuen Container samt rootfs
# (hier: Debian Bookworm, per Template heruntergeladen)
lxc-create -n mycontainer -t download \
    -- -d debian -r bookworm -a amd64

# Startet den Container im Hintergrund
lxc-start -n mycontainer -d

# Zeigt laufende Container inkl. IP, Speicher-
# und CPU-Auslastung an
lxc-ls -f

# Tritt einem laufenden Container bei (setns())
lxc-attach -n mycontainer

# Stoppt den Container wieder
lxc-stop -n mycontainer
```

Abbildung {ref}`ch3:fig:lxccommands` zeigt den grundlegenden Lebenszyklus eines LXC-Containers. `lxc-create` legt, ganz analog zu unserem `runc`-Beispiel, ein Root-Dateisystem an – hier jedoch komfortabel über ein *Template*, das ein fertiges Basis-Image herunterlädt, statt es wie zuvor manuell über `docker export` zu erzeugen. `lxc-start` erzeugt anschließend die konfigurierten Namespaces, führt `pivot_root` auf das neue Root-Dateisystem aus und startet darin einen Init-Prozess. `lxc-attach` nutzt den in Abschnitt {ref}`ch3:sec:mountns` vorgestellten Systemaufruf `setns()`, um einer laufenden Shell den Beitritt zu den Namespaces des Containers zu ermöglichen, ohne selbst über `clone()` erzeugt worden zu sein.

> **Die Konfigurationsdatei**

Interessanter als die Kommandos selbst ist die Konfigurationsdatei eines Containers (`config`), da sie sehr direkt zeigt, wie die einzelnen in diesem Kapitel behandelten Mechanismen konfiguriert werden. Ein typischer Ausschnitt ist in Abbildung {ref}`ch3:lst:lxcconfig` dargestellt.

```{code-block} text
:label: ch3:lst:lxcconfig
:caption: Ausschnitt aus einer LXC-Konfigurationsdatei
lxc.uts.name = mycontainer

lxc.net.0.type = veth
lxc.net.0.link = lxcbr0
lxc.net.0.flags = up

lxc.rootfs.path = dir:/var/lib/lxc/mycontainer/rootfs

lxc.idmap = u 0 100000 65536
lxc.idmap = g 0 100000 65536

lxc.cgroup2.cpu.max = 50000 100000
lxc.cgroup2.memory.max = 512M

lxc.cap.drop = sys_module sys_time mac_admin mac_override

lxc.apparmor.profile = generated
lxc.seccomp.profile = /usr/share/lxc/config/common.seccomp
```

Gehen wir die einzelnen Zeilen durch und ordnen sie den entsprechenden Abschnitten dieses Kapitels zu:
- `lxc.uts.name`: Setzt den Hostnamen, den der Container im eigenen *UTS-Namespace* sieht – genau der Mechanismus, den wir am Beispiel von `gethostname()` erläutert haben.
- `lxc.net.0.type = veth`: Erzeugt für den *Network-Namespace* des Containers ein virtuelles Ethernet-Paar (*veth*), dessen eines Ende im Container und dessen anderes Ende (`lxc.net.0.link`) an eine Bridge auf dem Host (`lxcbr0`) angebunden wird – exakt das veth-Konzept, das wir im Abschnitt zum Network-Namespace beschrieben haben.
- `lxc.rootfs.path`: Verweist auf das Root-Dateisystem des Containers, das per `pivot_root` innerhalb des neuen *Mount-Namespaces* eingehängt wird.
- `lxc.idmap`: Die *UID/GID-Abbildungstabelle* des *User-Namespaces*. Die Zeile `u 0 100000 65536` sorgt dafür, dass die UIDs $0$ bis $65535$ im Container auf die UIDs $100000$ bis $165535$ auf dem Host abgebildet werden – Root im Container (UID $0$) ist also auf dem Host lediglich ein unprivilegierter Benutzer. Dies ist genau die Abbildungstabelle, die wir im Abschnitt zum User-Namespace besprochen haben.
- `lxc.cgroup2.cpu.max`: Setzt über die *CPU-Cgroup* (Cgroup v2) ein Zeitbudget. Der Wert `50000 100000` bedeutet, dass der Container innerhalb einer Periode von $100000\,\mu s$ höchstens $50000\,\mu s$ CPU-Zeit erhält, also maximal die Hälfte einer CPU – die Datei `cpu.max`, die wir bereits im Abschnitt zur CPU-Cgroup kennengelernt haben.
- `lxc.cgroup2.memory.max`: Begrenzt über die zugehörige Speicher-Cgroup den maximal nutzbaren Arbeitsspeicher auf $512\,\text{MB}$.
- `lxc.cap.drop`: Entfernt einzelne *Capabilities* (hier u.a. `CAP_SYS_MODULE` und `CAP_SYS_TIME`) aus dem Bounding-Set des Containers, sodass selbst ein Root-Prozess im Container diese privilegierten Operationen nicht mehr ausführen kann.
- `lxc.apparmor.profile` und `lxc.seccomp.profile`: Aktivieren zusätzlich ein *AppArmor*-Profil sowie ein *Seccomp*-Profil, welches die dem Container erlaubten Systemaufrufe auf eine sinnvolle Teilmenge einschränkt – die beiden letzten Verteidigungsschichten, die wir in diesem Kapitel besprochen haben.

> **Container-Runtimes im Überblick**

In der Praxis rufen Nutzerinnen und Nutzer selten `lxc-create` oder `runc` direkt auf, sondern eines der Werkzeuge, die darauf aufbauen. Docker nutzt intern `containerd` als sogenannte *High-Level-Runtime*, die sich um Images, Netzwerke und Volumes kümmert, für das eigentliche Erzeugen des isolierten Prozesses jedoch auf eine *Low-Level-Runtime* wie `runc` zurückgreift. Kubernetes verwendet mit dem *Container Runtime Interface (CRI)* eine standardisierte Schnittstelle, über die `containerd` oder `CRI-O` als Runtime eingebunden werden – auch sie delegieren letztlich an `runc` oder das in `C` geschriebene, schlankere `crun`. *Podman* verfolgt einen zu Docker vergleichbaren Ansatz, kommt aber ohne dauerhaft laufenden Daemon aus. *LXD* bzw. dessen Nachfolger *Incus* setzen dagegen, wie das eben gezeigte Beispiel, auf LXC auf und positionieren sich bewusst als Alternative für System- statt Application-Container. So unterschiedlich diese Werkzeuge in Zielsetzung und Bedienung auch sind: Unter der Haube setzen praktisch alle auf dieselben Namespace-, Cgroup-, Capability- und Seccomp-Mechanismen auf, die wir in diesem Kapitel besprochen haben.

Man sieht an diesem Beispiel sehr schön, dass ein Container letztlich nichts anderes ist als ein gewöhnlicher Linux-Prozess, dem über genau die in diesem Kapitel vorgestellten Mechanismen – Namespaces zur Isolierung der Sichtbarkeit, Cgroups zur Begrenzung der Ressourcen, Capabilities zur feingranularen Rechteverwaltung sowie Seccomp und LSMs zur Einschränkung der Systemaufruf- und Zugriffsoberfläche – eine eigene, isolierte Umgebung gegeben wird. Ob dies, wie bei `runc`, über eine einzelne OCI-Spezifikationsdatei geschieht, oder, wie bei LXC, über eine Reihe benannter Konfigurationsoptionen: Die zugrunde liegenden Bausteine des Linux-Kernels sind dieselben, die wir in diesem Kapitel im Detail kennengelernt haben.

[^1]: root, engl: Wurzel
[^2]: man kann es auch anders Ausdrücken: In Linux ist alles eine Datei, daher wird alles als Datei dargestellt
[^3]: Jail: engl. Gefängnis
[^4]: PID, engl: Prozess Identifier
[^5]: Ein Daemon (auch Dämon genannt) ist in der Informatik ein Hintergrundprozess, der kontinuierlich im Hintergrund läuft und auf bestimmte Ereignisse oder Anforderungen wartet, ohne direkten Benutzerzugriff.
[^6]: Ein Trace-Programm ist eine Methode, um die Ausführung eines Programms oder Systems nachzuverfolgen und aufzuzeichnen. Solche Programme werden oft für Debugging, Leistungsanalysen oder das Verständnis von Programmausführungen eingesetzt.
[^7]: UID: User Identifier
[^8]: GID: Group Itentifier
[^9]: Root-Rechte bezeichnen die höchsten Berechtigungen, die ein Benutzer auf einem Unix- oder Linux-basierten Betriebssystem haben kann. Der Benutzer, der diese Rechte besitzt, wird als "Root-Benutzer" oder einfach "Root" oder Superuser  bezeichnet. Root-Rechte ermöglichen es einem Benutzer, nahezu uneingeschränkt auf alle Ressourcen und Einstellungen des Systems zuzugreifen und diese zu ändern.
[^10]: Ein Loopback-Interface ist ein virtuelles Netzwerk-Interface, das verwendet wird, um eine Verbindung zu sich selbst herzustellen.
[^11]: UTS: Unix Time Sharing
[^12]: NIS: Network Information System
[^13]: Fork: Erzeugung neuer Prozesse
[^14]: Eine Fork-Bombe ist eine Art von Denial-of-Service-Angriff (DoS) in einem Betriebssystem, bei dem ein Prozess kontinuierlich neue Prozesse erzeugt, die wiederum weitere Prozesse erstellen. Dies führt zu einer exponentiellen Zunahme der Prozessanzahl, bis die Systemressourcen (z. B. maximale Prozessanzahl oder Arbeitsspeicher) erschöpft sind.
[^15]: der Linux-Kernel unterscheidet nicht zwischen Prozessen und Threads.
[^16]: Wenn der Prozess mit `execve()` erzeugt wird, erbt er nicht alle Capabilities des Elternprozesses – aber das ist ein anderes Thema.
[^17]: BusyBox ist ein Computerprogramm, das verschiedene elementare Standard-Unix-Dienstprogramme in einem Programm vereint.
[^18]: <https://github.com/opencontainers/runtime-spec/blob/main/spec.md>
[^19]: Laut offizieller Dokumentation werden derzeit (Stand 2025) für x86-64 277 der 351 Linux-Systemaufrufe von gVisor unterstützt: <https://gvisor.dev/docs/user_guide/compatibility/linux/amd64/>
