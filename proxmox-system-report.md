# Proxmox System Report Generator

Bash-Skript, das einen Systembericht für einen Proxmox-VE-Host erzeugt: Host und OS, Netzwerk, Cluster, VMs und Container, Storage, Hardware, Dienste und Backup-Jobs. Ausgabe ist Markdown, mit installiertem `pandoc` zusätzlich HTML.

Das ältere `proxmox-report.sh` mit reiner Textausgabe liegt weiterhin im Repository.

## Voraussetzungen

- Proxmox VE 7.x oder 8.x
- Root-Zugriff auf dem Host
- Bash
- `pandoc` optional für HTML
- `bc` für Prozentwerte im Markdown-Report

## Installation

Direkt herunterladen:

```bash
wget https://raw.githubusercontent.com/sambila/proxmox-system-report/main/proxmox-report-md.sh
chmod +x proxmox-report-md.sh
```

Oder klonen:

```bash
git clone https://github.com/sambila/proxmox-system-report.git
cd proxmox-system-report
chmod +x proxmox-report-md.sh
```

Oder systemweit installieren:

```bash
git clone https://github.com/sambila/proxmox-system-report.git
cd proxmox-system-report
sudo ./install.sh
```

`install.sh` legt das Skript unter `/usr/local/bin/proxmox-report` ab und kopiert `report.css` nach `/usr/local/share/proxmox-report/`.

## Verwendung

```bash
./proxmox-report-md.sh
# oder systemweit
proxmox-report
```

Der Report landet als `proxmox_report_<hostname>_<datum>.md` im aktuellen Verzeichnis.

Cron, täglich um 2 Uhr:

```cron
0 2 * * * /usr/local/bin/proxmox-report > /dev/null 2>&1
```

Eigener Ablageort über einen kleinen Wrapper:

```bash
#!/bin/bash
REPORT_DIR="/var/log/proxmox-reports"
mkdir -p "$REPORT_DIR"
cd "$REPORT_DIR"
/usr/local/bin/proxmox-report
```

## Inhalt des Reports

- Hostname, FQDN, OS, Kernel, Uptime
- Netzwerk: Interfaces, IP-Adressen, Routing, offene Ports
- Proxmox: Version, Cluster-Status, Node-Konfiguration
- VMs (QEMU/KVM) und Container (LXC), inklusive Netzwerk
- Storage-Pools, ZFS-Pools, LVM-Volumes
- CPU, RAM, Festplatten, Load
- Status der Proxmox-Dienste
- Backup-Jobs aus `/etc/pve/vzdump.cron`

Ein Beispiel steht in [examples/sample-output.md](examples/sample-output.md).

## Anpassen

Der Dateiname wird am Anfang des Skripts gesetzt:

```bash
REPORT_FILE="proxmox_report_$(hostname)_$(date +%Y%m%d_%H%M%S).md"
```

Neue Abschnitte lassen sich mit den vorhandenen Hilfsfunktionen ergänzen:

```bash
print_header "Backup-Status"
vzdump list >> "$REPORT_FILE"
```

## Lizenz

MIT, siehe [LICENSE](LICENSE).

## Haftung

Das Skript wird ohne Gewähr bereitgestellt. Es liest Systemdaten und schreibt nur die Reportdatei.
