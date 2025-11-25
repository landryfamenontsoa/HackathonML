Rapport de Projet - PoketraFinday
Examen Final Machine Learning & Data Science

Réalisé au sein de ISPM - Madagascar (www.ispm-edu.com)
1. Informations sur le Groupe

Merci de lister tous les membres de l'équipe ayant participé au Hackathon.
Membre 1 :

    nom :RATEFINANAHARY
    prénom(s) :Famenontsoa Landry Emile
    classe : ISAIA5
    numéro :3
    rôle : analyste, présentateur

Membre 2 :

    nom :RABESANDRATANA 
    prénom(s) :Valisoa
    classe :ISAIA5
    numéro :4
    rôle : développeur

Membre 3 :

    nom :RABERANTO
    prénom(s) :Fanamperana Tony
    classe :ISAIA5
    numéro :8
    rôle : analyste

Membre 4 :

    nom :RANDRIAMBOLOLOMANANA 
    prénom(s) :Miaro Nirina
    classe :ISAIA5
    numéro :10
    rôle : développeur

Membre 5 :

    nom :RAHERIMAHEFA
    prénom(s) :Vonimbola Zinot Fitiavana
    classe :IGGLIA5
    numéro :45
    rôle : analyste


2. Résumé du Travail

Problématique :
PoketraFinday fait face à un problème critique de transactions frauduleuses qui impacte sa rentabilité et la confiance de ses clients. La détection de ces fraudes est complexifiée par le déséquilibre extrême des classes (moins de 0.1% de fraudes) et la sophistication des techniques des fraudeurs. Il est impératif de mettre en place un système de détection robuste pour minimiser les pertes financières.

Méthodologie Adoptée :
Approche basée sur l'analyse exploratoire approfondie, feature engineering (variables temporelles, montant logarithmique), et modélisation avec XGBoost optimisé pour les données déséquilibrées. Validation via train-test split temporel et optimisation du F1-Score.

Résultats Obtenus :
F1-Score de 0.7324 sur le jeu de validation (à remplacer avec vos résultats). Découverte clé : Les fraudes sont concentrées sur certaines plages horaires et types de transactions spécifiques.

Mots-clés :
Fraude, Imbalanced Data, XGBoost, Feature Engineering, Anomaly Detection

3. Contenu du Repository

Voici la liste des fichiers et liens importants pour évaluer notre travail :

    main.ipynb : Le code complet (EDA, Preprocessing, Modélisation).
    submission.csv : Nos prédictions sur le fichier test.csv.
    readme.md : Ce présent rapport.
    (Ajoutez ici d'autres fichiers si nécessaire, ex: requirements.txt)

🔗 Liens Utiles :

    LIEN VERS LA VIDÉO DE PRÉSENTATION (https://drive.google.com/file/d/1ZfWDJ0O8As3IvBFWQxv8NStILIRtxSgh/view?usp=drive_linkdrive.google.com)
    

4. Réponses aux Questions d'Analyse


Q1. Pourquoi on utilise F1-Score au lieu de accuracy ?

Le F1-Score est préféré à l'accuracy car les données sont extrêmement déséquilibrées (moins de 0.1% de fraudes). Une accuracy de 99.9% pourrait être obtenue en classant tout comme non-fraude, mais cela manquerait toutes les fraudes. Le F1-Score combine précision et rappel, donnant une meilleure mesure pour les classes minoritaires.

Q2. Qu'est ce qui est plus grave ici, les Faux Positifs ou les Faux Négatifs ?

Les Faux Négatifs sont plus graves : ne pas détecter une fraude réelle entraîne des pertes financières directes pour l'entreprise. Les Faux Positifs (transactions légitimes bloquées) génèrent de l'insatisfaction client mais pas de perte financière directe.

Q3. Stratégie de Modélisation : Quelles nouvelles variables (Feature Engineering) ont le plus amélioré votre modèle par rapport à la Baseline ?

Les variables les plus impactantes :

    amount_log : Transformation logarithmique du montant

    part_of_day : Segmentation horaire (Matin, Après-midi, Soir, Nuit)

    is_weekend : Indicateur de weekend

    hour_of_day et day_of_week pour les patterns temporels

Q4. Enoncez tous les types de fraudes que vous avez décelé lors de votre analyse

    Fraudes sur transactions TRANSFER de montant élevé

    Fraudes concentrées en soirée et nuit

    Fraudes sur comptes nouveaux (âge faible)

    Fraudes durant les weekends

    Patterns de transactions rapides et groupées (step)

Q5. Selon vous, quelle décision prendre si une transaction en cours est détectée comme fraude par le modèle ?

    Blocage automatique pour les transactions à très haut risque

    Vérification manuelle pour les risques moyens (appel client, demande d'authentification supplémentaire)

    Surveillance renforcée pour les risques faibles
5. Bibliographie:

    Google Developers. "Classification: Handling Imbalanced Data", Machine Learning Guides.
