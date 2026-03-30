# TP : Configuration mTLS MQTT OpenSSL

Ce dépôt contient les fichiers et la documentation relatifs à un Travail Pratique (TP) sur la configuration de MQTT avec mTLS (mutual Transport Layer Security) en utilisant OpenSSL. L'objectif principal de ce TP est de sécuriser les communications entre un client et un broker MQTT par une authentification mutuelle basée sur des certificats X.509.

## Objectifs du TP

Les objectifs clés de ce TP étaient de :

*   Générer une autorité de certification (CA) racine sécurisée.
*   Créer et signer des certificats client et broker avec une chaîne de confiance X.509.
*   Vérifier l'intégrité des certificats générés.
*   Préparer et configurer un broker Mosquitto pour utiliser mTLS en production.

## Étapes réalisées

Le TP a été réalisé en suivant les étapes suivantes :

1.  **Préparation de l'environnement :** Installation des outils nécessaires (Mosquitto, OpenSSL) et création des répertoires de travail (`certs`, `csr`).
2.  **Génération de la CA Root :** Création d'une clé privée et d'un certificat auto-signé pour l'autorité de certification racine.
3.  **Génération des clés et CSR :** Création des clés privées et des requêtes de signature de certificat (CSR) pour le broker et le client MQTT.
4.  **Signature des certificats :** Utilisation de la CA racine pour signer les CSR du broker et du client, générant ainsi leurs certificats respectifs.
5.  **Sécurisation des fichiers :** Application de permissions strictes sur les clés privées et les certificats pour garantir leur confidentialité et leur intégrité.
6.  **Configuration de Mosquitto :** Mise en place d'un fichier de configuration (`mosquitto.conf`) pour le broker Mosquitto, activant le listener TLS sur le port 8883, spécifiant les chemins vers les certificats (CA, broker) et la clé du broker, et activant l'authentification mutuelle (`require_certificate true`) ainsi que l'utilisation de l'identité du certificat comme nom d'utilisateur (`use_identity_as_username true`).
7.  **Tests de sécurité :** Validation de la configuration mTLS en tentant de publier des messages avec et sans certificat client. Les tests ont confirmé que seule la publication avec un certificat client valide est acceptée par le broker.

## Contenu du dépôt

Ce dépôt contient les éléments suivants :

*   `TP_MQTT_mTLS.pdf` : Le rapport complet du TP, détaillant chaque étape, les commandes utilisées, les explications et les résultats.
*   `TP_MQTT_mTLS_Files.zip` : Une archive ZIP contenant tous les fichiers générés durant le TP, y compris :
    *   Les certificats (`.crt`) : `ca.crt`, `broker.crt`, `client.crt`.
    *   Les clés privées (`.key`) : `ca.key`, `broker.key`, `client.key`.
    *   Les requêtes de signature de certificat (`.csr`) : `broker.csr`, `client.csr`.
    *   Le fichier de configuration Mosquitto (`mosquitto.conf`).

## Conclusion

Ce TP a démontré la mise en œuvre réussie d'une communication MQTT sécurisée via mTLS, essentielle pour les applications IoT où la sécurité et l'authentification des appareils sont primordiales.
