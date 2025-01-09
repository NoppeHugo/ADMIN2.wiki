Louvain-La-Neuve
 Administration des réseaux
 3TI - Bachelier en Technologie 
de l’informatique
 Maxime Vanlerberghe
 Email : m.vanlerberghe@ephec.be 
Plan du cours
 1. Introduction
 2. Réseaux
 3. Datacenter
 4. Virtualisation
 5. Windows Servers
 6. Domain et Active Directory
 7. Services Réseaux
 8. Sécurité
 9. Monitoring
Introduction
Rôle de l’Admin réseau
 • Définir l’architecture d’un système
 • Organisation des ressources (Services, Disque, CPU, 
capacité réseau, périphérique, mémoire, etc)
 • Gestion des performances
 • Installation et configuration des machines
 • Gestion des utilisateurs
 • Création/Suppression/Modification des comptes
 • Gestions des droits d’accès aux ressources
 • Maintenir le bon fonctionnement et faire évoluer le parc
 • Conseiller les utilisateurs
 • Sécuriser le système
But de l’Admin réseau
 • Assurer la mission de l’organisation
 Mission = Core Business
 • Core Business : Domaine d'activité 
premier d'une entreprise à partir 
duquel elle a réalisé sa croissance et 
pour lequel ses compétences sont 
certaines et non contestables.
Exercice 1 : Le pré-stage
 • Concevoir, Installer, Configurer, 
Rendre accessible et Protéger le 
réseau de votre entreprise
 • Assurer la connexion entre deux sites 
distants d’une entreprise et prévoir 
la possibilité pour la succursale de 
fonctionner de manière autonome en 
cas de perte de connexion entre les 
deux sites
Exercice 1 : Le pré-stage
 • Assigner les rôles :– Chef de projet : responsable du bon déroulement du projet et 
coordonne, supervise toutes les tâches.– Responsable de la sécurité : supervise tous les aspects liés à 
la sécurité des systèmes et du réseau (entre autre le Firewall, 
VPN, Anti-Virus, etc.)– Responsable Mail – Infrastructure mail (exchange, trafic mail, 
relais smtp, spam)– Responsable des services accessibles depuis internet – Responsable Infrastructure Réseau – Supervision Mise en 
place de l’infrastructure réseau : plan d'adressage ip, routage, 
switchs, vlan – Réalisation de plans professionnels– Responsable Ressources informatiques – Installation et 
configuration des serveurs (Active Directory, policies, file 
sharing, wsus) et des PC – Etc …
Exercice 1 : Le pré-stage
 • La société possède un site principal 
et une succursale à l’étranger. La 
succursale devra être reliée via une 
connexion vpn site à site.
Exercice 1 : Le pré-stage
 • 3 sous-réseaux (adresses IP 
privées) :– vlan DMZ, un intranet où se retrouveront 
les postes clients et un vlan serveur 
sécurisé.
Exercice 1 : Le pré-stage
 • Etablissez un plan logique et 
physique de votre infrastructure 
(adressage, matériel, etc)
Exercice 1 : Le pré-stage
 • Services à implémenter :– Service d’annuaire Active Directory avec les rôles de DNS, DHCP, File 
Server.– Une solution SCCM (ex WSUS) pour une mise à jour centralisée des OS 
Microsoft.– Une solution Microsoft SCCM (ex WDS) pour faciliter le déploiement des 
OS Microsoft via PXE.– Un serveur de mail Exchange intégré à l’AD et avec l’accès à OWA, un 
relais smtp.– Un site web.– Un serveur proxy avec authentification avec l’AD– Un reverse proxy pour l’accès aux sites web.– Un service de DNS public.– Un firewall sur les deux sites.– Un point d’accès Wifi sera déployé sur le réseau interne du site principal 
avec authentification WPA 802.1x.– Une centralisation des fichiers logs des différents serveurs linux et 
Windows.
Exercice 2
 • Prendre l’exemple d’une organisation 
et définir son Core Business;
 • A partir de cet exemple, dessinez un 
réseau pouvant remplir les missions 
de cette organisation;
 • Citez un maximum de composants 
pouvant intervenir dans ce réseau et 
leurs utilités;
Représentation d’un réseau
 • Topologie physique– Représentation de l’emplacement réel 
des matériels au sein d’un réseaux
 • Topologie logique– Représentation de la manière dont 
l’information circule au travers des 
équipements et des lignes de 
communication
• Topologie en anneau– Boucle– Passage d’un jeton– Pas de collisions de paquets– MAU (Media Access Unit)– SPOF ! Panne d’un nœud interrompt la transmission
• Exemples : 
• Token Ring, FDDI
• Topologie hiérarchique– Arborescence– Divisé en niveaux– SPOF ! Panne du nœud père coupe le réseau en 
deux
Exemples : réseau d’entreprise (blocks), domaine AD
• Topologie en bus– Simple– Un seul cable (physique) ou segment (logique)– La panne d ’un nœud n’interrompt pas la 
transmission entre les autres nœuds– Atténuation du signal avec la longueur des cables– SPOF ! Panne du support– Risque de collisions
• Exemples : Ethernet (10Base2/5), Backbone réseau, …
• Exemple Backbone
• Topologie en étoile– Concentrateur, Hub, Switch, …– La panne d’un nœud n’interrompt pas la 
transmission entre les autres nœuds– Collisions– Nombre de câbles– Atténuation du signal avec la longueur des câbles– SPOF ! Panne du Hub interrompt la transmission 
entre tous les autres nœuds du réseau– Exemples : – Ethernet Switches
• Topologie en maille (mesh)– Plusieurs liaisons point-à-point– « Fully meshed connected »– Tolérance aux pannes très élevé– Nombre de liaisons très élevé– Pour N nœuds, le nombre de liaisons nécessaires 
est de N = N x (N-1)/2 – Prix élevé– Exemple : – Internet
Planification
 • Plan d’adressage IP
 1. Classes d’adresses IP
 • A, B, C
 • Adresse IP = Net id + Host id
 • Adresses privées : 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16
 • Sous-réseau, masque et CIDR (Classless Inter-Domain 
Routing)– Classes d’IP versus Switches L2/L3
 • Plan de nommage (Naming Convention)– Evolution rapide de l’infra– Multi-sites
