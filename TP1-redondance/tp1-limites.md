# TP1 - Limites de la redondance keepalived
Bilal Chaybouti

| Limite constatée | Preuve obtenue | Exigence pour le TP2 |
|---|---|---|
| L'état applicatif n'est pas répliqué | curl /uploads/ : le fichier export-flotte-2026-10.csv est listé par n1, absent sur n2 après la bascule (tp1-upload.txt) | Stockage répliqué ou partagé entre les noeuds |
| Rien ne garantit l'ordre « VIP après service » | nginx arrêté, n1 a gardé la VIP environ 7 s : sondes à 000 de 12:20:33 à 12:20:40 | Contraintes d'ordre et de colocalisation : la VIP seulement là où le service tourne |
| Aucune notion de quorum : un lien coupé = deux maîtres | Annonces VRRP bloquées sur n2 : 192.168.56.100 présente sur n1 et n2 en même temps (tp1-deux-maitres.txt) | Quorum (troisième vote) et isolement du noeud douteux (fencing) |
| La préemption fait basculer le service inutilement | Journal de n2 à 12:24:39 : priorité 150 reçue, retour en BACKUP alors que n2 fonctionnait | Maintenir le service sur le noeud actif (stickiness) |
| Aucun compteur d'échec, aucune politique de retentative | nginx arrêté n'a jamais été relancé : la VIP n'est revenue sur n1 (12:21:51) qu'après un systemctl start manuel | Surveillance avec relance automatique et seuil d'échecs avant migration |
