# 📱 null-phone

Transformez un vieux smartphone (ici, un Samsung Galaxy A50) en un véritable "Cyberdeck" de poche. Le projet **null-phone** a pour objectif de créer un appareil dé-googlisé, anonymisé (via Tor), rooté, et équipé des outils de pentesting de Kali NetHunter, le tout avec une ergonomie pensée pour le mobile.

---

## 📑 Table des matières
1. [Prérequis](#-prérequis)
2. [Phase 1 : Préparation et Root](#-phase-1--préparation-et-root-du-samsung-a50)
3. [Phase 2 : L'OS Page Blanche](#-phase-2--los-page-blanche-lineageos)
4. [Phase 3 : La Couche Anonymat](#-phase-3--la-couche-anonymat-leffet-tails)
5. [Phase 4 : La Couche Pentest](#-phase-4--la-couche-pentest-kali-nethunter)
6. [Phase 5 : Matériel et Extensions](#-phase-5--matériel-et-extensions)

---

## ⚠️ Prérequis

> [!WARNING]
> Le root déclenchera le "Knox Trip" de Samsung. Les applications sécurisées natives (Samsung Pay, Dossier Sécurisé) seront définitivement désactivées. **Toutes les données du téléphone seront effacées.**

* Un PC sous Windows (indispensable pour le logiciel Odin de Samsung).
* Un câble USB de bonne qualité pour le transfert de données.
* Appareil cible : **Samsung Galaxy A50** (les phases 2 à 5 sont applicables à d'autres modèles Android).

---

## 🏗️ Phase 1 : Préparation et Root du Samsung A50

Pour obtenir les droits absolus sur le système de votre null-phone, nous allons rooter l'appareil avec **Magisk**.

### 1.1 Déverrouiller le Bootloader (OEM Unlock)
1. Allez dans `Paramètres > À propos du téléphone > Informations sur le logiciel`.
2. Appuyez 7 fois rapidement sur **Numéro de version** pour activer les options de développement.
3. Allez dans `Paramètres > Options de développement`.
4. Cochez **Déverrouillage OEM** et **Débogage USB**.
5. Éteignez le téléphone. Maintenez `Volume Haut + Volume Bas` enfoncés et branchez le câble USB relié au PC.
6. Sur l'écran bleu (Download Mode), maintenez `Volume Haut` pour confirmer le déverrouillage du bootloader (ceci formatera l'appareil).

### 1.2 Flasher Magisk (Le Root)
1. **Outils requis sur PC :**
   * [Frija](https://github.com/Slacky1965/Frija) (pour télécharger le firmware officiel via le modèle exact, ex: SM-A505F).
   * Odin3 (le logiciel de flash Samsung).
2. **Préparation du fichier :**
   * Extrayez le firmware téléchargé. Transférez le fichier **AP** sur votre téléphone.
   * Installez l'APK de [Magisk](https://github.com/topjohnwu/Magisk) sur le téléphone.
   * Dans Magisk : `Installer > Sélectionner et patcher un fichier` -> Choisissez le fichier AP.
   * Récupérez le fichier `magisk_patched.tar` généré dans le dossier `Download` et transférez-le sur le PC.
3. **Le Flash :**
   * Redémarrez le téléphone en **Download Mode**.
   * Ouvrez Odin sur le PC.
   * Placez le fichier `magisk_patched.tar` dans la case **AP**.
   * Placez les fichiers d'origine dans leurs cases respectives (**BL, CP, CSC**).
   * Cliquez sur **Start**. Le téléphone redémarre : il est rooté.

---

## 🛡️ Phase 2 : L'OS "Page Blanche" (LineageOS)

L'objectif est de supprimer l'écosystème Google pour éviter la télémétrie.

### Installation de TWRP et LineageOS
1. Téléchargez l'image **TWRP** (Recovery) et la dernière ROM **LineageOS** correspondante au Samsung A50 sur XDA Developers.
2. Flashez le fichier TWRP via Odin (dans la case **AP**).
3. Redémarrez immédiatement en mode Recovery (`Volume Haut + Power`).
4. Dans TWRP :
   * Allez dans **Wipe** et faites un **Format Data**.
   * Allez dans **Install**, sélectionnez le fichier `.zip` de LineageOS.
   * *Ne flashez surtout pas les GApps (Google Apps).*
5. Redémarrez le système.

---

## 🕵️ Phase 3 : La Couche Anonymat (L'effet "Tails")

Puisque l'appareil n'a plus de Play Store, nous utiliserons des dépôts open source et forcerons le réseau Tor.

1. **F-Droid :** Depuis le navigateur natif, installez le store via [f-droid.org](https://f-droid.org/).
2. **Aurora Store :** Téléchargez-le depuis F-Droid pour installer des applications du Play Store de manière anonyme.
3. **Orbot :** Installez-le via F-Droid.
   * Ouvrez Orbot et activez le **Mode VPN**.
   * Dans les paramètres, sélectionnez les applications dont le trafic doit obligatoirement transiter par les nœuds Tor.

---

## ☠️ Phase 4 : La Couche Pentest (Kali NetHunter)

Transformez le null-phone en couteau suisse d'audit réseau.

### 4.1 Installation de Termux
> [!IMPORTANT]
> Téléchargez Termux **UNIQUEMENT** depuis F-Droid. La version du Play Store est obsolète.

### 4.2 Installation de NetHunter via CLI
Ouvrez Termux et exécutez ces commandes séquentiellement :

```bash
# Autoriser l'accès au stockage
termux-setup-storage

# Installer wget
pkg install wget

# Télécharger le script d'installation NetHunter
wget -O install-nethunter-termux [https://offs.ec/2MceZWr](https://offs.ec/2MceZWr)

# Rendre le script exécutable
chmod +x install-nethunter-termux

# Lancer l'installation (peut prendre un certain temps)
./install-nethunter-termux