Planification
 • Rappel – Classes d’Adresses IP
 Class
 A
 B
 1st Octet 
Decimal 
Range
 1 – 126*
 128 – 191
 1st Octet 
High 
Order 
Bits
 0
 10
 Number 
of 
Network/
 Host ID 
(N=Netw
 ork, 
H=Host)
 N.H.H.H
 N.N.H.H
 Default 
Subnet 
Mask
 255.0.0.0
 255.255.0.0
 Network
 s
 126 (27 – 2)
 Hosts 
per 
Network 
(Usable 
Addresse
 s)
 16,777,214 
(224 – 2)
 16,382 (214 – 2) 65,534 (216 – 2)
 C
 D
 E
 192 – 223
 224 – 239
 240 – 254
 110
 1110
 1111
 N.N.N.H
 255.255.255.0
 2,097,150 
(221 – 2)
 Reserved for Multicasting
 254 (28 – 2)
 Experimental; used for research
Réseaux
Planification
 • Rappel – Adresses IP privées
 Class
 A
 B
 C
 Private Networks
 10.0.0.0
 172.16.0.0 - 172.31.0.0
 192.168.0.0
 Subnet Mask
 255.0.0.0
 255.240.0.0
 255.255.0.0
 Address Range
 10.0.0.0 - 10.255.255.255
 172.16.0.0 - 172.31.255.255
 192.168.0.0 - 
192.168.255.255
Concepts
 Plusieurs concepts réseaux utilisés 
pour assurer la transmission de 
données intra et inter Datacenter :
 • LAN
 • WAN
 • SAN
LAN : Local Area Network
 Edge 
Layer
LAN : Modèle à 3 couches
 • Access block/layer (Switches L2)– Fournit la connectivité aux utilisateurs
 • Distribution block/layer (L2/L3)– Fournit la connectivité basée sur des stratégies et 
permet de filtrer les couches Access et Core
 • Core block/layer (Switches L3, router)– Couche de routage assurant le transport rapide 
entre les switches de distribution au sein de 
l’entreprise– Server farm block (Servers, services réseaux)– Permet l’évolutivité du réseau
LAN
 • Edge block (FW, ISP)– Fournit les connections en dehors du 
réseau de l’entreprise– Internet (FAI, Bande passante)– Connexion VoIP– Accès à distance (PSTN)– VPN– WAN (SDWAN)
WAN : Wide Area Network
WAN
 • Interconnexion de plusieurs LAN par 
une « ISL » = Inter-Site Link
 • Fournit un accès aux sites distants de 
l’entreprise (branch offices, remote 
sites, datacenters, etc) pour le 
transport de Data, Voice & Video
 • Service Providers
 • Bandes passantes !
WAN
 • Technologies
 – Point-To-Point
 Lignes dédiées, ISDN
 – Point-To-Multipoint (Hub-and-Spoke)
 Historiquement : 

 Frame Relay, ATM
WAN
 • Technologies
 – Internet & VPN (tunnel)
 Privacy, Low cost
WAN
 • Technologies– MPLS (Multi-Protocol Label Switching)
 • ISP, QoS (ToS, DSCP)
 • Pop : point of presence
 • Longues distances / async
WAN
 • Technologies– Dark Fibre
 • DWDM (Mux/Demux)
 • Courtes distances / sync
SAN : Storage Area Network
 T
 I
 T
 I
SAN
 • Réseau spécialisé permettant de mutualiser 
des ressources de stockage.
 • No drop environnement
 • DAS / NAS / SAN
 • Block / File
 • SCSI / Fibre Channel / FCoE / iSCSI
 • Initiators / Targets
 • Storage Arrays / Consistency Group / RAID 
Groups / LUN
 • SAN Switches (WWN/ Port Zoning)
SAN
SAN
 • Protocols :– Fibre Channel– iSCSI– FCoE
 • RAID (Redundant Array of Independent 
Disks)
 • Niveau de RAID les plus utilisés : 0, 1, 
5, 6
 • Hotspare
SAN
 • RAID 0– Striping : Entrelacement de 
disques– Minimum 2 disques– Hautes performances car 
les disques fonctionnent en 
parallèle– Capacité du plus petit 
élément de la grappe 
multiplié par le nombre 
d'éléments présent dans la 
grappe– La perte d'un seul disque 
entraîne la perte de toutes 
ses données
SAN
 • RAID 1– Mirroring : Copie de disques– Minimum 2 disques– Capacité du plus petit 
élément de la grappe– Excellent niveau de 
protection des données. Elle 
accepte une défaillance de 
N – 1 éléments
SAN
 • RAID 5– Volume agrégé par 
bandes à parité répartie– Minimum 3 disques– Bonnes performances 
en Lecture car les 
disques fonctionnent en 
parallèle– Capacité = (N-1) x Cmin– Bon niveau de 
protection des données. 
Elle accepte une 
défaillance de N – 1 
éléments– Pénalité en écriture car 
calcul de la parité
SAN
 • RAID 6– Evolution de RAID 5– Minimum 4 disques– 2 bit de parité– Tolérance à 2 
pannes disques– Grosse pénalité en 
écriture
Caractéristiques d’un 
réseau
 • High Availability (HA)
 • Disaster Recovery (DR)
Caractéristiques d’un 
réseau
 • High Availability (HA) : Assurer la 
disponibilité de l’information ou d’un 
service par la redondance matérielle 
et des processus adaptés afin de 
réduire les erreurs et d’accélérer la 
reprise d’activité.
 • Systèmes synchrones (round trip time 
10ms, +-10km)
 • Dark fibre, courtes distances
Caractéristiques d’un 
réseau
 • Disaster Recovery (DR) : Assurer la remise en route 
