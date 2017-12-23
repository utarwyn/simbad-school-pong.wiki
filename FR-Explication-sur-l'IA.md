# Comment fonctionne l'IA du jeu ?

### Intégration au sein du jeu

Notre jeu est doté d'une IA capable de remplacer 1 ou 2 joueurs. Il est donc possible de lancer une partie avec deux IA indépendantes en duel. Les IAs prennent le contrôle des pads *"plateformes verticales"* et sont capables de savoir exactement ou se situe la balle à moment **t** donné. On leur a mis a disposition les mêmes moyens que pourrait avoir un joueur en jouant au jeu, afin de garder un jeu équitable : elles ont donc accès à la position de la balle, au fonction de mouvement du pad et au score actuel de la partie.

### Un système de prédiction intelligent

Pour obtenir une IA réactive et rapide, nous avons basé leur fonctionnement sur un système de prédiction complet. Ce dernier est capable de savoir à tout moment où va se diriger la balle, et ce **même si elle doit rebondir plusieurs fois** avant d'arriver au *pad*. L'IA est donc capable de se déplacer à l'endroit prédit et ainsi ne rater **quasiment jamais** la balle. Toutefois, pour rendre le jeu plus simple, nous avons appliqué une marge d'erreur sur la prédiction *suivant son niveau* : elle peut donc se tromper de lieu d'arrivée et ainsi louper la balle.

### Comment évolue-t-elle ?

Notre IA est évolutive, c'est-à-dire qu'elle est capable de s'améliorer ou de se détériorer suivant le score de la partie. Pour cela, nous avons joué sur son temps de réaction ainsi que sur sa marge d'erreur de prédiction. Cette évolution est établie sur 17 niveaux de difficulté : 1 niveau de base *par défaut*, 8 niveaux de plus en plus difficiles et 8 niveaux de plus en plus simples pour l'autre joueur. Cela permet de rendre la tâche de mettre un point plus ou moins difficile pour l'adversaire.

Dans un contexte normal, et pour respecter les conventions d'une IA de ce type, il est nécessaire de mettre à disposition les mêmes outils et les mêmes techniques pour un joueur et pour une IA. Ainsi, dans notre cas, il était normalement préférable de ne pas modifier la vitesse du pad de l'IA et garder la même vitesse pour les deux entités. Nous avons toutefois fait le choix de ne pas suivre cette règle pour rendre le jeu vraiment plus simple ou vraiment plus dur et ainsi percevoir la différence de difficulté de l'IA plus facilement. **Il est tout à fait possible de faire fonctionner le pad de l'IA à la même vitesse que celui du joueur**.

### Et si on parlait un peu technique ?

Pour implémenter correctement les deux entités *Joueur* et *IA*, nous avons utilisé une classe abstraite *Entity* pour regrouper les comportements parallèles aux deux types : gestion du score, gestion du *pad*. Les deux classes *Player* et *IA* se différencient de la sorte :
* Lors de l'initialisation d'un joueur, on se charge de lier le *pad* avec certaines touches du clavier afin que la personne puissent bouger sa plateforme et jouer ;
* Pour l'IA, c'est plus complexe : on créé notre système de prédiction, on défini le niveau de base et on lance dans un processus séparé *toutes les 20ms* le calcul de la prédiction et le mouvement du *pad*.

Pour calculer la prédiction, on utilise un algorithme qui trouve le lieu d'arrivée de la balle dans une certaine zone (ici la zone où le *pad* peut aller) en fonction de sa vélocité à un **instant t**. Il ajoute la vélocité sur une longue distance, prend en compte les potentiels rebonds, jusqu'à trouver un point de collision avec la zone décrite. Pour faire cela, nous avons dû transformer le plan 3D géré par Simbad en un plan 2D afin de faire nos calculs de prédiction.
Une fois la prédiction trouvée, on ajoute la marge d'erreur, et on déplace le *pad* jusqu'à la position générée par le système de prédiction en prenant en compte le temps de réaction et la vitesse définie du *pad*, c'est tout ! 👍 

> 
> **Code pour la gestion d'une entité :**
> * [Entity.java (Classe Entité abstraite)](https://github.com/utarwyn/simbad-school-pong/blob/master/src/main/java/pongpong/entity/Entity.java)
> * [Player.java (Classe pour gérer un joueur)](https://github.com/utarwyn/simbad-school-pong/blob/master/src/main/java/pongpong/entity/Player.java)
> ---
> **Code pour gérer une IA :**
> * [AI.java (Classe pour gérer une IA)](https://github.com/utarwyn/simbad-school-pong/blob/master/src/main/java/pongpong/entity/AI.java)
> * [AIPrediction.java (Classe pour stocker la prédiction d'une IA)](https://github.com/utarwyn/simbad-school-pong/blob/master/src/main/java/pongpong/entity/ai/AIPrediction.java)
> * [AILevel.java (Classe pour gérer le niveau d'une IA)](https://github.com/utarwyn/simbad-school-pong/blob/master/src/main/java/pongpong/entity/ai/AILevel.java)
>