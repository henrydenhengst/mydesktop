# Omarchy installeren: systeem op SSD, /home op HDD

## Uitgangspunten
- SSD: systeem, versleuteld (LUKS)
- HDD: `/home`, ext4, **niet versleuteld**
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
Druk op `Ctrl+Alt+F3` en log in. Voer de regels één voor één uit
en stop bij een foutmelding.

### 4.1 Grafische sessie stoppen
```bash
sudo systemctl stop sddm
```

### 4.2 HDD partitioneren en formatteren
**Dit wist de hele HDD.**
```bash
sudo wipefs -a /dev/sdb
sudo parted -s /dev/sdb mklabel gpt mkpart home ext4 1MiB 100%
sudo mkfs.ext4 -L home /dev/sdb1
```

### 4.3 Gegevens kopiëren
```bash
sudo mount /dev/sdb1 /mnt
sudo rsync -aHAX --exclude=.snapshots /home/ /mnt/
```

### 4.4 fstab aanpassen
```bash
sudo cp /etc/fstab /etc/fstab.bak
sudo sed -i '/^[^#].*[[:space:]]\/home[[:space:]]/s/^/#/' /etc/fstab
echo "UUID=$(sudo blkid -s UUID -o value /dev/sdb1) /home ext4 defaults,noatime 0 2" | sudo tee -a /etc/fstab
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
De bron moet `/dev/sdb1` zijn.

## 5. Twee schermen
Zet de positie (links/rechts), resolutie (1920x1080) en
verversingssnelheid via het monitorpaneel in de bovenbalk.

## Herstel als het systeem niet meer start
Start van een live-USB. Controleer met `lsblk -f` welke partitie
de LUKS-partitie is (hier `/dev/sda2`).
```bash
sudo cryptsetup open /dev/sda2 root
sudo mount -o subvol=@ /dev/mapper/root /mnt
sudo cp /mnt/etc/fstab.bak /mnt/etc/fstab
sudo umount /mnt
sudo reboot
```

## Aandachtspunten
- Apps starten trager doordat `/home` op de HDD staat.
- De oude `/home` blijft als reservekopie op de SSD staan.
- Snapshots van het systeem zijn geen back-up van `/home`.