des services et la disponibilité de l’information après 
une défaillance informatique importante par le 
basculement vers une infrastructure secondaire 
capable de prendre en charge les besoins 
informatiques nécessaires à la survie de l’entreprise.
 • Systèmes pouvant être Asynchrone
 • Longues distances (200, 300 km)
 • RTO (Recovery Time Objective): délai de 
rétablissement d’un service
 • RPO (Recovery Point Objective): Quantité maximale 
acceptable de perte de données
Datacenter
Datacenter
 • Site physique sur lequel se trouvent 
regroupés et interconnectés des 
équipements constituants du système 
d’information de l’entreprise 
(serveurs, storage array, switches, 
routeurs, etc)
 • Il peut être :– Interne– Externe
Datacenter
 • Interne– Raisons historique (cave, local pas toujours 
adéquats)– Problématiques :
 • Evolution des besoins (électriques, climatisation, 
espace, etc…)
 • Besoins CIA → Régulation, Compliance, Certificat 
de conformité, Audit annuel– Coûts ↗ ↗
 → Externalisation de ces besoins physiques
Datacenter
 • Externe– Climatisation précise et stable– Filtration air (poussières, etc…)– Distribution électrique– Alimentation d’urgence (UPS)– Alerte incendie– Extinction automatique (Gaz inerte : Azote, Argon, etc…)– Plancher surélevé– Conduite pour câbles– Surveillance caméra (légal 3 mois min)– Sécurité physique 24/7 (contrôle des accès)– Connectivité vers l’extérieur
Datacenter
 • Tiers level : Classification des centres 
de traitement de données
 Tier 
level
 Caractéristiques Taux de
 disponibilité
 Indisponibili
 té 
Statistique 
annuelle
 1 Non redondant 99,671 % 28,8 h
 2 Redondance 
partielle
 99,749 % 22 h
 3 Maintenabilité 99,982 % 1,6 h
 4 Tolérance aux 
pannes
 99,995 % 26 min
Datacenter
 • Tiers level : Classification des centres de 
traitement de données
 • Tier 1– Simple et non redondant– Une grande partie des maintenances et 
pannes génèrent un arrêt du site.
 Tier 
level
 Caractéristiques
 Taux de
 disponibilité
 Indisponibilité 
Statistique 
annuelle
 1
 Non redondant
 99,671 %
 28,8 h
Datacenter
 • Tier 2– Redondance de l’ensemble des composants 
DC– Pas de redondance dans les circuits de 
distribution– Certaines maintenances et pannes génèrent 
un arrêt du site, notamment sur les circuits 
de distribution.
 Tier 
level
 Caractéristiques
 Taux de
 disponibilité
 Indisponibilité 
Statistique 
annuelle
 2
 Redondance 
partielle
 99,749 %
 22 h
Datacenter
 • Tier 3– Tous les composants et circuits de 
distribution sont redondants et maintenables 
sans arrêt de l’informatique– Aucune maintenance ne doit provoquer un 
arrêt de l’informatique mais certaines 
pannes, incidents ou erreurs humaines 
peuvent interrompre l’informatique
 Tier 
level
 Caractéristiques
 Taux de
 disponibilité
 Indisponibilité 
Statistique 
annuelle
 3
 Maintenabilité
 99,982 %
 1,6 h
Datacenter
 • Tier 4– Tous les composants et circuits distributions 
sont maintenables sans impact IT– Tolérance aux pannes, Réponse automatique 
aux pannes uniques– Continuous Cooling– Compartimentage coupe-feu– Absence de SPOF
 Tier 
level
 Caractéristiques
 Taux de
 disponibilité
 4
 Tolérance aux 
pannes
 99,995 %
 Indisponibilité 
Statistique 
annuelle
 26 min
Datacenter
 • But ultime de la Haute Disponibilité:– Atteindre le « Five 9’s »– Taux de disponibilité total avec 
redondance à tous les niveaux pouvant 
pallier à quasi toutes les pannes et 
maintenance
 Caractéristiques
 Taux de
 disponibilité
 Indisponibilité 
Statistique 
annuelle
 Disponibilité 
totale
 99,999 %
 5,3 min
Datacenter
 • Organisation en racks 
(ou baies) pouvant 
accueillir des 
équipements de taille 
normalisée– Largeur : 48,26cm (19 
pouces)– Profondeur : 43,18 cm 
(17 pouces)– Hauteur : 40 U = 178 cm
 • 1U = 44,45 mm
Datacenter
 • Importance de la planification !
Datacenter
 •Design d’un rack
 Chemins 
de câbles 
G et D
 TOP
 Connectivité :
 • Patch 
Panel, SW
 MIDDLE
 Equipements :
 • Serveurs
 • Storage 
Array
 BOTTOM
 Power et 
Cooling
Datacenter
 • Problématique– Climatisation : 
• risque de surchauffe, consommation électrique
 • mélange air froid/air chaud : pas optimal, gaspillage 
énergie– Cold Corridor :
 • Ouverts
 • Fermés– Sécurité– Localisation– Gaspillage énergétique– Carrier Neutrality : Indépendance vis-à-vis des 
Telco
Datacenter
 • Cloud : – IAAS (Infrastructure As A Service): ex : une 
VM avec ressource désirée et dont on fait ce 
que l’on veut, ex : Développement
 • Hébergement mutualisé : Serveur loué à la 
demande selon les besoins techniques– PAAS (Platform As A Service): Couche 
supérieure avec un niveau de spécialisation, 
ex : Hébergement Web– SAAS (Software As A Service): Logiciel 
spécialisé disponible par le Web (exemple : 
Gmail, Office 365, etc.)
Datacenter
 • Private Cloud :– Interne à l’entreprise– Aspect sécurité– Derrière FW– Gestion en interne
 • Hybrid cloud :– Mix entre Cloud Public et Privé
Virtualisation
Virtualisation
 • Problématique :– Un Datacenter est un espace physique 
limité– Extension des capacités limitées et/ou 
couteuses dans les Datacenter.– Déploiement de nouvelles machines 
physiques lent et complexe– Ressources sous-utilisées sur les serveurs 
physiques. CPU, Mémoire, Réseau
Virtualisation
 • La Virtualisation a pour but de 
