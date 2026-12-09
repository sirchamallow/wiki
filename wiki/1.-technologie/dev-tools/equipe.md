---
description: Dans le monde merveilleux de Tchoupi ou tout le monde se fout sur la gueule
icon: campfire
---

# Equipe

## Gestionnaire de mot de Passe

{% embed url="https://www.passbolt.com/" %}

{% embed url="https://teampass.net/" %}

{% embed url="https://psono.com/fr" %}

### Comparatif

{% hint style="info" %}
_Comparatif générer le 9 décembre 2026_
{% endhint %}

| Critère                                                         | **Passbolt**                                                                     | **Psono**                                                | **Teampass**                                     |
| --------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------- | ------------------------------------------------ |
| **Pays d'origine**                                              | 🇱🇺 Luxembourg                                                                  | 🇩🇪 Allemagne                                           | 🇫🇷 France                                      |
| **Éditeur / organisation**                                      | Passbolt S.A.                                                                    | esaqa GmbH                                               | Projet indépendant (Nils Laumaillé), depuis 2009 |
| **Licence**                                                     | AGPL-3.0                                                                         | Apache 2.0                                               | GPL-3.0                                          |
| **Modèle économique**                                           | Open core                                                                        | Open core                                                | Serveur gratuit + extension payante              |
| **Version gratuite**                                            | Community, utilisateurs illimités                                                | Community illimitée + Enterprise jusqu'à 10 utilisateurs | Serveur complet, utilisateurs illimités          |
| **Offres payantes**                                             | Pro / Cloud                                                                      | Enterprise au-delà de 10 utilisateurs                    | Extension navigateur, dès 49 €/an                |
| **Auto-hébergement**                                            | ✅                                                                                | ✅                                                        | ✅                                                |
| **Hébergement SaaS**                                            | ✅                                                                                | ✅                                                        | ❌                                                |
| <p><strong>Localisation</strong><br><strong>SaaS</strong></p>   | <p>Belgique et Allemagne (Business);<br>Luxembourg (Sovereign et Enterprise)</p> | Pays non précisés                                        | -                                                |
| <p><strong>Infrastructure</strong><br><strong>SaaS</strong></p> | Google Cloud (Business) ; datacenter privé souverain (Sovereign)                 | AWS et Google Cloud Platform                             | -                                                |
| **Partage de mots de passe**                                    | ✅                                                                                | ✅                                                        | ✅                                                |
| **Groupes et permissions**                                      | ✅                                                                                | ✅                                                        | ✅ Dossiers et rôles                              |
| **LDAP / Active Directory**                                     | Édition payante                                                                  | Enterprise (gratuite jusqu'à 10 utilisateurs)            | ✅ Gratuit                                        |
| **SSO**                                                         | Édition payante                                                                  | SAML / OIDC (Enterprise)                                 | ✅ OAuth2, gratuit                                |
| **Journalisation / audit**                                      | Selon l'édition                                                                  | Enterprise                                               | ✅ Gratuit                                        |
| **Extension navigateur**                                        | ✅                                                                                | ✅                                                        | Payante                                          |
| **ISO 27001 (éditeur)**                                         | -                                                                                | ✅ Certifié (2025)                                        | -                                                |
| **SOC 2 Type II**                                               | ✅ Audit obtenu                                                                   | -                                                        | -                                                |
| **Certification ANSSI CSPN**                                    | ⏳ Démarche engagée (2026)                                                        | -                                                        | -                                                |
| **Audits indépendants**                                         | ✅ Quarkslab, Cure53                                                              | -                                                        | -                                                |
| **Hébergement certifié ISO 27001**                              | ✅ Offre Sovereign                                                                | -                                                        | -                                                |
| **Standard cryptographique**                                    | OpenPGP                                                                          | NaCl / libsodium                                         | AES + clés par utilisateur                       |
| **Chiffrement symétrique**                                      | Algorithmes OpenPGP                                                              | XSalsa20-Poly1305                                        | AES-256-GCM                                      |
| **Cryptographie asymétrique**                                   | Clés OpenPGP                                                                     | Curve25519                                               | RSA (distribution des clés)                      |
| **Dérivation des clés**                                         | Mécanismes OpenPGP                                                               | scrypt                                                   | PBKDF2 (600 000 itérations) + HKDF-SHA256        |
| **Chiffrement côté client**                                     | ✅                                                                                | ✅                                                        | ⚠️ Non équivalent                                |
| **Chiffrement de bout en bout (E2EE)**                          | ✅                                                                                | ✅ Selon la configuration                                 | ⚠️ Non revendiqué comme E2EE généralisé          |
| **Zero-Knowledge**                                              | ✅ Pour les secrets                                                               | ✅ Si `COMPLIANCE_SERVER_SECRETS: 'noone'`                | ⚠️ Non garanti si le serveur est compromis       |

**Sources**

Les données viennent des **sites et documentations officiels des éditeurs** : pages tarifs, sécurité, cryptographie et licences.

* **Passbolt** : [Offres Cloud et hébergement](https://www.passbolt.com/pricing/cloud) · [Chiffrement](https://www.passbolt.com/docs/user/introduction/how-passbolt-secures-your-data/) · [Audits et SOC 2](https://www.passbolt.com/blog/passbolt-clears-three-security-and-compliance-audits) · [Démarche CSPN](https://www.passbolt.com/blog/passbolt-enters-the-cspn-certification-process)
* **Psono** : [Sécurité et hébergement](https://psono.com/security) · [Cryptographie](https://doc.psono.com/admin/development/cryptography.html) · [Fonctionnalités](https://doc.psono.com/user/getting-started/features.html) · [ISO 27001](https://psono.com/fr/blog/iso27001-certification-2025)
* **Teampass** : [Architecture de sécurité](https://teampass.net/security.html) · [Installation et chiffrement](https://teampass.net/install.html) · [Conformité](https://teampass.net/compliance.html)

## Communication

### Element.io

{% embed url="https://element.io/fr" %}

***

### Flarum

{% embed url="https://www.flarum.org" %}

Flarum est une plateforme open-source conçue pour créer et gérer des forums communautaires

**Installation**

{% embed url="https://docs.flarum.org/install" %}

{% hint style="info" %}
Si l'installation s'avère trop complexe, vous pouvez créer votre forum en quelques secondes sur [**Free Flarum**](https://www.freeflarum.com), un service communautaire (qui n'est pas affilié à l'équipe en chage de Flarum)
{% endhint %}

**Themes**

Une sélection de liste de thèmes pour Flarum

* BetterFLarum - Next Admin UI : [https://github.com/betterflarum/nextadmintheme](https://github.com/betterflarum/nextadmintheme)
* Asirem : [https://github.com/afrux/asirem](https://github.com/afrux/asirem)
* Flarum-theme-fedora-fr : [https://github.com/Fedora-Fr/flarum-theme-fedora-fr](https://github.com/Fedora-Fr/flarum-theme-fedora-fr)
* OXO theme : [https://github.com/yannisme/flarum-oxo-theme](https://github.com/yannisme/flarum-oxo-theme)

***

## Prise de Rendez-vous

{% embed url="https://cal.rs/" %}

Connectez CalDAV, Google Agenda, Microsoft 365 ou Exchange. Proposez à vos invités un créneau horaire qui convient à tous. Réunions individuelles, équipes et ressources partagées, sur votre infrastructure.

***

## Compliance page

{% embed url="https://www.vanta.com/products/trust-center" %}
