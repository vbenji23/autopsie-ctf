# 🔬 Autopsie — CTF de démontage matériel

> Dossier n° 2026-1103-KL : la base clients de **Kestrel Logistique** a fuité dans la nuit du 3 novembre.
> Sur ton établi, deux scellés : la tour du principal suspect et le serveur de l'entreprise.
> Démonte, inspecte, analyse : chaque pièce garde une trace.

**Autopsie** est un CTF de forensic matériel jouable dans le navigateur. Tu prends tes outils, tu dévisses, tu sors les composants et tu les analyses pour retrouver **26 drapeaux** (5 050 points).

## 🎮 Jouer

 site est en ligne sur https://vbenji23.github.io/autopsie-ctf/
- En local : ouvre `index.html` dans un navigateur récent. Aucune installation, aucun serveur.

## 🧰 Le principe

1. Choisis un outil dans la boîte à outils : main, loupe, lampe UV, tournevis cruciforme, Torx de sécurité, spatule, câbles série et RJ45, bracelet antistatique.
2. Clique sur les pièces des trois scellés pour les démonter : la **tour HX-400**, le **serveur ATLAS** avec son onduleur, la **sacoche** du suspect, la **salle serveur** de l'entreprise et la **voiture** utilisée la nuit des faits.
3. Analyse les pièces extraites sur la **station d'analyse** : disques, barrette mémoire, carte microSD…
4. Valide les drapeaux `AUTOPSIE{...}` dans l'onglet **Drapeaux**.

Le jeu suit les règles du métier : sans bracelet antistatique, pas de contact avec les cartes. Sans bloqueur d'écriture, la preuve est compromise. Et un RAID dégradé ne se manipule pas à chaud.

## 🗂 Thèmes abordés

| Tour HX-400 | Serveur ATLAS |
|---|---|
| Encre UV, encodages | Console série et vitesse en bauds |
| Façade amovible et cachettes physiques | Keylogger matériel (puce SPI, disposition QWERTY/AZERTY) |
| SSD M.2 caché sous la carte graphique, BitLocker | Ouverture d'un disque dur : salle blanche ou rien |
| **Sacoche** : carte SIM (PIN/PUK, SMS en PDU 7 bits) | Implant Raspberry Pi caché dans l'onduleur |
| **Sacoche** : disque externe à chiffrement matériel | Tunnel SSH inverse (autossh) |
| **Salle serveur** : badge RFID cloné (T5577, EM4100, hex → décimal) | **Salle serveur** : contrôleur d'accès et capteur d'arrachement |
| **Salle serveur** : DVR, clip effacé, entier little-endian | **Salle serveur** : switch Cisco, port mirroring (SPAN), Vigenère |
| **Salle serveur** : disque d'imprimante, travaux PJL | |
| **Véhicule** : dashcam, journal GPS NMEA 0183 et sommes de contrôle | **Véhicule** : prise OBD-II, bus CAN, ISO-TP et numéro VIN |
| **Véhicule** : autoradio, Bluetooth, horodatages Unix et fuseaux horaires | **Véhicule** : fichier « chiffré » par XOR sur un octet, attaque par texte connu |
| Reset CMOS du BIOS | LED et code Morse |
| Analyse de RAM, chaînes UTF-16 | Shell Linux, journaux `auth.log` |
| Cachette physique | Persistance par cron |
| Signatures de fichiers (magic bytes) | Interface IPMI / BMC et journal SEL |
| Historique PowerShell, `-EncodedCommand` | Reconstruction RAID 5 par XOR |
| Chaîne de preuve et bloqueur d'écriture | Corrélation de journaux |

Niveau : débutant à intermédiaire. Prévois un outil de décodage (CyberChef, un terminal…).

## 🔒 Anti-triche

Les drapeaux sont seulement comparés à leur empreinte SHA-256. Le contenu du serveur est chiffré en AES-256-GCM avec une clé tirée d'un drapeau de la tour, et le coffre final avec la clé reconstituée en jeu. Lire le code source ne donne pas les réponses.

## ⚖️ Mentions

Personnes, entreprise, adresses IP et faits sont **entièrement fictifs**. Projet pédagogique réalisé par **Benjamin Vincenti** — Guardia Cybersecurity School.