diminuer les contraintes physiques et 
d’augmenter la flexibilité.
 • Elle consiste à faire fonctionner un ou 
plusieurs OS comme un simple 
logiciel, sur un ou plusieurs 
ordinateurs/serveurs au lieu de ne 
pouvoir en installer qu'un seul par 
machine
Virtualisation
 • Ces ordinateurs virtuels sont appelés machines 
virtuelles (Virtual Machine, VM ou Guest OS)
 • Un système d'exploitation traditionnel est 
conçu pour utiliser au mieux un matériel 
physique qui est entièrement sous son contrôle.
 • Un logiciel appelé «hyperviseur» va permettre 
de virtualiser les systèmes d'exploitation afin 
de travailler sur la même machine physique et 
garantir que les ressources physiques soient 
gérées et partagées entre les machines 
virtuelles.
Virtualisation
Virtualisation
 • Avantages :– Coût d'électricité et de climatisation 
réduit– Rapidité pour mettre en place un 
nouveau serveur– Gestion et assistance plus efficace des 
serveurs– Portabilité, Migration– Facilité et rapidité de se relever d'un 
désastre– Méthode simple de mise en place – Méthode simple de mise en place 
Virtualisation
 • Hyperviseur : est une plate-forme de 
virtualisation qui permet à plusieurs 
systèmes d'exploitation de travailler 
sur une même machine physique en 
même temps.
 • Il existe 2 types (ou classes) 
d’hyperviseur– Type 1– Type 2
Virtualisation
 • Type 1 : natif (ou bare metal)– un noyau système très léger et optimisé 
pour gérer les accès des noyaux d'OS 
invités à l'architecture matérielle sous
jacente– il s'exécute directement sur une 
plateforme matérielle ; cette plateforme 
permet alors à un système d'exploitation 
secondaire d’être exécuté au-dessus du 
matériel.
Virtualisation
 • Type 1 : natif (ou bare metal)
Virtualisation
 • Type 2 : hosted– logiciel qui s'exécute à l'intérieur d'un 
autre système d'exploitation. Un 
système d'exploitation invité 
s'exécutera donc en troisième niveau 
au-dessus du matériel.– coût en performance
Virtualisation
 • Type 2 : hosted
Virtualisation (VMWare)
 • Virtual Machine (Guest OS) est une machine software 
qui tourne des programmes comme une machines 
physique normale. En tant que logiciel, une VM est 
composée de fichiers parmi lesquelles les principaux 
sont :– Nvram : bios de la VM– Vmx : configuration de la VM (Nom, Mémoire, CPU, etc.)– Vmdk : contenu du disque dur de la VM, peut être :
 • fixe : “thick provisioning”, la totalité du disque est réservée et 
allouée dès la création de la VM sur le disque physique.
 • dynamique : “thin provisioning”, seul l’espace réellement utilisé 
par la VM est écrite sur le disque physique et peut “gonfler” 
jusqu’à la valeur maximale allouée. Problème de sur-allocation!
Virtualisation
 • Caractéristiques principales d’un environnement 
VMware :– vSwitch– dvSwitch– vCenter Server– vMotion– DRS– EVC– HA– FT– Snapshot– Template
Virtualisation
 • vSwitch- Switch logique interne au serveur ESX 
et qui reprend la plupart des 
fonctionnalités d’un switch physique- Le vSwitch est connecté au Switch 
physique par un port réseau physique
Virtualisation
 • vSwitch
Virtualisation
 • vMotion– Permet la migration de l'intégralité de 
l'état d'une machine virtuelle d'un hôte 
à un autre, y compris le contenu de la 
mémoire et toutes les informations 
définissant la machine virtuelle, telles 
que le BIOS, les périphériques, les 
adresses MAC, etc
Virtualisation
 • vMotion
Virtualisation
 • EVC Mode– Enhanced vMotion Compatibility– Assure la compatibilité des différents hosts au 
sein d’un cluster ESX en créant une base CPU 
commune à tous les hosts du cluster.– Tous les hosts présenteront les même 
caractéristiques CPU à toutes les VMs, même 
sur les CPU physiques des hosts ESX sont 
différents (différentes générations).– Les VMs pourront donc être migrées entre 
hosts ESX de génération de CPU différent
Virtualisation
 • Snapshots– Préserve l’état d’un disque vmdk en 
empêchant l’OS guest d’écrire sur celui
ci (fichier vmdk mis en mode Read-Only)
 VM– Disque Delta : A la création d’un 
snapshot, chaque disque virtuel reçois 
un fichier delta où sera écrit toutes les 
nouvelles données
 Vmdk -> 
RO
 Vmdk
delta1
 Vmdk
delta2
 Vmdk
delta3
Serveurs Windows
Serveurs Windows
 • Installation d’un nouvel OS sur un 
serveur?– CD-ROM physique– Image ISO
 • Remote Console– KVM– HP iLO, Dell iDrac
Serveurs Windows– PXE boot (Preboot Execution 
Environment): Démarrage depuis le 
réseau en récupérant une image d’un 
OS qui se trouve sur un serveur.
 • BIOS
 • serveur DHCP/BOOTP (UDP 67/68)
 • serveur TFTP (UDP 69)
 • Exécution : Chargement dans la RAM
Serveurs Windows– Automatisation : Combinaison de PXE et 
WDS (Windows Deployment Server).
 • Chargement par PXE d’une version 
miniature de Windows “WinPE” (menu de 
sélection si plusieurs images disponibles)
 • Menu de configuration (fichier de réponse)– Servername– Network Settings– Packages optionnels– Partitionnement
Serveurs Windows
 • Sysprep : Utilitaire MS utilisé pour le 
déploiement d’OS Windows permettant 
d’éviter les problèmes de clonage– Reconnaissance du matériel– Pilotes périphériques– Duplicate sur le réseau– SID identique dans un domaine Windows– Disque dur de tailles différentes
Serveurs Windows
 • A partir de Windows Server 2008, 2 types 
