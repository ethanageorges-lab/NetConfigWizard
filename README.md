# NetConfigWizard

Générateur Android de scripts de configuration réseau multi-constructeurs (Cisco IOS, HP/Aruba ProCurve, Juniper Junos) avec calcul réseau, validation IP/masque et interface FR/EN --- projet SAÉ 302 BUT R&amp;T.

## Téléchargement

Télécharge la dernière version de l'APK depuis la section **Releases** :
👉 **[Télécharger NetConfigWizard.apk](https://github.com/ethanageorges-lab/NetConfigWizard/releases/latest)**

*(Sur Android, autorise l'installation depuis cette source si ton téléphone le demande.)*

## Fonctionnalités

* **Multi-constructeurs & modèles** : prise en charge de **Cisco (IOS)** — dont Switch Catalyst 2960, Switch Catalyst 9300 et Routeur ISR 4000 —, **HP / Aruba (ProCurve)** (Aruba 2930F, Aruba CX 6000) et **Juniper (Junos)** (Switch EX2300, Routeur SRX300).
* **Sélection d'options** : configuration de base, SSH, utilisateur admin, VLANs, SNMP, NTP, logs/syslog, bannière, serveur DHCP, ACL, etc.
* **Validation & calcul réseau** : vérification des formats d'adresse IP, masque de sous-réseau et DNS, accompagnée du calcul automatique de l'adresse réseau.
* **Templates distants (JSON)** : récupération dynamique des modèles de commandes depuis un fichier JSON distant (`netconfig_commands.json`) afin de faciliter les mises à jour de syntaxe.
* **Multilingue (FR / EN)** : adaptation automatique à la langue du système avec possibilité de bascule.
* **Partage rapide** : export / partage des commandes générées en un clic.

## Confidentialité et avertissement

* **Données** : les adresses IP et paramètres saisis sont traités localement sur l'appareil. L'accès réseau sert uniquement à récupérer les templates JSON.
* **Usage pédagogique** : projet étudiant à but éducatif. Toujours vérifier et tester les configurations avant tout déploiement en production.

## Auteurs

* Ethan Ageorges
* Simon Guillerminet
```[cite: 1, 2, 3, 4, 5, 6]
