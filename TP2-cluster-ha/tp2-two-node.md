# TP2 - La directive two_node: 1
Bilal Chaybouti

## Ce qu'elle fait au calcul du quorum
Le quorum exige normalement la majorité des votes : floor(2/2) + 1 = 2 votes sur 2.
Avec two_node: 1, votequorum abaisse ce seuil à 1 vote : un noeud seul garde le
quorum. Elle active aussi wait_for_all : au premier démarrage, le cluster attend
d'avoir vu les deux noeuds avant d'être quorate
(corosync-quorumtool -s : Flags: 2Node Quorate WaitForAll).

## Pourquoi elle est nécessaire
Sans elle, la perte d'un seul des deux noeuds fait perdre la majorité : le survivant
arrête ses ressources. Le cluster tomberait à chaque panne, ce qui est l'inverse du but.

## Pourquoi elle est dangereuse
Un noeud seul ne peut pas savoir si l'autre est arrêté ou seulement injoignable.
Si le lien entre n1 et n2 est coupé, chacun garde le quorum avec son propre vote et
démarre les ressources : deux noeuds portent la VIP, c'est le split-brain.
two_node suppose donc un fencing : le premier noeud qui éteint l'autre gagne.
Ici, stonith-enabled=false supprime ce garde-fou. La vraie solution est un troisième
vote externe (qdevice, TP5).