d’installations possibles :– Core : Installation minimale, réduit les problèmes de 
sécurité, simplifie la gestion. Evite les charges 
supplémentaires. Nombre limité de rôle : AD DS, DHCP, 
DNS, File Server, Print Server. Gestion Powershell.– GUI (full) : Interface utilisateur habituelle
 • A partir de Windows Server 2016 :– Nano : encore moins de fonctionnalité que Core, pas la 
possibilité d’ouverture de session locale, gestion unique 
à distance par powershell, 64 bits. Très petite emprunte 
disque (+-400Mo), mise en place beaucoup plus rapide, 
beaucoup moins de mises à jour et redémarrage.
Serveurs Windows
 • Partitionnement : Evaluation préalable 
indispensable. Dépend aussi de la RAM (swap 
f
 ile! = paging, hibernation, dump files). Prévoir 
au moins 1,5x la mémoire RAM
 • Registry (base de registre Windows) : Base de 
donnée des OS Windows, contenant toutes les 
données de configuration de l’OS et des 
programmes installés. L’Exécution de « regedit 
» permet la consultation et la modification de 
cette base de données avec les risques en 
découlant. 
Serveurs Windows
 • Gestion des serveurs :– Rôle (Server Role) – Services de rôle (Role Services) – Fonctionnalité (Feature)
Serveurs Windows– Rôle (Server Role)
 • Programme qui permet à un ordinateur de devenir 
serveur en remplissant une fonction spécifique pour 
des utilisateurs ou d’autres ordinateurs du réseau. 
Autrement dit, il s’agit de la fonction primaire d’un 
serveur qui fournit à des utilisateurs l’accès à des 
ressources. Rôles de base :
 • Active Directory
 • DNS/DHCP
 • File Server
 • Print Server
 • Terminal Server
 • Web Server
Serveurs Windows– Services de rôle (Role Services)
 • L’installation d’un rôle implique celle d’un ou 
de plusieurs services. Certain rôle comme 
DNS ne possède qu’une seule fonction et 
donc un donc un seul service à installer. 
D’autres rôles offrent la possibilité de 
services supplémentaires en fonction des 
besoins de l’entreprise. Par exemple, un rôle 
« Web Server » permet l’installation 
optionnelle d’un serveur FTP.
Serveurs Windows– Fonctionnalité (Feature)
 • Fonctionnalité (Feature) : Programme qui 
permet d’augmenter la fonctionnalité d’un 
ou de plusieurs rôle ou de l’améliorer. Par 
exemple, le feature « Failover Clustering » 
permet d’augmenter la disponibilité ou 
redondance du Role Service installé sur un 
serveur (ex : File Server).
Active Directory
Active Directory
 L’AD est un service d’annuaire basé sur 
LDAP (Lightweight Directory Access 
Protocol) référençant n’importe quel objet 
constitutif d’un domaine (utilisateurs, 
ordinateurs, imprimantes, groupes 
d’utilisateurs, etc.). Il s’agit d’une 
structure arborescente d’OU (Organisation 
Unit) dans lesquelles résident ces objets, 
eux-mêmes constitués d’attributs 
associés à une valeur. 
Active Directory
 Cette structure hiérarchique inclus :– La forêt de l’Active Directory (forest);– Le(s) domaine(s) de la forêt (domains);– Les Organisational Units de chaque 
domaine (OU).
 Le serveur qui éxécute l’Active Directory 
s’appelle un Domain Controller.
Active Directory– Intérêts :
 • La forêt sert de limite de sécurité pour une 
organisation et définit la portée d’autorité des 
administrateurs. Par défaut, une forêt contient 
un seul domaine, appelé « forest root 
domain »;
 • Plusieurs domaines peuvent être créé dans une 
forêt en fonction des différentes stratégies 
misent en place;
 • Les OUs, simplifient la gestion d’un très grand 
nombre d’objet, ainsi que les règles qui 
peuvent leur être appliquées.
Active Directory– Structure
 • Classes et attributs– Au sein d’un AD, existe différents types d’objets 
(Users, Computers, OUs, Groups, etc…);– Ces types d’objets correspondent à des classes;– Chaque objets d’une même classe disposent des 
mêmes attributs.
 • Schéma– Le schéma définit toutes les classes et tous les 
attributs disponibles et autorisés dans un AD;– Il peut évoluer en fonction des besoins (ex: 
Exchange).– Modifications réservées au Schema Admin!
Active Directory– Structure
 • Partitions– L’AD est réparti dans le DC sur trois partitions de 
répertoire différentes (Naming Context) afin de 
permettre une indépendance des réplications 
entre DC.– Schema Partition : 
» ensemble des définitions des classes et 
attributs d’objets, qu’il est possible de créer 
au sein de l’annuaire Active Directory. Chaque 
DC de la forêt contient un réplica de la même 
partition de schéma.
DC
 Bruxe
 lles
 DC
 Dubai
 DC
 Tokyo
 DC
 HK
Active Directory– Structure
 • Partitions– Configuration Partition : 
» topologie de la forêt (informations sur les domaines, 
les liens entre les contrôleurs de domaines, les sites, 
etc.). Chaque DC de la forêt contient un réplica de la 
même partition de configuration.– Domain Partition : 
» cette partition contient les informations de tous les 
objets d’un domaine (ordinateur, groupe, utilisateur, 
etc.). Associé au domaine local. Cette partition est 
unique au sein d’un domaine, il y aura donc autant 
de partitions de domaine qu’il y a de domaines.
Active Directory– Domaine
 • Entité réseau logique reflétant l’organisation 
hiérarchique des objets (users, computers, 
printers, etc…) dans un réseau d’entreprise et 
pouvant être composé de sous-domaines 
(Domain tree), le tout formant une forêt (Forest).
 • Ces objets sont enregistrés dans une base de 
données centrale situés sur un ou plusieurs 
Domain Controllers permettant l’administration 
des utilisateurs et ordinateurs déployés au sein 
de l’entreprise.
Active Directory– Domaine
 • Avantages :– Base d’utilisateurs, de groupes et d’ordinateurs centralisée. Un 
