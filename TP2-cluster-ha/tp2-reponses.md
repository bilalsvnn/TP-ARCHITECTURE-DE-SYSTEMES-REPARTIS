# TP2 - Réponses aux questions
Bilal Chaybouti

## Mission 1.3 - two_node: 1
Voir tp2-two-node.md.

## Mission 2.4 - Quelle exigence du TP1 chaque élément satisfait-il ?
- Le groupe oreade_web : l'ordre « VIP après service ». La VIP démarre puis nginx,
  l'arrêt se fait dans l'ordre inverse, et les deux restent sur le même noeud
  (ordre et colocalisation implicites).
- resource-stickiness=100 : la préemption. Le service reste sur le noeud où il
  tourne au lieu de revenir automatiquement sur n1.
- migration-threshold=2 : l'absence de compteur d'échecs. Pacemaker relance nginx sur
  place au premier échec et déplace le groupe au deuxième.

## Mission 3.1 - Pourquoi move-with-constraint et ban doivent être suivis de clear
Ces commandes ne déplacent pas seulement la ressource : elles créent une contrainte
de localisation permanente (cli-prefer-oreade_web pour move, cli-ban pour ban).
pcs resource clear la supprime ("Removing constraint: cli-prefer-oreade_web").
Si on l'oublie, la contrainte reste active : après un move vers n1, le cluster
ramènera le service sur n1 dès que possible, et après un ban, il n'utilisera plus
jamais le noeud banni. Lors d'une panne future, la bascule peut être bloquée ou
annulée par une règle que plus personne ne se rappelle avoir posée.
