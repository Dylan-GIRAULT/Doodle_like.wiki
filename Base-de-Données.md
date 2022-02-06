# Diagramme de classe
![diagramme](https://github.com/Dylan-GIRAULT/Doodle_like/blob/main/wiki/img/db-v3.png)
# SQL Extrait
```
CREATE TABLE utilisateur (
	login varchar(30) PRIMARY KEY,
    passwordHash varchar(255) NOT NULL,
    nom varchar(30) NOT NULL,
    prenom varchar(30) NOT NULL,
    email varchar(50) NOT NULL
);
```
```
CREATE TABLE sondage (
	clef varchar(50) PRIMARY KEY,
    titre varchar(30) NOT NULL,
    description varchar(250) NOT NULL,
    lieu varchar(50) NOT NULL,
    login varchar(30) NOT NULL,
    etat integer NOT NULL,
    resultat bigint NOT NULL,
    CONSTRAINT FK_sondage_login FOREIGN KEY (login)
    REFERENCES utilisateur(login)
);
```
```
CREATE TABLE optionsSondage (
    unix_timestamp bigint NOT NULL,
    clefSondage varchar(50) NOT NULL,
    PRIMARY KEY (unix_timestamp, clefSondage),
    CONSTRAINT FK_options_clef FOREIGN KEY (clefSondage)
    REFERENCES sondage(clef)
);
```
```
CREATE TABLE reponseSondage(
    nom varchar(20) NOT NULL,
    clefSondage varchar(50) NOT NULL,
    PRIMARY KEY (nom, clefSondage),
    CONSTRAINT FK_reponse_clef FOREIGN KEY (clefSondage)
    REFERENCES sondage(clef)
);
```
```
CREATE TABLE optionsReponseSondage (
	clefSondage varchar(50) NOT NULL,
    unix_timestamp bigint NOT NULL,
    nom varchar(20) NOT NULL,
    typeReponse int NOT NULL,
    PRIMARY KEY (clefSondage, unix_timestamp, nom),
    CONSTRAINT FK_clef_sondage_opts_rep FOREIGN KEY (clefSondage) REFERENCES sondage(clef),
    CONSTRAINT FK_timestamp_opts_rep FOREIGN KEY (unix_timestamp) REFERENCES optionsSondage(unix_timestamp),
    CONSTRAINT FK_nom_opts_rep FOREIGN KEY (nom) REFERENCES reponseSondage(nom)
);
```

# Suite

[Diagrammes Séquence](https://dwarves.iut-fbleau.fr/git/toutain/Projet_Wims_PHP_CI/wiki/Diagrammes+Sequences)