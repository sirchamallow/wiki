---
icon: lightbulb-exclamation-on
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Astuces

### Commandes de bases

Voici 15 commandes **CMD** de base essentielles à connaître pour l'utilisation du terminal (l'invite de commandes) sous Windows. Elles sont particulièrement utiles pour la gestion des fichiers, l'obtention d'informations système et le dépannage réseau.\
\
Je vous recommande [l'usage de PowerShell](https://learn.microsoft.com/fr-fr/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.4) qui rendra l'expérience plus agréable.

1. **`DIR`** : Affiche la liste des fichiers et dossiers du répertoire courant
2. **`CD`** (ou `CHDIR`) : Permet de changer de répertoire ou d'afficher le répertoire courant
3. **`MKDIR`** (ou `MD`) : Crée un nouveau répertoire
4. **`RMDIR`** (ou `RD`) : Supprime un répertoire
5. **`COPY`** : Copie un ou plusieurs fichiers vers un autre emplacement
6. **`DEL`** : Supprime un ou plusieurs fichiers
7. **`REN`** (ou `RENAME`) : Renomme un fichier ou un répertoire
8. **`TYPE`** : Affiche le contenu d'un fichier texte
9. **`CLS`** : Efface l'écran de la console
10. **`IPCONFIG /ALL`** : Affiche les paramètres de configuration réseau
11. **`SLMGR /DLVSL`** : Affiche les paramètres de configuration réseau
12. **`PING`** : Teste la connectivité réseau vers une adresse IP ou un nom de domaine
13. **`SYSTEMINFO`** : Affiche des informations détaillées sur la configuration du système
14. **`TASKLIST`** : Affiche la liste des processus en cours d'exécution
15. **`TASKKILL`** : Permet de terminer un processus en cours d'exécution
16. **`SHUTDOWN`** : Permet d'éteindre, redémarrer ou mettre en veille l'ordinateur

***

### Télémétrie pilotes carte graphique Nvidia

Penser à désactiver la télémétrie activée par défaut de la suite _GeForce Experience_, un logiciel de **Nvidia** accompagnant bien souvent les drivers de la carte graphique. Ils remontent automatiquement des informations sur votre système au fabricant.\
\
Avec le refrain classique "nous nous servons de cette télémétrie pour améliorer ses pilotes et l'expérience de ses utilisateurs". Mais comme tout est chiffré, il n'y aucun moyen de savoir ce qui est envoyé réellement. Il n'est possible de désactiver cette option depuis l'interface des pilotes.\
\
Il vous sera nécessaire soit de vous plonger dans les tâches planifiées, le registre et les services de Windows en suivant par exemple [ce guide de PC-Astuces](https://www.pcastuces.com/pratique/astuces/4871.htm), ou un installant [ce package depuis Chocolatey](https://chocolatey.org/packages/disable-nvidia-telemetry).

***

### **Désactiver les services inutiles**

Pour des solutions officielles concernant l'optimisation de Windows, afin de Désactiver les services inutile&#x73;**,** il y a... le site de Microsoft (:

{% embed url="https://learn.microsoft.com/fr-fr/windows/iot/iot-enterprise/optimize-your-device/services" %}

***

### Lancer des applications automatiquement au démarrage

1. Sélectionnez le bouton **Démarrer** et faites défiler jusqu’à trouver l’application que vous souhaitez exécuter au démarrage.
2. Cliquez sur l’application, sélectionnez **Plus**, puis sélectionnez **Ouvrir l’emplacement du fichier**. L’emplacement où est enregistré le raccourci vers l’application s’ouvre. S’il n’y a pas d’option pour **Ouvrir l’emplacement du fichier**, cela signifie que l’application ne peut pas s’exécuter au démarrage.
3. Avec l’emplacement du fichier ouvert, appuyez sur la **touche de logo Windows** + **R** (fenêtre exécutez), tapez **shell:startup**, puis sélectionnez **OK**. Le dossier **Démarrage** s’ouvre.
4. Copiez et collez le raccourci de l’application à partir de l’emplacement du fichier dans le dossier **Démarrage**.

{% hint style="info" %}
Source : [https://support.microsoft.com/fr-fr/windows/configurer-des-applications-de-d%C3%A9marrage-dans-windows-115a420a-0bff-4a6f-90e0-1934c844e473](https://support.microsoft.com/fr-fr/windows/configurer-des-applications-de-d%C3%A9marrage-dans-windows-115a420a-0bff-4a6f-90e0-1934c844e473)
{% endhint %}

***

### Faire quelques vérifications

#### chkdsk

Vérifie le système de fichiers et les métadonnées du système de fichiers d’un volume à la recherche d’erreurs logiques et physiques.&#x20;

{% embed url="https://learn.microsoft.com/fr-fr/windows-server/administration/windows-commands/chkdsk" %}

#### sfc

La commande sfc /scannow analyse tous les fichiers système protégés et remplace les fichiers endommagés par une copie mise en cache. Les résultats de l'analyse seront affichés une fois ce processus terminé.

{% embed url="https://learn.microsoft.com/fr-fr/windows-server/administration/windows-commands/sfc" %}

{% embed url="https://support.microsoft.com/fr-fr/topic/utilisez-l-outil-v%C3%A9rificateur-des-fichiers-syst%C3%A8me-pour-r%C3%A9parer-les-fichiers-syst%C3%A8me-manquants-ou-endommag%C3%A9s-79aa86cb-ca52-166a-92a3-966e85d4094e" %}

***

### Réparer les fichiers de données Outlook (.pst et .ost) <a href="#page-header" id="page-header"></a>

{% embed url="https://support.microsoft.com/fr-fr/office/r%C3%A9parer-les-fichiers-de-donn%C3%A9es-outlook-pst-et-ost-25663bc3-11ec-4412-86c4-60458afc5253" %}

***

### Vérifier l'état de la batterie sur Windows

Ouvrez l'invite de commandes ou PowerShell en appuyant sur les touches `Win + X` et sélectionnez Invite de commandes en mode administrateur.&#x20;

Tapez la commande suivante et appuyez sur `Entrée` pour générez un rapport de batterie

```powershell
powercfg /batteryreport /output "C:\battery-report.html"
```

Et pour consulter le rapport, aller dans le dossier `C:\battery-report.html` et ouvrez ce fichier dans votre navigateur pour voir un rapport détaillé sur l'état de votre batterie (capacité de la batterie, l'historique d'utilisation...)

***

### Changer son adresse MAC Bluetooth <a href="#article-title" id="article-title"></a>

Windows ne permet pas tout le temps de le faire directement via les paramètres.

Avant de vous lancer dans ce genre de manipulations :&#x20;

{% hint style="danger" %}
L'adresse `00:00:00:00:00:00` (tous zéros) est interdite car elle peut rendre votre adaptateur inutilisable.
{% endhint %}

{% hint style="success" %}
Conservez l’adresse MAC d’origine si vous devez revenir en arrière. Pour restaurer la configuration initiale, il vous suffira de répéter l’opération en saisissant l’adresse d’origine.
{% endhint %}

Voici deux façon de faire la manipulation :

#### **Gestionnaire de périphériques**

1. Appuyez sur `Win + X` et sélectionnez **Gestionnaire de périphériques**.
2. Trouvez votre adaptateur Bluetooth sous la section **Bluetooth**.
3. Faites un clic droit sur l'adaptateur Bluetooth et sélectionnez **Propriétés**.
4. Allez dans l'onglet **Avancé** ou **Avancé** (selon la version de Windows).
5. Recherchez une option appelée **Adresse réseau** ou **Network Address**.
6. Si cette option est disponible, vous pouvez entrer une nouvelle adresse MAC. Si elle n'est pas disponible, cette méthode ne fonctionnera pas pour votre adaptateur.

#### Bluetooth MAC Address Changer

{% embed url="https://macaddresschanger.com" %}

***

### Installer Windows 11 en contournant TPM

{% embed url="https://next.ink/168574/windows-11-trois-methodes-pour-contourner-tpm-2-0/" %}

***

### Utilisation du Presse-papiers <a href="#page-header" id="page-header"></a>

Lorsque vous copiez du contenu sur votre PC, il est automatiquement copié dans le Presse-papiers pour que vous le colliez.

Pour activer votre Presse-papiers, sélectionnez touche **Windows + V**, puis sélectionnez **Activer**.&#x20;

Pour effacer l'historique du Presse-papiers  : Démarrer  > Paramètres  > Système  > Presse-papiers . Puis ensuite dans la zone Effacer les données du Presse-papiers, sélectionnez Effacer.

{% hint style="info" %}
Source : [https://support.microsoft.com/fr-fr/windows/obtenir-de-l-aide-pour-le-presse-papiers-30375039-ce71-9fe4-5b30-21b7aab6b13f](https://support.microsoft.com/fr-fr/windows/obtenir-de-l-aide-pour-le-presse-papiers-30375039-ce71-9fe4-5b30-21b7aab6b13f)
{% endhint %}

***

### Ajouter les secondes à l’horloge

Pour ajouter les secondes à l’heure dans la barre d’état système, procédez comme suit :

* Ouvrez les **Paramètres de Windows** (**Windows + I**).
* Cliquez sur **Personnalisation**.
* Cliquez sur la page **Barre des tâches** sur le côté droit.
* Cliquez ensuite sur **Comportements de la barre des tâches**.
* Cochez l’option **Afficher les secondes de l’horloge de la barre d’état système (utilise plus d’énergie)** pour afficher les secondes de l’horloge.

Une fois que vous avez effectué ces manipulations, l’horloge de Windows 11 affichera une horloge avec les heures, les minutes et les secondes :)

***

### Changer la mise en veille de l'ordinateur

{% embed url="https://support.microsoft.com/fr-fr/windows/param%C3%A8tres-d-alimentation-dans-windows-11-0d6a2b6b-2e87-4611-9980-ac9ea2175734" %}

***

### Désactiver l'hibernation

L’hibernation (ou veille prolongée) est un mode entre la veille et l’extinction du PC. Le contenu de la mémoire vive (la RAM) est mis dans un fichier « hiberfile » sur le disque avant de mettre l’ordinateur hors-tension. Cela peut s'avérer utile dans certains cas, mais si vous ne l’utilisez pas, penser à désactiver cette option (qui est activer par défaut).&#x20;

Lancer le terminal en tant qu’**administrateur** et tapez :

```bash
powercfg.exe /hibernate off
```

Par défaut, si la commande réussit, Windows **n'affiche aucun message** et passe simplement à la ligne suivante. Pour vérifier que la mise en veille prolongée a bien été désactivée, tapez cette seconde commande

```bash
powercfg /a
```

***

### Définir manuellement la mémoire virtuelle

Par défaut la gestion de la mémoire vive est gérer par Windows :/

Le mieux à faire lors de l'ouverture de gros fichiers est de définir manuellement la mémoire virtuel disponible sur votre poste.\
Vous gagnerez en performance et en vitesse :)

1. Dans l’onglet **Avancé**, section **Performances**, cliquer sur **Paramètres**
2. Aller dans l’onglet **Avancé** > section **Mémoire virtuelle** > cliquer sur **Modifier**
3. Décochez la case **Gestion automatique**
4. Sélectionnez le disque le plus rapide (SSD recommandé)
5. Choisissez **Taille personnalisée** : Taille initiale : RAM× 1
6. **Valider et redémarrer** : Cliquez sur OK, puis redémarrez votre PC

***

### Barre des tâches bloquée/ne fonctionne plus

Réinitialiser la barre des tâches Windows

1\. Appuyez simultanément sur les touches Windows + R pour ouvrir la fenêtre Exécuter.

2\. Tapez cmd dans le champ et appuyez sur OK pour ouvrir l’Invite de commandes.

Ouvrez l'invite de commandes

3\. Saisissez la commande suivante :

_`>taskkill /f /im explorer.exe && start explorer.exe`_

***

### Explorateur de fichiers ne s'ouvre plus&#x20;

Ouvrir l'explorateur de fichiers **en mode minimal**

1\. Appuyez simultanément sur les touches Windows + R pour ouvrir la fenêtre Exécuter.

2\. Tapez cmd dans le champ et appuyez sur OK pour ouvrir l’Invite de commandes.

Ouvrez l'invite de commandes

3\. Saisissez la commande suivante :

`explorer.exe /safe`

***

### Réinitialiser Windows Update manuellement

Cette méthode permet de repartir sur une base saine en réinitialisant entièrement les composants de Windows Update. Elle est particulièrement utile lorsque les fichiers du cache ou les services Windows sont endommagés.

Ouvrez Invite de commandes (admin).

Exécutez les commandes suivantes une par une :

```powershell
net stop wuauserv
net stop bits
net stop cryptsvc
ren C:\Windows\SoftwareDistribution SoftwareDistribution.old
ren C:\Windows\System32\catroot2 catroot2.old
net start wuauserv
net start bits
net start cryptsvc
```

Ces commandes arrêtent les services liés à Windows Update, renommant les dossiers temporaires défectueux avant de redémarrer les services.

&#x20;**Option bazooka :** Supprimer les fichiers présent dans le dossier C:\Windows\SoftwareDistribution\Download

***

### Windows Update

Listing des mise à jour, KB etc. Possible de les télécharger manuellement à l'unité

* Windows 11 : [https://www.catalog.update.microsoft.com/Search.aspx?q=%20Windows%2011](https://www.catalog.update.microsoft.com/Search.aspx?q=%20Windows%2011https://www.catalog.update.microsoft.com/Search.aspx?q=%20Windows%2011)
* Windows 10 : [https://www.catalog.update.microsoft.com/Search.aspx?q=%20Windows%2010](https://www.catalog.update.microsoft.com/Search.aspx?q=%20Windows%2010)
* Windows 8 : [https://www.catalog.update.microsoft.com/Search.aspx?q=%20Windows%208](https://www.catalog.update.microsoft.com/Search.aspx?q=%20Windows%208https://www.catalog.update.microsoft.com/Search.aspx?q=%20Windows%208)
* Windows 7 : [https://www.catalog.update.microsoft.com/Search.aspx?q=%20Windows%207](https://www.catalog.update.microsoft.com/Search.aspx?q=%20Windows%207https://www.catalog.update.microsoft.com/Search.aspx?q=%20Windows%207)

***

### Désactiver réseau (mode avion)

#### Désactiver le service radio

```powershell
sc config RmSvc start= disabled # Modifie la configuration du service "RmSvc" pour qu’il soit désactivé (ne démarre plus) → coupe les radios (Wi‑Fi, Bluetooth)
net stop RmSvc # Arrête immédiatement le service "RmSvc" en cours d’exécution → applique tout de suite le mode avion
```

#### Réactiver le service radio

```powershell
sc config RmSvc start= auto # Configure le service "RmSvc" pour qu’il démarre automatiquement → permet de réactiver les radios (Wi‑Fi, Bluetooth) au démarrage
net start RmSvc # Démarre immédiatement le service "RmSvc" → réactive tout de suite le réseau (sort du mode avion)
```

***

### Installation Windows11 en mode local

{% embed url="https://windowsforum.com/threads/windows-11-local-account-bypass-fragile-tricks-vs-enterprise-deployments.384055/" %}

***

### God Mode

Voici la marche à suivre pour activer le God mode de Windows 10, 11. Celui-ci vous donne accès à un ensemble de paramètres et d’options.

1. Positionnez vous sur le bureau de Windows
2. Ensuite faites un clic droit sur le bureau de Windows puis **Nouveau**.
3. Dans l’emplacement du raccourci, copier coller : **explorer shell:::{ED7BA470-8E54-465E-825C-99712043E01C}**
4. Validez.
5. Puis dans le nom du raccourci, saisissez **God Mode**.
6. Enfin pour accéder à ce dernier, il vous suffit de double-cliquer dessus.

La liste des raccourcis du God mode s’affiche :)
