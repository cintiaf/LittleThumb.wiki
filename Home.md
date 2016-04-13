# Welcome to the LittleThumb wiki!

LittleThumb est un projet ambitieux et innovant initié par l'entreprise SmarDTV ainsi que ses collaborateurs AXYN, PIXMAP et Epitech. Il s'agit de développer une application mobile permettant le pilotage d'un robot de téléprésence. Il doit également, sans interaction avec un utilisateur, pouvoir retourner à sa position de départ ou à sa base de chargement de manière autonome (en mode "patrouille").

## Les partenaires

### SmarDTV
![SmarDTV_logo](http://www.coolmedia.it/wp-content/uploads/2014/08/logo_SMARDTV-300x50.png)

SmarDTV est à l'initiative du projet. Il s'agit d'un leadeur international dans les technologies de télévision payante. Membre fondateur du CI Plus Forum, SmarDTV conçoit et fabrique des modules hautement sécurisés et interchangeables qui offrent une alternative attrayante aux décodeurs pour accéder à la télévision payante.
Les étudiants d'Epitech Marseille ont bénéficiés d'un encadrement et d'un suivi de trois référents de SmarDTV ainsi que de leurs connaissances techniques et logistiques. SmarDTV a notamment fourni la tablette TANGO et une formation sur son SDK.

### AXYN
![Axyn_logo](https://pbs.twimg.com/media/Ces_B_8VAAAE4TC.jpg)

AXYN Robotique est une startup spécialisée dans la robotique dont l'objectif est la conception de robots d'aide aux personnes à mobilité réduite. Dans le cadre du projet, AXYN a fourni la base du robot Ubyx, une formation sur son architecture matérielle ainsi que des explications sur les notions de contrôleur PID et de filtre de Kalman.

### PIXMAP
![Pixmap_logo](http://www.pixmap3d.com/wp-content/uploads/2015/08/logo-pixmap-3d.png)

PIXMAP est une société qui propose une technique portable pour scanner un environnement en 3D, en temps réel et de façon photoréaliste. Les applications sont nombreuses et touchent des marchés aussi différents que l’immobilier, la robotique, les jeux vidéos et l'ingénierie. PIXMAP a abordés les concepts de robotique mobile, de navigation et fourni une formation sur le middleware ROS et leur SDK PIXMAP.

### Epitech
![Epitech_logo](http://hack.openedx.fr/images/logo-epitech.png)

Epitech est une école informatique qui forme en 5 ans des experts du secteur. Elle permet aux étudiants de transformer une passion en expertise via une pédagogie innovante, organisée par projets. Dans le cadre du projet, 5 étudiants de 3e année ont apportés leur connaissances techniques au développement des différents applications. 

## Le projet

Le projet se dénomme Little Thumb en référence au conte de Charles Perrault, le petit poucet, qui raconte l’histoire de sept enfants qui retrouvent leur chemin après avoir été abandonnés dans la forêt grâce à la prévoyance du plus jeune frère qui balisa la route à l’aide de cailloux.
 
Cette histoire est transposée aux robots de télé-présence afin de leur permettre de retrouver leur chemin jusqu’à leur station d’accueil après que l’utilisateur ait fini de s’en servir.

### Description

Un robot de télé-présence est utilisé pour interagir à distance dans un environnement donné. La personne qui prend le contrôle du robot doit savoir où il se trouve dans cet environnement afin de pouvoir s’y déplacer. Lorsque la tâche est terminée, la personne se déconnecte et le robot reste à l’emplacement sans avoir de capacité de navigation pour retourner à sa base de recharge. En conséquence, la personne suivante prend le contrôle d’un robot qui est à la fois à un emplacement indéterminé et avec un niveau intermédiaire de charge de ses batteries.

![tango](http://ausdroid.net/wp-content/uploads/2014/11/Project-Tango-White-640x378.png)

La solution développée lors de ce projet vise à exploiter la capacité de la tablette Google Tango afin de réaliser en temps réel une cartographie tridimensionnelle de l’environnement parcouru lors de l’utilisation du robot afin de lui permettre de refaire le parcours inverse lors de la déconnexion de la session de l’utilisateur. Grace à cette analyse de l’environnement, le robot sera à la fois capable de :

• Cartographier très précisément et sans aucun moyen de géolocalisation le parcours pour le réaliser en sens inverse.

• Adapter son parcours de retour en fonction des obstacles placés entre temps. Grace à l’analyse temps réel, le robot devra adapter le parcours pour contourner l’obstacle.

• Enfin, grâce à l’analyse permanente de l’environnement, la solution sera en mesure de faire une représentation tridimensionnelle de tout l’espace dans lequel le robot est amené à évoluer au fur et à mesure de ses déplacements. 

Il sera ainsi capable de construire un modèle 3D de tout l’espace et de le mettre à jour au cours du temps.

## Moyens mis en oeuvre

Le projet est initialement prévu pour mettre en œuvre un prototype développé par un consortium d’entreprises réunies autour de Google. Ce projet s’appelle TANGO. Il consiste à exploiter un nouvel ensemble de capteurs directement intégrés dans une tablette ou un smart phone pour scanner l’environnement proche afin d’exploiter les données 3D en temps réel. SmarDTV met à disposition du projet l’environnement de développement.

Le projet utilise également la plateforme robotisée de téléprésence UBYX sur laquelle la tablette TANGO prend la place de la tablette Android initialement utilisée. 

Enfin, le projet met en œuvre le framework Pixmap qui exploite un brevet issu de l’université de Sophia et du CNRS permettant de localiser, cartographier et d’orienter le robot dans un environnement indéterminé.  
