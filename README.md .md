# Evaluation finale cours sécurité domotique

Présentation vidéo du sujet : [Présentation évaluation finale Domotique - YouTube](https://youtu.be/C0V_k12uvZ8)



Après toutes ces heures passées à découvrir le grand domaine de la domotique, il est temps de mettre à l'oeuvre toutes vos nouvelles compétences pour voir ce que vous êtes capables de faire en quasi autonomie.Le sujet suivant regroupera un peu tous les tps vus précédemment pour produire un système domotique virtualisé complet. Il ne faudra surtout pas hésiter à vous inspirer des autres tps en cas de blocage même si, dans l'idéal, il serait bien de tout faire sans aide.

Contexte :

On considère que l'on est dans l'appartement d'un couple trentenaire ayant une activité professionnelle hors de leur domicile. Le couple est absent du domicile entre 7h30 et 18h du lundi au vendredi.

Le soir, ils aiment regarder la TV pendant environ deux heures entre 20h et 22h.

Ils vont ensuite dans leur chambre pour un moment calme d'environ 1h. Moment durant lequel ils lisent tous les deux un livre. Ils s'endorment vers 23h.

## Partie 1 : Scénario du "couple"

### Exercice 1 : Installer Home Assistant

Pour commencer le TP, installez Home Assistant. Afin de faciliter les choses, on va considérer que tout le TP sera virtualisé (machines virtuelles, entités simulés sur Home Assitant), ainsi vous ne serez pas just limité au matériel que vous auriez ou non à la maison.

*Pensez à donner une IP fixe à votre Home Assistant, cela évitera des surprises.*

### Exercice 2 : Simuler des entités

Créez 4 lampes sur l'interface web de Home Assistant.

### Exercice 3 : Créer des automatisations

Mettre en place les scénarios et automatisations correspondants au contexte décrit au début du tp.

Voici la réparition des lampes :

* Lampes 1 & 2 : Salon/Salle à manger

* Lampes 3 & 4 : Chambre

Vous devez :

* Prendre en compte les heures de présence et d'absence du couple.

* Vous mettre à la place du couple selon les moments de la journée. Quel type de luminosité voulez-vous en regardant un film ? En lisant un livre ? En vous réveillant ? En mangeant ?

N'hésitez pas à noter la justification de vos choix quelque part, cela pourrait vous servir lors du rendu final.

## Partie 2 : Scénario "libre"

Dans cette deuxième partie du tp, vous allez pouvoir donner libre court à votre imagination en explorant les fonctionnalités de Home Assistant.

Vous devez ajouter au moins deux nouvelles choses sur votre tp :

* Sécurité réseau

* Entités simulées

* Automatisations

* ...

Soyez créatifs !

N'oubliez pas de justifier chacun de vos choix, leur intérêt, l'apport réel de ces éléments domotiques d'après vous. Ajoutez en autant que vous le souhaitez. Deux est le minimum requis pour ce tp, mais ne vous limitez pas à si peu.

#### Modalités de rendu

Produire une vidéo présentant tout ce qui a été mis en place, à la fois pour la partie 1 et surtout pour la partie 2. Il faut penser à justifier chaque choix et leur intérêt dans l’infrastructure domotisée.  
Le cas échéant, extraire tous les fichiers de configuration que vous auriez pumettre en place et expliquer tout ce qu’ils permettent de faire.

Le tout est à déposer sur un dépôt github vous appartenant, le lien du dépôt github sera à envoyer à l’adresse mail [sylvain.brois@myskolae.fr](mailto:sylvain.brois@myskolae.fr)

Vous serez corrigé dans les plus brefs délais.