seul compte utilisateur est nécessaire pour accéder à l’ensemble 
des machines du domaine.– L’annuaire contient toutes les informations relatives aux objets, 
tout est centralisé sur le contrôleur de domaine, il n’y a pas 
d’éparpillement sur les machines au niveau des comptes 
utilisateurs.– Ouverture de session unique par utilisateur, notamment pour 
l’accès aux ressources situées sur un autre ordinateur ou serveur.– Chaque contrôleur de domaine contient une copie de l’annuaire, 
qui est maintenue à jour et qui permet d’assurer la disponibilité 
du service et des données qu’il contient. Les contrôleurs de 
domaine se répliquent entre eux pour assurer cela.– Administration et gestion de la sécurité centralisée.
Active Directory– Domain Controller
 • Lorsque le premier Domain Controller est créé 
dans une organisation, se crée par la même 
occasion le premier domaine, la première 
forêt, le premier site, ainsi que l’installation de 
l’Active Directory. 
• Un Domain Controller va stocker les données 
de l’annuaire et gérer les interactions entre 
utilisateurs et domaine, y compris les 
processus d’ouverture de session, 
l’authentification et les recherches d’annuaire.
Active Directory– Domain Controller
 • NTDS.dit– L’ensemble des informations d’un domaine Active 
Directory sont contenu dans un fichier de base de 
données nommé NTDS.DIT. Ce fichier est créé lors 
de l’installation du 1er contrôleur de domaine et 
est automatiquement répliqué sur tout nouveau 
DC.– %SystemRoot%\NTDS\Ntds.dit   
Active Directory– Domain Controller
 • Replication– La disponibilité et la continuité des services du 
domaine sont assurés par la mise en place de 
plusieurs Domain Controller.– La base d’annuaire doit présenter le même niveau 
d’information sur tous les DC, des mécanismes de 
réplications sont donc mis en place (FRS en 2000 
et 2003, et DFSR à partir de 2008)– Le dossier partagé SYSVOL utilisé dans la 
distribution de stratégies de groupes ou des 
scripts de démarrage est également répliqué.
 » \\nomdedomain\SYSVOL
Active Directory– Représentation
 • Domain
 Domai
 n
 ephec.loca
 l
 • Ce domaine est composé de tout un ensemble 
d’OUs remplies d’objets de différentes classes.
Active Directory– Représentation
 • Child-Domain
 Domai
 n
 Child - 
Domai
 n
 woluwe.ephec.loc
 al
 ephec.loca
 l
 Child 
Domai
 n
 lln.ephec.loc
 al
 • Si l’on a plusieurs sites géographiques, 
environnement des sous-domaines peuvent être 
créés
Active Directory– Représentation
 • Domain-tree– Un arbre est un regroupement hiérarchique de 
plusieurs domaines– Les domaines d’un même arbre partagent un 
espace de nom contigu (contiguous namespace).
 » Ex : « ephec.local »
Active Directory– Représentation
 • Domain-tree
 Child - 
Domai
 n
 Domai
 n
 ephec.loca
 l
 woluwe.ephec.loc
 al
 Child 
Domai
 n
 lln.ephec.loc
 al
Active Directory– Représentation
 • Forest– Dans le cas le plus simple, une forêt ne contient 
qu’un seul arbre;– Dans le cas de fusions, de rachats d’entreprises, etc 
une forêt devient un regroupement plusieurs 
arborescences de domaine, autrement dit d’un ou 
plusieurs arbres;– Un trust (relation d’approbation) peut être établi 
entre plusieurs domaine ou forêt afin de permettre à 
un utilisateur d’un domaine d’accéder aux 
ressources d’un autre domaine, et à un 
administrateur de pouvoir gérer les objets de l’autre 
domaine
Active Directory– Représentation
 • Forest
 TRUS
 T
 Doma
 in
 Child - 
Doma
 in
 woluwe.ephec.l
 ocal
 ephec.loc
 al
 Child 
Doma
 in
 lln.ephec.lo
 cal
 Doma
 in
 Child - 
Doma
 in
 university.loca
 l
 namur.university.local
 Child 
Doma
 in
 liège.university.local
Active Directory– TRUST (Relation d’approbation)
 • Lien de confiance établie entre deux forêts 
ou domaines Active Directory
 • Mise en relation des bases de données des 
deux domaines afin permettre l’accès aux 
ressources entre ces deux domaines
 • Les Trusts ont des propriétés spécifiques– Direction– Transitivité
Active Directory– TRUST (Relation d’approbation)
 • Direction– Unidirectionelle
 » permet d’approuver un domaine à partir d’un 
autre domaine sans que l’inverse soit appliqué. 
C’est à dire que si un domaine A approuve un 
domaine B, alors un utilisateur du domaine A 
pourra accéder aux ressources du domaine B 
mais l’inverse ne serra pas possible– Bidirectionelle
 » les deux domaines s’approuvent mutuellement 
et n’importe quel utilisateur d’un domaine peut 
accéder aux ressources de l’autre domaine
Active Directory– TRUST (Relation d’approbation)
 • Transitivité– une suite d'objets reliés consécutivement aboutit 
à une relation entre le premier et le dernier– Exemple :  si un domaine A approuve un domaine 
B et que le domaine B approuve lui même un 
domaine C et bien alors implicitement le domaine 
A approuvera le domaine C
Active Directory– Types de TRUST
 • Prédéfinis– relations d’approbations qui sont créées 
automatiquement lorsque l’on étend une forêt ou 
un domaine.– Bidirectionnelle et Transitive.– Ex : Child-Domain
 • Externes– relations d’approbations entre des domaines 
situés dans des forêts différentes. – Unidirectionnelles et non transitives.– Pour qu’une approbation réciproque existe entre 
deux domaines, chacun des deux domaines doit 
créer une approbation externe vers l’autre.
Active Directory– Les Protocoles principaux
 • LDAP– Gestion de l’annuaire– Port 389 TCP/UDP (636 TCP pour LDAP SSL)– Chemin LDAP : cn=Maxime, ou=system, 
