---
description: Quelques informations sur ProtonVPN
icon: shield-check
---

# VPN

## ProtonVPN

### Hébergeurs partenaires

{% hint style="info" %}
Notes : **Il n'existe pas de liste officielle complète.** Proton ne publie pas l'inventaire de ses hébergeurs partenaires
{% endhint %}

Parfois, quand vous êtes connecté sur ProtonPVN, mais le point de sortie n'a pas ce nom. C'est normal, nous vous inquietez pas. Les éditeurs de solutions de VPNs utilisent des hébergeurs partenaires. La liste ci dessous est une reconstitution d'observation des plages d'IP utilisées _par les serveurs Proton_ (analyses ASN, type Netify ou ipinfo).&#x20;

#### Principaux

* **M247 / M247 Europe SRL** (`AS9009`, Roumanie) — le plus gros contributeur, présent dans la plupart des pays.
* **Datacamp Limited** (`AS212238` / `AS60068`, lié à CDN77, UK) — deuxième gros contributeur.
* **Proton AG** (`AS209103`, `AS208172`, `AS199218`) — infrastructure propre, notamment les nœuds Secure Core en Suisse, Islande et Suède.

#### Régionaux&#x20;

Bahnhof (Suède), Farice (Islande), Worldstream et NovoServe et NForce (Pays-Bas), servers.com (Luxembourg), xTom (Japon), EstNoc, HostRoyale, Packet Exchange (Irlande), Amanah Tech (Canada), GTHost et Limestone Networks (États-Unis), Latitude.sh / Maxihost (Mexique), Host Universal (Singapour), BaCloud (Lituanie), Creanova (Finlande), AltusHost (Serbie), Keminet (Albanie), Interspace (Macédoine du Nord), Globalhost (Bosnie), Global Secure Layer (Nouvelle-Zélande), HostingInside (Taïwan), Bandwidth Technologies (UK), ainsi que quelques opérateurs locaux en Afrique, au Moyen-Orient et en Asie.

{% hint style="info" %}
Cette liste **évolue en permanence et n'est pas exhaustive** :) . \
Un petit partenaire peut n'apparaître que sur un ou deux serveurs dans un pays donné.\
Et disparaitre après quelque mois plus tard.
{% endhint %}

{% hint style="success" %}
Pour identifier précisément l'hébergeur d'une connexion, vous pouvez prendre l'IP de sortie affichée par un test « what is my IP » et la passer dans une recherche ASN (bgp.he.net, ipinfo.io). Le champ « AS » vous donnera alors l'opérateur.
{% endhint %}

#### Marché&#x20;

**Le marché est très concentré.** Une analyse portant sur 50 fournisseurs de VPN et 6 429 blocs `/24` a identifié 491 ASN distincts, mais les gros hébergeurs reviennent partout :

| Hébergeur        | Part des blocs | Siège  |
| ---------------- | -------------- | ------ |
| DigitalOcean     | 4,5 %          | USA    |
| CDN77 / Datacamp | 2,7 %          | UK     |
| Vultr            | 2,3 %          | USA    |
| Zenlayer         | 2,0 %          | USA    |
| OVH              | 1,6 %          | France |

M247 (AS9009) est de son côté décrit comme l'un des réseaux de sortie VPN les plus courants au monde, utilisé par Mullvad, NordVPN, Proton VPN, CyberGhost, hide.me, IVPN… Datacamp est aussi massivement présent chez ProtonVPN et d'autres.

Cette concentration s'explique du fait que monter un réseau de serveurs dans 100+ pays demande des accords de colocation et du transit IP dans des dizaines de datacenters. Seuls quelques opérateurs comme M247, Datacamp/CDN77, Zenlayer, Vultr, OVH, DigitalOcean… disposent de cette couverture mondiale. Ils louent des racks, des serveurs ou de l'espace d'adressage à des marques qui n'ont pas d'infrastructure propre. Louer est plus rapide et moins cher qu'être propriétaire partout.

