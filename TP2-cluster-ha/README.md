# TP2 - Cluster de haute disponibilité avec Pacemaker / Corosync

Bilal Chaybouti - BTC2, IPSSI - Architecture de systèmes répartis

Cluster à deux noeuds (n1, n2) : la VIP 192.168.56.100 puis nginx, dans un groupe géré par Pacemaker.

**Rapport complet : [rapport-TP2-CHAYBOUTI.pdf](rapport-TP2-CHAYBOUTI.pdf)**

| Scénario | RTO |
|---|---|
| Standby de n1 | 4 s |
| Move vers n1 | 3,5 s |
| 1er kill de nginx (relance sur place) | 3,5 s |
| 2e kill de nginx (migration) | 15 s |
| Extinction brutale du noeud actif | 7 s |

## Livrables

| # | Livrable | Fichier |
|---|---|---|
| 1 | État du cluster et quorum | [tp2-cluster.txt](tp2-cluster.txt) |
| 2 | Explication de two_node: 1 | [tp2-two-node.md](tp2-two-node.md) |
| 3 | Ressources et propriétés | [tp2-ressources.txt](tp2-ressources.txt), [tp2-curl-vip.txt](tp2-curl-vip.txt) |
| 4 | Tableau des bascules | [tp2-bascules.md](tp2-bascules.md) |
| 5 | Les cinq logs | [standby](tp2-standby.log), [move](tp2-move.log), [kill1](tp2-kill1.log), [kill2](tp2-kill2.log), [poweroff](tp2-poweroff.log) |
| 6 | Réponses aux questions | [tp2-reponses.md](tp2-reponses.md) |
| 7 | Snapshots fin-TP2 | [tp2-snapshots.txt](tp2-snapshots.txt) |

Extrait de journal de la mission 3.3 : [tp2-journal-poweroff.txt](tp2-journal-poweroff.txt)
