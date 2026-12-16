# TP3 - Ansible pour l'automatisation des tâches d'administration système

Bilal Chaybouti - BTC2, IPSSI - Architecture de systèmes répartis

adm pilote n1 et n2 avec Ansible : un rôle `web` idempotent, puis une mise à jour 1.0 -> 1.1 nœud par nœud en s'appuyant sur le standby Pacemaker du TP2.

**Rapport complet : [rapport-TP3-CHAYBOUTI.pdf](rapport-TP3-CHAYBOUTI.pdf)**

| Résultat | Valeur |
|---|---|
| Ping Ansible | pong sur n1 et n2, sans mot de passe |
| 2e passage de site.yml | changed=0 sur n1 et n2 |
| Rolling update 1.0 -> 1.1 | 7 lignes 000 (~3,5 s), 0 ligne 5xx, 112 lignes 200 |
| État final | X-App-Version: 1.1, aucun standby, aucune contrainte |
| Dépôt oreade-infra | 2 commits |

## Livrables

| # | Livrable | Fichier |
|---|---|---|
| 1 | Dépôt Ansible (hors .git) | [tp3-oreade-infra.tgz](tp3-oreade-infra.tgz) |
| 2 | Inventaire et ping | [tp3-inventaire.txt](tp3-inventaire.txt) |
| 3 | check --diff et idempotence | [tp3-idempotence.txt](tp3-idempotence.txt) |
| 4 | Log du rolling update | [tp3-rolling.log](tp3-rolling.log) |
| 5 | Réponses aux questions | [tp3-reponses.md](tp3-reponses.md) |
| 6 | git log --oneline | [tp3-gitlog.txt](tp3-gitlog.txt) |
| 7 | Snapshots fin-TP3 | [tp3-snapshots.txt](tp3-snapshots.txt) |

État final du cluster : [tp3-etat-final.txt](tp3-etat-final.txt)
