# Omarchy installeren: SSD en HDD (/home) versleuteld

Platform & Technology

""Linux" (https://img.shields.io/badge/OS-Linux-FCC624?logo=linux&logoColor=black)" (https://www.linux.org/)
""Omarchy" (https://img.shields.io/badge/Desktop-Omarchy-1793D1?logo=archlinux&logoColor=white)" (https://omarchy.org/)
""Arch Linux" (https://img.shields.io/badge/Base-Arch%20Linux-1793D1?logo=archlinux&logoColor=white)" (https://archlinux.org/)
""Btrfs" (https://img.shields.io/badge/Filesystem-Btrfs-3584E4)" (https://btrfs.readthedocs.io/)
""LUKS2" (https://img.shields.io/badge/Encryption-LUKS2-4B8BBE)" (https://gitlab.com/cryptsetup/cryptsetup)
""ext4" (https://img.shields.io/badge/Data-ext4-6C8EBF)" (https://www.kernel.org/)
""Bash" (https://img.shields.io/badge/Shell-Bash-4EAA25?logo=gnubash&logoColor=white)" (https://www.gnu.org/software/bash/)
""systemd" (https://img.shields.io/badge/Init-systemd-333333?logo=systemd&logoColor=white)" (https://systemd.io/)

Storage Layout

"SSD" (https://img.shields.io/badge/System-SSD-2B7BBB)
"HDD" (https://img.shields.io/badge/Home-HDD-3E8E41)
"LUKS" (https://img.shields.io/badge/Encryption-Full%20Disk-6A5ACD)
"Automatic Unlock" (https://img.shields.io/badge/Unlock-Automatic-success)

## Uitgangspunten
- SSD: systeem, versleuteld (LUKS)
- HDD: `/home`, ext4, versleuteld (LUKS)
- De HDD ontgrendelt automatisch met een sleutelbestand op de SSD
- Voorbeelden: SSD = `/dev/sda`, HDD = `/dev/sdb` (altijd controleren)
- Een NVMe-schijf heet `/dev/nvme0n1`

> **Waarschuwing:** beide schijven worden gewist. Maak eerst een back-up.

## 1. Voorbereiding
1. Download de Omarchy-ISO.
2. Zet de ISO op een USB-stick (balenaEtcher of caligula).
3. BIOS/UEFI: Secure Boot **uit**, TPM 2.0 **aan**.

## 2. Installatie
1. Start op van de USB-stick.
2. Kies **full-disk install**.
3. Selecteer de **SSD**.
4. Rond de vragen af en herstart.

## 3. Schijven controleren
```bash
lsblk -o NAME,SIZE,MODEL,ROTA,MOUNTPOINTS
```
`ROTA 1` is de HDD. Pas hieronder `/dev/sdb` aan als dat nodig is.

## 4. /home verhuizen naar de HDD
Voer dit **alleen uit als /home nog op de SSD staat**.
Druk op `Ctrl+Alt+F3` en log in. Voer de regels één voor één uit
en stop bij een foutmelding.

### 4.1 Grafische sessie stoppen
```bash
sudo systemctl stop sddm # of
sudo systemctl stop display-manager # en
systemctl status display-manager
```

### 4.2 HDD versleutelen en formatteren
**Dit wist de hele HDD.**
```bash
sudo wipefs -a /dev/sdb
sudo parted -s /dev/sdb mklabel gpt mkpart home 1MiB 100%

# kies een sterk herstelwachtwoord en bewaar het goed
sudo cryptsetup luksFormat /dev/sdb1

# sleutelbestand voor automatisch ontgrendelen
sudo mkdir -p /etc/cryptsetup-keys.d
sudo dd if=/dev/urandom of=/etc/cryptsetup-keys.d/home.key bs=64 count=1
sudo chmod 600 /etc/cryptsetup-keys.d/home.key
sudo cryptsetup luksAddKey /dev/sdb1 /etc/cryptsetup-keys.d/home.key

sudo cryptsetup open /dev/sdb1 home --key-file /etc/cryptsetup-keys.d/home.key
sudo mkfs.ext4 -L home /dev/mapper/home
```

### 4.3 Gegevens kopiëren
```bash
sudo mount /dev/mapper/home /mnt
sudo rsync -aHAX --numeric-ids --exclude=.snapshots /home/ /mnt/
```

### 4.4 crypttab en fstab aanpassen
```bash
echo "home UUID=$(sudo cryptsetup luksUUID /dev/sdb1) /etc/cryptsetup-keys.d/home.key luks" | sudo tee -a /etc/crypttab

sudo cp /etc/fstab /etc/fstab.bak
sudo sed -i '/^[^#].*[[:space:]]\/home[[:space:]]/s/^/#/' /etc/fstab
echo "/dev/mapper/home /home ext4 defaults,noatime 0 2" | sudo tee -a /etc/fstab

sudo umount /mnt
sudo findmnt --verify
```

### 4.5 Herstarten en controleren
```bash
sudo reboot
```
Daarna:
```bash
findmnt /home
```
De bron moet `/dev/mapper/home` zijn.

## 5. Twee schermen
Zet de positie (links/rechts), resolutie (1920x1080) en
verversingssnelheid via het monitorpaneel in de bovenbalk.

## Herstel als het systeem niet meer start
Start van een live-USB. Controleer met `lsblk -f` welke partitie
de LUKS-partitie van de SSD is (hier `/dev/sda2`).
```bash
sudo cryptsetup open /dev/sda2 root
sudo mount -o subvol=@ /dev/mapper/root /mnt
sudo cp /mnt/etc/fstab.bak /mnt/etc/fstab
sudo umount /mnt
sudo reboot
```

## Aandachtspunten
- Bewaar het herstelwachtwoord van de HDD buiten deze pc. Zonder
  sleutelbestand (bijv. bij een kapotte SSD) heb je het nodig.
- Apps starten trager doordat `/home` op de HDD staat.
- De oude `/home` blijft als reservekopie op de SSD staan.
- Snapshots van het systeem zijn geen back-up van `/home`.

## Aanbevelingen

Onderstaande verbeteringen worden aanbevolen voordat de installatiehandleiding als versie 1.0 wordt gepubliceerd.

1. Schijfidentificatie en veiligheid

- Gebruik "/dev/disk/by-id/" voor betrouwbare identificatie van de HDD.
- Toon vóór destructieve opdrachten het schijfmodel, serienummer, formaat en UUID.
- Controleer expliciet dat de geselecteerde HDD niet de systeem-SSD is.
- Voorkom dat USB-schijven per ongeluk worden geselecteerd.
- Vraag expliciete bevestiging voordat een schijf wordt gewist.

2. Compatibiliteit met Omarchy

- Maak de procedure onafhankelijk van SDDM of greetd.
- Gebruik "systemctl stop display-manager" om de actieve displaymanager te stoppen.
- Vermeld de Omarchy-versie waarop de procedure getest is.
- Controleer de actuele schijfindeling en Btrfs-subvolumes voordat herstelcommando's worden uitgevoerd.

3. LUKS2 en sleutelbeheer

- Leg expliciet vast dat de HDD met LUKS2 wordt versleuteld.
- Maak het sleutelbestand aan met "umask 077".
- Controleer de eigenaar en toegangsrechten van het sleutelbestand.
- Bewaar het herstelwachtwoord buiten de computer.
- Controleer of het sleutelbestand daadwerkelijk de HDD kan ontgrendelen voordat de configuratie wordt aangepast.

4. Datamigratie

- Gebruik "rsync -aHAX --numeric-ids" voor het kopiëren van "/home".
- Behoud de oorspronkelijke gegevens totdat de nieuwe configuratie volledig getest is.
- Voer na de migratie een tweede rsync-controle uit met "--dry-run".
- Controleer eigenaarschap, permissies, ACL's en extended attributes.
- Ga niet verder wanneer de migratie onverwachte verschillen oplevert.

5. Configuratiebestanden

- Maak back-ups van zowel "/etc/fstab" als "/etc/crypttab".
- Voorkom dubbele of conflicterende configuratieregels.
- Gebruik UUID's in plaats van veranderlijke apparaatnamen.
- Controleer de configuratie met "findmnt --verify" en "systemd-analyze verify".

6. Opstartprocedure

- Controleer na de configuratie of systemd de crypttab-instellingen correct heeft verwerkt.
- Controleer de automatische ontgrendeling van de HDD.
- Controleer of de HDD daadwerkelijk op "/home" gemount wordt.
- Controleer de status van "systemd-cryptsetup@home.service".
- Test de procedure na een volledige herstart.

7. Herstelprocedure

- Herschrijf de herstelprocedure zodat deze niet afhankelijk is van "/dev/sda2".
- Identificeer de systeemschijf en LUKS-partitie dynamisch.
- Controleer het Btrfs-bestandssysteem en de beschikbare subvolumes.
- Maak herstel van zowel "fstab" als "crypttab" mogelijk.
- Beschrijf hoe de oorspronkelijke "/home" op de SSD toegankelijk blijft wanneer de HDD defect raakt.
- Voeg een afzonderlijke procedure toe voor het vervangen van een defecte HDD.

8. Foutafhandeling

- Stop de procedure wanneer een noodzakelijke opdracht mislukt.
- Gebruik duidelijke foutmeldingen.
- Voer geen automatische herstart uit.
- Verwijder geen oorspronkelijke gegevens tijdens de installatie.
- Maak duidelijk hoe de gebruiker veilig kan terugkeren naar de oorspronkelijke configuratie.

9. Testprocedure

Test de volledige installatie op een schone Omarchy-installatie.

Voer minimaal de volgende tests uit:

1. Normale installatie en eerste herstart.
2. Automatische HDD-ontgrendeling.
3. Controle van de "/home"-mount.
4. Herstart zonder aangesloten HDD.
5. Herstel met het LUKS-herstelwachtwoord.
6. Herstel van de oorspronkelijke "fstab" en "crypttab".
7. Controle of gebruikersgegevens behouden blijven.

10. Publicatie

Publiceer versie 1.0 pas nadat de installatie- en herstelprocedure daadwerkelijk zijn getest.

Belangrijk uitgangspunt: de procedure moet niet alleen een succesvolle installatie mogelijk maken, maar ook veilig herstel wanneer de HDD, SSD of automatische ontgrendeling problemen veroorzaakt.