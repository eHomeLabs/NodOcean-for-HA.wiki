# Installation

## 1. Ce qu'il faut

| Élément | Détail |
|---|---|
| Home Assistant | Version **2025.3** ou plus récente. Toutes les installations : HA OS, Supervised, Container, Core. |
| Clé USB EnOcean | **USB300** (recommandée), ou toute clé compatible ESP3 : TCM310, USB500… |
| HACS | Pour l'installation et les mises à jour en un clic (sinon, voir l'installation manuelle). NodOcean for HA s'ajoute comme **dépôt personnalisé** (voir étape 3). |
| Produits NodOn EnOcean | Voir la [liste des produits pris en charge](Home#produits-pris-en-charge-16). |

Pas besoin de broker MQTT ni d'add-on : l'intégration dialogue directement avec la clé.

Langues : français, anglais et allemand (selon la langue de Home Assistant).

> **Attention aux clés USB génériques.** Un adaptateur série USB (FTDI, CH340…) n'est pas une clé EnOcean. Vérifiez que le nom de la clé contient bien « EnOcean » (par exemple `usb-EnOcean_GmbH_EnOcean_USB_300_DB_...`).

## 2. Libérer la clé

Une clé ne peut servir qu'à **une seule** intégration à la fois. Avant d'installer NodOcean for HA :

1. Dans **Paramètres → Appareils et services**, supprimez l'intégration **EnOcean** native de Home Assistant si elle est configurée.
2. Arrêtez les add-ons qui utiliseraient la clé (EnOcean MQTT, EnOceanMQTT UI…).
3. Si Home Assistant propose la clé dans **Découvertes** avec l'intégration EnOcean native, cliquez sur **Ignorer**.


## 3. Installer depuis Home Assistant Marketplace (recommandé)

> ℹ️ **NodOcean for HA est disponible directement dans le catalogue Home Assistant Marketplace.** Depuis Home Assistant 2026.11, Marketplace remplace HACS et est intégré nativement à Home Assistant. Aucun dépôt personnalisé n'est nécessaire.

### Installer NodOcean for HA

1. Dans Home Assistant, ouvrez **Paramètres → Marketplace**.
2. Recherchez **NodOcean for HA** dans le catalogue.
3. Ouvrez sa fiche et cliquez sur **Installer**.
4. Confirmez l'installation et suivez les instructions affichées.
5. Si nécessaire, rendez-vous dans **Paramètres → Appareils et services → Ajouter une intégration**, puis recherchez **NodOcean for HA**.
6. Passez à la [Configuration de la clé](Configuration-de-la-clé).

### Accès direct à Marketplace

Ce bouton permet d'accéder directement à la fiche NodOcean for HA depuis votre navigateur (Home Assistant doit être accessible).

[![Ouvrir dans Marketplace](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=eHomeLabs&repository=NodOcean-for-HA&category=integration)

### Alternative : ajouter le dépôt manuellement

Si NodOcean for HA n'apparaît pas dans votre catalogue Marketplace :

1. Dans Home Assistant, ouvrez **Paramètres → Marketplace**.
2. Sélectionnez **Ajouter depuis un lien**.
3. Collez l'adresse du dépôt :

   `https://github.com/eHomeLabs/NodOcean-for-HA`

4. Validez l'ajout du dépôt.
5. Ouvrez sa fiche et cliquez sur **Installer**.
6. Passez à la [Configuration de la clé](Configuration-de-la-clé).

> ℹ️ L'ajout manuel d'un dépôt peut nécessiter de connecter votre compte GitHub au Marketplace.

### Vous utilisiez déjà HACS ?

Si vous avez installé NodOcean for HA via HACS avant Home Assistant 2026.11, **aucune réinstallation n'est nécessaire**.

Les intégrations et dépôts personnalisés existants sont conservés lors de la migration vers Marketplace.

> **Compatibilité :** pour les versions de Home Assistant antérieures à 2026.11, l'installation via HACS reste applicable.

### Installation manuelle (sans Marketplace)

Vous pouvez également installer NodOcean for HA manuellement :

1. Téléchargez la dernière version depuis les [Releases GitHub](https://github.com/eHomeLabs/NodOcean-for-HA/releases).
2. Copiez le dossier `custom_components/nodon_enocean` dans le répertoire `config/custom_components/` de Home Assistant.
3. Redémarrez Home Assistant.
4. Passez à la [Configuration de la clé](Configuration-de-la-clé).


## 5. Mettre à jour

- **Avec HACS** : une mise à jour apparaît dans **Paramètres → Mises à jour** (ou dans HACS). Installez-la, puis redémarrez Home Assistant.
- **Manuellement** : remplacez le dossier `custom_components/nodon_enocean`, puis redémarrez.

Les produits déjà appairés et leurs réglages sont conservés lors des mises à jour.

## 6. Désinstaller

1. Supprimez l'intégration dans **Paramètres → Appareils et services → NodOcean for HA → ⋮ → Supprimer**.
2. Supprimez-la ensuite dans HACS (ou le dossier `custom_components/nodon_enocean`), puis redémarrez.
3. Facultatif : dans HACS, **⋮ → Dépôts personnalisés**, retirez le dépôt `eHomeLabs/NodOcean-for-HA`.

---
Étape suivante : [Configuration de la clé](Configuration-de-la-clé)
