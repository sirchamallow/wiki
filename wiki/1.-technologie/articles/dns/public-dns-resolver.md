---
description: Une sélection de résolveurs DNS public
icon: list-ul
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: false
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Liste de résolveur DNS public

{% hint style="info" %}
Une sélection de résolveurs DNS publics, mise à jour le 2 décembre 2026.
{% endhint %}

> **DoH** = DNS over HTTPS\
> **DoT** = DNS over TLS\
> **DoQ** = DNS over QUIC (requêtes chiffrées)\
> **Filtré** = bloque certains domaines (malwares, publicités, etc.)\
> **Non filtré** = répond sans blocage volontaire

### Associatifs et indépendants

#### FDN (French Data Network)

{% embed url="https://www.fdn.fr/actions/dns/" %}

Fournisseur d'accès associatif créé en 1992. Il met à disposition de tous des résolveurs ouverts, sans filtrage volontaire, avec validation DNSSEC. Depuis le 15 mars 2025, FDN a renforcé la protection de ses résolveurs -> privilégier DoT ou DoH. **Mise en service** : 2014

* **Chiffré** : DoH `https://ns0.fdn.fr/dns-query` · `https://ns1.fdn.fr/dns-query` — DoT `ns0.fdn.fr` · `ns1.fdn.fr` (port TCP 853)

| Serveur    | Pays   | IPv4         | IPv6             |
| ---------- | ------ | ------------ | ---------------- |
| Primaire   | France | 80.67.169.12 | 2001:910:800::12 |
| Secondaire | France | 80.67.169.40 | 2001:910:800::40 |

***

#### Stéphane Bortzmeyer

{% embed url="https://www.bortzmeyer.org/doh-bortzmeyer-fr-policy.html" %}

Résolveur personnel, public et sans filtrage, géré à titre individuel par Stéphane Bortzmeyer. Il est accessible en DoH, DoT et, à titre expérimental, en DoQ (`doq.bortzmeyer.fr`). Il est aussi joignable via un service Tor (.onion). **Mise en service** : 2019

* **Chiffré** : DoH `https://doh.bortzmeyer.fr/dns-query` — DoT `dot.bortzmeyer.fr`

<table><thead><tr><th width="98">Serveur</th><th width="140">Pays</th><th width="130">IPv4</th><th>IPv6</th></tr></thead><tbody><tr><td>Unique</td><td>France</td><td>193.70.85.11</td><td>2001:41d0:302:2200::180</td></tr></tbody></table>

{% hint style="warning" %}
**Résolveur personnel - Aucune garantie de bon fonctionnement**.
{% endhint %}

***

#### UncensoredDNS

{% embed url="https://blog.uncensoreddns.org/dns-servers/" %}

Service danois, gratuit et sans filtrage, géré à titre privé par Thomas Steen Rasmussen. Aucun journal des requêtes. **Chiffré uniquement** : le DNS classique (port 53) a été désactivé en septembre 2022, un appareil réglé de la manière traditionnelle n'obtient donc aucune réponse. **Mise en service** : 2009

* **Chiffré** : DoT port 853 · DoH `https://anycast.uncensoreddns.org/dns-query` · `https://unicast.uncensoreddns.org/dns-query` · DoQ et DoH3 depuis octobre 2025

| Serveur              | Pays          | IPv4           | IPv6             |
| -------------------- | ------------- | -------------- | ---------------- |
| Anycast              | International | 91.239.100.100 | 2001:67c:28a4::  |
| Unicast (Copenhague) | Danemark      | 89.233.43.71   | 2a01:3a0:53:53:: |

***

#### dnsforge.de

{% embed url="https://dnsforge.de" %}

Résolveur public allemand dont les serveurs sont hébergés en Allemagne, sans journalisation.\
La variante « Normal » bloque publicités, traqueurs et malwares ; des variantes « Clean » (contrôle parental), « Hard » (blocage strict) et « Blank » (sans filtre) existent sur le site. **Mise en service** : date non trouvée

* **Chiffré** : DoH `https://dnsforge.de/dns-query` — DoT `dnsforge.de` — DoQ `quic://dnsforge.de`

