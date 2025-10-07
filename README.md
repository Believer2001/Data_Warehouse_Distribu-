<h1>DATA WAREHOUSE DISTRIBUE AVEC VISUALISATION :  APACHE HIVE ET  SUPERSET </h1>

<h2>1. Introdcution </h2>

<p> 
Le but de ce Projet est de concevoir un entrepôt de données distribuées en utilisant Hive et d’effectuer la visualisation de données en utilisant Superet. Hive est l’un des outils de Hadoop conçu pour servir de pont entre les   professionnels du BI   qui n’ont pas des compétences solides  dans les technologies qui sont utilisé par   Hadoop notamment la programmation en Java et  le paradigme de Map Reduce. 
Cela leur permette de pouvoir interagir avec les entrepôts de données distribuées en utilisant un langage qui est proche du langage  SQL.  Superset à son tour permet d’effectuer des visualisations par la création des Charts et des Dashboard. Il dispose des interfaces capable de se connecter   à plusieurs sources de données dont Hive.  Il permet entre autre, d’exécuter des requête  SQL et d’exporter les données vers Dataset. Des Ainsi, dans ce projet , nous allons comprendre les concepts de base de Data Warehousing surtout dans le contexte du Big Data, ensuite nous allons concevoir un entrepôt de données en Hive (modèle en étoile ou flocon), puis nous allons Créer et un Dashbord interactive pour la visualisation de certains indicateurs. 

</p>

<h2>2. Data Warehousing </h2>

<p>
Le Data Warehousing, ou entrepôt de données, désigne l’ensemble des méthodes, technologies et processus permettant de collecter, stocker, organiser et gérer de grandes quantités de données issues de sources hétérogènes dans une organisation. Il s’agit d’un système centralisé qui regroupe les données provenant des différentes bases opérationnelles (ventes, marketing, finances, production, etc.) afin de les rendre cohérentes, fiables et exploitables pour l’analyse et la prise de décision. Concrètement, le Data Warehouse constitue une base de données historique et intégrée où les données sont transformées et structurées pour répondre à des besoins analytiques. Contrairement aux bases de données transactionnelles (OLTP) qui gèrent les opérations quotidiennes, un entrepôt de données repose sur une approche analytique (OLAP), orientée vers la lecture, l’exploration et la synthèse d’informations. 
</p>

<p>
Le processus de mise en place d’un entrepôt de données s’appuie sur une chaîne ETL (Extract, Transform, Load) :

 <ul>
  <i> Extraction des données à partir de multiples sources internes et externes,</i>

<i> Transformation pour assurer leur qualité, leur cohérence et leur uniformité,</i>

<i> Chargement dans l’entrepôt où elles seront stockées de manière structurée selon des modèles tels que le schéma en étoile ou le schéma en flocon.</i>
</ul>

Une fois centralisées, ces données peuvent être utilisées par des outils de Business Intelligence (BI), des tableaux de bord ou des systèmes d’aide à la décision (DSS), permettant aux dirigeants et analystes de mieux comprendre les tendances, d’anticiper les évolutions du marché et de prendre des décisions stratégiques fondées sur des faits. Ainsi, le Data Warehousing représente un élément essentiel de la stratégie data-driven des entreprises modernes. Il favorise la gouvernance des données, améliore la qualité des analyses, et constitue la base pour des approches plus avancées telles que le Big Data Analytics, le Data Mining et l’Intelligence Artificielle.
</p>


<h2>3.  Le  but de nnotre Projet </h2>

<ul>
<i> Concevoir un petit entrepôt de données orienté santé dans Hive </i>
<i> Insérer manuellement des données dans les tables </i>
<i> Écrire des requêtes OLAP sur Hive </i>
<i> Visualiser les résultats analytiques avec Superset </i>
<i> Créer un tableau de bord dynamique </i>
</ul>


<h2>4. Description du projet </h2>

<p>
Un hôpital souhaite analyser son activité médicale : nombre de consultations par spécialité, patients 
par tranche d’âge, consultations par ville, etc. Nous  sommes chargés de modéliser, remplir et analyser ces 
données dans Hive, et de les visualiser via  Superset. 
</p>


<h2>4. Réalisation du projet </h2>

<h3>i.Technologies utilisées</h3>

