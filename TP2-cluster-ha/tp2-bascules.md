# TP2 - Synthèse des bascules
Bilal Chaybouti

Mesure : sonde HTTP sur la VIP toutes les 0,5 s depuis adm.
RTO = lignes en 000 ou 50x x 0,5 s.

| Scénario | RTO mesuré | Mécanisme de détection | Visible du client ? |
|---|---|---|---|
| 3.1 standby | 4 s (8) | Aucune détection : ordre de l'administrateur (pcs node standby n1). Arrêt nginx puis VIP sur n1, démarrage VIP puis nginx sur n2 | Oui, brève coupure planifiée |
| 3.1 move | 3,5 s (7) | Aucune détection : ordre de l'administrateur, via une contrainte cli-prefer temporaire | Oui, brève coupure planifiée |
| 3.2 1er kill | 3,5 s (7) | Opération monitor de nginx (toutes les 15 s) : échec, failcount = 1, relance sur place sur n1 | Oui |
| 3.2 2e kill | 15 s (30) | Monitor : 2e échec, migration-threshold=2 atteint, le groupe part sur n2 | Oui, la plus longue |
| 3.3 poweroff | 7 s (14) | Corosync : jeton non reçu (token 3000 ms) puis consensus (3600 ms), n2 déclaré perdu, groupe démarré sur n1 | Oui |

## Analyse
- Les coupures planifiées sont les plus courtes : rien à détecter.
- Un processus tué est détecté par le monitor de Pacemaker : la coupure dépend du
  moment où tombe le prochain contrôle (0 à 15 s), d'où 3,5 s puis 15 s.
- Un serveur éteint est détecté par Corosync en environ 6,6 s (token + consensus).
- Sans fencing, n1 a repris le service sans prouver que n2 était éteint
  (journal : "Blind faith: not fencing unseen nodes").
- Au retour de n2, le service est resté sur n1 grâce à resource-stickiness=100 :
  pas de seconde bascule, contrairement à la préemption VRRP du TP1.