<table><thead><tr><th width="105">Serveur</th><th width="139">Pays</th><th>IPv4</th><th>IPv6</th></tr></thead><tbody><tr><td>#1</td><td>Allemagne</td><td>49.12.67.122</td><td>2a01:4f8:c013:29d::122</td></tr><tr><td>#2</td><td>Allemagne</td><td>91.99.154.175</td><td>2a01:4f8:c010:8c35::175</td></tr><tr><td>#3</td><td>Allemagne</td><td>176.9.93.198</td><td>2a01:4f8:151:34aa::198</td></tr><tr><td>#4</td><td>Allemagne</td><td>176.9.1.117</td><td>2a01:4f8:141:316d::117</td></tr></tbody></table>

***

#### DNS.SB

{% embed url="https://dns.sb" %}

Résolveur DNS gratuit et sans filtrage, exploité par la société allemande xTom. Aucun journal des requêtes, validation DNSSEC, réseau anycast sur 30 sites et 6 continents. **Mise en service** : 2019

* **Chiffré** : DoH `https://doh.dns.sb/dns-query` — DoT `dot.sb` (port 853)

| Type     | Serveur    | Pays                    | IPv4            | IPv6   |
| -------- | ---------- | ----------------------- | --------------- | ------ |
| Standard | Primaire   | International (Anycast) | 185.222.222.222 | 2a09:: |
| Standard | Secondaire | International (Anycast) | 45.11.45.11     | 2a11:: |

***

### Résolveurs institutionnels et commerciaux

#### DNS4EU

{% embed url="https://joindns4.eu/for-public" %}

**Résolveur public européen**, cofinancé par l'**Union européenne** et exploité par la société tchèque **Whalebone**. Il fonctionne sur une infrastructure européenne, soumise au droit de l'UE, gratuit pour les particuliers en Europe. Cinq variantes selon le niveau de filtrage. Les blocages ordonnés par la justice s'appliquent à toutes les variantes, y compris « Non filtré ». **Mise en service** : 2025

* **Chiffré** : DoH `https://<variante>.joindns4.eu/dns-query` — DoT `<variante>.joindns4.eu` (`<variante>` = `protective`, `child`, `noads`, `child-noads` ou `unfiltered`)

| Type                                        | Serveur    | IPv4         | IPv6                    |
| ------------------------------------------- | ---------- | ------------ | ----------------------- |
| Protective (malwares, phishing)             | Primaire   | 86.54.11.1   | 2a13:1001::86:54:11:1   |
| Protective (malwares, phishing)             | Secondaire | 86.54.11.201 | 2a13:1001::86:54:11:201 |
| Protective + contrôle parental              | Primaire   | 86.54.11.12  | 2a13:1001::86:54:11:12  |
| Protective + contrôle parental              | Secondaire | 86.54.11.212 | 2a13:1001::86:54:11:212 |
| Protective + blocage des publicités         | Primaire   | 86.54.11.13  | 2a13:1001::86:54:11:13  |
| Protective + blocage des publicités         | Secondaire | 86.54.11.213 | 2a13:1001::86:54:11:213 |
| Protective + contrôle parental + publicités | Primaire   | 86.54.11.11  | 2a13:1001::86:54:11:11  |
| Protective + contrôle parental + publicités | Secondaire | 86.54.11.211 | 2a13:1001::86:54:11:211 |
| Non filtré                                  | Primaire   | 86.54.11.100 | 2a13:1001::86:54:11:100 |
| Non filtré                                  | Secondaire | 86.54.11.200 | 2a13:1001::86:54:11:200 |

***

#### Quad9

{% embed url="https://www.quad9.net" %}

