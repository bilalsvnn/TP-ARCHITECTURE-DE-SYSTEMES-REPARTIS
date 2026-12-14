# TP1 - Redondance des services sur plusieurs serveurs

Bilal Chaybouti - BTC2, IPSSI - Architecture de systèmes répartis

Deux serveurs web (n1, n2) derrière une adresse IP flottante (192.168.56.100) gérée par keepalived / VRRP.

**Rapport complet : [rapport-TP1-CHAYBOUTI.pdf](rapport-TP1-CHAYBOUTI.pdf)**

| Panne provoquée sur n1 | Échecs | RTO |
|---|---|---|
| Arrêt du service nginx | 13 | 6,5 s |
| Arrêt brutal du serveur | 5 | 2,5 s |

## Livrables

| # | Livrable | Fichier |
|---|---|---|
| 1 | Mission 1 : curl et réponse | [tp1-mission1.txt](tp1-mission1.txt) |
| 2 | Configurations keepalived | [keepalived-n1.conf](keepalived-n1.conf), [keepalived-n2.conf](keepalived-n2.conf) |
| 3 | VIP sur un seul noeud | [tp1-vip.txt](tp1-vip.txt), [capture navigateur](capture-navigateur-vip.png) |
| 4 | Mesures du RTO | [tp1-rto.md](tp1-rto.md) |
| 5 | Tableau des limites | [tp1-limites.md](tp1-limites.md) |
| 6 | Snapshots fin-TP1 | [capture VirtualBox](capture-snapshots-fin-TP1.png) |

## Preuves complémentaires

- [tp1-bascule-service.log](tp1-bascule-service.log), [tp1-bascule-serveur.log](tp1-bascule-serveur.log), [tp1-retour-n1.log](tp1-retour-n1.log) : sondes toutes les 0,5 s
- [journal-keepalived-n2.txt](journal-keepalived-n2.txt) : bascules vues par n2
- [tp1-upload.txt](tp1-upload.txt) : fichier perdu après la bascule
- [tp1-deux-maitres.txt](tp1-deux-maitres.txt) : VIP présente sur les deux noeuds
