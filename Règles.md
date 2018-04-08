Taille de carte fixe
Camera fixe



## Points à discuter
> Quand un point est décidé on peut le cocher
- [ ] Taille de niveau fixe ou extensible avec caméra qui bouge ?  
Guillaume: pour moi fixe, et why not extensible + camera dans une éventuelle V2, mais clairement avec le tchat + l'aspect communautaire on aura assez de taf jusqu'en juillet

- [ ] Point de spawn + point d'arrivée : fixes ou le user peut les choisir en créant la map ?  
Guillaume: le user peut les choisir, ça me semble facile à faire et évident mais je voulais votre opinion ^^

- [ ] Les différentes tiles existantes (voir liste ci-dessous, en ajouter si vous avez des idées !)

- [ ] Les différents objets existants (les objets placés au-dessus des tiles, et souvent interactifs avec le user) (voir liste ci-dessous aussi)

- [ ] Les déclencheurs : j'en avais parlé vite fait, c'est un nouveau bloc drag'n'drop qui se superpose aux actions pour les "conditionner" : l'action est lue seulement si la condition du déclencheur est vraie 
<img src="https://s7.postimg.org/91smmpul7/Capture_d_e_cran_2018-04-08_a_14.46.13.png" width="300">


## Idées de tiles (sprite sur le sol, la 1ère couche)
> on peut écrire en mode `code` avant le nom de texture à lui donner dans le code source  
- `grass` : l'herbe, basique, on peut marcher dessus
- `water` : l'eau, à priori bloquant / agit comme un mur ? Pour un chat ça me semble logique ^^ MAIS pourrait peut-être être traversé par un objet barque, planche ou truc du genre ?
- `stone` : sol en pierre, pareil que l'herbe, autre style graphique c'est tout
- `sand` : sable, même effet que herbe ou pierre, décoratif
- `hole-grass`, `hole-stone`... : pareil que l'herbe / la pierre, mais avec un trou ? ça infranchissable à priori, sauf si un objet nous permet d'enjamber ?
- `ice` : (tricky à coder celui-là ^^) de la glace, dès qu'on marche dessus le chat se déplace automatiquement dans la même direction parce qu'il glisse, peu importe les steps d'action qu'il doit suivre, jusqu'à être arrêté par un autre bloc ?
- `quicksand` : sable mouvant, texture un peu plus foncée que le sable classique, le chat peut se noyer dedans s'il reste stuck contre un mur ? xD



## Idées d'objets (sprite au-dessus du sol, des tiles, la 2e couche)
> pareil, hésitez pas à proposer des idées, et me dire si mes idées sont de la merde !
- `wall` : mur en pierre classique, infranchissable
- `low-wall` : muret, peut-être franchi / enjambé, mais avec une certaine condition ?
- `spiderweb` : toiles d'araignées, franchissable mais ralentit la vitesse du chat ?
- `boat` : barque, peut être uniquement placé sur un tile `water` et peut avoir 2 états : fixe ou en mouvement continu dans une direction définie
- `stair` : escalier ? mais franchement ça me semble chaud d'envisager des déplacements sur plusieurs étages sur les map, pareil je mettrais ça en V2 potentielle
- `npc` : un PNJ ? genre où dans l'éditeur le joueur peut pré-programmer ses mouvements en boucle, et qui pourrait intercepter le chat s'il le croise ?


## Propositions (pour pas salir ce qu'a fait minimus)

- `chien` : PNJ qui se déplace (ou pas) avec un rayon autour de lui de cases dangereuses, genre cases rouges avec 1 de portée tout autour du chien diagonales comprises
- `item activable` : un item qui te permet d'effectuer des actions sur la map une fois que le chat passe sur la case. exemple: un levier qui te fait apparaître un pont pour passer au dessus de l'eau

- `case dangereuse` : du coup c'est une tile qui te fait recommencer le niveau (maybe avec animation sur le sprite du chat pour montrer qu'il faut pas passer ici)
- `case boost` : une tile en mode flèche verte dans mario, qui te permet d'effectuer un déplacement plus rapidement, dans le cas des déplacements des PNJ pour les esquiver, ou bien pour donner de la vitesse afin de passer au dessus  d'un petit muret