{% hint style="success" %}
**Voir également la page du wiki consacré au sujet :** [_**9.9.9.9 (Quad9)**_](public-dns-resolver.md#quad9)
{% endhint %}

Fondation suisse à but non lucratif. Le résolveur 9.9.9.9 bloque les domaines malveillants connus ; 9.9.9.10 est la variante sans blocage. **Mise en service** : 2017 (lancement officiel par IBM Security, PCH et GCA)

<table><thead><tr><th width="100">Type</th><th width="116">Serveur</th><th width="203">Pays</th><th>IPv4</th><th>IPv6</th></tr></thead><tbody><tr><td>Filtré</td><td>Primaire</td><td>International (Anycast)</td><td>9.9.9.9</td><td>2620:fe::fe</td></tr><tr><td>Filtré</td><td>Secondaire</td><td>International (Anycast)</td><td>149.112.112.112</td><td>2620:fe::9</td></tr><tr><td>Non filtré</td><td>Primaire</td><td>International (Anycast)</td><td>9.9.9.10</td><td>2620:fe::10</td></tr></tbody></table>

{% hint style="warning" %}
**Quad9 n'est plus disponible en France depuis le 24 novembre 2026 (9 h, heure de Paris).** Toute requête envoyée depuis la France à l'une de ses adresses est refusée, après des décisions de justice obtenues par beIn (société détentrice de droits sportifs) pour imposer le blocage de domaines liés au streaming pirate. Un appareil encore configuré sur Quad9 reste connecté mais n'affiche plus aucun site : il faut changer de résolveur.
{% endhint %}

***

#### Cloudflare

{% embed url="https://one.one.one.one/" %}

{% hint style="success" %}
**Voir également la page du wiki consacré au sujet :** [**1.1.1.1 (Cloudflare)**](public-dns-resolver.md#cloudflare)
{% endhint %}

Résolveur public de Cloudflare, opéré avec APNIC Labs. **Mise en service** : 2018

<table><thead><tr><th width="149">Serveur</th><th>Pays</th><th width="142">IPv4</th><th>IPv6</th></tr></thead><tbody><tr><td>Primaire</td><td>International (Anycast)</td><td>1.1.1.1</td><td>2606:4700:4700::1111</td></tr><tr><td>Secondaire</td><td>International (Anycast)</td><td>1.0.0.1</td><td>2606:4700:4700::1001</td></tr></tbody></table>

{% hint style="info" %}
En France, Cloudflare a été condamné à bloquer certains sites (décision confirmée en appel en mars 2026).
{% endhint %}

***

#### Google Public DNS

{% embed url="https://developers.google.com/speed/public-dns" %}

{% hint style="success" %}
**Voir également la page du wiki consacré au sujet :** [**8.8.8.8 (Google)**](public-dns-resolver.md#google-public-dns)
{% endhint %}

Résolveur public de Google. **Mise en service** : 2009

<table><thead><tr><th width="139">Serveur</th><th>Pays</th><th width="121">IPv4</th><th>IPv6</th></tr></thead><tbody><tr><td>Primaire</td><td>International (Anycast)</td><td>8.8.8.8</td><td>2001:4860:4860::8888</td></tr><tr><td>Secondaire</td><td>International (Anycast)</td><td>8.8.4.4</td><td>2001:4860:4860::8844</td></tr></tbody></table>

{% hint style="info" %}
En France, Google a été condamné à bloquer certains sites (décision confirmée en appel en mars 2026).
{% endhint %}

***

#### Control D

{% embed url="https://controld.com/free-dns" %}

Résolveurs gratuits de la société canadienne **Control D**, sans compte et sans journal des requêtes. Chaque adresse correspond à un filtre fixe ; les règles personnalisées sont réservées à l'offre payante. D'autres profils (listes tierces OISD, StevenBlack, 1Hosts) existent sur la documentation. Serveurs en Anycast. **Mise en service** : 2021&#x20;

* **Chiffré** : DoH `https://freedns.controld.com/<profil>` — DoT `<profil>.freedns.controld.com` — DoQ `quic://<profil>.freedns.controld.com`

<table><thead><tr><th>Type</th><th width="134">Serveur</th><th>IPv4</th><th>IPv6</th></tr></thead><tbody><tr><td>Non filtré (<code>p0</code>)</td><td>Primaire</td><td>76.76.2.0</td><td>2606:1a40::0</td></tr><tr><td>Non filtré (<code>p0</code>)</td><td>Secondaire</td><td>76.76.10.0</td><td>2606:1a40:1::0</td></tr><tr><td>Malwares (<code>p1</code>)</td><td>Primaire</td><td>76.76.2.1</td><td>2606:1a40::1</td></tr><tr><td>Malwares (<code>p1</code>)</td><td>Secondaire</td><td>76.76.10.1</td><td>2606:1a40:1::1</td></tr><tr><td>Pubs et traqueurs (<code>p2</code>)</td><td>Primaire</td><td>76.76.2.2</td><td>2606:1a40::2</td></tr><tr><td>Pubs et traqueurs (<code>p2</code>)</td><td>Secondaire</td><td>76.76.10.2</td><td>2606:1a40:1::2</td></tr><tr><td>Réseaux sociaux (<code>p3</code>)</td><td>Primaire</td><td>76.76.2.3</td><td>2606:1a40::3</td></tr><tr><td>Réseaux sociaux (<code>p3</code>)</td><td>Secondaire</td><td>76.76.10.3</td><td>2606:1a40:1::3</td></tr><tr><td>Famille (<code>family</code>)</td><td>Primaire</td><td>76.76.2.4</td><td>2606:1a40::4</td></tr><tr><td>Famille (<code>family</code>)</td><td>Secondaire</td><td>76.76.10.4</td><td>2606:1a40:1::4</td></tr><tr><td>Uncensored (<code>uncensored</code>)</td><td>Primaire</td><td>76.76.2.5</td><td>2606:1a40::5</td></tr><tr><td>Uncensored (<code>uncensored</code>)</td><td>Secondaire</td><td>76.76.10.5</td><td>2606:1a40:1::5</td></tr></tbody></table>

***

### Résolveurs locaux

Leur utilisation est recommandée uniquement à des fins de test de connexions russes ou américaines.

#### Yandex.DNS

{% embed url="https://dns.yandex.com" %}

Résolveur du moteur de recherche russe Yandex, avec trois modes : Basic (sans filtrage), Safe (sites malveillants) et Family (sites malveillants et contenus pour adultes). **Mise en service** : 2013

<table><thead><tr><th width="85">Type</th><th width="127">Serveur</th><th width="136">Pays</th><th width="145">IPv4</th><th>IPv6</th></tr></thead><tbody><tr><td>Basic</td><td>Primaire</td><td>Russie</td><td>77.88.8.8</td><td>2a02:6b8::feed:0ff</td></tr><tr><td>Basic</td><td>Secondaire</td><td>Russie</td><td>77.88.8.1</td><td>2a02:6b8:0:1::feed:0ff</td></tr><tr><td>Safe</td><td>Primaire</td><td>Russie</td><td>77.88.8.88</td><td>2a02:6b8::feed:bad</td></tr><tr><td>Safe</td><td>Secondaire</td><td>Russie</td><td>77.88.8.2</td><td>2a02:6b8:0:1::feed:bad</td></tr><tr><td>Family</td><td>Primaire</td><td>Russie</td><td>77.88.8.7</td><td>2a02:6b8::feed:a11</td></tr><tr><td>Family</td><td>Secondaire</td><td>Russie</td><td>77.88.8.3</td><td>2a02:6b8:0:1::feed:a11</td></tr></tbody></table>

{% hint style="danger" %}
**Utilisation hors zone russophone déconseillée.** Yandex est une société russe. En dehors de la zone russophone, ce résolveur est surtout à réserver aux tests plutôt qu'à une utilisation permanente, notamment sur un réseau professionnel ou d'établissement.
{% endhint %}

***

### Autres

#### OpenNIC

{% embed url="https://www.opennicproject.org" %}

Projet communautaire de DNS alternatif, indépendant de l'ICANN, qui propose des résolveurs publics et des TLD alternatifs. **Mise en service** : 2000

#### Knot Resolver

{% embed url="https://www.knot-resolver.cz" %}

Logiciel libre de résolveur DNS développé par CZ.NIC, à installer soi-même. Ce n'est pas un service public. **Mise en service** : 2016
