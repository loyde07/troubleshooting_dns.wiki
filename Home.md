Mayala-Luneko Loyde                                  								17/12/2024
Classe : 2L1

# Rapport de troubleshooting DNS 

## Situation  1 : 

### Identification du problème :
 
1.Echec de connectivité vers un domaine publique et privé : 

Les pings vers l’adresse  [www.google.com](http://www.google.com/) et [www.woodytoys.lab](http://www.woodytoys.lab/) à partir du client de direction ont échoué, ceux-ci affiche une erreur :

![image](https://github.com/user-attachments/assets/1dc82059-c4fe-4032-90bb-4f0efa2d76e0)

### Collecte des symptômes 

1.	Erreur lors des requêtes DNS avec dig : 

 Une requêtes via dig à partir du client de direction vers une adresse pour obtenir les informations sur le domaine [www.woodytoys.lab](http://www.woodytoys.lab/) échoue

![image](https://github.com/user-attachments/assets/5c7b0143-5864-4d5c-a7dd-47e13d8c8574)
![image](https://github.com/user-attachments/assets/c21a2b42-5adb-42a2-92b5-323e060b4e82)

2.	Une erreur lors de la configuration aperçu via la commande named-checkconf 

Lors de la commande  du named-checkconf effectué dans le résolveur  affiche qu’il y a un manque le « forward only » dans le fichier de configuration du résolveur 

![image](https://github.com/user-attachments/assets/e12b2620-454d-43c5-97b4-9db8dc8389df)

3.	Résolution  DNS échoué avec nslookup :  

L’exécution de la requêtes nslookup vers Google « génère une erreur » (REFUSED) : 


![image](https://github.com/user-attachments/assets/10d6fd4d-2323-468b-a4df-59ae9d1f534a)

### Description du problème

1.	Problème dû au manque du forward only 

Si la directive "forward only" est absente, le résolveur DNS tente de résoudre les requêtes de manière récursive, c'est-à-dire qu'il interroge d'abord les serveurs racines DNS, et s'il ne trouve pas la réponse, il tente d'autres méthodes locales de résolution. Ce comportement empêche le résolveur de simplement relayer la requête vers le serveur de noms autoritaire (SOA) pour une résolution directe

![image](https://github.com/user-attachments/assets/9ae64b7c-384a-49e0-961a-b9208edc4ee1)


2.	Problème dû au récursion non valide : 
 
Analyse des trames WireShark : 
Le message « REFUSED » dans une réponse DNS indique que le serveur DNS refuse de traiter la requêtes 

![image](https://github.com/user-attachments/assets/39caf3f9-a70c-401a-b316-4881384abc44)

Lorsque l’on regarde de plus prêt, on comprend qu’il y a un souci de récursion. L’indication Recursion Desired: Do query recursively (1)  indique si le client (votre machine) souhaite que le serveur DNS résolve la requête de manière récursive. (le flag est de 1) 
Cela dit, on remarque que le flag est à O près de l’indication : Recursion available : Server can’t do recursive queries . En effet, les requêtes récursive ne sont pas activée et donc le résolveur ne traite pas la requêtes comme demandé .
De plus, l’indication pour la réponse est à 0 ( Answer RRs : 0), cela signifie qu’il n’y a pas de réponse valide dans la section "Answer" de la réponse DNS et  que le résolveur n'a pas renvoyé de Resource Record) correspondant à la requête.

![image](https://github.com/user-attachments/assets/a865dcc2-99b4-4d87-8e6b-9de5cdeacd17)

Les raisons de ce problème : 

Le résolveur ne fait pas des requêtes récursives pas sur la bonne adresse de sous réseaux ce qui mène à ce que les requêtes qui veinent de l’autre adresse sous-réseaux (192.168.0.0) ne sont pas traités 

![image](https://github.com/user-attachments/assets/1d2a87ae-6c28-4bb9-9214-d278a8f27a49)

### Proposition de solution 

1.	SOLUTION  : 

La première chose,  serait de rajouter les forward-only dans le résolveur afin que celui-ci puissent déléguer les requêtes au SOA 

![image](https://github.com/user-attachments/assets/175d0519-a8e7-4529-ba37-10742555a455)

La deuxième serait de modifier le sous réseaux dans lequel le résolveur acceptent les requêtes et donc mettre le bon sous réseaux 

![image](https://github.com/user-attachments/assets/b8a54c63-4f36-4188-910a-e2a85a70fcdd)

2.	RESOLUTION DU PROBLEME :

Le ping à partir du client de direction  vers [www.google.com](http://www.google.com/) et [www.woodytoys.lab](http://www.woodytoys.lab/) fonctionnent

![image](https://github.com/user-attachments/assets/b2bccb6b-6663-4f1d-9e9f-4e4268c8a1fb)
![image](https://github.com/user-attachments/assets/09c9e546-54a8-45ec-84f9-4c2d40a4c3c6)

Le dig à partir du client de direction vers une adresse obtenir les informations sur le domaine [www.woodytoys.lab](http://www.woodytoys.lab/) a enfin réussit

![image](https://github.com/user-attachments/assets/30d2feeb-0672-465d-80fb-ad9d7f3291a9)

## Situation 2 

### Identification du problème 

1.	Echec de connectivité vers un domaine  privé : 

Lors ce que l’on fait un ping à partir du client de direction vers www.woodytoys.lab , celui-ci échoue, il indique qu’il ne le reconnait pas.
Cela dit, un ping vers le domaine public ([www.google.com](http://www.google.com/)) fonctionne

![image](https://github.com/user-attachments/assets/869443df-4e03-40bc-82fb-3410fdcfdff0)

### Collecte des symptômes 

1.	Erreur lors des requêtes DNS avec dig 

Lors de l’exécution du dig vers la zone inverse échoue 

![image](https://github.com/user-attachments/assets/2185ce37-78c4-408b-84e9-534e00439599)

2.	Une erreur lors de la configuration aperçu via la commande named-checkconf et 

 Lors de l’exécution de la commande « named-checkconf » , celui-ci affiche qu’il manque un « forward only » 

![image](https://github.com/user-attachments/assets/1246a8b1-10c9-4187-991a-71cc10bdac64)

3.	Résolution  DNS échoué avec nslookup :  
 
 Lorsque l’on fait un « nslookup »  celui-ci indique « NXDOMAIN » ce qui indique qu’il ne     connait pas le domaine

![image](https://github.com/user-attachments/assets/65adb957-de00-4474-b42f-7621b83137a9)

4.	Adresse en écoute par le serveur 

Lors de l’exécution de la commande netstat -nltpu (servant a savoir  les adresses en écoute), on se rend compte qu’il n’y a aucune des adresses de notre sous -réseaux qui en écoute mis à part celle-ci 127.0.0.1

![image](https://github.com/user-attachments/assets/c76df6f5-5197-4a1d-b739-d1dfc29036b7)

### Description du problème  


1.	Problème dû au manque du forward only 

Lorsque la directive "forward only" est omise dans la configuration du résolveur, celui-ci commence par tenter de résoudre les requêtes en interrogeant les serveurs racine DNS. Si ces serveurs ne parviennent pas à fournir une réponse, une erreur NXDOMAIN est renvoyée.

![image](https://github.com/user-attachments/assets/f56469e9-9aca-4e31-95ae-d19e6f083e56)

2.	Erreur dans la configuration du SOA 	

Dans le fichier de configuration du SOA, on remarque qu’il y a un soucis au niveau de « listen-on » . En effet, celui-ci n’écoute pas toute les interfaces mais uniquement celui du localhost donc il ne traite que les requête local et pas ceux externes.
Donc on comprend que le résolveurs délèguent bien les requêtes vers le SOA mais que c’est celui-ci le problème 

![image](https://github.com/user-attachments/assets/84776b1b-abdb-4cfe-81ed-68e043640bce)

Proposition de solution 

SOLUTION : 

On change la valeur du listen -on en « any » afin que le serveur  puisse écouter toutes les interfaces externe aussi

![image](https://github.com/user-attachments/assets/a62d12d2-6749-4c5e-82ec-04d9cf443208)

RESOLUTION DU PROBLEME : 

Lors du ping vers le www.woodytoys.lab celui-ci fonctionne : 

![image](https://github.com/user-attachments/assets/f87762ec-9c38-474a-84fb-63aa596e60e7)

## Situation 3 

### Identification du problème 

Echec de connectivité vers un domaine privé et Résolution  DNS échoué avec nslookup : 
Lorsque l’on fait un ping vers [www.woodytoys.lab](http://www.woodytoys.lab/) ceci ne fonctionne pas et le nslookup indique NXDOMAIN donc il ne reconnait pas le domaine

![image](https://github.com/user-attachments/assets/982c99cd-213e-497d-a8b9-0e793ebb64b2)

### Collecte des symptômes 
 
1.	Erreur lors des requêtes DNS avec dig  

Une requêtes directe avec dig engendre un échec, cela  indique un domaine pas reconnu

![image](https://github.com/user-attachments/assets/9e8cba5f-b47f-4524-9d10-e6ed6d58e616)

Des requêtes inverses avec le dig échouent également :  

![image](https://github.com/user-attachments/assets/e242a6ce-8468-40a8-bbaa-8b8318803371)

### Description du problème

1.	Anomalies dans les réponses DNS

Comme on peut le voir dans cette trame suit à une requête dig, on voit que le résolveur répond par  i une indication « No such name » et dans la section Flags il y  a un code qui correspond à 3 (Name Error), ce qui équivaut à NXDOMAIN. Ce qui signifie que le domaine n’a pas été enregistré ou n’est pas configuré donc No such name" indiquer que le serveur DNS interrogé ne peut pas trouver le domaine ou les enregistrements demandés.

De plus dans la section authoritative nameservers on retrouve ceci : Type: SOA, Class: IN, MNAME: a.root-servers.net ce qui veut dire que la requête concerne un domaine qui n'existe pas ou qui est mal configuré dans la hiérarchie DNS, car on revient aux  SOA pour chercher une réponse, mais il n'y a pas de correspondance plus spécifique pour ce domaine.

![image](https://github.com/user-attachments/assets/543203f3-cb48-4137-8fcc-e5be7ea0060c)
![image](https://github.com/user-attachments/assets/d317ba7c-076e-4540-89da-eea988a1b524)

2.	Problèmes liés à la configuration incomplète du résolveur 

Il y a des zones de délégation  du domaine [www.woodytoys.lab](http://www.woodytoys.lab/) vers le SOA qui manquent. Ils manquent la zones directe et la zone inverse de ce domaine.

![image](https://github.com/user-attachments/assets/95c5918b-d5b9-4f61-ac38-27a626e8ff22)

### Proposition de solution 

SOLUTION : 

On va donc rajouter les zones des domaines manquantes dans le fichier « named.conf » du résolveur

![image](https://github.com/user-attachments/assets/0763d914-67e5-4bc0-b92b-0ee926307af7)

RESOLUTION DU PROBLEME : 

Le ping vers [www.woodytoys.lab](http://www.woodytoys.lab/) qui fonctionne :

![image](https://github.com/user-attachments/assets/20446c8d-3f0f-492c-a5e5-e623bcd0a341)

Les digs fonctionnent également (inverse ou pas) 

![image](https://github.com/user-attachments/assets/0e04c8c9-120a-448d-a1d8-c333001765fb)


