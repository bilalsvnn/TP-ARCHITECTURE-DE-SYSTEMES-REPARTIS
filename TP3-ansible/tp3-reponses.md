# TP3 - Réponses aux questions

Bilal Chaybouti - BTC2

## Mission 2.2 - Écarts révélés par `--check --diff`

Le diff est identique sur n1 et n2 :

- `iputils-arping` : paquet absent, à installer (tâche apt `changed`).
- `/var/www/oreade/index.html` :
  - `-<h1>OreadeTrack -- version 1.0</h1>` / `+<h1>OreadeTrack — version 1.0</h1>`
  - `+<p>Deploye par Ansible</p>`
- `/etc/nginx/sites-available/oreade` :
  - `+# Fichier gere par Ansible - toute modification locale sera ecrasee`
  - `+    add_header X-App-Version "1.0" always;`

`worker_connections` valait déjà 768 sur les deux nœuds : pas de changement.

Le 4e `changed` de n2 (contre 3 pour n1) n'est pas un écart de config. C'est le handler « Recharger nginx », qui ne s'exécute que sur le nœud où nginx tourne (n2 à ce moment-là).

Dans notre lab, n1 et n2 avaient été configurés avec les mêmes commandes au TP1. Il n'y avait donc pas de différence propre à n2. Le diff montre surtout l'écart entre la config faite à la main et l'état décrit par le code.

## Mission 3.3 - `serial: 1`, `max_fail_percentage: 0`, `crm_resource --wait`

- **`serial: 1`** traite les nœuds un par un. Un seul nœud est en standby à un instant donné, l'autre porte le service. Sans lui, Ansible mettrait n1 et n2 en standby en même temps : coupure totale.
- **`max_fail_percentage: 0`** arrête tout le playbook dès qu'un nœud échoue. Sans lui, un échec sur n1 n'empêcherait pas Ansible de passer à n2, et le cluster pourrait perdre ses deux nœuds.
- En résumé, `serial` limite **combien** de nœuds sont touchés à la fois, et `max_fail_percentage` décide **si on continue** après un échec. L'un ne remplace pas l'autre.
- **Sans `crm_resource --wait`**, Ansible enchaînerait juste après `pcs node standby`, alors que les ressources sont encore en train de migrer. Le contrôle « nginx ne tourne plus » échouerait ou, pire, on mettrait l'autre nœud en standby avant que le service soit remonté : coupure longue ou ressources arrêtées.

## Mesure du rolling update

- 1 seule bascule (n2 -> n1). n1 était passif : sa mise en standby n'a rien déplacé. Après l'`unstandby` de n2, la `resource-stickiness=100` a gardé le service sur n1.
- Coupure : 7 lignes `000` (environ 3,5 s, de 10:44:02.3 à 10:44:05.9).
- 0 ligne `5xx`, 112 lignes `200`.
- Fin : `X-App-Version: 1.1`, les deux nœuds servent la 1.1, aucun nœud en standby, aucune contrainte résiduelle.

Bonus non traité.
