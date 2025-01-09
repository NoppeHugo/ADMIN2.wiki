2021-2022 
ADMINISTRATION DES RÉSEAUX 
JULIE FINO 
EPHEC 3TI 
Professeur : M. Vanlerberghe  
Julie Fino  
Administration des réseaux – théorie 
EPHEC 3TI 2021/2022 
Plan du cours  
I. 
II. 
III. 
IV. 
V. 
VI. 
VII. 
VIII. 
IX. 
Introduction 
Réseaux 
Datacenter 
Virtualisation 
Windows Server 
Domain & Active Directory 
Services réseaux 
Sécurité  
Monitoring 
I. Introduction  
Qu’est-ce qu’un administrateur réseaux ? 
Un administrateur réseaux va définir l’architecture d’un système (lesquels sont nécessaire pour 
l’entreprise), organiser les ressources, gérer les performances/utilisateurs, installer et configurer les 
machines, sécuriser le système, maintenir un bon fonctionnement, … 
Le réseau c’est ce que l’on connaît tous (la couche des équipements : switch, firewall, router, ...) 
au-dessus de cette couche, il y a d’autres éléments qui viennent se greffer : couche système 
(servers), couche stockage (disques array), couche services (faire tourner les services ftp, filesharing, 
…). En tant qu’administrateur réseau, on va délivrer ces services aux couches supérieures (back-office 
(=écriture en base de données, …), front-office (=interface que le client utilise), …). 
Les différents services vont être traités en petites fonctions, par différents niveaux de supports. 
Une fois que l’infrastructure est mise en place (architecture/design) par la couche engineering, elle 
va passer par la couche opérations (on prend soin de l’application). La dernière couche est la couche 
Helpdesk qui va recevoir les demandes/problèmes clients. 
Le but de l’administrateur réseau est d’assurer la mission de l’organisation (=core business / 
domaine d’activité premier de l’entreprise) de la société.  
Le pré-stage consiste en l’installation, la configuration, l’accessibilité et protéger un réseau 
d’entreprise. 
1 
Julie Fino  
EPHEC 3TI 2021/2022 
Exercice : prendre l’exemple d’une organisation et définir son core business, dessiner un réseau 
pouvant remplir les missions de cette organisation (citer un maximum de composants pouvant 
intervenir dans ce réseau et leurs utilités). 
En général, on part d’internet lié à un firewall qui mène vers 3 zones différentes : DMZ, Trusted 
zone (ou production, rassemble les éléments critiques pour le core business avec une sécurité 
maximale) et User zone. 
Représentations d’un réseau & topologies 
La représentation d’un réseau peut être logique ou physique. Logique montre la manière dont 
l’information circule au travers des équipements, physique montre l’emplacement réel des matériels 
au sein du réseau. 
La topologie en anneau représente une boucle avec un passage d’un jeton, il n’y a pas de collision 
de paquet, on y retrouve un MAU (=hub), un SPOF (single point of failure). 
La topologie hiérarchique, ressemble à une arborescence, on retrouve un SPOF, elle est divisée en 
niveaux, on le retrouve dans le réseau d’entreprise. 
La topologie en bus, simple, un seul câble physique, la panne d’un nœud ne coupe pas la 
transmission entre les autres nœuds, le signal est atténué avec la longueur des câbles, on a un risque 
de collision, présence du SPOF. 
La topologie étoile, la panne d’un nœud ne coupe pas la transmission entre les autres nœuds, il y 
a des collisions, de nombreux câbles, un SPOF. 
La topologie en maille (mesh), on retrouve plusieurs liaisons en point à point, la tolérance aux 
pannes est très élevée, beaucoup de liaisons, cela coute assez cher. 
Planification 
Réfléchir au plan d’adressage IP (quelles classes ?), création des subnets selon les différentes 
zones, un adressage qui diffère selon la zone géographique, les sous-réseaux, masques, …  
2 
Julie Fino  
EPHEC 3TI 2021/2022 
Réfléchir au plan de nommage, donner des noms qui vont résister à l’évolution du réseau. Si on a 
différents sites mais des servers qui réalisent la même chose, comment les nommer ?  
II. Réseaux 
On a 3 grands concepts : LAN (local area network), WAN (wide area network) et SAN (storage area 
network, réseau où vivent les équipements qui vont contenir les données). 
LAN (Local Area Network) 
On a 3 couches principales : l’access layer (ou les équipements utilisateurs sont interconnectés, 
elle fournit la connectivité aux utilisateurs -> switch L2), distribution layer ou agrégation layer 
(agrégation des différents équipements du niveau de l’access layer -> switch L2/L3) elle n’est pas 
toujours présente, la core layer (assure le routage pour tous les switchs du dessous, on y crée les 
vlan, les startégies de routage, … -> switch L3 / router), la edge layer (connectivité vers le monde 
extérieur (firewall, modem, internet, VPN, …). 
WAN (Wide Area Network) 
Permet d’interconnecter différents sites ensemble (= ISL Inter-Site Link), permet les accès aux 
sites distants, les bandes passantes sont plus importantes. 
Pour les technologies, on parle de Frame Relay, lignes dédiées (ISDN), switched connection MPLS 
(permettant les connections longues distances asynchrone), dark fiber (pour les courtes distances en 
synchrone), VPN. 
SAN (Storage Area Network) 
Pour les équipements de type fileserver, ils vont avoir un grand nombre de données qui y 
résident, elles font parties d’un cluster. On va interconnecter plusieurs servers avec plusieurs types 
de stockages. C’est un no drop environnement = on ne peut pas avoir de collision et de pertes 
C’est un réseau spécialisé capable de mutualiser des ressources de stockage.  Si on a des données 
sur des disques en local sur un serveur qui crash, les données sont perdues. Alors que comme le 
storage array est redondant en therme de disque, la panne d’un ou plusieurs disques n’entraine pas 
la perte des données. Les données peuvent toujours être reconstruite grâce à des bits de parités.  
3 
Julie Fino  
EPHEC 3TI 2021/2022 
Différence entre SAN (Storage Area Network = là où l’on va stocker toutes les données de 
l’entreprise), NAS (Network Attached Storage = serveur de stockage en réseau) et DAS (Direct 
Attached Storage = disque dure branché au PC, pas adapté aux entreprises). Certains SAN peuvent 
faire NAS. 
Différence entre block (on donne un espace disk et on l’utilise comme on le souhaite) et file (on 
donne un espace de stockage déjà formaté). Le SAN on est plus dans le block, le NAS, on est plus 
dans le file. 
Il y a des disques qui sont dans un array. Ils ne sont pas encore redondants, pour ça, il faut créer 
des raids groups et on va assigner des hot spares (disque de 
remplacement en cas de crash d’un disk).   
Une fois que les différents RAID vont être créés on va leur 
donner des volumes. Sur lesquels, on va créer les logicals 
unit.   
L’initiateur : La machine qui fait la demande, la target : La 
machine qui reçoit. Les SAN switch peuvent être à la fois 
Target et Initiateur (il interconnecte des fibres entre servers 
et des disques).   
Les protocoles utilisés en SAN sont : Fibre Channel, iSCSI 
et FCo 
On utilise des RAID (Redundant Array of Independent 
Disks), les niveaux les plus utilisés sont 0, 1,5 et 6. 
RAID 0 : Striping : on a 2 disques, on écrit sur un disque, puis sur l’autre (ping pong) cela permet 
de hautes performances MAIS si on perd un disque, on perd toutes les données. Capacité du plus 
petit élément fois le nb de disques. 
RAID 1 : Mirroring : 2 disques, on écrit sur un disque, les données sont copiées sur le deuxième 
disque, bonne protection des données. Capacité de la plus petite unité (si un disque de 500Go et un 
de 1TO, capacité max = 500Go). 
RAID 5 : volume agrégé par bandes à parité répartie, bonne performance (fonctionnement en 
parallèle), un peu comme RAID 0 mais sur plusieurs disques, un bit de parité calculé pour recalculer 
l’information manquante si un des disques tombe en panne. 
RAID 6 : c’est l’évolution de RAID5, on a une tolérance à 2 pannes disques. 
Caractéristiques d’un réseau 
Deux grands concepts : le High Avaibility (haute disponibilité) et Disaster Recovery (plan de 
recouvrement de l’activité). 
High Avaibility on veut assurer la disponibilité de l’information par la redondance matérielle et 
des processus adaptés afin de réduire les erreurs et d’accélérer la reprise d’activité (adapté aux 
systèmes synchrones avec la dark fibre sur les courtes distances) -> Assurer que l’information soit 
toujours disponible 
Disaster Recovery on veut assurer la remise en route des services et la disponibilité de 
l’information après une défaillance du système par le basculement vers une infrastructure 
secondaire (systèmes pouvant être asynchrones sur les longues distances). -> Assurer que 
l’information peut être remise en service 
4 
Julie Fino  
EPHEC 3TI 2021/2022 
On retrouve donc le RTO (recovery time objective = délai de rétablissement d’un service) et le 
RPO (recovery point objective = quantité maximale acceptable de la perte des données en temps). 
III. Datacenter 
Site physique ou se trouvent groupés et interconnectés des équipements constituants du système 
d’information de l’entreprise, il peut être interne ou externe. 
Interne : pas toujours dans un local adéquat, cela peut poser problèmes : pour l’évolution des 
besoins, la CIA (confidentiality, integrity & availability), cela coute plus cher. C’est pratique pour 
commencer mais il faudra songer à externaliser. 
Externe : besoin d’une climatisation stable, une filtration de l’air, distribution électriques, alertes 
incendies, conduits pour les câbles, surveillance caméra (sécurité), connectivité vers l’extérieur. 
Les datacenters sont classés en tier level. 
Tier Levels (savoir qu’il en existe plusieurs) 
> Le tier level 1 : simple et redondant, une grande partie des maintenances et pannes génèrent 
un arrêt du site. 
> Le tier level 2 : redondance dans les composants du datacenter mais pas dans les circuits de 
distribution, certaines maintenances/pannes génèrent un arrêt du site. 
> Le tier level 3 : tous les composants sont redondants et maintenable sans arrêt de 
l’informatiques, aucune maintenance ne doit provoquer un arrêt de l’informatique mais dans 
certains cas cela arrive. 
> Le tier level 4 : tous les composants et circuits sont maintenables san impact IT, tolérance et 
réponse automatique aux pannes, refroidissement continu, SPOF, coupe-feu. 
Meilleure haute disponibilité : Five 9’s : disponibilité totale, redondance à tous les niveaux qui 
pallie à quasi toutes les pannes et maintenances. (5,3 minutes d’indisponibilité statistique annuelle). 
Organisation d’un rack (ou baie) 
On retrouve des tailles normalisées (19 pouces x 17 
pouces x 40 U (1U = +/- 45mm)). Parler en termes de U, 
importance de la planification de l’installation des racks. 
5 
Julie Fino  
EPHEC 3TI 2021/2022 
Problématiques 
La climatisation (surchauffe, consommation électrique, gaspillage d’énergie) -> création de cold 
corridor ouverts ou fermés pour empêcher le mélange air froid et chaud, on optimise les échanges 
dans le datacenter (=greenIT). 
La sécurité (montrer carte d’identité, autorisations pour rentrer). 
La localisation (se trouve souvent en périphérie) -> faire appel à une main d’œuvre extérieure à 
l’entreprise qui bosse dans le datacenter. 
Le Carrier Neutrality (neutre vis-à-vis du carier de télécommunication). 
Cloud 
IAS (infrastructure as a service) : Une vm avec ressource désirée, on en fait ce que l’on veut 
(exemple louer une vm chez OVH avec x CPU et x mémoire). C’est à nous à maintenir notre serveur 
(configuration de l’applicatif). 
PAAS (platform as a service) : Couche supérieur avec un niveau de spécialisation, on ne loue pas 
une vm mais un service (exemple : hébergement web, les mises à jours + connectivité cela n’est plus 
notre problème). 
SAAS (software as a service) : On loue un logiciel disponible par le web (par exemple : boite 
GMAIL, office 365, …).  
Private cloud  
Vouloir utiliser le datacenter comme un cloud. On a une structure que l’on va ouvrir pour les 
autres départements de la société.  
Hybrid Cloud  
Mélange entre cloud public et privé, certains services sont mis dans un cloud par exemple le mail 
afin de faciliter la gestion de leur infrastructure. Ils gardent dans leur datacenter les services plus 
critiques comme les file server ou base de données. On l’utilise afin de faciliter la maintenance des 
services et l’utilisation des utilisateurs. 
IV. Virtualisation 
Pourquoi faire appel à la virtualisation ?  
Avant tous les os étaient installés sur des machines physiques, mais un datacenter a un espace 
physique limité, l’étendre coute assez cher (électrique, espace, …) et le déploiement de nouvelles 
machines physiques est lent et complexe. De plus, les ressources sur les servers physiques sont sous
utilisées (mémoire, CPU, …). 
Le but de la virtualisation est de diminuer les contraintes physiques et d’augmenter la flexibilité. 
On fait fonctionner plusieurs os sur une ou plusieurs ordinateur server au lieu d’en installer qu’un par 
machine. 
6 
Julie Fino  
EPHEC 3TI 2021/2022 
Les ordinateurs virtuels sont des VM, quand on installe un os, il a des drivers pour pouvoir accéder 
et gérer les différentes ressources physiques du server. On a un os particulier appelé hyperviseur 
(virtualization layer) qui va permettre de virtualiser les os afin de les faire travailler sur la même 
machine physique. 
Avantages 
Le cout de l’électricité diminue, plus rapide à mettre en place un nouveau server, gestion plus 
efficace en console, portabilité, migration, facilité de se relever suite à un désastre, peu couteux. 
L’hyperviseur 
Plateforme de virtualisation permettant à plusieurs os de travailler sur une même machine 
physique en même temps. Deux grands types : 
Type 1 : natif (bare metal) : directement installé comme un os sur le server physique, il est noyau 
système léger et gère l’accès des os sous-jacent, on va émuler un type de hardware. (ESX) 
Type 2 : hosted : le logiciel s’exécute dans un autre système d’exploitation, un troisième os invité 
s’exécute au-dessus du matériel, en général on utilise ça pour développer, on ne l’utilise pas sur des 
servers. Cela coute en performance. (VMWARE WORKSTATION) 
7 
Julie Fino  
EPHEC 3TI 2021/2022 
Virtual machine (VMWare) 
C’est comme une machine physique normale qui fait tourner des programmes. En tant que 
logiciel, elle est composée d’une NVRAM (bios), VMX (configuration de la VM), VMDK (contenu du 
disque dur fixe ou dynamique, sa taille peut varier, se trouve dans le datastore)  
> VMDK fixe (thick provisioning) : tout le disque est alloué dès la création de la VM sur le disque 
physique. 
> VMDK dynamique (thin provisioning) : seul l’espace réellement utilisé par la VM est écrite sur 
le disque physique. On crée plus de VM avec plus d’espace que ce que le server propose, peut 
provoquer des pannes lorsque l’espace utilisé dépassera les 500Go. 
Caractéristiques d’un environnement VMware 
vSwitch : Switch logique (dans le server ESX) qui reprend la plupart des fonctionnalité d’un switch 
physique, il fait le lien entre une carte physique qui est relié à un switch physique avec un switch 
virtuel. On peut assigne le vswitch en tant que NIC (network interface controller) à la vm qui sera lié à 
une carte réseau physique. 
vMotion : permet la migration de l’intégralité d’une vm d’un hôte à un autre (y compris bios, 
adresses mac, périphériques, …). C’est la mémoire RAM qui est migrée par le réseau d’un sevrer à un 
autre server (ils ont accès au même fichier vmdk). Cold vMotion : Transfert d’un host à l’autre en 
éteignant la machine. Hot vMotion : Transfert live d’un host à l’autre sans éteindre la machine.   
EVC Mode (enhanced vmotion compatibility) : assure la compatibilité dans un cluster ESX entre 
les différents hosts grâce à un CPU commun. Permet la migration des vm. 
Snapshot : préserver l’état d’un disque vmdk en empêchant l’os guest d’écrire sur celui-ci (mode 
read-only). Quand on crée un snapshot, chaque disque reçoit un fichier delta avec les nouvelles 
données. Dans le cas où on fait une mise à jour d’une vm. 
HA (high avaibility) : on l’active pour qu’il prenne en charge le crash d’un des hosts (si un host 
crash, on restart toutes les vm). 
DRS (distributed ressource scheduler) : vérifie qu’à tout moment l’host a la possibilité de faire 
tourner une VM (qu’elle n’est pas trop gourmande et que l’host a toutes les ressources pour 
accomplir les tâches). 
V. Serveurs Windows 
Comment installer un server Windows ? En utilisant le cd-rom (présence physique) ou en montant 
une image ISO (possédant des modules afin de faire du remote console = avoir accès à l’écran de 
console dev la machine que l’on souhaite installer). 
8 
Julie Fino  
EPHEC 3TI 2021/2022 
On essaye d’automatiser le déploiement du server avec par exemple une PXE boot (Preboot 
Execution Environment) la machine est configurée pour booter sur le réseau. Une fois connectée sur 
le réseau, elle va contacter le server DHCP pour obtenir une adresse IP et une adresse BOOTP pour 
chercher son iso sur un server TFTP, l’image sera chargée dans la RAM du server. Un os Windows 
(WinPE) va être chargé qui donnera accès à différents menus permettant la configuration de la 
machine (servername, network settings, package optionnels, partitionnement). 
Le fichier sysprep permet de reconfigurer la totalité de la machine, il va ouvrir le menu de 
réinstallation de la machine. 
Il existe différents types d’os server : server 2008 (permettait l’installation en mode core = 
minimale, on simplifie la gestion qui se fait uniquement en powershell, les rôles sont limités) server 
2016 (installation en mode nano avec moins de fonctionnalité que la core, petite emprunte disque, 
rapide). 
Le partitionnement, il faut d’abord évaluer ce dont on a besoin, voir la RAM qui va être mise en 
place, on prévoit en général 1.5x la mémoire RAM (c’est le minimum). 
Le registry est une base de données qui contient tous les settings de mon os, on peut tout y 
configurer. 
Qu’est ce qui différencie un os server d’une machine windows 10 ? Sur l’os server on va pouvoir 
installer des rôles (server role), services de rôles (role services) et fonctionnalités (feature). Elle va 
fournir des services. 
> Rôle (server role) : programme permettant à un ordinateur de devenir server en remplissant 
une fonction spécifique pour des utilisateurs ou d’autres machines du réseau (rôles de base : 
AD, DNS/DHCP, File Server, Print Server, Web Server, Terminal Server) 
> Service de rôles (role services) : c’est un ajout au premier rôle, cela implique l’installation d’un 
ou de plusieurs services. Certains rôles n’ont qu’une seule fonction (DNS), d’autres auront des 
services supplémentaires qui vont venir se greffer (Web Server) 
> Fonctionnalité (feature) : permet d’augmenter les fonctionnalités d’un rôle voir l’améliorer 
(plus performant, plus redondant). 
VI. Active Directory 
C’est un service d’annuaire basé sur le protocole LDAP (Lightweight Directory Access Protocol). 
Un service d’annuaire = référencement de n’importe quel objet (utilisateur, imprimante, ordinateur, 
…) constitutif d’un domaine, en arborescence d’Organisation Unit. Chaque objet a des attributs avec 
valeur (nom, numéro, …) qui peuvent être obligatoire en fonction du type de l’objet.  
La structure hiérarchique comprend une forêt (Forest), les domaines de la forêt (domains) et les 
Organisation Unit de chaque domaine (folder où se trouvent les objets). 
L’active directory est exécuté par le server Domain Controller. 
Intérêts de l’AD 
Pourquoi ajouter les ordinateurs d’une entreprise à un domaine ? la forêt sert à définir une limite 
de sécurité pour l’organisation ainsi que la portée d’autorité des administrateurs, n’importe quel 
objet ajouté à l’AD peut être géré par un administrateur. Une forêt contient un seul domaine ‘forest 
root domain’. Quand on crée notre premier domaine, on crée notre première Forest de type root. 
9 
Plusieurs domaines peuvent être créé dans une Forest en fonction des stratégies mises en place. 
Julie Fino  
EPHEC 3TI 2021/2022 
Les Organisation Unit simplifie la gestion des objets et les règles appliquées. 
Structure  
Dans un AD, il y a différents types d’objets qui correspondent à des classes (User, Computer, …), 
tous les objets d’une même classe auront les mêmes attributs mais avec des valeurs qui diffèrent. 
Le schéma définit toutes les classes et les attributs disponibles et autorisés dans un AD. En 
fonction des besoins, le schéma peut évoluer mais certaines modifications sont réservées au schéma 
admin. 
L’AD est réparti sur le DC (domain controller) sur 3 partitions (images) de répertoire différent afin 
d’avoir une indépendance des réplications entre DC. 
> Partition de schéma : ensemble des définitions de classes et d’attributs d’objets que l’on peut 
créer dans l’AD, chaque DC de la Forest a une copie de la même partition de schéma 
> Partition de configuration : comprend la topologie de la Forest (info sur les domains, liens 
entre les DC et sites), chaque DC de la Forest a une copie de la même partition de 
configuration 
> Partition de domaine : contient les informations de tous les objets d’un domaine associé au 
domaine local. Elle est unique au domaine (nb de domaines = nb de partitions de domaine) 
Domaine 
C’est une entité réseau logique reflétant l’organisation hiérarchique des objets dans un réseau 
d’entreprise et pouvant posséder des sous-domaines, le tout forme un Forest. Le domaine est 
composé d’un ensemble d’OU (contenant des objets et des classes). 
Les objets sont stockés dans une base de données centrale située sur un ou plusieurs DC 
permettant la définissions des objets. 
Les avantages d’un domaine sont : un compte unique pour accéder à l’ensemble des machines du 
domaine (avec ouverture de session unique par utilisateur), toutes les données des objets sont 
regroupées dans le DC, chaque DC a une copie de l’annuaire qui est tenu à jour. 
Pour représenter un domaine, on utilise le symbole du triangle. Si on a plusieurs sites 
géographiques/environnements, on peut créer des sous-domaines (child-domain). 
DC (Domain Controller)  
Quand le premier DC est créé dans une organisation, le premier domaine, Forest, site et 
l’installation de l’AD se fait par la même occasion (‘forest root domain’). Le DC va stocker les 
données de l’annuaire et gérer les interactions entre utilisateurs et domains (processus d’ouverture 
de session, …). 
On retrouve le NTDS.dit c’est l’ensemble des informations d’un domaine de l’AD, il est créé à 
l’installation 
du 1er DC et est copié sur chaque nouveau DC (emplacement : 
%SystemRoot%\NTDS\Ntds.dit). 
La copie (=réplication) permet la disponibilité et continuité des services du domaine, la base 
d’annuaire doit présenter le même niveau d’information dur tous les DC (mécanisme de réplication : 
DFSR), le dossier sysvol pour la distribution des stratégies de groupes est aussi répliqué. 
10 
Julie Fino  
EPHEC 3TI 2021/2022 
Représentation  
Le domain-tree est un regroupement hiérarchique de plusieurs domaines, les domaines d’un 
même arbre ont un nom contigu (contiguous namespace) : ephec.local par exemple. 
La Forest contient un seul arbre (dans un cas simple), en cas de fusion, une forêt devient un 
regroupement de domaines (donc un ou plusieurs arbres). Un trust est une relation d’approbation, 
on l’établi entre plusieurs domaine et/ou Forest afin de permettre l’accessibilité d’un domaine à 
l’autre. 
Trust  
Relation d’approbation, lien de confiance entre 2 Forest ou domaines de l’AD. On met en relation 
les bases de données des 2 domaines pour que les 2 domaines puissent y avoir accès. Ils peuvent 
avoir une propriété direction ou transitivité : 
> Direction : elle peut être unidirectionnelle (approuver un domaine à partir d’un autre domaine 
sans que l’inverse se fasse, un domaine A approuve un domaine B, A aura accès aux ressources 
de B mais pas l’inverse) ou bidirectionnelle (les 2 domaines s’approuvent mutuellement et 
« partagent » leurs ressources) 
> Transitivité : si un domaine A approuve un domaine B et que le domaine B approuve le 
domaine C, indirectement A approuve le domaine C. 
Il y a différents types de Trust : prédéfini (relation qui est créée automatiquement quand on 
étend une forêt ou un domaine, elle est par défaut bidirectionnelle et transitive, par exemple : child
domain) ou externe (relation entre des domaines situés dans des Forest différentes, elles sont 
unidirectionnelles et non-transitives, pour changer ceci, chacun des domaines doit créer une 
approbation externe vers l’autre). 
Protocoles principaux dans l’AD 
LDAP (gestion de l’annuaire port 389 TCP/UDP (636 TCP pour LDAP SSL)), DNS (résolution des 
noms port 53 TCP/UDP, AD ne peut être installé sans DNS !) et Kerberos (authentification/gestion 
des sessions, clés secrètes, émissions de tickets port 88 UDP, 464 TCP/UDP). 
Groupes 
Plusieurs types de groupes dans un domaine, se caractérisent par un type et une étendue : 
> Étendue au sein d’un domaine local : ce groupe aura une étendue uniquement au niveau du 
domaine où il est créé. 
11 
Julie Fino  
EPHEC 3TI 2021/2022 
> Étendue globalement : sera utilisé dans le domaine locale et dans tous les domaines 
approuvés par le domaine de base. 
> Étendue universellement : portée maximale, il est accessible à l’ensemble de la Forest, il est 
défini dans le catalogue global. 
On a 2 types de groupes principaux : sécurité (les plus utilisés), distribution (dans le cadre des 
adresses emails, une adresse pour contacter un groupe entier de mails). 
On a aussi des groupes qui sont créés par défaut (everyone, authenticatedUsers, …). 
RBAC (Role Base Access Control) 
Recommandation (best practise) de la part de Microsoft pour gérer de manière efficace les 
différentes autorisations des utilisateurs/ordinateur à une ressource spécifique en passant par 
différents groupes. 
On prend en compte l’étendue des groupes et les réplications dans les domaines/Forest. 
AGUDLP (All good Users Do Love Permissions = Account Global Universal Domain Local 
Permissions) : on ajoute les comptes à un groupe global qu’on ajoute au groupe universel, qu’on 
ajoute au groupe domaine local où on y attribue les autorisations. 
Catalogue global 
C’est l’annuaire reprenant les éléments de l’ensemble de la Forest, sa fonction est de : 
> Rechercher des objets dans la Forest 
> Résolution des noms principaux utilisateurs 
> Informer sur les appartenances aux groupes universels 
> Vérifier les références d’objets inter-domaine 
En général on voit que le catalogue global est activé sur tous les DC de la Forest (avant on devait 
réfléchir à quels DC on élit le catalogue global). 
Rôles FSMO (Flexible Single Master Operation) 
C’est la minimisation des risques de conflits en limitant la modification de certaines données de 
l’annuaire AD pour des tâches plus critiques. On donne certains rôles à certains DC pour effectuer 
certaines tâches. 
Lors de la réplication, il y a un temps entre les différents DC (+/- 15 minutes par défaut). Dans ce 
cas-ci, le rôle FSMO dit que tel tâche sera réalisée par tel DC à un moment précis afin d’éviter les 
conflits.  
Un DC avec un ou plusieurs rôles FSMO est appelé Maitre d’opérations. Il peut alors réaliser une 
action particulière au sein de l’annuaire. 
Il peut y avoir plusieurs rôles par domaine ou non, certains rôles doivent être unique pou un DC 
au sein d’un domaine/Forest : 
> Maitre d’attribution des noms de domaine : quand on crée un nouveau domaine, le seul DC à 
pouvoir créer et distribuer des noms de domaine aux autres DC. Unique dans la Forest. 
> Contrôleur du schéma : initie tous les changements en sein de la structure du schéma, unique 
dans la Forest. 
12 
Julie Fino  
EPHEC 3TI 2021/2022 
> Maitre RID (relative ID) : alloue un id relatif dans un domaine pour un utilisateur/groupe. 
L’association du RID avec l’ID du domaine = SID (id de sécurité). + gère le déplacement d’un 
objet d’un domaine à un autre domaine dans la Forest. Unique au domaine.  
> Maitre d’infrastructure : gère les références d’un objet dans un domaine. Unique au domaine. 
> Émulateur PDC (Primary Domain Controller) : pour être compatible avec d’anciennes version 
de DC, évite les conflits et écrasements, gérer le verrouillage des comptes, changer les mots de 
passe. 
GPO (Group Policy Object) 
Ce sont des stratégies de groupe qui permettent une gestion centralisée de la configuration des 
os, applications et paramètres utilisateur dans un environnement AD. 
Par exemple : une entreprise peut restreindre les actions/risques potentiels en verrouillant le 
panneau de configuration, certaines applications, … 
VII. Services Réseaux  
DNS (Domain Name System 53 UDP) 
Résolution de nom de domaine compréhensible par un humain (adresse IP). Différents types de 
record (A ou AAA, CNAME, MX, PTR, NS), contient également la Forward et Reverse Lookup Zone, le 
FQDN, le Host File (fait le raccord entre IP et nom de domaine) -> nécessaire à la création d’un 
domaine ! 
DHCP (Dynamic Host Configuration Protocol 67 UDP pour server 68 UDP pour client) 
Assure la configuration automatique des paramètres IP d’une machine (masque, adresse IP, 
passerelle, bail d’adresses, réserve d’adresses (Pool), …). Fonctionnement : DHCP DISCOVER, DHCP 
OFFER, DHCP REQUEST, DHCP ACK.  
Web Server (80 TCP http 443 TCP https 20 TCP data 21 TCP connexion) 
Server qui stocke et diffuse du contenu web grâce aux requêtes http, il est souvent associé à un 
Server FTP. 
File Server 
Permet le partage de données sur le réseau avec les protocoles CIFS et NFS. CIFS (Common 
Internet File System) et SMB (Server Message Block) sont des protocoles identiques et les plus 
commun, partage de fichiers et d’imprimantes, port TCP 445. NFS (Network File System) port TCP 
2049 sous Linux sur IP. 
Mail Server 
On utilise 3types de protocoles : 
> SMTP (Simple Mail Transfer Protocol) : transfert d’email d’un client vers le serveur de 
messagerie électronique. Port TCP 25 (défaut) 587 (sécurisé ssl). Besoin d’un MX record. 
Attention aux spams 
> POP3 (Post Office Protocol) : permet la réception d’un mail sur un Server Mail. Port TCP 110 
(défaut) 995 (ssl). Commandes : HELO, USER, PASS, LIST, RETR, DELE, QUIT. 
13 
Julie Fino  
EPHEC 3TI 2021/2022 
> IMAP (Internet Message Access Protocol) : manipulation des mails sur un Server Mail. Port 143 
(défaut) 993 (ssl). Opérations en ligne ou hors ligne. On a de la mémoire, on crée des dossiers, 
trier les emails, … 
VIII. Sécurité  
Hardening/Stripping 
C’est sécuriser le système en réduisant la surface d’attaque possible sur le système. On élimine les 
utilisateurs et droits non indispensables tout en conservant les fonctionnalités requises. SI on change 
le mot de passe par défaut de notre machine, fermer les ports non-nécessaire, on fait du hardening. 
On trouve des guides en ligne décrivant les best practises en ligne pour faire du hardening. 
Audit 
Il diffère selon la société (banque, société de construction, …). On identifie et évalue les risques 
(opérationnels, financiers, de réputation) liés aux activités informatiques d’une entreprise ou d’une 
administration, on le fait dans un cadre réglementaire et sur les bonnes pratiques existantes 
Vulnerability Scan 
Dans une entreprise, sur un cadre bien défini de machine, on va utiliser une application qui va 
identifier les vulnérabilités d’un os, d’une application ou d’un réseau On veut corriger les failles de 
sécurité avant qu’elles puissent être exploités par des pirates. 
Penetration test  
Simulation d’une attaque sur les réseaux de l’entreprise pour évaluer la sécurité des systèmes. On 
l’assimile à des périodes où l’on fait des mises à jour des systèmes, on prévoit qu’il pourrait y avoir un 
impact au niveau business. 
CVE (Common Vulnerabilities and Exposures) 
Comment savoir qu’une vulnérabilité est critique ou non, on se base sur le score. Cela vient des 
organismes officiels (CISA), on tente de prévenir la plupart des sociétés des différentes vulnérabilités 
qui sont mises à jour et qui doivent être contrées.  
EOS/EOL (End of Support/Life) 
On veut être sûre que nos machines/applications/équipements ne sont pas EOS/EOL. Après une 
certaine date, on peut considérer une machine qui est EOS comme EOL. Certains fournisseurs 
externes peuvent fournir du support pour ces machines en EOL pendant encore quelques années 
IX. Monitoring  
Principes et Objectifs 
Détecter les pannes, réduire le temps d’intervention, aider à résoudre le problème en donnant 
des informations pertinentes, analyser l’utilisation des ressources sur le long terme (Capacity 
Management = possibilité de retracer l’utilisation de x ressource et de voir son évolution probable 
dans le futur), un monitoring peut être actif ou passif. 
Protocoles 
La manière la plus simple de monitorer c’est faire un ping indiquant si la machine est joignable : 
ICMP (Internet Control Message Protocol), WMI (Windows Management Instrumentation = faire des 
query avec un record wmi pour avoir le statut d’une information), SNMP (Simple Network 
14 
Julie Fino  
EPHEC 3TI 2021/2022 
Management Protocol = protocole de monitoring par excellence, le plus utilisé) et Netflow (de plus 
en plus utilisé pour les switchs et router). 
SNMP (Simple Network Management Protocol) 
SNMP Polling (Monitoring Actif) : on a un outil de monitoring en place (un server mis en place 
pour gérer le monitoring), on va apprendre à cette machine tous les équipements au sein du réseau 
(sonder les machines). Une fois les machines connues, elle va envoyer une requête SNMP (UDP 161) 
et va chercher les informations sur le server : utile pour créer une vue générale du réseau. On peut 
également faire du WRITE MODE (= configuration de machine mais on évite de l’utiliser). 
SNMP Traps (Monitoring Passif) : on envoie un message (=trap) suite à un évènement à l’outil de 
monitoring : SNMP (UDP 162). On l’utilise pour des choses spécifiques : panne matérielle, 
changement de statut pour un équipement réseau, … Le problème est que l’on doit configurer notre 
équipement pour qu’il ait connaissance de notre outil de monitoring (+ il faut que le problème 
détecté n’empêche pas d’envoyer le message). 
SNMP est basé sur une MIB (Management Information Base) toutes les informations sont écrites 
dans un fichier texte structuré qui décrit les informations disponibles via SNMP. On y retrouve des 
OID (Object Identifiers), chaque objet a son identifiant, cela permet de naviguer au sein de la 
structure du fichier MIB. 
La Community String c’est comme un mot de passe utilisé pour s’identifier à l’appareil supervisé, 
problème : le mot de pas n’est pas crypté (donc si on sniff le réseau il est détectable), si le WRITE 
MODE est désactivé, il permet que le READ donc ce n’est pas dramatique. On peut définir le 
WRITE/READ MODE avec le Community String. 
Netflow 
Utilisé régulièrement, il est unidirectionnel, on a besoin d’un outil de monitoring comprenant 
Netflow, il est en Layer3 (comprends l’IP, les ports et les types de services) il permet d’avoir des 
statistiques plus pointus. 
Examen : 
Dizaine de question dont une sur 4 points (proposer un design pour une infrastructure, création 
de zones et justifier pourquoi tel équipement se trouve dans tel zone, justifier quels ports au niveau 
du firewall doivent être ouvert), quelques vrai/faux, retenir les ports et protocoles. 
15 