- Docker 
- HDFS  : pour les stockage des données   des tables indexér
- Postgress : base de SGBDR dont Hive a besoin pour la création de ces tables 
- Apache Hive : Technologies Open source de  création de base de data warehouse distribué. Intègre parfaitement l'ecosystème  Apache Hadoop
- Apache SuperSet : Technologie Open Source de Création des visualisation Dynamique ( Changement automaquue si la sources des données est mise à jour)


<h3>ii. Architecture du projet : Architecture en étoile  </h3>

```bash

                
                        
┌──────────────┐  ┌─────┴─────┐   ┌──────────────┐
│ Dim_Patient  │──│Fait_Consult│──│ Dim_Medecin  │
└──────────────┘  └─────┬─────┘   └──────────────┘
                        │
                ┌───────┴────────┐
                │   Dim_Temps    │
                └────────┬───────┘
                          
                 

```

<h3>iii. Mise en place du cluster </h3>

Nous disposons d’un fichier [**docker-compose.yml**](./docker-compose.yaml)  et un fichier de configuration [**.env**](.env) que nous allons exécuter avec la commande dans le terminale une fois que notre docker engine est démarrer:

```bash
 docker-compose up -d 
```
 Cela permet de créer les conteneurs nécessaires pour notre projet.

 ![lancement des conteneur docker](./img/img1.png)

Après cela, on se connecte à hive pour créer les tables  dans la base de données **Hopital**  les donnes dans la tables :

- Connexion à hive en tant que  *root* :

```Bash 
docker exec -u root-it hiveserver2 bash
```

- Installation de l'outil *bealine* :

```Bash 
beeline -u jdbc:hive2://localhost:10000 
```
- Création de la basede donnée **Hopital** :

```sql
create database Hopital
```

- Création de la table des dimensions:

  - table  dim_patient :

  ```sql
     create table dim_patient(id_patient int , nom string , age int , sexe string , ville string );
  ```

  - table  dim_medecin :

  ```sql
  create  table dim_medicin( id_medecin int , nom string , specialiste string);

  ```
    - table  dim_temps :

  ```sql
  create  table dim_temps( id_temps int , jour string , jour string, annee int );

  ```

- Création de la table des faits ( consultation : contient les clés de patient, médecin, temps + le coût de la consultation):
    

  ```sql
  create  table consultation( id_consultation int , id_patient int  ,id_patient int , id_temps int, cout float  ) as parquet;

  ```

- Insertion des données :
Nous disposons des fichiers csv de ces differentes tables, nous les inserons ensuite en utilisant: 

 ```sql

  insert into dim_patient(id_patient, nom, mois,annee) values (?,?,?,?)

 ```


- Configuration de Superset :

  - On se connecte au terminal du conteneur Superset :

  ```bash
   docker exec -u root -it superset  bash 
   ```

  - On install installe de compilation nécessaires pour les parquets python natifs :

  ```bash
  apt-get update && apt-get install -y build-essential g++  
  ```
  - On install des bibliothèques Python pour permettre à superset de se connecter à hive :

  ```bash
  pip install "pyhive[hive]" thrift sasl thrift-sasl 
  ```
  Cette commande installe : 
    - - Le driver PyHive compatible   avec SQLAlchemy 
     - - Le protocole Thrift 
     - - Le support SASL 


- Création des visualisations : charts + dashbord

  - connexion :
   On se connecte à Hive depuis l interface web de Superset , ensuite on  connecte se conncte à hive via SQLAlchemy URI et on Importe les tables dasn Superset 

 - Requete OLAP  et création de Chart
  Nous avoons les différentes requete à executer dans le  fichier [requet.sql](/requete.sql)

    - Un graphique en barres ou pie chart : consultations par spécialité
  ![](./img/img2.png)
  ![](./img/img3.png)

   -  Une carte ou un bar chart : patients par ville
  ![](./img/img4.png)

   - Une ligne temporelle : nombre de consultations par mois
  ![](./img/img5.png)
  ![](./img/img6.png)

   
   - Un KPI ou compteur : consultation moyenne par patient
   ![](./img/img7.png)

   - Un top-N : médecins les plus actifs
   ![](./img/img8.png)
   ![](./img/img9.png)



<h3>Tableau de bord :</h3 >

   ![](./img/img10.png)


   <h2>Conclusion</h2>




  



