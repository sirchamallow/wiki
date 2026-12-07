---
description: TDR (Time Domain Reflectometer)
icon: ethernet
---

# Tester un câble réseau

Certains switches manageables savent tester eux-mêmes le câble branché sur un port cuivre, sans testeur externe. Cette fonction s'appelle **TDR** (_Time Domain Reflectometer_), ou **VCT** (_Virtual Cable Test_) chez Huawei. Elle indique l'état de chacune des quatre paires du câble et, en cas de défaut, la distance approximative à laquelle il se situe.

### Fonctionnement

Le switch envoie une impulsion électrique dans le câble. Si le signal rencontre une coupure, un court-circuit ou un changement d'impédance, une partie de l'énergie revient vers le port. Le switch mesure le temps aller-retour et le convertit en distance.

Un câble RJ45 contient quatre paires (1-2, 3-6, 4-5 et 7-8). Le test les analyse chacune séparément. Il permet donc de repérer un câble « à moitié mort » : une liaison en 100 Mb/s fonctionne avec deux paires seulement, alors qu'une liaison en Gigabit en exige quatre.

### Détection

<table><thead><tr><th width="214">État affiché</th><th>Signification</th></tr></thead><tbody><tr><td><strong>Normal / OK / good</strong></td><td>La paire est intacte.</td></tr><tr><td><strong>Open</strong></td><td>Coupure, câble débranché à l'autre bout, ou paire non terminée par l'équipement distant.</td></tr><tr><td><strong>Short</strong></td><td>Court-circuit à l'intérieur d'une paire ou entre deux paires.</td></tr><tr><td><strong>Impedance mismatch</strong></td><td>Impédance anormale, souvent liée à un câble abîmé ou mal serti.</td></tr></tbody></table>

### Switchs compatibles

La fonction dépend du constructeur, de la gamme et du type de port.\
Elle est présente sur de nombreux switches manageables, mais pas sur tous :)\
Il faut vérifier dans la documentation du modèle exact.

<table><thead><tr><th width="177">Constructeur</th><th width="143">Nom de la fonction</th><th>Lancer le test</th><th>Afficher le résultat</th></tr></thead><tbody><tr><td><strong>Cisco Catalyst</strong></td><td>TDR</td><td><code>test cable-diagnostics tdr interface Gi1/0/1</code></td><td><code>show cable-diagnostics tdr interface Gi1/0/1</code></td></tr><tr><td><strong>Aruba / HPE (ArubaOS-Switch)</strong></td><td>Cable diagnostics</td><td><code>test cable-diagnostics 1-2</code></td><td><code>show cable-diagnostics</code></td></tr><tr><td><strong>Aruba (AOS-CX)</strong></td><td>Cable diagnostics</td><td><code>diag cable-diagnostic test 1/1/1</code></td><td><code>diag cable-diagnostic show 1/1/1</code></td></tr><tr><td><strong>Huawei</strong></td><td>VCT</td><td><code>virtual-cable-test</code><br>(en mode interface)</td><td><code>display interface GigabitEthernet 0/0/1 virtual-cable-test</code></td></tr><tr><td><strong>Juniper EX</strong></td><td>TDR</td><td><code>request diagnostics tdr start interface ge-0/0/1</code></td><td><code>show diagnostics tdr interface ge-0/0/1</code></td></tr></tbody></table>

### Procédure type (exemple Cisco)

Repérer le port à tester et le câble qui y est branché.

Lancer le test

```bash
test cable-diagnostics tdr interface GigabitEthernet1/0/14
```

Attendre quelques secondes, puis afficher le résultat

```bash
show cable-diagnostics tdr interface GigabitEthernet1/0/14
```

Exemple de résultat (illustration)

```
Interface  Speed  Local pair  Pair length        Remote pair  Pair status
---------  -----  ----------  -----------------  -----------  -----------
Gi1/0/14   1000   Pair A      N/A                Pair A       Normal
                  Pair B      N/A                Pair B       Normal
                  Pair C      12 +/- 10 meters   Pair C       Open
                  Pair D      N/A                Pair D       Normal
```

Ici, la paire C est coupée à environ 12 mètres du switch, avec une marge d'erreur importante.

### Bien lire les résultats

* **Une distance n'est qu'une estimation.** La marge d'erreur varie selon le modèle, de quelques mètres à ±10 m, ou ±10 % de la longueur sur certains Aruba.
* **Selon les modèles, une paire saine peut afficher une distance de 0** (Catalyst récents) : seules les paires défectueuses reçoivent une distance.
* **Une liaison en 100 Mb/s n'utilise que deux paires.** Les deux autres peuvent apparaître _Open_ ou _Not Supported_ sans que le câble soit défectueux.
* **Relancer le test deux ou trois fois** et comparer les résultats limite les faux diagnostics.
* **Pour une mesure plus fiable**, débrancher l'équipement distant : le test donne alors la longueur réelle du câble.

### Précautions

* **Le test peut interrompre la liaison** quelques secondes. Sur Aruba et Huawei, le switch prévient que le service sera coupé. Il ne faut donc pas le lancer sur un port critique en production sans prévenir.
* **Ne pas modifier la configuration du port** pendant le test.
* **Si l'équipement distant utilise l'Auto-MDIX**, les résultats peuvent être erronés (documentation Cisco).
* **Seuls les ports cuivre sont concernés.** Les ports SFP et la fibre ne sont pas supportés. Pour une fibre, il faut consulter les niveaux optiques (DOM) ou utiliser un testeur optique.

### Quand utiliser un testeur de câble externe

Le TDR du switch est un outil de première intention : il permet de savoir rapidement si le câble est en cause et à peu près où. Il ne remplace pas un testeur ou un certificateur de câblage, qui reste nécessaire pour vérifier la conformité d'une installation neuve (catégorie, diaphonie, atténuation) ou pour localiser précisément un défaut.
