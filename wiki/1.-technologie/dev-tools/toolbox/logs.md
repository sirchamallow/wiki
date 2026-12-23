---
description: Pour vos logs, je vous conseil 3 outils open-source développer par Grafana.
icon: block-quote
---

# Logs

## Fonctionnement attendu&#x20;

Vos Serveurs / vos applis --> Alloy (collecte) --> Loki (stockage logs) --> Grafana (visualisation)

{% embed url="https://grafana.com/oss/alloy-opentelemetry-collector/" %}

**Alloy** = agent de collecte pour envoyer les logs vers Loki.

{% embed url="https://github.com/grafana/loki" %}

**Loki** = stockage + requêtes logs

{% embed url="https://grafana.com/oss/grafana" %}

**Grafana** = visualisation / dashboards logs

