# TP1 - Mesure du temps d'indisponibilité (RTO)
Bilal Chaybouti

Mesure : une sonde HTTP sur la VIP toutes les 0,5 s. RTO = nombre d'échecs x 0,5 s.

| Panne provoquée sur n1 | Échecs | RTO |
|---|---|---|
| Arrêt du service (systemctl stop nginx) | 13 | 6,5 s |
| Arrêt brutal du serveur (poweroff) | 5 | 2,5 s |

## 3.1 Arrêt du service
Le bloc track_script a fait perdre la VIP à n1. La sonde doit échouer 2 fois
(fall 2, interval 2), soit 2 à 4 s. La priorité de n1 passe alors à 150 - 60 = 90,
sous les 100 de n2. n2 ignore les annonces à 90 et prend la VIP après environ 3,6 s.
Avec weight -20, n1 serait resté à 130, au-dessus de 100 : pas de bascule, et le
service serait resté coupé alors que n2 fonctionnait.

## 3.2 Arrêt brutal du serveur
n1 n'envoie plus aucune annonce. n2 prend la VIP après environ 3 x advert_int, plus
un court délai lié à sa priorité. C'est plus rapide, car il n'y a pas à attendre
d'abord les deux échecs de la sonde.

## Retour de n1
n1 a repris la VIP dès son retour (12:24:39) alors que n2 fonctionnait : c'est la
préemption. Elle provoque une seconde bascule inutile. Aucune sonde en échec n'est
visible au moment du passage. Contre-mesure : nopreempt, avec state BACKUP sur les
deux noeuds.
