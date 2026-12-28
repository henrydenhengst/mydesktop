# Omarchy installeren met versleutelde SSD en data-HDD

> **Let op:** maak eerst een back-up van alle belangrijke data.
> De SSD wordt tijdens de installatie volledig gewist.

## 1. Installatiemedium maken

Zet de gewone Omarchy-ISO op een USB-stick met **balenaEtcher** of **caligula**.

## 2. BIOS-instellingen

- Zet **Secure Boot** uit.
- Laat **TPM 2.0** aan staan.

## 3. Installeren

Start van de USB-stick, kies **full-disk install** en selecteer de SSD.
De SSD wordt gewist en blijft versleuteld.

## 4. HDD opzoeken

Na de eerste start zoek je de HDD op:

```bash
lsblk -f
```

## 5. HDD voorbereiden

- Staat er al data op in **ext4**, sla formatteren dan over.
- Is de schijf leeg, maak dan een partitie en formatteer die.

Vervang `sdX1` door de juiste partitie, want dit wist alles erop:

```bash
sudo mkfs.ext4 -L data /dev/sdX1
```

## 6. HDD vast koppelen aan /data

```bash
sudo mkdir /data
echo 'LABEL=data /data ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload && sudo mount -a
sudo chown $USER:$USER /data
```

### Bijzonderheden

- Gebruik je een bestaande schijf **zonder** het label `data`,
  zet dan `UUID=…` (uit `lsblk -f`) in `/etc/fstab` in plaats van `LABEL=data`.
- De `chown` geldt voor een nieuwe, lege schijf.

## 7. Schermen instellen

Zet de schermen links en rechts goed via het **monitorpaneel in de bovenbalk**.

## Overzicht

| Schijf | Versleuteld | Gebruik |
| --- | --- | --- |
| SSD | Ja (via full-disk install) | Besturingssysteem |
| HDD | Nee | Data, gekoppeld aan `/data` |

## Als het anders ligt

Heeft de HDD nog geen partitie, of staat er **NTFS** op?
Plak dan de uitvoer van `lsblk -f`, dan volgen de juiste regels.