ou=IT,dc=ephec,dc=local
 • DNS– Communication et résolution des noms– Sans DNS un AD ne peut pas être installé– Port 53 TCP/UDP
 • Kerberos– Authentification et gestion des sessions– Clés secrètes– Service d’émission de tickets– Port 88 UDP, 464 TCP/UDP
Active Directory– Les groupes
 • Se caractérisent par leur étendues et par leur types
 • Etendue d’un groupe– Domain local
 » Permet le contrôle des accès aux ressources 
uniquement au niveau du domaine local où il est créé.– Globale
 » Peut être utilisé dans le domaine local, mais aussi dans 
tous les domaines approuvés par le domaine de base. 
Ainsi, si un « domaine A » approuve via une relation un 
« domaine B », alors un groupe global créé dans le « 
domaine A » pourra être utilisé dans le « domaine B ».– Universel
 » Groupe avec une portée maximale puisqu’il est 
accessible dans l’ensemble de la forêt.
 » Ce groupe est défini au sein d’un catalogue global.
Active Directory– Les groupes
 • Se caractérisent par leur étendues et par leur 
types
 • Type d’un groupe– Sécurité
 » Les plus utilisés!
 » Gère les autorisations d’accès à des ressources– Distribution
 » Création de liste de distribution (adresses 
emails).
 • Les groupes par défaut– Groupes Built-In– Groupes spéciaux (Everyone, Authenticated Users)– Groupes prédéfinis (Users, Computers)
Active Directory– RBAC (Role Base Access Control)
 • Recommandations de Microsoft pour gestion 
efficace de l'imbrication de groupes lors de 
l'attribution d'autorisations.
 • Prends en compte l’étendue des groupes 
(Domain Local, Global, Universel) et les 
phénomènes de réplications au sein des 
domaines ou des forêts.
 • AGUDLP (All Good Users Do Love Permissions)!– Ajouter les comptes au groupe global– Ajouter le groupe global au groupe universel– Ajouter un groupe universel au groupe de domaines 
local– Attribuer des autorisations au groupe de domaine local
- AGUDLP
Active Directory– Global Catalog
 • Le catalogue global est un annuaire qui regroupe 
des éléments provenant de l’ensemble de la forêt.
 • Il se situe sur un DC qui contient une copie des 
attributs principaux de tous les domaines de la 
forêt et sera capable de localiser des objets dans 
l’ensemble de la forêt grâce a sa vue d’ensemble 
sur tous les objets.
 • Fonctions :– Rechercher des objets dans la forêt– Résolution des noms principaux d’utilisateurs– Informations sur les appartenances aux groupes 
universels– Vérification des références d’objets inter-domaines
Active Directory– Roles FSMO (Flexible Single Master 
Operation)
 • Minimisation des risques de conflits en 
limitant la modification de certaines 
données internes à l’annuaire Active 
Directory pour des tâches plus critiques.
 • Un DC qui détient un ou plusieurs rôle FSMO 
est appelé « maitre d’opération ».
 • Détenir un rôle FSMO signifie pour un 
contrôleur de domaine qu’il est capable de 
réaliser une action particulière au sein de 
l’annuaire.
Active Directory– Roles FSMO (Flexible Single Master 
Operation)
 • Maitre d’attribution des noms de domaine
 • Contrôleur de schéma
 • Maitre RID
 • Maitre d’infrastructure
 • Emulateur PDC
Active Directory– Roles FSMO (Flexible Single Master 
Operation)
 • Maitre d’attribution des noms de domaine– Un DC est le seul autorisé à distribuer des noms 
de domaine aux autres DC lors de la création d’un 
nouveau domaine– Il est unique dans la forêt
 • Contrôleur de schéma– Initie tout changement au sein de la structure de 
l’annuaire (schéma)– Il est unique dans la forêt
Active Directory– Roles FSMO (Flexible Single Master 
Operation)
 • Maitre RID (relative ID)– alloue un identificateur relatif à l’intérieur d’un 
domaine (pour un utilisateur, un groupe ou tout 
autre objet géré par Active Directory). 
L’association de ce RID avec l’identificateur du 
domaine forme le SID (l’identificateur de 
sécurité). Le maître RID gère aussi le 
déplacement d’un objet d’un domaine à un autre, 
à l’intérieur de la forêt.– il est unique au sein d’un domaine
Active Directory– Roles FSMO (Flexible Single Master Operation)
 • Maitre d’infrastructure– Gère les références objets au sein d’un domaine– Il est unique au sein d’un domaine
 • Emulateur PDC (Primary Domain Controller)– Modification des stratégies de groupe du domaine (éviter 
les conflits et les écrasements)– Synchroniser les horloges sur tous les contrôleurs de 
domaine (heure et date)– Gérer le verrouillage des comptes– Changer les mots de passe– Assure la compatibilité avec les contrôleurs de domaine 
Windows NT
Active Directory– GPO (Group Policy Object)
 • stratégies de groupe permettant la gestion 
centralisée de la configuration des OS, des 
applications, ou des paramètres des 
utilisateurs dans un environnement Active 
Directory. 
• Exemple : Les entreprises peuvent 
restreindre les actions et les risques 
potentiels en verrouillant le panneau de 
configuration, en désactivant certaines 
applications, ou en forçant le changement 
du mot de passe à intervalle stricte.
Services Réseaux
Services Réseaux
 • DNS (Domain Name System) : – Résolution de nom de domaine, compréhensible par un 
humain, en information de type machine, tel que l’adresse IP.– Port UDP 53– Système hiérarchique– Différents types de records
 • A record / AAAA record
 • CNAME (Alias)
 • MX record
 • PTR record
 • NS record– Forward Lookup Zone– Reverse Lookup Zone– FQDN (Fully Qualified Domain Name)– Host file!– Indispensable à la création d’un domaine Windows
Services Réseaux
 • DHCP (Dynamic Host Configuration Protocol)– Assure la configuration automatique des 