Quelques nuances néanmoins. Plusieurs éditeurs possèdent leur propre infrastructure. Dans le cas de Proton, l'entreprise possède ses datacenters en Suisse (Lausanne, Attinghausen), et ses nœuds Secure Core en Suisse, Islande et Suède. Pour ses confrères comme Mullvad et NordVPN, ils exploitent aussi des serveurs colocalisés ou en propre, en plus de la capacité louée.&#x20;

La bonne nouvelle pour l'anonymat c'eqt que votre adresse IP de sortie est partagée avec des milliers d'autres utilisateurs et plusieurs marques, ce qui dilue l'attribution. Le revers de la médaille c'est la réputation des IP (puisque elle sont partagées aussi). D'où les CAPTCHA et blocages fréquents sur les IP M247/Datacamp, et le fait que ces plages soient classées « VPN/hosting » par les services de détection. Le jeu du chat de la souris continue de plus belle.

***

## ProtonVPN x NextDNS

Voici un guide complet pour configurer `ProtonVPN` et `NextDNS` ensemble sur plusieurs OS (Fedora, macOS, iPhone/iPad et Android). Utiliser un VPN casse généralement le filtrage DNS personnalisé (et c'est bien dommage) car dès que le tunnel s'établit, le fournisseur du VPN impose ses propres résolveurs DNS. Mais depuis peu, Proton à fait évoluer l'application et permets désormais de changer ceux de base.

Ce guide explique comment garder **`NextDNS`** **actif** — filtrage des pubs, trackers, contenus malveillants — **tout en restant connecté en permanence à `ProtonVPN`**.

{% hint style="success" %}
Source : [https://protonvpn.com/fr/support/custom-dns](https://protonvpn.com/fr/support/custom-dns)
{% endhint %}

### Pré-requis

<table><thead><tr><th width="77.41536458333331">Logiciel</th><th width="154.66536458333337">Plan nécessaire</th><th>Pourquoi</th></tr></thead><tbody><tr><td><strong>Proton VPN</strong></td><td><strong>Plus</strong> (à partir de ~3 à 10 €/mois selon l'engagement) ou <strong>Unlimited</strong></td><td>Le DNS personnalisé est réservé aux offres payantes. Le plan <code>Free</code> ne le propose pas.</td></tr><tr><td><strong>NextDNS</strong></td><td>Free (300 000 requêtes/mois, toutes les fonctions de filtrage incluses)</td><td>L'IP liée et le <code>DoH</code> sont disponibles gratuitement. Le plan <strong><code>Pro</code></strong> (1,99 $/mois) retire seulement le plafond de requêtes — utile si plusieurs appareils tournent dessus en continu.</td></tr></tbody></table>

{% hint style="success" %}
En résumé : `ProtonVPN Plus` est **obligatoire**, `NextDNS Pro` est confortable mais pas indispensable.
{% endhint %}

### Point clé à retenir

En **`IPv6`** ou en **`DoH`,** l'identifiant de ta configuration NextDNS est intégré dans l'adresse elle-même. Pas besoin de lier une IP, ni d'automatiser quoi que ce soit — ça fonctionne du premier coup, à chaque connexion, sur n'importe quel serveur ! C'est la méthode à privilégier partout où elle est disponible.&#x20;

{% hint style="warning" %}
Seule l'app ProtonVPN sur **iOS** et **MacOS** limite son champ DNS personnalisé à l'`IPv4`, ce qui oblige à passer par la liaison d'IP (voir plus bas).
{% endhint %}

{% hint style="warning" %}
Pour les utilisateurs de la version **Proton VPN** intégré à **Vivaldi**, cette intégration s'apparente plus à un **"secure web proxy"** qui ne protège que le trafic du navigateur Vivaldi et non celui du reste du système. De plus certaines connexions internes du navigateur peuvent contourner l'extension selon les limitations imposées par le navigateur. Source : https://protonvpn.com/fr/support/browser-extension-limitations.\
Le résultat est trop improbable pour vous le garantir.\

{% endhint %}

### NextDNS credentials

{% hint style="info" %}
Sur la page `my.nextdns.io`, dans l'onglet **Installation**, bloc **IP liée** vous trouverez :

* 2x adresses **IPv4** dédiées à votre compte (`45.90.xx.xxx` et `45.90.xx.xxx`)
* 2x adresses **IPv6** au format `2a07:a8c0::<ton-id>` et `2a07:a8c1::<ton-id>`
* Une URL **DoH** : `https://dns.nextdns.io/<ton-id>` (ajoute `/<nom-appareil>` à la fin pour identifier l'appareil dans les logs)
* Le lien personnel de liaison d'IP : `https://link-ip.nextdns.io/<ton-id>/<jeton>` (ne le partage jamais)
{% endhint %}

***

### MacOS&#x20;

1. Barre de menus → **Proton VPN** → **Réglages…** → onglet **Paramètres avancés** → **DNS personnalisé**
2. Active le toggle, accepte l'avertissement _`NetShield`_ (les deux fonctions sont incompatibles)
3. Ajoute directement tes deux adresses **IPv4** NextDNS (`45.90.xx.xxx` et `45.90.xx.xxx`). Aucune liaison d'IP n'est nécessaire
4. Vérifie que le protocole est **WireGuard** (Réglages → Sécurité → Protocole)
5. Teste sur `https://test.nextdns.io` une fois connecté : `status: ok` et ton `profile` doivent apparaître

***

### Linux (Fedora)

1. Installe l'application officielle ProtonVPN :

{% hint style="success" %}
Source : [https://protonvpn.com/support/official-linux-vpn-fedora](https://protonvpn.com/support/official-linux-vpn-fedora)
{% endhint %}

<pre class="language-bash"><code class="lang-bash">wget https://repo.protonvpn.com/fedora-$(cat /etc/fedora-release | tr -dc '0-9')-stable/protonvpn-stable-release/protonvpn-stable-release-1.0.2-1.noarch.rpm # Téléchargez le package ProtonVPN (GUI +CLI)
sudo dnf install ./protonvpn-stable-release-1.0.2-1.noarch.rpm # Installez le package ProtonVPN (GUI +CLI)
s<a data-footnote-ref href="#user-content-fn-1">udo dnf check-update</a>                     # Vérifier les mise à jour
sudo dnf install proton-vpn-gnome-desktop # Installez ProtonVPN pour Fedora/GNOME
</code></pre>

1. Dans l'application : Réglages → Connexion → DNS personnalisé → ajoute tes deux adresses **IPv6** NextDNS. Là aussi, pas de liaison d'IP nécessaire
2. Ou en CLI :

```bash
protonvpn config set custom-dns --dns 2a07:a8c0::<ton-id>,2a07:a8c1::<ton-id> on
```

Vérifier le résultat avec `curl -s https://test.nextdns.io | jq`

***

### Android

1. Ouvrir l'application ProtonVPN → **Réglages** → **Connexion** → **Paramètres avancés** → **DNS personnalisé**
2. Ajouter un nouveau serveur DNS et _accepter l'avertissement NetShield_
3. Renseigne tes deux adresses **IPv6** NextDNS. L'app Android accepte nativement l'IPv6, donc aucune automatisation à mettre en place
4. Reconnecter le VPN et vérifier la connexion sur `test.nextdns.io`

***

### iPhone / iPad (iOS)

C'est la seule plateforme où le champ DNS personnalisé de Proton VPN n'accepte que l'**IPv4**, ce qui impose la liaison d'IP.

1. **Réglages → Connexion → DNS personnalisé** : ajoute `45.90.xx.xxx` et `45.90.xx.xxx` (tes IPv4 dédiées).
2. Accepter l'avertissement NetShield
3. Vérifier que le protocole est **WireGuard**
4. **Automatiser la liaison d'IP** avec l'app `Raccourcis`, puisque sans IP dédiée côté Proton, l'IP de sortie change à chaque reconnexion ou changement de serveur :
   * Raccourcis → Automatisation → Créer une automatisation personnelle
   * Déclencheur : **VPN** → ta config ProtonVPN → **Se connecte**
   * Action : **Obtenir le contenu de l'URL** avec ton lien `link-ip.nextdns.io/<ton-id>/<ton-jeton>` (méthode **`GET`**)
   * Désactive **Demander avant d'exécuter**
5. Teste sur `test.nextdns.io`. Le champ `client` doit afficher l'IP du serveur Proton, et `status` doit être `ok`

[^1]: 
