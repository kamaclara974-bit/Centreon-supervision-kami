# Supervision d'une infrastructure avec Centreon 25.10

Projet réalisé pendant ma formation de Technicienne Supérieure Systèmes et Réseaux (TSSR).

## Objectif
Installer une plateforme de supervision Centreon et superviser une machine Linux par SNMP.

## Environnement
- Debian 12 (bookworm)
- Centreon 25.10 Open Source
- PHP 8.2 et MariaDB 10.11

## Réalisation
La version Open Source ne donne pas accès aux Monitoring Connectors. J'ai donc construit toute la chaîne de supervision à la main :
1. Configuration de SNMP sur la machine supervisée
2. Test du plugin en ligne de commande
3. Création de la commande, de l'hôte, puis des services

Indicateurs supervisés : CPU, mémoire, stockage, swap, charge et trafic réseau.

## Incidents rencontrés et résolus
- **Mot de passe root MariaDB refusé par l'assistant web** : root utilisait l'authentification unix_socket. Diagnostic dans mysql.global_priv, puis création d'un compte dédié, supprimé après l'installation.
- **Interface vide** : le service centengine était en échec, et un filtre par défaut n'affichait que les alertes non traitées.
- **MIB SNMP absentes sous Debian** (paquets non-free) : utilisation des OID numériques.

## Vérification réseau avec Wireshark
Filtre utilisé : `snmp` (ou `udp.port == 161`)
Les échanges entre le serveur Centreon et la machine supervisée sont bien visibles.

![Capture Wireshark SNMP](captures/wireshark-snmp.png)

## Documentation
J'ai rédigé le tutoriel d'installation de la version 25.10, en mettant à jour l'ancien support 24.04 à la demande de mon formateur.

## Compétences mises en œuvre
Administration de serveurs Linux, supervision, SNMP, diagnostic et résolution d'incidents, rédaction de documentation technique. /s