paramètres IP d’une machine (Adresse IP, Masque, 
Passerelle, DNS, etc.).– Port UDP 67 (serveur), UDP 68 (client)– Fonctionnement :
 • Broadcast (DHCP DISCOVER)
 • Réponse par serveur DHCP (DHCP OFFER)
 • Assignation de l’IP (DHCP REQUEST)
 • Accusé de réception (DHCP ACK)– Bail– Réserve d’adresses (Address Pool)– Réservation d’adresses
Services Réseaux
 • Web Server– Serveur stockant et diffusant du contenu 
Web par l’exécution de requêtes HTTP. Il 
est souvent associé à un serveur FTP. – Port TCP 80 (http)– Port TCP 443 (HTTPS)– Port TCP 20 (données), 21 (connection)
Services Réseaux
 • File Server : Permet le partage de 
données sur un réseau, principalement 
par les protocoles CIFS et NFS.– CIFS (Common Internet File System) et SMB 
(Server Message Block) : protocoles 
identiques mais renommés au gré de 
l’évolution des OS Windows et des versions
 • Port TCP 445
 • Partage de fichiers et d’imprimantes– NFS (Unix / Linux) (Network File System 
version 4)
 • Port TCP 2049
Services Réseaux
 • Mail Server– SMTP (Simple Mail Transfer Protocol)
 • Transfert d’email d’un client vers le serveur de 
messagerie électronique
 • Port TCP 25 (par défaut, non sécurisé)
 • Port TCP 587 (version sécurisée SSL)
 • MX record
 • Problématique de la sécurité et du spam (open relay)– POP3 (Post Office Protocol version 3)
 • Permet la récupération du courrier électronique situé sur 
un serveur Mail
 • Port TCP 110 (par défaut, authentification non cryptée)
 • Port TCP 995 (SSL)
 • Commandes : HELO, USER, PASS, LIST, RETR, DELE, QUIT
Services Réseaux
 • Mail Server– IMAP (Internet Message Access Protocol 
v 4)
 • Protocole de manipulation de courriers 
électroniques sur un serveur Mail offrant des 
fonctionnalités avancées
 • Port TCP 143 (par défaut)
 • Port TCP 993 (SSL)
 • Opérations Online ou Offline
 • Webmail
Sécurité
Sécurité
 • Hardening / Stripping– Processus destiné à sécuriser un système en réduisant 
la surface d’attaque possible sur ce système. La 
démarche consiste à réduire à l’indispensable les 
objets installés sur le système, ainsi qu’à éliminer les 
utilisateurs et les droits non indispensables, tout en 
conservant les fonctionnalités requises.
 • Audit– Identification et évaluation des risques (opérationnels, 
f
 inanciers, de réputation) associés aux activités 
informatiques d'une entreprise ou d'une 
administration. L’Audit se base sur un cadre 
réglementaire du secteur d’activité du pays ou sur les 
référentiels de bonnes pratiques existants.
Sécurité
 • Vulnerability Scan– Application permettant l’identification des 
vulnérabilités dans un OS, une application, un 
réseau. Le but est de corriger des failles de 
sécurité avant que celles-ci ne puissent être 
exploitées par des pirates.
 • Penetration test– Simulation d’une attaque informatique sur le 
réseau d’une entreprise en vue d’évaluer la 
sécurité des systèmes. Alors qu’un vulnerability 
scan ne fait que détecter une faille, le pentest 
tente lui de l’exploiter afin d’évaluer le risque 
associé.
Sécurité
 • CVE Score (Common Vulnerabilities 
and Exposures)
 • EOS/EOL
Sécurité
 • CVE
Sécurité
 • CVE
Sécurité
 • CVE
Sécurité
 • CVE– https://cve.mitre.org/cve/
Monitoring
Monitoring– Principes et Objectifs
 • Détecter les pannes
 • Réduire le temps d’intervention
 • Aider à résoudre les problèmes complexes 
en donnant des informations pertinentes
 • Analyse de l’utilisation des ressources sur le 
long terme (Capacity Management)
 • Actif ou Passif
Monitoring– Protocoles
 • ICMP (Internet Control Message Protocol)
 • WMI (Windows Management 
Instrumentation)
 • SNMP (Simple Network Management 
Protocol)– Actif : polling– Passif : Traps– Versions : 1, 2, 3
 • Netflow– Flux IP
Monitoring– SNMP
 • Polling– Monitoring Actif, Demande envoyé régulièrement 
par l’outil de monitoring.– Utilise le port UDP 161– Utile pour créer une vue générale de tout un 
réseau (Serveur + Network).– Peut également servir à configurer les appareils : 
WRITE MODE.
Monitoring– SNMP
 • Traps– Monitoring passif, envoie un message suite à un 
évènement à l’outil de monitoring– Utilise le port UDP 162– Utilisé pour des évènements spécifiques tel que 
panne matériel, changement de statut pour un 
équipement réseau (câble débranché),…
Monitoring– SNMP
 • MIB (Management Information Base)– Fichier Texte qui décrit les informations 
disponibles via SNMP sur l’appareil supervisé.
 • OID (Object Identifiers)– Suite de nombre séparés par des points dont la 
séquence permet de naviguer au sein de la 
structure hiérarchisée de la MIB (exemple : 
« .1.3.6.1.2.1.25.3.3.1.2. » permet d’avoir une 
vue sur le pourcentage d’utilisation CPU sous 
Windows). 
Monitoring– SNMP
 • Community String– SNMP V2– Mot de passe utilisé pour s’authentifier auprès de 
l’appareil supervisé.– Envoyé en clair, pas d’encryptions sauf si V3 
utilisé.– Défini les droits possibles sur l’appareil.
Monitoring– Netflow
 Unidirectionnel
 1. le protocole de couche 3 (en général IPv4, mais 
d'autres protocoles sont possibles)
 2. l'adresse IP source
 3. l'adresse IP de destination
 4. le port source (UDP ou TCP, 0 pour les autres 
protocoles)
 5. le port de destination
 6. le champ Type of Service
 7. l'interface en entrée