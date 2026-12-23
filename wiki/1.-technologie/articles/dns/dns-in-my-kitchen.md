---
description: Avoir son propre résolveur DNS à son domicile
icon: grid-4
---

# DNS in my kitchen

## Tutoriels

{% embed url="https://www.bortzmeyer.org/son-propre-resolveur-dns.html" %}

{% embed url="https://next.ink/260020/tuto-installer-facilement-son-propre-resolveur-dns-sur-raspberry-pi-vm-freebox-vps/" %}

{% embed url="https://www.it-connect.fr/technitium-dns-server/" %}

{% embed url="https://korben.info/dns-local-unbound.html" %}

## Logiciels

### Technitium DNS Server

{% embed url="https://technitium.com/dns/" %}

Technitium DNS Server est un serveur DNS open-source (GPLv3) qui fonctionne à la fois en mode **récursif** (il résout lui-même depuis les serveurs racines) et **autoritatif** (il héberge vos zones). Il bloque les publicités au niveau DNS, prend en charge les protocoles chiffrés DoH, DoT et DoQ, signe et valide DNSSEC, embarque un serveur DHCP, et se pilote via une console web.

### Unbound

{% embed url="https://nlnetlabs.nl/projects/unbound/about/" %}

Unbound est un résolveur DNS validateur, cache, récursif développé par NLnet Labs, VeriSign Inc., Nominet, et Kirei. Le logiciel est distribué sous licence BSD.

### Comparatif&#x20;

<table data-header-hidden><thead><tr><th width="128"></th><th></th><th></th></tr></thead><tbody><tr><td><strong>Critère</strong></td><td><strong>Technitium DNS Server</strong></td><td><strong>Unbound</strong></td></tr><tr><td><strong>Rôle principal</strong></td><td>Résolveur récursif + serveur faisant autorité + sinkhole pubs/trackers</td><td>Résolveur récursif et validateur DNSSEC (pas fait pour héberger de vraies zones en autorité)</td></tr><tr><td><strong>Administration</strong></td><td>Console web complète, API REST, RBAC / SSO (selon config)</td><td>Fichier <code>unbound.conf</code> + <code>unbound-control</code> (pas d'interface web native)</td></tr><tr><td><strong>Blocage pubs / logs</strong></td><td>Intégré (listes, apps comme les journaux de requêtes / blocage avancé)</td><td>Absent nativement (se couple souvent à Pi-hole ou AdGuard)</td></tr><tr><td><strong>Protocoles chiffrés</strong></td><td>DoT, DoH (HTTP/1.1, 2, 3), DoQ</td><td>DoT, DoH et transfert amont chiffré (selon version/build)</td></tr><tr><td><strong>Empreinte &#x26; stack</strong></td><td>Basé sur .NET (GPLv3), plus gourmand en RAM/CPU</td><td>Écrit en C par NLnet Labs (BSD 3-Clause), très léger</td></tr><tr><td><strong>Haute dispo / lab</strong></td><td>Clustering / zones primaires-secondaires intégrées</td><td>Surtout via double instance, GitOps ou pare-feu (OPNsense / pfSense)</td></tr></tbody></table>
