---
description: Réagir après une fuite de données personnelles
icon: faucet-drip
---

# Fuite de données

Une fuite de données (ou « violation de données ») est un accès ou une divulgation non autorisés d'informations personnelles détenues par un organisme : site web, entreprise, association, administration… Elle peut être accidentelle ou malveillante. Recevoir un message d'alerte ne signifie pas que vos données ont déjà servi à frauder, mais le risque d'hameçonnage, d'usurpation d'identité, d'escroquerie ou de piratage de comptes augmente. Plus on réagit tôt, plus on limite les dégâts.

Cette page est un guide pratique : que faire, dans quel ordre, et vers qui se tourner.

## Dans les premières heures

### Comprendre

* Lisez attentivement le message reçu et **conservez-le** : il prouvera plus tard que vous étiez concerné.
* Vérifiez son authenticité sans cliquer sur les liens qu'il contient : saisissez vous-même l'adresse du site officiel de l'organisme dans votre navigateur, ou ouvrez son application.
* Relevez précisément les catégories de données touchées (identité, coordonnées, mot de passe, IBAN, carte bancaire, pièce d'identité, numéro de sécurité sociale…). Cette liste détermine les actions à mener
* Si le message ne le précise pas, interrogez l'organisme concerné. Lui seul peut confirmer si vous faites partie des personnes touchées

### Sécuriser

1. Changez en priorité le mot de passe du service touché, puis celui de **tous les comptes qui utilisaient le même mot de passe**, en commençant par votre **messagerie principale** (c'est elle qui permet de réinitialiser la plupart des autres comptes).
2. Utilisez un mot de passe solide et **unique** pour chaque compte ; un gestionnaire de mots de passe facilite cette organisation. Je vous recommande Proton Pass ou Bitwarden
3. Activez la **double authentification** partout où c'est possible. Si le choix existe, préférez une application d'authentification au code reçu par SMS, car le SMS est lié à votre numéro de téléphone (voir « Perte de réseau » plus bas).

### Vigilance

Dans les jours suivant une fuite, soyez très prudent face à tout message ou appel inattendu, alarmant ou trop séduisant. Ne cliquez sur aucun lien suspect, n'ouvrez aucune pièce jointe douteuse et ne donnez jamais mot de passe, code reçu par SMS ou numéro de carte.

***

## Adapter votre réponse

<table><thead><tr><th width="198">Données touchées</th><th width="236">Risque principal</th><th>Réaction prioritaire</th></tr></thead><tbody><tr><td>Mot de passe ou identifiant</td><td>Prise de contrôle de comptes</td><td>Changer les mots de passe, activer la double authentification</td></tr><tr><td>Coordonnées (e-mail, téléphone, adresse)</td><td>Hameçonnage ciblé, faux conseillers</td><td>Rester vigilant face aux messages et appels</td></tr><tr><td>IBAN</td><td>Prélèvements frauduleux</td><td>Prévenir la banque, surveiller le compte</td></tr><tr><td>Carte bancaire</td><td>Paiements frauduleux</td><td>Faire opposition à la carte</td></tr><tr><td>Pièce d'identité, état civil</td><td>Usurpation d'identité</td><td>Surveiller son nom, déposer plainte en cas d'usage</td></tr><tr><td>Numéro de téléphone</td><td>Détournement de la ligne (SIM swapping)</td><td>Surveiller la ligne, alerter l'opérateur en cas de perte de réseau</td></tr></tbody></table>

### IBAN

* Informez votre banque de la fuite et demandez-lui d'être particulièrement attentive aux mouvements sur votre compte.
* Consultez régulièrement vos relevés, et activez si possible les notifications de paiement.
* Dans votre espace en ligne, regardez quels créanciers sont autorisés à vous prélever. Si votre banque propose une « liste blanche » (n'autoriser que certains créanciers), mettez-la en place.
* Ne signez aucun mandat de prélèvement dont vous ne connaissez pas l'origine.
* **Prélèvement que vous ne reconnaissez pas :** signalez-le à votre banque et demandez son remboursement. Une opération non autorisée peut être signalée dans un délai de **13 mois** après le débit, mais mieux vaut agir immédiatement. Pour un prélèvement que vous aviez autorisé (mandat signé) mais dont le montant vous paraît abusif, le délai de demande de remboursement est de **8 semaines**.

### Carte bancaire

1. Faites **opposition** sans attendre, par l'application ou le service téléphonique de votre banque (le numéro figure au dos de la carte), ou via le serveur interbancaire `0 892 705 705` (24 h/24, 7 j/7, numéro surtaxé). Certaines banques ne sont pas rattachées à ce serveur : utilisez alors leur numéro dédié.
2. Notez le **numéro d'enregistrement** remis lors de l'opposition : il constitue une trace datée de votre démarche.
3. Sachez que l'opposition est **irréversible** : même si vous retrouvez la carte, elle ne pourra pas être réactivée, et une nouvelle carte sera nécessaire.
4. Contrôlez vos derniers paiements et signalez à la banque ceux que vous ne reconnaissez pas.
5. En cas de fraude à la carte sur Internet, vous pouvez en plus **signaler les faits en ligne** (service « Perceval » sur Service-Public, accès via FranceConnect) : vous recevez un récépissé qui facilite les échanges avec la banque.

{% hint style="info" %}
Un IBAN seul ne permet pas de payer par carte. Si seul l'IBAN a fuité, faire opposition à la carte est inutile.
{% endhint %}

### Identité

Une identité complète peut servir à ouvrir des comptes, souscrire des crédits ou des abonnements. Soyez attentif à tout signe inhabituel : courrier d'une banque à propos d'une opération inconnue, refus de crédit inexpliqué, relance pour une dette que vous ne connaissez pas.&#x20;

En cas de doutes :

* **Fichier Ficoba** : depuis votre espace particulier sur _impots.gouv.fr_, vous pouvez demander la liste des comptes bancaires ouverts à votre nom en France. Ce fichier indique l'existence des comptes, pas leur solde ni leurs opérations. [Démarche sur Service-Public.fr](https://www.service-public.gouv.fr/particuliers/vosdroits/F2233)
* **Fichiers de la Banque de France** (dont le FICP, fichier des incidents de remboursement des crédits aux particuliers) : la consultation est gratuite [et se demande en ligne](https://accueil.banque-france.fr/uti/#/accueil) (connexion via FranceConnect, courrier signé et copie de pièce d'identité à joindre).

{% hint style="warning" %}
Un compte ou un crédit que vous n'avez jamais ouvert est le signe d'une usurpation d'identité : déposez plainte rapidement et prévenez vos banques.
{% endhint %}

### Numéro de téléphone

Avec des données personnelles suffisantes, un fraudeur peut se faire passer pour vous auprès de votre opérateur et faire transférer votre numéro vers une carte SIM (ou une eSIM) qu'il contrôle. Il reçoit alors vos SMS, y compris les codes de validation bancaires et de réinitialisation de mots de passe. On appelle cette technique le « SIM swapping »

**Signes d'alerte :** perte brutale et inexpliquée du réseau mobile en zone habituellement couverte, mention « Appels d'urgence uniquement » ou « Carte SIM absente », message de l'opérateur annonçant un changement de SIM que vous n'avez pas demandé, alertes de modification de mot de passe non sollicitées.

**Que faire :**

1. Contactez immédiatement votre opérateur **depuis un autre téléphone** pour signaler la situation et faire bloquer la SIM frauduleuse.
2. Prévenez votre banque et vérifiez vos comptes sensibles (banque, messagerie, cloud, réseaux sociaux).
3. Changez vos mots de passe et passez, si possible, à une double authentification par application.
4. Déposez plainte.

***

## Dans les semaines qui suivent

Les données volées peuvent être exploitées longtemps après la fuite. La vigilance doit donc durer, notamment sur les 30 jours suivants et au-delà.

* Continuez à surveiller vos comptes bancaires et activez les notifications de paiement.
* Vérifiez dans vos comptes en ligne importants les **appareils et sessions connectés**, et supprimez tout accès inconnu.
* Contrôlez vos **adresses e-mail et numéros de récupération** : un pirate pourrait les avoir modifiés.
* Dans votre messagerie, vérifiez qu'aucune **règle de redirection ou de filtrage** n'a été créée à votre insu.
* Faites des **captures d'écran** de toute activité suspecte, elles serviront de preuves.
* Signalez les messages frauduleux :
  * SMS : transférez-le au **33700** (plateforme gratuite de lutte contre les SMS et appels indésirables, ou formulaire sur [33700.fr](https://www.33700.fr/))
  * E-mails : utilisez la plateforme **Signal Spam** ([signal-spam.fr](https://www.signal-spam.fr/)).

***

## Si vos données ont déjà été utilisées

1. **Rassemblez les preuves** : message d'alerte de l'organisme, e-mails et SMS frauduleux, captures d'écran, relevés bancaires, courriers reçus.
2. **Contactez votre banque** pour toute opération frauduleuse et demandez le remboursement.
3. **Déposez plainte** auprès d'un commissariat ou d'une brigade de gendarmerie, ou adressez un courrier au procureur de la République. L'usurpation d'identité est un délit.
4. Si vous estimez que l'organisme n'a pas protégé vos données comme il le devait, vous pouvez aussi **saisir la CNIL**. Cette démarche est distincte de la plainte pénale et peut se cumuler avec elle.&#x20;
5. Pour être guidé, la plateforme **Cybermalveillance.gouv.fr** propose des fiches pratiques et une assistance aux victimes.

***
