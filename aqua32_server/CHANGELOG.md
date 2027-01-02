## 0.20.61

- AQS-29 : correction de « Mesure périmée » sous la température. L’âge de la mesure MQTT en secondes et celui de la puissance auxiliaire en millisecondes ne s’écrasent plus, y compris si l’âge électrique est absent, inconnu ou expiré.
- Les délais de fraîcheur existants, les mesures réellement périmées, la disponibilité MQTT et les états électriques restent indépendants. Tests de non-régression sur le snapshot, /api/status et MQTT Discovery.
- Mettre à jour uniquement Aqua32-server. Aucune migration, modification des réglages, commande physique ou mise à jour firmware requise.

## 0.20.60

- AQS-28 : commandes HA facultatives (désactivées par défaut) pour CLE60/Plants, intensité, retour au programme, et CO₂ (OFF manuel, ON = reprise du programme uniquement si plage active et pH frais au-dessus du seuil bas existant). États réels MQTT non optimistes, résultats d'envoi séparés.
- LCD compatible ≥0.31.51, option de rafraîchissement CO₂ et accès HTTPS avec TLS vérifié requis. Activer chaque équipement et adapter les ACL MQTT de l'add-on / HA ; aucune commande de la prise énergie globale, du chauffage, de la maintenance ni des consignes de régulation. Aucun changement de programme, aucune migration des données.
- Commandes reçues non retenues, validation et file bornée, pas de rejeu automatique après échec/reconnexion. La recette matérielle doit confirmer le comportement réel avant activation en production.

## 0.20.59

- Dernières analyses : source de la jauge pH paramétrable dans Apparence, dernière analyse réelle ou sonde instantanée ; préférences locales par navigateur. NH₄ : curseur sur la valeur affichée, borne conservée. NH₃ : affichage direct de sa borne estimée, identifiants MQTT inchangés.
- Consommation : calculs globaux sur la prise Aquarium, agrégations et coûts avec couverture, source chauffage auxiliaire explicitement sélectionnable indépendamment de Discovery. Données existantes conservées, aucune écriture directe InfluxDB par l’application.
- Diagnostic pH : lecture à la demande, qualité et historique disponibles, contexte chauffage et événements réels lorsqu’ils existent. Pas de donnée inventée.
- Chronologie : import manuel des exports LCD schema 1, déduplication locale SQLite, rétention 30 jours configurable (1–90), nouvel audit des requêtes HTTPS sans polling supplémentaire. Aucun changement de fréquence de la surveillance des redémarrages.
- Recette terrain : export Node-RED installé requis pour la migration réelle, mise à jour du flux après sauvegarde/validation ; tests Home Assistant et observation 48–72 h après déploiement. Aucun changement firmware ni commande matérielle.

## 0.20.58

- Analyses : restituer 0 sous limite de détection, conserver le qualificatif et la borne réelle. NH₄/NH₃ : seuils paramétrables, états de vigilance/alerte/critique et couleurs, conservation des cibles enregistrées.
- MQTT Discovery : états des équipements et diagnostics réseau/SD sur le topic complémentaire aqua/diagnostics lorsqu’il est disponible ; diagnostics facultatifs, aucun état matériel inventé, aucune commande.
- Pas de migration destructive ; le firmware compatible et les droits MQTT complémentaires sont requis pour les nouveaux états équipement/SD/Wi-Fi.

## 0.20.57

- Dernières analyses : libellés distincts NH₄ (test) et NH₃ estimé, reprise des anciens ordres avec NH₃ juste après NH₄. Conservation des autres préférences, des données, des calculs et des identifiants MQTT. Aucune action sur le LCD.

## 0.20.56

- NH₃ estimé : calcul d’équilibre en eau douce avec convention de mesure, date et durée de validité explicites. Une limite de détection donne une borne, jamais un zéro exact.
- Nouvelle jauge du tableau de bord, réglages (convention, âge maximal, seuil facultatif) et entités MQTT. Pas de modification du firmware LCD ni de commande matérielle.
- Réglages persistants SQLite, sans migration des analyses existantes.

## 0.20.55

- MQTT Discovery : résultat textuel des analyses (limite de détection, non mesuré), identifiants numériques conservés.
- Source chauffage Zigbee ou prise auxiliaire configurable ; énergie brute distincte du compteur cumulatif, charge réelle et consommation calculée avec couverture.
- Consommation des 24 créneaux Aquarium et diagnostics MQTT supplémentaires. Historique chauffage auxiliaire collecté à partir de son activation uniquement ; aucune suppression ni migration destructive.

## 0.20.54

- Intégration Home Assistant MQTT Discovery native, désactivée par défaut, avec catégories configurables et un appareil Aqua32.
- Mesures, analyses datées, énergie, état auxiliaire et diagnostics en lecture seule. Détection des mesures périmées, suppression des annonces désactivées et republication après reconnexion.
- Aucune migration de la base ni modification du pilotage du matériel.

## 0.20.53

- AQS-23 : repères et curseurs des jauges sur une échelle commune, précision adaptée aux cibles, pH à deux décimales dans les graphiques.
- Électricité : puissance instantanée, consommation des 24 créneaux horaires affichés (couverture partielle signalée), horaires alignés et infobulles en Wh.
- Icônes CO₂ communes et commandes alignées ; typographie conservée. Aucune migration ni modification des API.

## 0.20.52

- AQS-23 : correction de « Rapport introuvable » à la réalisation d’un changement d’eau ; la fiche renvoie la référence SQLite exacte du calcul, y compris pour les rapports déjà enregistrés.
- Fenêtre de réalisation : volumes lisibles, libellé Commentaire au-dessus, zone de quatre lignes pleine largeur, adaptation sur smartphone et sous Ingress.
- Le calcul source, les analyses, les volumes, les températures et les produits restent conservés ; aucune migration.

## 0.20.51

- AQS-23 : correction de « Validation de calcul invalide. » lors de la confirmation d’une simulation de changement d’eau. L’API transmet le jeton sans ajouter de stratégie de calcul.
- Le résultat validé est conservé sans recalcul, consultable dans l’historique ; les confirmations répétées du même jeton ne créent pas de doublon.
- Aucune migration, aucune modification des analyses, des stocks ou du planning. Après mise à jour, relancer une simulation avant de la valider.

## 0.20.50

- Saisie manuelle du pH avec virgule ou point, sans déplacement du curseur ; validation des valeurs.
- Fenêtres contextuelles et tableaux réorganisés selon la largeur disponible, sans défilement horizontal prévu.
- Dernières analyses : jauges colorées, bornes du bac, marqueur et état textuel ; adaptation mobile.
- Aucun changement des API, des données ou des migrations.

## 0.20.49

- AQS-23 : zone de défilement dédiée aux changements d’eau sous Ingress, synthèse des incompatibilités et recalcul automatique sans enregistrement.
- Maximum pH brut sur 24 h, saisie manuelle et source datée ; logo et description Home Assistant, codes de redémarrage ESP32 11 à 15. Données et migrations conservées.

## 0.20.48

- AQS-23 : couleurs des bornes indépendantes des avertissements de faisabilité, séparateurs continus, défilement des vues longues, produits et simulation pH/CO₂ côte à côte dans la fiche. Aucune modification du moteur, des données ou des API.

## 0.20.47

- AQS-23 : titre Préparation et Mélange recommandé à 20 px, avec une seule règle CSS commune ; contrôle de géométrie renforcé. Calculs, API et données inchangés.

## 0.20.46

- AQS-23 : présentation compacte de Préparation, bornes modifiées en orange individuellement, % du bac renouvelé et validation alignée.
- Détails et fiche de mélange : volumes, températures, produits, analyses avant/après, cibles conservées, pH/CO₂, sources et avertissements. Données historiques manquantes explicites ; aucun changement d’API ou migration.

## 0.20.45

- AQS-23 : aligner la cellule Contrôle dans l’historique ; conserver le badge centré, y compris les statuts des calculs enregistrés.
- Tests de structure et de géométrie renforcés. Calculs et données inchangés, aucune migration.

## 0.20.44

- AQS-23 : titre et contenu de Préparation séparés, sans marge négative, pour conserver champs alignés et absence de débordement.
- Contrôles de géométrie enrichis et exécution automatique de tous les tests JavaScript. Aucune migration ni modification du calcul.

## 0.20.43

- AQS-23 : corriger la présentation de Préparation selon les maquettes, les aides contextuelles, le bouton Calculer, les couleurs et les sections dépliables.
- Historique : partager exactement la grille de l’en-tête et des lignes, corriger la largeur sous Aquascaping et réunir les entrées du menu. Les anciens liens et données restent accessibles.

## 0.20.42

- AQS-23 : préparation, mélange et bilan thermique séparés ; température automatique si disponible.
- Prévisualisation sans écriture, validation explicite du résultat, historique unifié et fenêtres sources/graphiques.
- Conservation des rapports, des routes historiques, des contrôles et des données sans migration.

## 0.20.41

- AQS-23 : volume exact à renouveler (L) accessible directement sous les pourcentages de Préparation. Contrôle de cohérence associé au champ visible ; priorité au volume exact conservée, pas de modification du moteur de calcul ni migration.

## 0.20.40

- AQS-23 : volumes maximum d’eau du robinet et d’eau osmosée visibles directement dans Préparation ; police et taille harmonisées avec Mélange recommandé, champs alignés et espacés, disposition adaptée aux petits écrans. Aucun changement de calcul, données, API ou migration.

## 0.20.39

- AQS-22 : plaquettes JBL affichées en miniature sur la page des tests et dans la configuration ; fenêtre d’agrandissement adaptée à la largeur et à la hauteur de l’écran, sans débordement horizontal. Aucun changement des données, des minuteurs ou des API.

## 0.20.38

- AQS-22 : report des résultats JBL sans quitter les tests, passage au suivant, campagne de brouillon et accès explicite à la saisie des analyses préremplie.
- Préservation des valeurs et du profil PO₄, des minuteurs, des saisies existantes et du contrôle utilisateur avant validation. Aucun changement de données, d’API ou de migration.

## 0.20.37

- AQS-14 : correctif de recette Aquascaping sur téléphone. Le menu utilise la hauteur réellement disponible, une seule zone de défilement et remonte les sections ouvertes ; les dernières entrées des Paramètres restent accessibles en portrait et paysage. Les flèches des sous-menus disposent d’une cible tactile de 44 px distincte des liens.
- Les onglets JBL retrouvent leur présentation antérieure, couleurs de repère et minuteurs, même si les onglets généraux sont désactivés. Aucun autre onglet visible dans Aquascaping ; option Apparence toujours masquée. Menu JBL toujours disponible.
- Aucun changement des API, de la récupération, des données ou des migrations.

## 0.20.36

- AQS-14 (lot 5) : Aquascaping utilise exclusivement les menus ; onglets et option Apparence correspondante masqués, même avec une ancienne préférence visible.
- Sous-menus des rampes et de la bibliothèque, tests JBL configurés accessibles depuis le menu Aquatest, vues de travail et liens historiques conservés. Les menus réutilisent les contrôleurs existants sur la page active sans recharger les brouillons ni interrompre les minuteurs.
- Nettoyage du CSS et du code de déplacement/déduplication des anciens onglets, audit des dépendances et ressources. Aucune suppression de contrat externe, aucune migration, aucune action utilisateur supplémentaire.

## 0.20.35

- AQS-14 (lot 4) : suppression des doublons de destinations dans les menus Aquascaping, y compris Tableau de bord. Les liens uniques et les vues distinctes restent accessibles.
- Les onglets de travail déjà représentés dans les menus restent dans leur bandeau, avec leurs handlers et leur visibilité configurée ; accès direct aux seuils CO₂ via Paramètres.
- Aucun changement des API, des dispositions enregistrées ou des données ; aucune migration. Inventaire des branches sans suppression.

## 0.20.34

- Nettoyage AQS-14 (lot 3) : suppression de règles CSS redondantes pour les rappels et le bandeau Aquascaping ; espacement de quatre pixels des tuiles centralisé et condition des valeurs de brouillon mutualisée. Thèmes, dispositions enregistrées, redimensionnement et navigation conservés.
- Le générateur historique C6 exige une destination neuve hors du dépôt ; il ne peut plus réécrire les pages de production. Sources vendor conservées.
- Aucune migration, aucune modification des API ou des données, aucune action utilisateur supplémentaire.

## 0.20.33

- Nettoyage AQS-14 (lot 2) : retrait du téléchargement FishBase inactif et de son ancien mécanisme asynchrone. Le statut historique de job reste disponible et vaut toujours `idle` ; les API de l’atlas, la migration 0.5.1, le retrait explicite avec sauvegarde et les fiches protégées sont conservés.
- Les pages historiques analyses/import et les alias de récupération affichent la version réelle du serveur ; le tableau de bord de secours identifie la version serveur et non celle du firmware.
- Toutes les routes de récupération, les archives, l’aperçu, la comparaison et l’import transactionnel restent disponibles. Aucune nouvelle migration ou suppression de données ; aucune action utilisateur supplémentaire.

## 0.20.32

- Nettoyage interne AQS-14 (lot 1) : une seule page pour les deux URL d’éclairage, avec les mêmes onglets par défaut et les mêmes commandes.
- Retrait de l’ancienne page SD C6 (déjà non routée), d’un script de réglages orphelin et de trois imports Python inutilisés. Le proxy API SD et les sources historiques vendoriées sont conservés.
- Aucune migration, aucune modification des données, des réglages ou des contrats MQTT/InfluxDB ; aucune action utilisateur supplémentaire lors de la mise à jour.

## 0.20.31

- Les seuils de couleur du pH enregistrés dans **Paramètres → Cibles et seuils → pH · seuils** sont inclus dans le message MQTT de tendances destiné à Aqua32-LCD (AQS-16).
- Le LCD à partir de la version 0.31.41-lcd-dev utilise la même palette bleu/violet/rose. En l’absence de seuils valides ou en cas d’erreur de lecture SQLite, le message transmet explicitement `null` ; aucune valeur n’est inventée. Les tendances continuent à être publiées normalement.
- Le réglage existant `lcd_trends_enabled`, le sujet, la cadence et le format des tendances sont conservés. Les anciens firmwares ignorent le nouveau champ. Aucun pilotage de matériel, aucune migration ni modification des mesures, seuils ou historiques enregistrés.

## 0.20.30

- Les tarifs de référence (prix et contenance) sont centralisés dans **Produits et consommables → Stocks et achats**. Migration SQLite automatique et atomique des anciens tarifs des rapports, sans double saisie. Les tarifs déjà présents sont prioritaires en cas de conflit, et les anciens tarifs divergents sont archivés sans être appliqués.
- Bilan et rapports utilisent une valorisation commune des consommations : coût des lots en priorité, achat antérieur ou tarif de référence à titre estimatif lorsque nécessaire. Arrondi au centime par ajout réel.
- Les stocks et achats restent distincts des tarifs de référence ; aucun mouvement ni historique enregistré n’est réécrit. Les prix de référence sont visibles et modifiables dans Stocks et achats.
- Le bilan et l’export CSV distinguent les coûts estimés, incomplets, inconnus et explicitement nuls. Les rapports conservent leurs réglages d’envoi et le tarif électrique.
- Aucun stock initial n’est créé à partir des prix et contenances. Conserver une sauvegarde Home Assistant d’avant la mise à jour si un retour à une version antérieure est nécessaire.

## 0.20.29

- Le sous-menu **Produits et consommables** ouvre le catalogue, les stocks et achats, la saisie d’un ajout manuel ou le bilan. L’ajout d’un produit hors changement d’eau est accessible avec les onglets masqués.
- La date préremplie avec les secondes peut être validée dans les formulaires d’achat et d’ajout.
- La mise à jour reprend les produits, les mouvements de stock et l’historique des ajouts enregistrés.

## 0.20.28

- Le bouton « Organiser » est masqué dans le tableau de bord Aquascaping sur téléphone et sur ordinateur. Les dispositions enregistrées sont conservées lors de la mise à jour.

## 0.20.27

- Tableau de bord Aquascaping sur téléphone. Les titres et valeurs de température, pH, CO₂ et électricité sont séparés. Les graphiques et les légendes tiennent dans leurs tuiles, en portrait comme en paysage.
- Les dispositions enregistrées dans **Organiser** sont reprises à la mise à jour.

## 0.20.26

- Les entretiens peuvent être regroupés avec le changement d’eau planifié le plus proche. L’option, désactivée par défaut, est disponible dans le planning et dans les réglages de filtration.
- Le planning et le tableau de bord affichent la date regroupée et conservent l’échéance d’origine pour les reports. Les interventions déjà enregistrées sont conservées.

## 0.20.25

- Le bouton « Modifier » d’un entretien amène au formulaire prérempli dans le planning.

## 0.20.24

- Chaque changement d’eau validé crée une entrée dans le journal du bac avec les volumes d’eau et les doses de produits confirmées. La suppression du changement retire son entrée. Les changements déjà enregistrés sont conservés sans création rétroactive d’entrée. Aucune action requise après la mise à jour.

## 0.20.23

- Dans Planning → Distributeur, consulter les stocks simulés, les cycles incertains et les lacunes de l’historique. La préparation du programme et de la calibration reste locale.
- Dans Home Assistant → Aqua32 Server → Configuration, laisser « Activer le banc de simulation Aqua32 Feeder » désactivé sans distributeur. Pour les essais, activer ce réglage, enregistrer puis redémarrer le serveur.
- Les minuteurs JBL et les infobulles Énergie de la 0.20.18 sont conservés. Les cycles du banc sont archivés séparément. Aucune migration des données existantes.

## 0.20.18

- Les minuteurs JBL restent visibles et acquittables pendant la navigation. La sonnerie s’active par défaut, suivie d’une annonce vocale en français avec le nom du test lorsque le navigateur le permet.
- Les graphiques de la page Énergie affichent une infobulle au survol avec la valeur du relevé et son état.

## 0.20.17

- Tableau de bord : titre À réaliser aligné à gauche, icône conservée et bloc plus compact.

## 0.20.16

- Tableau de bord : priorité aux tâches Aujourd’hui et titres harmonisés.
- Changements d’eau : historique en lignes dépliables avec volumes, proportions et état du contrôle.

## 0.20.15

- Tableau de bord Aquascaping : placer les tâches entre Commandes et Journal, dans la hauteur des dernières analyses.

## 0.20.14

- Graphiques Aquascaping : tuiles de même largeur, hauteur compacte et tracés étirés dans l’espace disponible.

## 0.20.13

- Tableau de bord Aquascaping : maintenir les quatre graphiques sur une même rangée sur ordinateur.

## 0.20.12

- Changements d’eau : rétablir la présentation précédente de la vue Changements réalisés et son graphique multi-échelles.

## 0.20.11

- Aquascaping : tableaux, panneaux dépliants et graphiques harmonisés. Navigation Analyses et JBL simplifiée, profil du bac allégé et menu Équipement réorganisé.
- Changements d’eau : suivi des prévisions et des contrôles sur une échelle par paramètre.

## 0.20.10

- Aquascaping : largeur commune, sous-menus visibles, navigation smartphone et graphiques alignés.
- Électricité : historique horaire par journée et bilan min/max/total. Diagnostic distinct des trois équipements Tuya.

## 0.20.9

- Changement d’eau : analyses sources et cibles du calcul toujours visibles, minimum de renouvellement initial à 20 %.

## 0.20.8

- Refonte Aquascaping de la saisie des analyses, des tests JBL, de l’historique et des statistiques par paramètre.

## 0.20.7

- Refonte de la préparation des changements d’eau selon la maquette Aquascaping, avec mélange et analyse après ajouts sur la même page.

## 0.20.6

- Aquascaping : tuile Électricité alignée avec les mesures directes, icône et légende sous l’histogramme.

## 0.20.5

- Aquascaping : onglets JBL et éclairages rétablis, tuile électrique avec relevés horaires, flèches et repères de seuil, journal rapproché des commandes.

## 0.20.4

- Aquascaping : fiches du vivant avec liste d’espèces latérale, miniatures locales et photo d’en-tête.

## 0.20.3

- Aquascaping : tableaux alternés, journal en chronologie avec miniatures et historique combiné plus lisible.

## 0.20.2

- Aquascaping : menu déroulant unique, rubrique active en jade et bandeau photo de hauteur responsive.

## 0.20.1

- Accès HTTPS direct et authentifié au réseau local, facultatif et indépendant du port Ingress.

## 0.20.0

- Aquascaping : bandeau et navigation partagés, boutons jade et forêt, et alternance de fonds dans les dernières analyses sans trait sous la dernière ligne.

## 0.19.9

- Aquascaping : journal remonté sous Commandes, conductivité alignée, bannière de 90 px et hauteur des graphiques détaillés rétablie.

## 0.19.8

- Aquascaping : bouton d’information déplacé à côté du titre Aqua32 Server dans le bandeau.

## 0.19.7

- Aquascaping : retour de la photo du bandeau, informations à côté de Température, tuiles de même hauteur, valeurs alignées et journal sous Commandes.

## 0.19.6

- Aquascaping : valeurs à droite des mesures, interrupteur CO₂ aligné sur les curseurs et bandeau Aqua32 Server de 60 px au-dessus du menu.

## 0.19.5

- Aquascaping : panneau Commandes en trois lignes, curseurs jade, pourcentages alignés et interrupteur visuel pour la sortie configurée en CO₂.

## 0.19.4

- Accueil Aquascaping : mesures sur toute la largeur, analyses sans chevauchement, courbes jade et navigation adaptée aux écrans étroits.

## 0.19.3

- Accueil Aquascaping : disposition Maquette dédiée, navigation et journal intégrés. La disposition personnalisée reste accessible dans Apparence.

## 0.19.2

- Accueil Aquascaping : courbes avec axes et accès aux historiques, tableau d’analyses compact, commandes en lignes et icônes de la maquette.

## 0.19.1

- Accueil Aquascaping rapproché de la maquette : photo d’origine, courbes compactes et groupes réorganisés dans la disposition par défaut.
- Bandeau automatique masqué aussi sur téléphone en paysage. Préférences et thèmes existants conservés.

## 0.19.0

- Aqua32 adopte une identité forêt et jade dans le thème Aquascaping. Les thèmes Classique et Rivière restent disponibles.
- Bandeau photo compact et configuré dans Apparence. Affichage mobile privilégiant mesures, commandes et analyses.
- Après mise à jour, recharger l’interface et sélectionner le thème dans Apparence. Les dispositions enregistrées sont conservées.

## 0.18.7

- Tableau de bord (AQS-7) : rétablit l’application des dimensions individuelles des tuiles en édition et après enregistrement. Agrandit les poignées sur écran tactile et conserve les dispositions enregistrées.

## 0.18.6

- Énergie : suivi global de la prise Aquarium en kWh, coût estimé au tarif du profil, graphique horaire et tendance quotidienne.
- Après mise à jour, les nouveaux relevés alimentent l’historique SQLite. Les données existantes sont conservées.

## 0.18.5

- Affiche les mesures électriques en direct de la prise Aquarium dans la page Énergie, à partir de la télémétrie MQTT de l’ESP32.

## 0.18.4

- Diagnostics : les redémarrages observés par HTTPS et l’état hors ligne reçu par MQTT sont affichés au même endroit, avec leur source et l’heure de réception locale. Les données existantes sont conservées.

## 0.18.3

- Diagnostics : distinction entre le journal local, la connexion MQTT du serveur, la lecture directe d’InfluxDB et la vérification séparée de la chaîne complète de télémétrie.

## 0.18.2

- Historique SQLite des redémarrages ESP32 observés dans Diagnostics, avec leur cause lorsqu’elle est fournie.
- Les tables sont ajoutées au démarrage et les données existantes sont conservées.

## 0.18.1

- Rapports : filtrage des pics pH isolés et des estimations CO₂ supérieures à 200 mg/L, avec indication des exclusions.
- Tracés affinés, couleurs par série, dépassements des cibles en bleu ou en rouge selon le sens.

## 0.18.0

- Rapports du bac par e-mail, hebdomadaires ou manuels sur une période libre, avec aperçu, destinataires et historique.
- Cibles, courbes avec lignes minimum et maximum, journal et pièces liées, consommables et coût électrique connu.
- Configurez le SMTP dans les options Home Assistant. L’envoi automatique est désactivé par défaut. Les données existantes sont conservées.

## 0.17.0

- Journal du bac avec chronologie, recherche, filtres, édition et pièces jointes de la bibliothèque.
- Les entrées sont sauvegardées dans SQLite. Retirer une entrée conserve ses fichiers dans la bibliothèque.
- Après mise à jour, recharger l’interface. Les données existantes sont conservées.

## 0.16.3

- Correction du diagnostic des connexions : suppression de la référence SD obsolète, suivi des neuf contrôles et affichage des échecs.
- Ajout d'un test JavaScript de non-régression et attente explicite du module AquaWorkspace dans le test Chromium.

## 0.16.2

- Maintenance technique : adaptation de la référence GitHub utilisée par les sources Atlas au compte staunel.
- Documentation des dépôts actifs et diagnostics de la chaîne de publication privée AMD64 et ARM64.
- Aucune nouvelle fonctionnalité ni migration des données prévue.

## 0.16.1

- Extinction progressive et retour au planning des rampes forcées depuis le tableau de bord ou les commandes d’éclairage, avec firmware S3 compatible.
- Mettre à jour l’application depuis Home Assistant et recharger le tableau de bord. Aucune migration de données.

## 0.16.0

- Depuis « À réaliser », marquer un entretien réalisé ou acquitter son échéance. L’acquittement conserve la récurrence.
- Consulter les décisions horodatées dans « Historique des entretiens ».
- Après installation depuis Home Assistant, recharger le tableau de bord. Les données et réglages existants sont conservés sans migration.

## 0.15.0

- Composition paramétrable des engrais liquides et préréglage Tropica Specialised Nutrition.
- Dose proposée sur le volume net du bac et bilan des apports après calcul du mélange, puis selon les quantités confirmées.
- Après la mise à jour, recharger les pages. Les fiches et rapports existants sont conservés.

## 0.14.0

- Atlas local : catalogue repliable, photos mises en avant et caractéristiques et conditions Flowgrow à droite sur écran large. Description et sources en dessous.
- Export : impression ou enregistrement en PDF d’une fiche ou de tout l’Atlas depuis le navigateur, avec un titre personnalisable. Les titres des photos sont éditables et conservés dans SQLite.
- Profil du bac : entrée de menu unique et liens directs vers les fiches Atlas.
- Éclairage : onglets à icônes pour les deux rampes et la prise auxiliaire. L’entrée Éclairages et horaires ouvre directement la page.
- Retrait de la page Mise à jour du firmware et de ses routes dans Aqua32 Server. La mise à jour de l’application reste disponible dans Home Assistant.
- Recharger le navigateur après mise à jour. Les fiches, photos, analyses et réglages existants sont conservés.

## 0.13.1

- Le vivant et les propositions de cibles liées aux espèces utilisent exclusivement les fiches Atlas sélectionnées. L’éditeur de fiches du profil et la copie des anciennes fiches vers l’Atlas sont retirés.
- Recharger les pages après mise à jour. Les anciennes fiches restent dans le profil SQLite et les sauvegardes de configuration. Les fiches Atlas déjà copiées ou personnalisées et leurs sélections sont conservées.

## 0.13.0

- Changements d’eau : contrôles des litres et pourcentages dans le formulaire et à l’enregistrement. Un écart avec le profil ou un renouvellement intégral donne un avertissement. Les saisies manuelles restent modifiables sans flèches ni arrondi à la sortie du champ.
- Conditionneur : réglages, propositions et validation dans Produits, consommables et coûts. Les confirmations historiques restent consultables et les ajouts validés sont enregistrés avec le changement d’eau dans SQLite.
- Planning : semaine type éditable du lundi au dimanche. La validation des jours garde l’ancrage, la répétition, l’heure existante, les mesures et les réalisations.
- Profil du bac : les plantes et poissons sélectionnés dans l’Atlas alimentent la rubrique Vivant dans le bac. Le raccourci qui générait six fiches est retiré ; toutes les fiches et personnalisations existantes sont conservées.
- Après mise à jour, recharger les pages. Aucun nettoyage ou transfert de données automatique.

## 0.12.0

- Aquatest JBL : véritables onglets de tests toujours accessibles, y compris lorsque les onglets généraux sont masqués. Couleur de chaque test avec texte contrasté, temps restant, clignotement à échéance et signal sonore après activation. Ordre, visibilité et minuteurs simultanés conservés ; suppression du sélecteur de secours.
- Bibliothèque : titre personnalisé par document dès l’import, modifiable ensuite ; nom du fichier conservé séparément. Les anciens documents utilisent leur nom enregistré tant qu’aucun titre n’est choisi. Tuiles avec métadonnées distinctes et actions alignées : consulter, renommer, supprimer.
- Consultation des documents : fenêtre adaptée au viewport, en-tête et fermeture accessibles, image ajustée et PDF occupant l’espace disponible. Pas de défilement externe superposé au lecteur ; le défilement nécessaire à la lecture du PDF reste disponible.
- Produits : commentaires/descriptifs de 10 000 caractères, retours à la ligne conservés, compteur à la saisie et intitulé Commentaire/Descriptif.
- Changements d’eau : retirer les flèches des champs numériques tout en conservant saisie manuelle et validation native. Supprimer directement un calcul ou un changement depuis la liste des fiches, avec confirmation explicite des effets et conservation des analyses indépendantes.
- Entretiens du planning : miniature près du nom et de la fréquence ; agrandissement au survol, au focus et au toucher. Recommandations : lecture et réglages séparés, contrôles alignés et adaptation aux petits écrans. Espacement des actions dans les pages concernées.
- Atlas : flèches entre fiches de la sélection filtrée, y compris aux limites des pages ; bouton Wikipédia aux mêmes dimensions et typographie que les autres actions.
- Retirer la page Carte SD et ses entrées de navigation/diagnostic de l’interface serveur. Les protocoles et commandes du firmware ne sont pas modifiés.
- Recharger les pages après mise à jour. Documents, octets des fichiers, analyses, historiques, stocks et dispositions conservés. Les titres sont des métadonnées SQLite séparées ; aucune suppression automatique des données existantes. Le lot 3 n’est pas inclus.

## 0.11.7

- Bibliothèque : importer par blocs de 256 Kio, sans requête contenant le PDF entier. Validation finale transactionnelle et contrôle des tailles ; un import partiel ne devient jamais un document visible. Nettoyage des imports abandonnés après une heure, quotas maintenus.
- Import : afficher une erreur HTTP claire lorsque le proxy retourne du HTML ; conserver uniquement les fichiers échoués pour réessayer. Finalisation répétable sans doublon après une réponse perdue.
- Aquatest JBL : conserver un sélecteur et une action « Réaliser le test » lorsque les onglets sont masqués dans Apparence. Préserver navigation, ordre, visibilité des tests et minuteurs simultanés. Ne plus écraser le message lorsqu’aucun test n’est sélectionné.
- Tableau de bord : afficher les réglages « Personnaliser » directement sous les raccourcis de période, hors du graphique classique replié.
- Planning : afficher les rappels JBL déjà ajoutés, permettre de les retirer individuellement ou tous ensemble, y compris le dernier. Conserver les autres interventions et l’historique des réalisations.
- Recharger la page après mise à jour. Documents, mesures, dosages, dispositions et réglages existants conservés ; aucun changement automatique des rappels. Pas de migration des données utilisateur. Les tests x64 ne valident pas l’image aarch64 ni le proxy de l’installation Home Assistant.

## 0.11.6

- Largeur minimale : prendre en compte les mots réellement affichés, la police, le bouton, les marges et les bordures pour empêcher le nom d’une commande ou d’une tâche de toucher son action.
- Petits écrans : permettre le retour à la ligne dans un libellé trop long lorsque la colonne ne peut plus s’élargir, sans masquer le contenu ni créer de barre interne.
- Recharger la page ; documents, mesures, dispositions et réglages conservés.

## 0.11.5

- Largeur minimale des commandes et tâches : mesurer les colonnes de texte et de bouton séparément pour réserver leur place, même avec un libellé plus long.
- Vérification des menus déroulants : utiliser les métriques de la police lorsque le navigateur conserve une hauteur de ligne native « normale ». Contrôler l’espace réellement disponible pour le texte.
- Recharger la page ; réglages, documents, minuteurs et analyses conservés.

## 0.11.4

- Tailles minimales : remise à zéro locale des variables de hauteur avant mesure. Éviter qu’une tuile hérite du minimum de son groupe et amplifie la hauteur de la colonne à chaque actualisation. Étirement à partir de la taille réellement affichée, y compris après une réduction limitée par le contenu.
- Aquatest et bibliothèque : navigation compatible avec les onglets déplacés dans l’en-tête fixe ; maintien de leur identité et de leurs interactions après chargement asynchrone.
- Retour navigateur : relire les minuteurs et les brouillons lors d’une restauration depuis le cache de navigation, afin de conserver les ajouts et suppressions effectués sur la page précédente.
- Vérifications : croissance bornée des groupes, étirement à la souris, absence de défilement interne et de chevauchement, onglets déplacés, saisies et délais conservés.
- Recharger la page ; aucune remise à zéro des documents, analyses, rappels ou commandes.

## 0.11.3

- Organisation : largeur lisible du choix de groupe et contrôle détaillé du placement des poignées.
- Validation navigateur : encodage UTF-8 des pages de test comme en production, chargement des styles communs, contrôle des conseils JBL et ajout d’un test supplémentaire au planning. Les deux parcours navigateur restent indépendants et bloquants.
- Recharger la page ; aucune modification des données ou fichiers conservés.

## 0.11.2

- Aquatest : pastilles de couleur sur les onglets, en conservant l’apparence commune et l’état actif ; masquage des tests désactivés sauf minuteur encore en cours. Précisions de rédaction pour les étapes CO₂ Direct et Pond Check.
- Vérification Chromium : exécuter les deux parcours indépendants, même si l’un échoue, et détailler les dimensions des titres de groupes pour corriger tout conflit de poignée. Aucune suppression de contrôle.
- Recharger la page ; documents, réglages, dispositions et échéances conservés.

## 0.11.1

- Organisation : espace réservé au-dessus des titres de groupes et minima du graphique en mode édition ; contrôle de toutes les tuiles réduites au minimum, absence de chevauchement et lisibilité des listes.
- Brouillons : préserver les étapes non reprises lorsqu’une autre saisie est modifiée après navigation ; conserver le contexte et la précision des volumes restaurés. Encarts compacts indépendants des styles de la page.
- Minuteurs : démarrer l’échéance immédiatement, même en cas de refus du signal sonore ; activation audio bornée et avertissement explicite.
- Bibliothèque et plaquettes : lecture PDF intégrée avec la visionneuse du navigateur et lien d’ouverture. Les cartes de volumes utilisent deux décimales.
- Contrôles supplémentaires : parcours navigateur des brouillons, minuteurs, configuration, import/agrandissement de plaquette et bibliothèque PDF/photos. Import et relecture exacte d’un PDF JBL de 32 Mo vérifiés dans une base temporaire, sans ajout dans les données utilisateur.
- Recharger la page. Conservation des données, fichiers, préférences et rappels existants ; aucune action matérielle ajoutée.

## 0.11.0

- Aquatest JBL : 24 fiches (réactifs, eau douce/marine, Pond Check, CO₂ permanent, EASY 7in1 et PROSCAN), étapes, prélèvements, réactifs, attentes, conseils et fréquences. Navigation par onglets ; ordre, visibilité et couleurs modifiables dans Configuration Aquatest. Références des notices détaillées et du guide français V02 de février 2022 indiquées ; les divergences de durée sont signalées.
- Minuteurs indépendants par étape, conservés dans l’onglet du navigateur pendant les changements de page et les rechargements ; onglet clignotant à échéance, acquittement et signal sonore à activer. Réactiver le son après navigation complète. Un navigateur fermé ou suspendu ne garantit pas l’alarme.
- Plaquettes : import, aperçu, agrandissement, remplacement et suppression par test (PNG/JPEG/WebP/PDF, 2 Mio). Les nuanciers officiels non disponibles au téléchargement restent à importer ; aucune couleur de mesure n’est recréée. L’écran ne remplace pas le comparateur papier.
- Fréquence des mesures : conseils JBL dans le calendrier existant et tests supplémentaires avec cadence personnalisable / première échéance, ajout explicite au planning. Pas de cadence inventée quand JBL n’en indique pas. Jusqu’à 64 interventions pour accueillir les tests et les entretiens existants ; aucun rappel ajouté automatiquement.
- Bibliothèque PDF et photos : import multiple, consultation, agrandissement, renommage et suppression. Formats PDF/JPEG/PNG/WebP, 40 Mio par fichier, 250 fichiers et 500 Mio au total. Fichiers conservés dans une table SQLite dédiée, incluse dans la sauvegarde complète du fichier de base ; les exports d’analyses seuls ne contiennent pas ces documents.
- Tableau de bord : menus déroulants lisibles, commandes compactes, minima de largeur et hauteur calculés sur le contenu pour bloquer la réduction avant une barre de défilement ; espacement de 4 px conservé. Les anciennes hauteurs de commandes sont compactées ; les nouveaux étirements explicites restent mémorisés.
- Brouillons : encart flottant en bas à droite uniquement avec des saisies conservées, aperçu au survol/focus ou au clic, reprise explicite après navigation. Supprimer retire le brouillon ; un enregistrement confirmé retire uniquement les données utilisées. Les échecs et simulations conservent le brouillon.
- Volumes : deux décimales à l’affichage et dans les champs de préparation thermique ; précision du calcul initial conservée tant que le volume affiché n’est pas modifié.
- Mise à jour : recharger la page. Données existantes préservées, table de bibliothèque créée à sa première utilisation ; conserver une sauvegarde SQLite complète. Aucune commande matérielle ou écriture InfluxDB ajoutée. Contrôles x64 ; image aarch64 et matériel à valider sur installation.

## 0.10.4

- Tuiles : retour au redimensionnement direct en tirant le coin ↘ à la souris, en largeur et en hauteur. Poignées immédiatement visibles pour le groupe choisi ; suppression des champs numériques et de la case Toute la largeur. Double-clic ou touche Début sur la poignée : taille initiale.
- À réaliser : de une à trois colonnes réglables pour Aujourd’hui et En retard, adaptation à la largeur disponible et étirement individuel des cartes de tâches. Les actualisations réutilisent les cartes pour ne pas interrompre le glissement ; dimensions et colonnes mémorisées.
- Commande CO₂ : contenu aligné en haut de la tuile, comme celui des rampes.
- Graphiques : ligne verticale et valeurs proches du pointeur, unités et date réelle des points, affichage des données absentes sans interpolation, repli du cartouche au bord du graphique et disparition à la sortie. Suivi, galerie, analyses, statistiques, énergie et cyclage couverts ; zoom et défilement conservés.
- Mise à jour : recharger la page. Dispositions existantes et analyses masquées conservées, Appliquer/Annuler restent disponibles. Aucune migration de base ni commande matérielle supplémentaire.

## 0.10.3

- Organisation : une barre compacte avec deux modes distincts, Déplacer les groupes et Organiser les tuiles. Les poignées de tuiles sont limitées au groupe choisi ; seuls les réglages de la carte sélectionnée apparaissent.
- Colonnes : intitulé et choix de une ou deux places directement au-dessus de chaque colonne, sans grandes bandes de commandes séparées. Jusqu’à trois commandes côte à côte conservées.
- Déplacement : aperçu de destination visible, annulation du glissement avec Échap et défilement de page près des bords. Les groupes affichent leur contenu sans défilement interne pendant l’organisation ; les hauteurs personnalisées restent utilisées en affichage normal.
- Validation : les modifications restent en aperçu jusqu’à Appliquer. Annuler restaure la disposition à l’ouverture. La disposition par défaut est proposée en aperçu et conserve la visibilité des analyses.
- Vérifications : transactions de disposition, glisser-déposer, clavier, anciennes dispositions et rendu Chromium hors ligne, dont application, annulation, graphique, rechargement et petits écrans.
- Mise à jour : recharger la page. Aucune migration de base, aucune commande matérielle supplémentaire ; dispositions et sélections existantes conservées dans le navigateur.

## 0.10.2

- Espacement minimal de 4 px entre les tuiles, commandes et groupes, y compris après redimensionnement et déplacement ; les hauteurs restent indépendantes.
- Commandes : choix de une à trois colonnes dans le mode Réorganiser, avec réduction automatique du nombre de colonnes sur les petits écrans.
- Groupes : deux groupes côte à côte possibles dans chacune des trois zones ; disposition et tailles mémorisées dans le navigateur.
- Graphique : largeur et hauteur réglables avec la poignée, tracé adapté automatiquement à la surface disponible.
- Mise à jour : recharger la page ; aucune migration ni remise à zéro des données, sélections ou dispositions existantes. Aucune commande matérielle supplémentaire.

## 0.10.1

- Tuiles : empilement indépendant par colonne après redimensionnement en hauteur ; suppression des bandes vides dues aux rangées communes. Les boîtes réelles réservent leur place sans chevauchement.
- Dimensions, ordre, choix de colonne et visibilité existants conservés. Tailles initiales uniformes par bloc ; les grandes tuiles restent des séparations sur toute la largeur.
- Conductivité : titre à gauche et valeur/unité contre le bord droit intérieur sur la même ligne. Dans une tuile trop étroite, le titre est abrégé visuellement plutôt que de chevaucher la valeur.
- À réaliser : cartes Aujourd’hui et En retard compactes, hauteur ajustée au contenu, marges de section et minimum de 100 px retirés.
- Vérifications : placement, glisser-déposer et test Chromium de géométrie hors ligne (hauteurs, masquage, largeur, alignement et tâches).
- Mise à jour : aucune migration des analyses ni du stock. Aucune nouvelle option Home Assistant ; dispositions personnalisées conservées.

## 0.10.0

- Tableau de bord : « À réaliser », sous-sections Aujourd’hui / En retard uniquement si elles contiennent des tâches ; aucun message vide.
- Tailles de tuiles uniformes par défaut dans les blocs ; hauteur et largeur réglables et mémorisées. Une hauteur réduite conserve le contenu par défilement.
- Produits : commentaires multiligne, dosage conditionnel selon le pH avec seuils inclus dans la tranche centrale, et règles JBL pH-Minus à reprendre explicitement.
- Calcul : milieu des fourchettes visé par défaut dans l’interface, optimisation des écarts relatifs si les milieux ne sont pas conjointement atteignables, sans sortir des bornes. Compatibilité du moteur historique conservée pour les anciens appelants sans stratégie.
- Option acidifiant désactivée par défaut ; si elle est activée et que les conditions sont exploitables, prise en compte du KH minimal connu avant produit. Possibilité de désactiver et recalculer sans cette contrainte.
- Référence pH automatique : médiane d’une heure stable récente issue de l’historique, avec couverture et perturbations vérifiées. Ce n’est pas un pH corrigé du CO₂ ; aucun historique confirmé de l’électrovanne n’est inventé.
- Acidifiants : absence de proposition si historique 24 h incomplet, pH descendu sous le seuil bas ou KH mesuré récent insuffisant. Effet du produit sur le KH inconnu : aucun KH après traitement ni compensation arbitraire du mélange garantis.
- Simulation mélange et températures sans aucune écriture SQLite, sans historique, stock, bilan ni planning modifiés.
- Quantité réelle modifiable lors de la confirmation ; dose proposée et contexte conservés pour comparaison et études ultérieures. Pas de modèle d’apprentissage chimique activé dans cette version.
- Mise à jour : aucune nouvelle option Home Assistant, aucun recalcul des anciens rapports. Les nouveaux champs sont conservés avec les nouveaux calculs dans SQLite ; les dispositions personnalisées existantes restent disponibles.

## 0.9.0

- Produits et consommables dans Paramètres : nom, catégorie, unité, concentration descriptive, dosage de référence, volume de calcul (robinet / renouvelé / bac), proposition facultative ou obligatoire, seuil de stock, archivage et commentaire.
- Doses proposées conservées dans les nouveaux calculs et fiches. Quantités réelles validées avant enregistrement d’un changement d’eau. Un ajout obligatoire manquant ou un stock suivi insuffisant annule toute la transaction. Le conditionneur existant est conservé ; sa gestion peut être reprise explicitement dans le catalogue.
- Stocks et achats : quantités, prix total en euros, fournisseur, date et note. Sorties manuelles et ajouts validés décrémentent uniquement les produits dont le suivi est activé. Coût FIFO au centime ; prix inconnus distingués de zéro. Pas de déduction automatique lors d’une intervention de filtration.
- Bilan : achats, quantités réellement ajoutées, coûts connus, montants incomplets et historique lié aux changements d’eau ou aux ajouts manuels ; filtre de période et export CSV. Les anciennes confirmations du conditionneur restent identifiées comme doses théoriques historiques.
- Recommandations d’entretien : fréquences indicatives sourcées ou repères Aqua32, contexte stabilisé / démarrage, fréquences personnelles et création explicite d’un rappel dans le planning. Aucun rappel ni réglage de bac modifié automatiquement.
- Confirmation avant envoi de l’intensité de chaque rampe et avant sauvegarde de son intensité maximale dans les horaires. Annuler le curseur rétablit le dernier retour confirmé sans envoyer de commande.
- Réorganisation des analyses : action « 2 tuiles par ligne », retour à la disposition initiale limité aux analyses, dépôt latéral aussi disponible pour la conductivité et prise en compte des espaces entre tuiles. Les compteurs suivent les cartes affichées ; les analyses masquées sont signalées et réaffichables.
- Mise à jour habituelle depuis Home Assistant après fusion et publication, puis rechargement de la page. Conserver le volume /data et les sauvegardes Home Assistant. Les ajouts, achats et réglages utilisent la base SQLite existante ; aucune réécriture des anciens rapports, aucun stock initial ou prix inventé, aucune nouvelle écriture MQTT ou InfluxDB.
- Validation : tests x64, transactions SQLite, HTTP local, moteur métier et JavaScript. Le rendu et le geste réels dans Home Assistant et le build aarch64 restent à contrôler.

## 0.8.72

Commentaires par masse filtrante : une ligne jusqu’à 500 caractères, commune aux opérations de nettoyage et remplacement, enregistrée explicitement sur le serveur. Bio-Bact A/B restent séparées. Photos agrandies au survol ; lignes Nettoyer bleues et Remplacer orange. Aucun changement des fréquences ou interventions ; données conservées.

Les lignes de filtration distinguent Nettoyer (fond bleu) et Remplacer (fond orange), avec un repère coloré à gauche et les libellés conservés.

- Filtration · Ciano CFBIO XL : aperçu des photos agrandi au survol de la souris et au focus clavier. L’aperçu reste dans la fenêtre et n’est pas coupé par le tableau défilant ; fermeture à la sortie, au défilement ou avec Échap.
- Miniatures et formulaires conservent leur place. Données et planning de filtration inchangés. Mise à jour habituelle après publication, puis recharger la page.

## 0.8.70

- Dans Dernières analyses du bac, déposer une tuile sur le quart gauche ou droit d’une autre les place côte à côte dans les deux colonnes existantes, même après un agrandissement en pleine ligne. Hauteurs conservées, largeur et cellule enregistrées.
- Double-cliquer sur la poignée ↘ (ou touche Début sur cette poignée) rétablit la taille initiale de la seule tuile sélectionnée. La conductivité conserve sa ligne entière pour préserver son libellé et sa valeur.
- Synchronise l’ordre déplacé des analyses avec Paramètres → Apparence pour éviter sa remise en ordre au rechargement. Visibilité des analyses et données conservées.
- Mise à jour habituelle Home Assistant après publication puis rechargement de la page. Aucune migration des données ni réinitialisation globale de la disposition.

## 0.8.69

- Corrige le bouton Entretiens des cartes Kanban : ouvre la rubrique repliée et y place le focus sans navigation vers l’accueil, même avec le préfixe Home Assistant Ingress.
- Les liens de saisie d’analyses et d’enregistrement de changement restent accessibles. Aucune écriture au clic sur Entretiens.
- Après mise à jour habituelle depuis Home Assistant, recharger le planning. Données et calendriers conservés, aucune migration.

## 0.8.68

- Suspend les panneaux de conseils pendant la réorganisation du tableau de bord : le survol, le focus et le clic sur les poignées des analyses ne recouvrent plus la zone de déplacement. Les conseils reprennent à la sortie du mode édition.
- Corrige le glissement des tuiles empilées verticalement (Commandes) et entre les lignes d’une grille : le choix avant/après suit la disposition réelle, au lieu de toujours utiliser l’axe horizontal.
- Déplacement des groupes, raccourcis clavier, redimensionnement et disposition enregistrée conservés. Test de non-régression ajouté aux contrôles automatiques.
- Mise à jour habituelle depuis Home Assistant après publication, puis rechargement de la page. Aucune réinitialisation de disposition ni migration des données.

## 0.8.67

- Menu intégré à la barre : rubrique active contrastée, chevrons animés et panneaux à ouverture douce ; animations désactivées si la réduction des mouvements est demandée.
- Équipements rassemble éclairages, filtration, noms et carte SD ; Vivant rassemble profil et espèces ; Eau accueille le conditionneur. Analyses : saisie avant historique ; changements : préparation, calculs, fiche puis réalisations.
- Groupes explicites, sous-menus en accordéon, Échap ferme d’abord le sous-menu au clavier ; panneaux adaptés au téléphone et au tactile. Toutes les adresses existantes restent accessibles.
- Mise à jour habituelle de l’application Home Assistant ; aucune migration, données et réglages conservés.

## 0.8.66

- Les curseurs des rampes appliquent leur valeur après une seconde. Le retour au planning apparaît pendant un forçage.
- Les coins des groupes et des tuiles permettent de les redimensionner. Les dimensions et l’ordre sont conservés dans le navigateur.
- Bordure verte dans la cible, compteurs près des analyses et section En retard masquée quand elle est vide. La conductivité tient sur une ligne.

## 0.8.65

- Corrige les poignées de réorganisation sur mobile. Elles sont masquées à l’ouverture et restent superposées aux cartes en mode édition, sans ajouter de ligne. La disposition enregistrée est conservée.

## 0.8.64

- Réorganisation du tableau de bord via une icône discrète en bas à droite. Les poignées apparaissent en bordure des tuiles, sans agrandir les cartes. La disposition enregistrée est conservée.
- Tuiles Dernières analyses du bac raccourcies en plaçant le paramètre et sa mesure sur la même ligne quand la largeur le permet.

## 0.8.63

- Tableau de bord réorganisable avec disposition enregistrée dans le navigateur.
- Tuiles de mesures et d’analyses plus compactes. Date d’en-tête et commandes de graphique redondantes retirées.
- Axes chiffrés et repères temporels dans les graphiques agrandis. Les données existantes sont conservées.

## 0.8.62

- Filtre commun des capteurs dans la galerie, fermé après application et à la fermeture de la galerie.
- Double-clic sur un graphique pour l’agrandir ou revenir à la grille.
- Correction de la lecture des tendances manuelles sur huit semaines. Les données existantes sont conservées.

## 0.8.61

- Galerie presque plein écran avec quatre graphiques en grille 2 × 2. Données et réglages conservés.

## 0.8.60

- Tableau de bord sans photo ni titre « Aquarium · fiche principale ».
- Courbes empilées de température, pH et CO₂ estimé par défaut. Graphique classique toujours accessible.
- Fenêtre de quatre vues : bande min/max à 5 min, courbes empilées, pH et horaires programmés des équipements, tendances des analyses sur huit semaines. Périodes et zoom disponibles.
- Mise à jour habituelle avec conservation des données et des réglages.

## 0.8.59

- Trois tuiles compactes dans Commandes. Les titres reprennent les noms configurés et les intensités confirmées restent visibles.
- Mise à jour habituelle avec conservation des données et des réglages.

## 0.8.58

- Curseurs de 0 à 100 % pour les deux rampes sur le tableau de bord, avec application explicite et retour au programme.
- Graphique combiné avec lecture au survol sur le tableau de bord et deux tracés synchronisés dans l’historique. Les repères horizontaux indiquent les cibles min/max. Les transitions du planning restent visibles.
- Mise à jour habituelle avec conservation des données.

## 0.8.57

- Jauges pour toutes les cartes d’analyse. Une valeur sous le seuil de détection est représentée à zéro et comparée aux cibles sur le tableau de bord. La notation et les données enregistrées sont conservées.

## 0.8.56

- Refonte du tableau de bord : état du bac, mesures, commandes, tâches, analyses avec repères de cible et graphique. Disposition adaptée aux écrans étroits. Mise à jour habituelle avec conservation des données.

## 0.8.55

- Flowgrow : import local enrichi des plages pH/KH/GH disponibles, températures de tolérance et optimale séparées, CO₂, NO₃, PO₄, potassium et fer, taxonomie, origine, croissance, multiplication et autres caractéristiques structurées publiées. Six fiches plantes préchargées actualisées ; source et date conservées. Aucune valeur inventée lorsqu’une information manque.
- Atlas : affichage des références détaillées et bouton visible « Copier / actualiser depuis Flowgrow ». Les fiches déjà copiées dans la base peuvent être actualisées avec ce bouton. Les conditions, notes, sélections et cibles personnelles restent inchangées.
- Validation des conditions regroupée dans un encadré explicite avec « Enregistrer et valider les conditions ». Le GH peut rester vide ; les nouvelles références ne sont pas validées ni appliquées automatiquement.
- Graphiques : cartes de hauteur naturelle, dates/heures sur deux lignes, étiquettes de seuils contenues dans le cadre et repères horaires disposés sans chevauchement. Les repères sans place suffisante restent consultables dans la légende détaillée.
- Rappels : compteur « 1 analyse hors limite » / « X analyses hors limites », détails des valeurs, seuils et dates dans un encart au survol, au clavier ou au toucher. Les seuils de rappel restent distincts des cibles.
- Suppression du titre supplémentaire « Aqua » du tableau de bord, sans modifier le nom du profil enregistré.
- Mise à jour habituelle depuis Home Assistant. Analyses, fiches, images, conditions validées et paramètres conservés. Aucun transfert ni migration manuelle de données.

## 0.8.54

- Légende des seuils température/pH, min/max et chauffage repliable, fermée par défaut et placée immédiatement sous les graphiques.
- Barre supérieure limitée à Aqua32 et sa version ; titres des pages dans leur contenu. Police, taille et alignement des intitulés de menus et sous-menus harmonisés.
- Atlas réorganisé sans zones de défilement internes : sélection en liste de boutons, descriptions complètes et édition intégrée à la page. Les données et références restent accessibles.
- Cibles de l’Atlas : blocages explicites près du bouton Appliquer, motifs cumulés, espèces concernées et raccourcis pour vérifier leurs fiches. Les validations et sauvegardes avant application sont conservées.
- Outils d’import des anciennes fiches et d’entretien FishBase conservés dans une rubrique avancée en bas de page. Aucune suppression de fiche automatique liée à cette refonte.
- Mise à jour habituelle depuis Home Assistant. Analyses, fiches, images et paramètres conservés.

## 0.8.53

- Repères verticaux des horaires d’éclairage et de la prise CO₂ sur les graphiques du tableau de bord, température/pH/chauffage et CO₂. Horaires du planning actuel en Europe/Paris, avec début/fin, jours choisis, plages de nuit et changements d’heure. Les forçages manuels et les anciens plannings ne sont pas reconstitués.
- Conductivité et solides dissous arrondis sans décimale sur le tableau de bord uniquement ; précision des données enregistrées et qualificatifs de détection conservés.
- Publication du journal complet dans le catalogue Home Assistant et conservation de l’historique GitHub.
- Mise à jour habituelle depuis Home Assistant ; données, analyses et paramètres conservés.

## 0.8.52

- Tests exécutés avec Node.js 24 ; vérification de Node.js 24 lors de la construction de l’image. Mise à jour habituelle depuis Home Assistant, données et paramètres conservés.

## 0.8.51

- Tableau de bord : rubriques À réaliser aujourd’hui et En retard ; une analyse due aujourd’hui et en retard apparaît une seule fois avec la date du plus ancien retard.
- Version du serveur affichée en petit sous Aqua32 dans la navigation. Mise à jour habituelle depuis Home Assistant, données et paramètres conservés.

## 0.8.50

- Si le pH devient indisponible, la dernière valeur reste affichée et clignote ; suppression du message sous la tuile. Le clignotement cesse au retour d’une mesure valide. Aucune valeur inventée avant la première mesure. Mise à jour habituelle, données conservées.

## 0.8.49

- Alignement des libellés et des valeurs des trois tuiles en direct. Police, taille, graisse, hauteur des titres et espacements communs ; unités et tendances conservées. Mise à jour habituelle, sans migration de données.

## 0.8.48

- Les tuiles température, pH et CO₂ restent côte à côte sur une ligne. Taille des valeurs et flèches adaptée à la largeur disponible. Mise à jour habituelle, données et paramètres conservés.

## 0.8.47

- Version de validation de la diffusion automatique après les contrôles de main. Aucun changement fonctionnel ni migration de données ; analyses, historique et paramètres conservés.

## 0.8.46

- Les flèches de tendance restent à côté des valeurs de température et de pH, même lorsque les tuiles se réorganisent sur un écran étroit. Mise à jour habituelle avec conservation des données.

## 0.8.45

- Mesures en tuiles. Dernières valeurs conservées à l’écran en cas de coupure et clignotantes au-delà de 30 secondes. KH utilisé accessible au survol ou au focus du CO₂. Mise à jour habituelle avec conservation des données.

## 0.8.44

- Déplacement des réglages CO₂ dans Paramètres → Cibles et seuils → CO₂ dissous. Affichage du CO₂ estimé en mg/L sur le tableau de bord.
- Légendes détaillées et valeurs des bornes sur les axes des graphiques température, pH et CO₂. Les bornes hors échelle restent visibles dans la légende.
- Mise à jour habituelle. Mesures et réglages conservés.

## 0.8.43

- Affichage des valeurs des dernières analyses du bac au dixième sur le tableau de bord. Les limites de détection gardent leur précision. Mise à jour habituelle avec conservation des données.

## 0.8.42

- Page CO₂ dissous avec historique et seuils de couleur persistants. Chaque point utilise le dernier KH connu à la date du pH. Mise à jour habituelle, données conservées.

## 0.8.41

- Estimation du CO₂ dissous sur le tableau de bord à partir du pH en direct et du dernier KH du bac mesuré ou calculé après un changement réalisé. Origine et date du KH affichées. Mise à jour habituelle de l’add-on avec conservation des données.

## 0.8.40

- Filtrage des pics de pH d’un ou deux points sur le tableau de bord et l’historique. Les statistiques et le survol utilisent la série filtrée. Les mesures InfluxDB sont conservées.

## 0.8.39

- Graphiques plus hauts, graduations chiffrées et marge pH réglable séparément.
- Numéro distinct pour permettre au magasin Home Assistant de détecter le correctif. Copier le dossier complet et recharger le magasin. Les données locales sont conservées lors de la mise à jour.

## 0.8.38

- Graphiques du tableau de bord et de l’historique : température à gauche, pH sur une échelle indépendante à droite ; chauffage conservé dans une bande inférieure synchronisée.
- pH : minimum, maximum, dernière valeur et delta de la période affichée, recalculés lors du zoom ; détails au survol dans l’historique. Les statistiques concernent les moyennes InfluxDB affichées, pas les extrema bruts entre deux points.
- Paramètres → Cibles et seuils → pH : quatre seuils persistants sur le serveur. Bleu dans la cible, violet dans les marges et rose hors limites, pour la valeur de sonde et la courbe. La température conserve vert/orange/rouge. Aucun seuil pH inventé au premier démarrage ; cibles d’analyse conservées séparément.
- Tendances température et pH : régression sur les mesures valides des dix dernières minutes ; trous jusqu’à 60 secondes tolérés, aucun remplacement par zéro. Une interruption strictement supérieure à 60 secondes, y compris au début ou à la fin de la fenêtre, rend la tendance indisponible. La même règle s’applique à la tendance publiée vers le LCD.
- Mise à jour normale et redémarrage de l’application ; saisir les seuils pH dans les paramètres. Aucune migration, modification firmware ou Node-RED. Données et réglages existants conservés.

# 0.8.37

- Jauges raccordées au firmware AquaLight 1.0.2 du dépôt emploialertes-st/aqualight : même protocole percent/auto et détection de capacité. Consignes et documentation corrigées.
- Installer AquaLight compatible puis mettre à jour/reconstruire le serveur ; aucun flow Node-RED à modifier pour les rampes Tuya, aucun OTA automatique.

# 0.8.36

- Jauge 0–100 % au clic sur les deux rampes Tuya, application explicite et bouton Retour au programme.
- Détection de compatibilité firmware ; ancien firmware signalé sans commande d’intensité envoyée. Prise auxiliaire inchangée, programmes conservés.
- Installer le firmware AquaLight 1.0.2 compatible, puis mettre à jour/reconstruire et redémarrer le serveur. Aucune mise à jour matérielle automatique.

# 0.8.35

- Reprise Flowgrow unifiée depuis la fiche et l’éditeur ; références locales utilisées immédiatement sans requête Internet inutile.
- Progression sur le bouton et confirmation/erreur à proximité, y compris absence de sélection et changement de fiche. Enregistrement toujours explicite après vérification.
- Pas de migration des données ; mise à jour/reconstruction et redémarrage habituels.

# 0.8.34

- Bouton de reprise des tolérances Flowgrow directement sur la fiche plante, avec progression/erreur et éditeur prérempli. Enregistrement et validation des conditions restent explicites.
- Import des caractéristiques structurées disponibles et affichage depuis la référence Flowgrow sans remplacer les valeurs personnelles. Champs absents non inventés ; GH absent laissé vide.
- Aucune migration ; récupérer à nouveau la fiche Flowgrow pour compléter les anciennes références. Mise à jour/reconstruction puis redémarrage habituels.

# 0.8.33

- Reconnaissance étendue des variantes d’URL officielles CC BY-SA : versions anciennes, variantes nationales, langues composées, deed/legalcode et HTML, HTTP/HTTPS/www/liens sans protocole, paramètres et ancres.
- Version et juridiction conservées dans l’URL canonique. Domaines trompeurs, versions inconnues et autres licences toujours refusés ; aucun changement des fiches existantes.
- Mise à jour/reconstruction puis redémarrage habituels.

# 0.8.32

- Correction de « Licence Wikipédia non reconnue » : liens officiels CC BY-SA localisés (notamment 4.0/deed.fr) acceptés pour copie et complément Wikipédia.
- Licence, référence de version et lien des auteurs conservés ; autres licences et domaines toujours refusés. Aucune migration des fiches existantes. Mise à jour/reconstruction puis redémarrage habituels.

# 0.8.31

- Résolution des conflits avec main : retrait complet de Telegram du serveur (module, options, démarrage, documentation et tests spécifiques). Telegram relève du firmware LCD, non modifié par cette version.
- Tendances calculées en base et publication de données LCD conservées, ainsi que toutes les améliorations TDS/EC, affichage et Atlas.
- Aucune migration ni suppression des données utilisateur ; anciennes options Telegram inutilisées. Mise à jour/reconstruction habituelle sans désinstallation.

# 0.8.30

- Recherche Wikipédia en cartes lisibles et adaptables aux petites largeurs.
- Copie locale : progression, confirmation et erreur près du bouton, protection contre les doubles clics, réessai après échec et accès à la fiche après succès. Filtres locaux adaptés pour rendre la fiche visible.
- Pas de changement de schéma ou de cible. Mise à jour/reconstruction et redémarrage habituels, sans désinstallation.

# 0.8.29

- Consolidation des nouveautés de main avec TDS/EC, présentation des analyses et résultats de mélange de la PR nº 11. Conflits de version résolus sans retirer de fonctionnalité.

- Tendances en base par régression sur plusieurs valeurs, résultat partagé avec le LCD par le sujet MQTT de données aqua-lcd/trends (option lcd_trends_enabled). Aucun pilotage matériel MQTT.


# 0.8.28

- Résultat de mélange clarifié : volumes en premier, bilan des cibles, avertissement sur hypothèses à zéro et consigne thermique calculée.
- Tableau de prévisions conservé ; hypothèses, légende et détails thermique/pH/CO₂ repliables. Actions de fiche et réalisation espacées.
- Volumes et températures résumés à deux décimales, sans modifier les valeurs enregistrées ni le moteur de calcul. Mise à jour/reconstruction et redémarrage habituels.

# 0.8.27

- Les encadrés des cibles incompatibles ou inatteignables restent affichés pendant les corrections ; une saisie ne les efface plus sur les autres paramètres.
- Effacement au lancement du prochain calcul, puis application de ses nouveaux repères. Mesures, réglages enregistrés et moteur de calcul inchangés. Mise à jour/reconstruction et redémarrage habituels.

# 0.8.26

- Choix des cartes visibles et de leur ordre dans Paramètres → Apparence, aperçu et réinitialisation. Boutons Monter/Descendre utilisables au clavier et sur mobile.
- Préférence mémorisée par navigateur/adresse, partagée entre ses onglets ; aucune mesure ou cible modifiée. Mise à jour/reconstruction et redémarrage habituels, sans migration.

# 0.8.25

- Cartes d’analyses compactes : unité à côté de la valeur, précision EC/TDS (±2 %) près de l’unité, date à la minute.
- États Hors cible/Indéterminé et ancienneté relative retirés du texte visible ; couleurs conservées, détails au survol et états accessibles. Intitulés sans suffixes EC/TDS.
- Aucun changement de mesure, cible, historique ou commande. Mettre à jour/reconstruire puis redémarrer, sans désinstaller.

# 0.8.24

- Correction du journal HTTP 503 « Rappels de changement invalides » après ajout du TDS : anciens réglages à neuf paramètres acceptés, règle TDS absente désactivée en mémoire.
- Aucun rappel existant effacé, aucune réécriture automatique SQLite ; paramètres inconnus et règles historiques manquantes toujours refusés.
- Reconstruire/mettre à jour puis redémarrer l’application, sans désinstaller ni réimporter les données.

# 0.8.23

- Ajout du suivi manuel TDS (ppm) et intitulé EC (µS/cm) pour la conductivité existante : saisie 0–9 990, corrections, historique, graphiques, statistiques et exports.
- Précision annoncée SuperFish Digi Test EC-TDS ±2 % sous les intitulés de saisie et sur le tableau de bord ; aucune conversion automatique EC/TDS.
- Mise à jour normale puis redémarrage de l’application. Aucune migration de schéma ni modification des analyses existantes ; les anciennes conductivités restent lisibles. TDS absent = non mesuré, sans cible ni rappel imposés.

# 0.8.22

- Flèches de tendance calculées sur les dix dernières minutes en base, disponibles dès l’ouverture lorsque l’historique récent est suffisant.
- Lecture partagée en cache ; données périmées ou absentes signalées sans extrapolation. Aucun changement des données ou commandes.

# 0.8.21

- Tendances par flèches uniquement (↗/↘/→) près de la température et du pH, sur les mesures reçues (dix minutes maximum, une minute de recul minimum).
- Écart et durée observée au survol ; états invalides ou périmés exclus, sans extrapolation ni requête supplémentaire.
- Variation du fond jaune des boutons de rampes renforcée selon le pourcentage confirmé. Aucune migration ou commande automatique.

# 0.8.20

- Prévision du mélange : rouge au-dessus et bleu en dessous des cibles actuelles du bac.
- Comparaison indépendante aux cibles du calcul : encadré orange au-dessus, violet en dessous, avec légende et texte explicite.
- Cibles ajustées toujours signalées, sans masquer les écarts de prévision. Bornes inclusives, aucune donnée recalculée ou migrée.

# 0.8.19

- Ligne CO₂/éclairages séparée des mesures de température et pH.
- Jaune des ampoules de rampes proportionnel au pourcentage confirmé ; état inconnu neutre.
- Rappels lisibles en colonne étroite : cartes pleine largeur, dates courtes, texte non découpé et actions à droite ; disposition adaptée aux petites largeurs.
- Aucun changement des données ou des commandes matérielles.

# 0.8.18

- Sous-menus avec accès direct à toutes les vues des parcours regroupés, y compris Eau → Analyses → Corriger. Nom du groupe cliquable pour ouvrir sa page.
- Onglets optionnels dans Apparence, indépendamment du bandeau des rappels ; préférence par navigateur.
- Repérage de la vue active dans les sous-menus, liens Ingress et données conservés. Aucune migration.

# 0.8.17

- Polices du tableau de bord et de la navigation agrandies, détails plus lisibles.
- Barre des onglets distincte du menu, fond propre et onglet actif plein contrasté.
- Cartes d’analyse à hauteur naturelle pour réduire les grands espaces vides. Aucune migration de données.

# 0.8.16

- Bandeau des rappels optionnel dans Apparence, mémorisé par navigateur. Rappels sous la photo conservés.
- Cartes de tâches compactes, texte centré et actions à droite ; bouton Voir le planning retiré.
- Consommation absente : message court à la place des blocs vides. Valeurs à zéro conservées.
- Disposition bureau compactée selon la hauteur disponible, sans masquer globalement le contenu ; mobile avec défilement naturel. Aucune migration.

# 0.8.15

- Onglets principaux toujours en haut dans la barre fixe, directement sous les rappels ; espace résiduel réduit.
- Forme d’onglets avec coins supérieurs arrondis, contours et fond actif contrasté ; défilement horizontal mobile.
- Actions, navigation clavier, état des formulaires, menus et couleurs des mesures conservés ; aucune migration.

# 0.8.14

- Lot consolidé : éclairages en onglets communs, horaires conservés entre onglets, avertissement avant sortie avec modifications.
- Lectures périodiques limitées à l’équipement visible ; pause quand la page est masquée et absence de chevauchement des lectures de prise auxiliaire.
- Vivant : catalogue local prioritaire, import/gestion/propositions repliables ; profil et noms/icônes protégés par avertissement de sortie.
- Historique des changements : sources et comparaison construites à l’ouverture, une seule fois ; actions regroupées.
- Tests de navigation, de lecture différée et de conservation des saisies ajoutés. Aucune migration SQLite, aucune copie ou suppression automatique de données, aucun changement de protocole ESP.

# 0.8.13

- Correction du test des liens de réalisation pour les actions désormais regroupées ; vérification du préfixe Ingress et des identifiants conservée.

- À propos : versions serveur et firmware séparées, informations matérielles repliables et rôle réel des composants.
- Distinction mise à jour Home Assistant / OTA ESP ; aide adaptée au journal SQLite et aux parcours regroupés.
- Rubriques d’aide repliables ; anciennes ancres conservées. Aucun changement des données ou des contrats.

# 0.8.12

- Changements réalisés : historique en premier, contrôle juste à sa suite, saisie manuelle sans calcul préalable repliée.
- Parcours depuis un calcul enregistré explicité pour reprendre ses volumes et analyses.
- Formulaires et données inchangés ; aucune migration ni écriture à l’ouverture.

# 0.8.11

- Calendrier semaine/mois : boutons Ignorer compacts et placés sous le texte avec un espace dédié ; couleur conservée.
- Calculs enregistrés : analyses sources/cibles repliables, actions regroupées, distinction calcul/préparation et changement réalisé.
- Aucune modification des données, du calcul ou des confirmations. Pas de migration.

# 0.8.10

- Planning : vue et date conservées dans l’adresse ; liens directs, rechargement et retour navigateur sous Ingress, sans nouvelle requête pour changer de vue.
- Correction des raccourcis vers les onglets de fréquences et rappels. Dates invalides ignorées, historique sans entrée identique répétée.
- Feuille de route clarifiée. Aucune migration, aucun changement des données ou fréquences enregistrées.

# 0.8.9

- Planning : retrait du bandeau Échéances / Fréquences / Changements d’eau / Entretiens et du message de réussite permanent.
- Onglets des vues, erreurs et avertissements conservés ; aucun changement de données.

# 0.8.8

- Planning : onglets communs Kanban, semaine et mois, sélection au clavier et date conservée. Changer de vue ne relit pas la base.
- Profils de tests et configuration des entretiens repliés pour dégager le planning ; liens vers les parcours regroupés.
- Reports, échéances ignorées et validations conservés. Aucune migration ou modification automatique des données.

# 0.8.7

- Fiche du mélange intégrée dans un quatrième onglet du parcours de changement d’eau : liste, détail, impression et actions existantes sans navigation complète.
- Réalisation avec confirmation du conditionneur et actualisation du suivi sans réinitialiser les formulaires. Suppression et association thermique conservent leurs validations.
- Protection contre les réponses tardives, lectures à l’ouverture et conservation des données figées des rapports. Actions masquées réellement cachées.
- Ancienne page de fiche conservée. Aucun recalcul automatique, aucune migration SQLite.

# 0.8.6

- Retour au menu Paramètres déroulant avec séparateurs et accès directs, sans passage par des cartes de catégories.
- Cibles et seuils : eau, température/marge et limites de détection réunies dans trois onglets cohérents avec le reste de l’application.
- Fréquences et rappels : tests et changements d’eau réunis dans deux onglets, avec formulaires et enregistrements indépendants.
- Anciennes URLs, validations, calendriers et réglages conservés. Aucun enregistrement au changement d’onglet, aucune migration de données.

# 0.8.5

- Statistiques regroupées : synthèse/comparaison, bilans/changements et cyclage dans des onglets avec période commune et lectures à l’ouverture.
- Suspension des lectures périodiques du cyclage lorsqu’il est masqué ; état conservé et actualisation à la réouverture si nécessaire.
- Paramètres regroupés en quatre catégories d’accès, avec retour contextuel ; les formulaires et leurs enregistrements sont conservés.
- Présentation commune de tous les onglets de la refonte, état actif et focus clavier centralisés. Menus et couleurs des mesures préservés.
- Anciennes URLs, modèles, rapports et données SQLite inchangés ; aucune migration.

# 0.8.4

- Espace d’analyses commun : historique, saisie, correction et export dans des onglets sans rechargement, avec conservation des formulaires.
- Filtres de consultation partagés et mémorisés dans la session. L’eau d’une nouvelle saisie reste explicitement choisie ; une correction conserve l’identité/révision de son enregistrement.
- Lecture initiale partagée pour historique/saisie ; correction et export chargés à leur première ouverture, puis invalidés après une écriture confirmée.
- Brouillon explicite pour les nouvelles analyses ; corrections conservées entre onglets et avertissement avant sortie. Anciennes URLs, export global, métadonnées sous détection et données SQLite préservés.

# 0.8.3

- Correction du graphique « Évolution comparée — plusieurs échelles » : une variable de zoom hors portée provoquait une erreur JavaScript et bloquait le tracé.
- Compteurs de séries et courbes utilisent désormais la même plage de zoom. Test du chargement complet des neuf paramètres et des trois eaux, filtres et réinitialisation.
- Aucune modification des analyses ou données SQLite. Recharger l’interface après mise à jour.

# 0.8.2

- Espace commun de changement d’eau : préparation, calculs enregistrés et changements réalisés dans des onglets sans rechargement, avec conservation des formulaires.
- Sources communes initialisées une seule fois, copies indépendantes et actualisation explicite ; historiques hors écran chargés à la demande.
- Brouillons isolés par formulaire : enregistrer une étape conserve les autres saisies non enregistrées. Retour vers l’espace commun après réalisation d’un calcul.
- Anciennes pages et fiches détaillées conservées. Aucune migration SQLite ni modification rétroactive des rapports. Brouillons des anciennes pages disponibles sur leur adresse d’origine.

# 0.8.1

- Préparation : brouillons de session et reprise explicite des saisies, volumes, températures et analyses sources ; avertissement avant de quitter une page modifiée. Aucun enregistrement automatique en base.
- Regroupement des lectures identiques simultanées du journal, sans cache persistant de réponses et avec résultats indépendants.
- Détails des calculs construits à l’ouverture uniquement ; suppression des bandeaux de navigation en double.
- Étapes du parcours de préparation mieux identifiées. Conservation des anciennes routes et des données SQLite ; regroupement complet des formulaires à poursuivre.

# 0.8.0

- Premier lot de simplification : cinq entrées principales et réglages regroupés, sans sous-menus imbriqués.
- Onglets contextuels entre les écrans existants d’analyses, changements d’eau, statistiques, planning, vivant et application. Température et énergie accessibles depuis le tableau de bord.
- Fiches de mélange sélectionnées dans un tableau chronologique avec états et volumes, au lieu d’une succession de boutons.
- Anciennes URLs et moteurs métier conservés ; aucune migration ni suppression SQLite. Regroupement complet des formulaires et optimisation des requêtes prévus dans les lots suivants.

# 0.7.7

- Correction du lien « Enregistrer comme changement réalisé » : conservation du préfixe Ingress Home Assistant au lieu d’ouvrir une page Home Assistant dans Aqua32.
- Test de régression avec résolution des liens comme dans un navigateur ; données et calculs existants conservés.

# 0.7.6

- Enregistrer un calcul de mélange comme changement réalisé depuis les calculs enregistrés ou la fiche récapitulative.
- Date réelle et commentaire avant validation ; reprise des volumes, analyses sources, températures et dose de conditionneur conservés dans le calcul.
- Calcul d’origine préservé et lié au changement. Reprise idempotente et protection contre les doublons ; aucune nouvelle analyse source créée.
- Confirmation de l’ajout du conditionneur après enregistrement. Aucune migration ni suppression des données existantes.

# 0.7.5

- Suppression accessible directement sur la fiche récapitulative : calcul de mélange ou thermique seul.
- Pour un changement réalisé, libellé et confirmation explicites sur la suppression du changement associé.
- Confirmation sans mot de passe, retour à la liste après succès serveur ; analyses séparées conservées.

# 0.7.4

- Rapport thermique à compléter sélectionnable avec date et volumes ; dernier mélange proposé à l’ouverture de la page.
- Fiche thermique seule explicitement identifiée, tableau chimique vide masqué et explication affichée.
- Association explicite des températures à un calcul de mélange compatible, sans remplacement de ses analyses, cibles ou dosage. Aucun rapport ancien modifié automatiquement.

# 0.7.3

- Sauvegarde automatique des températures : suppression de la case optionnelle d’inclusion au rapport.
- Le calcul thermique enregistre son résultat en SQLite et complète le dernier mélange calculé si les volumes correspondent ; sinon aucune association silencieuse. Sans mélange, création d’une fiche thermique seule.
- Lien vers la fiche mise à jour, vérification serveur des volumes et températures. Analyses et dose conservées ; anciens rapports incomplets non modifiés automatiquement.

# 0.7.2

- Suivi théorique après changement transposé : un tableau par changement, paramètres en colonnes, prévisions/contrôles/dates/hypothèses en lignes. Volumes regroupés en tête.

- Tableau Analyses : dispersion et respect des cibles transposé : paramètres en colonnes, indicateurs en lignes.
- Un tableau par eau et origine, en-têtes avec unités, libellés fixes, valeurs compactes et couleurs de conformité.
- Filtres et calculs conservés, aucune modification des données.

# 0.7.1

- Correction du menu bleu sur la fiche du mélange : styles des boutons limités au contenu de la fiche.
- Suppression d’un changement réalisé depuis l’historique, avec confirmation sans mot de passe. Marquage transactionnel en SQLite ; exclusion du suivi actif et des calculs/exports qui lisent les changements.
- Analyses et calculs enregistrés séparément conservés ; trace de suppression gardée. Anciennes pages empêchées de modifier un changement supprimé.

# 0.7.0

- Conditionneur configurable : produit et ratio x mL / y L, calcul sur le volume de robinet uniquement. Aucun dosage inventé.
- Dosage figé avec les nouveaux calculs et changements dans leur transaction SQLite ; anciens rapports et analyses conservés.
- Popup après enregistrement du changement : ajout confirmé / pas encore ajouté ; fermeture sans perte du changement. Confirmation reprenable dans l’historique, aucune popup sans robinet.
- Fiche récapitulative imprimable : volumes, températures disponibles, conditionneur, analyse calculée et informations manquantes. Lien depuis résultats et historique, accès par le menu Eau.
- Activer le module thermique du calcul pour conserver ses températures. Les anciens rapports sans température ou dosage restent inconnus. Aucun déploiement ESP/Node-RED requis.

# 0.6.7

- Correction du message « Introuvable » lors de l’enregistrement de la marge graphique : route POST ajoutée au gestionnaire HTTP.
- Test du trajet complet de requête jusqu’au stockage et à la relecture, avec conservation des protections Ingress/JSON.
- Après mise à jour, enregistrer à nouveau la valeur souhaitée. Aucune perte ou migration de données.

# 0.6.6

- Marge verticale paramétrable dans Configuration → Seuils de température, section Affichage des graphiques.
- Valeur initiale 0,3 °C, plage 0,05–10 °C ; sauvegarde SQLite commune au tableau de bord et à l’historique.
- Réglage indépendant des seuils matériels, sans mise à jour ESP ou Node-RED. Mesures et paramètres existants conservés.

# 0.6.5

- Température : marge verticale réduite à ± 0,3 °C autour des extrema visibles.
- Détail sous la courbe actualisé avec le dernier point visible ; survol explicitement nommé et retour au dernier point à la sortie du pointeur.
- Aucun changement du stockage.

# 0.6.4

- Repères horizontaux : valeurs seules, légende sous les deux graphiques de température.
- Axe vertical : minimum visible − 0,5 °C / maximum visible + 0,5 °C, recalculé selon la période et le zoom.
- Seuils hors de cette fenêtre masqués ; coloration par seuil inchangée. Aucune modification des données.

# 0.6.3

- Température du tableau de bord et de l’historique : min/max pointillés, valeurs et delta sur la période visible.
- Lignes des seuils configurés ; courbe verte, orange ou rouge par portion, découpée au franchissement des seuils.
- Échelle incluant les seuils, étiquettes décalées pour limiter les chevauchements ; interruptions de mesure préservées. Sans seuil reçu : courbe neutre.
- Repères recalculés avec la période et le zoom, sur les moyennes chargées. Aucune migration ni modification des données.

# 0.6.2

- Bouton Personnaliser à côté des raccourcis 1 h, 8 h, 24 h ; dates et zoom masqués par défaut.
- Même ouverture/fermeture sur les autres graphiques temporels.
- Dates alignées, commandes de même taille sur une ligne distincte ; disposition adaptée aux écrans étroits. Retour à une durée rapide : fermeture du panneau et remise à zéro du zoom.
- Aucun changement de stockage ou migration ; données conservées.

# 0.6.1

- Température/chauffage : les dates personnalisées chargent directement la période InfluxDB demandée, sans limitation aux 1/8/24 dernières heures. Retour aux durées rapides et zoom conservés.
- Agrégation adaptée à la durée, cache limité et validation des dates côté serveur.
- Présentation Home Assistant : suppression du titre obsolète 0.3.0. La version installée est celle affichée par Home Assistant et le journal des modifications.

# 0.6.0
- Sélecteurs de date et heure de début/fin en heure de Paris sur les graphiques temporels : tableau de bord, température/puissance, historique des analyses, cyclage, suivi théorique, synthèse comparée, statistiques des eaux et consommation.
- Zoom +/−, réinitialisation, molette avec Ctrl, sélection d’une zone par glissement, déplacement de période et zoom tactile à deux doigts. Activation explicite du glissement pour préserver le défilement mobile.
- Chaque graphique filtre sa fenêtre indépendamment ; les mesures exclues ne sont pas tracées et les infobulles de consommation suivent les barres visibles.
- La sélection est limitée à l’historique déjà chargé : charger une durée plus large avec le sélecteur existant pour accéder à d’autres dates. Avertissement explicite hors plage, aucune récupération implicite ni précision inventée.
- Les statistiques et consommations agrégées par jour restent des journées entières, sans découpe intrajournalière ; cette limite est affichée.
- Aucun changement du stockage, des calculs métier ou du firmware. Version basée sur 0.5.8 ; reconstruire l’application existante sans désinstallation.

# 0.5.8
- Compteur « Dernière mesure il y a X s » sous la température et sous le pH continu du tableau de bord.
- Compteurs actualisés chaque seconde dans le navigateur, à partir de l’âge de mesure connu ; une réponse HTTP ne remet pas artificiellement l’âge à zéro.
- Ancienneté inconnue ou mesure non actuelle explicitement signalée ; le compteur continue lors d’une interruption de liaison si une mesure était connue.
- Aucun changement de fréquence d’acquisition, de stockage ou du firmware. Reconstruire l’application existante sans la désinstaller.

# 0.5.7
- Suppression des confirmations par mot de passe pour les analyses, corrections, calculs, suppressions de calculs, cibles, profils, sauvegardes de configuration, calendriers et rappels.
- Enregistrement direct des seuils de température, limites de détection et horaires d’éclairage depuis l’interface serveur.
- Suppression de la saisie du mot de passe du journal pour le formatage SD ; la confirmation explicite FORMATER reste nécessaire.
- Accès Home Assistant/Ingress, contrôle des requêtes, validations métier et mots de passe techniques serveur→ESP conservés. Mot de passe et protection OTA inchangés.
- Aucune modification des données existantes. Mettre à jour et reconstruire Aqua32 Server ; aucun changement du firmware requis.

# 0.5.6
- Bouton rouge « Supprimer » visible sur chaque ligne des calculs de changement d’eau enregistrés, sans ouvrir le détail.
- Utilisation de l’identifiant de stockage du calcul et de la procédure de suppression existante ; les changements réellement réalisés et analyses restent conservés.
- Commentaires des valeurs sources affichés sur toute leur hauteur avec retour à la ligne, sans ascenseur interne dans les tableaux de calcul et de changement d’eau.

# 0.5.5
- Uniformisation des horodatages affichés : JJ/MM/AA HH:mm:ss, fuseau Europe/Paris, changement été/hiver automatique.
- Tableaux, diagnostics, graphiques, infobulles, historiques, rapports et dates sources affichées avec secondes et année sur deux chiffres.
- Conversion des dates sources françaises sans les interpréter dans le fuseau du navigateur. Les champs de saisie d’analyses et changements utilisent l’heure de Paris.
- Dates de calendrier et sources sans heure conservées comme dates seules ; aucune heure de mesure inventée. Les formats techniques ISO/UTC de stockage et les identifiants d’export sont conservés.
- Aucune migration ni modification des données enregistrées.

# 0.5.4
- Cyclage : les analyses NO₂ des eaux ajoutées âgées de plus de 7 jours ne bloquent plus le calcul de dilution.
- Avertissement explicite indiquant l’eau concernée, la date de l’analyse et son âge au changement ; résultat calculé à partir des valeurs connues.
- Date source manquante ou postérieure signalée sans masquer une valeur connue. Mesure absente ou seulement supposée à zéro : correction impossible avec motif précis.
- Aucun changement des analyses en base ni des règles de confirmation de fin de cyclage ; aucune mise à jour ESP ou Node-RED nécessaire.

# 0.5.3
- Dates intermédiaires et repères verticaux sur l’axe horizontal du graphique de cyclage.
- Nombre de graduations adapté à la largeur disponible, avec dates courtes pour une lecture sur mobile ; année affichée sur les longues périodes.
- Aucun changement des mesures, calculs ou données stockées.

# 0.5.2
- Ajout des NO₃ au graphique de cyclage avec courbe bleue et échelle indépendante à droite en mg/L.
- Conservation de l’échelle NH₄/NO₂ à gauche, des marqueurs de changements d’eau, du scénario NO₂ et des infobulles avec valeurs exactes.
- Résultats NO₃ sous détection affichés à zéro avec un triangle ; absence de mesures signalée sans valeur inventée.
- Le modèle de fin de cyclage reste inchangé : les NO₃ seuls ne constituent pas une preuve de nitrification.
- Mise à jour de l’application Home Assistant uniquement, sans modification des données ni du firmware ESP.

# 0.5.1
- Recherche Wikipédia directement visible en haut de l’atlas, sans ouvrir ni compléter une fiche existante.
- Chaque résultat propose le lien vers Wikipédia et le bouton « Copier dans ma base ».
- Suppression du bouton « Compléter avec Wikipédia » pour éviter la confusion entre recherche et enrichissement.
- Retrait unique de l’ancien catalogue FishBase à la première ouverture de l’atlas : sauvegarde préalable, conservation des fiches personnalisées, favorites, sélectionnées ou enrichies. Les analyses du bac restent inchangées.
- Mettre à jour puis reconstruire l’application existante sans la désinstaller.

# 0.5.0
- Recherche directe sur Wikipédia en français ou anglais, lien vers l’article et copie locale du texte avec révision, licence et attribution.
- Modification locale des fiches et de leur texte, conservée lors des actualisations des sources.
- Suppression des fiches et images associées avec confirmation, contrôle de révision et sauvegarde SQLite préalable.
- Récupération individuelle des conditions Flowgrow pour les plantes, sans application automatique des cibles.
- Galerie de 12 images personnelles par fiche en complément de Commons, avec crédit, contrôle du format et suppression individuelle.
- Retrait du téléchargement FishBase ; nettoyage explicite du catalogue local avec protection des fiches personnalisées, favorites, sélectionnées ou enrichies.
- Mise à jour : reconstruire l’application existante sans la désinstaller. Les analyses, calculs, réglages et personnalisations sont conservés ; aucun catalogue n’est effacé automatiquement.

# 0.4.3
- Références Flowgrow locales pour les six plantes initiales : pH, KH et températures.
- Distinction entre température optimale et tolérance ; GH laissé inconnu lorsqu’il n’est pas publié.
- Reprise explicite des références dans l’éditeur, sans remplacer automatiquement les conditions personnelles ni les cibles.

# 0.4.2
- Liste native compacte des espèces, recherche par nom scientifique ou commun et correspondance partielle ou en début de nom.
- Enrichissement des anciennes fiches FishBase avec les informations disponibles de famille, origine et habitat, sans perte des personnalisations.
- Complément Wikipédia conservé localement avec révision, licence et auteurs.
- Plages de référence affichées séparément des conditions de maintenance validées.

# 0.4.1
- Présentation de l’atlas avec liste à gauche et fiche permanente à droite.
- Éditeur séparé, caractéristiques facultatives et adaptation aux petits écrans.

# 0.4.0
- Atlas local plantes et poissons, favoris, sélection des espèces présentes dans le bac et fiches manuelles.
- Import taxonomique Wikidata, photos Commons avec attribution et catalogue FishBase optionnel (retiré en 0.5.0).
- Proposition de cibles à partir des conditions validées, avec inconnues et incompatibilités explicites ; application séparée après aperçu.
- Stockage additif dans SQLite sans remplacement des analyses existantes.

# 0.3.4
- Noms des équipements du tableau de bord et icône de l’équipement auxiliaire paramétrables.
- Affichage du pH continu près de la température ; indication explicite des mesures anciennes, invalides ou suspendues pour étalonnage.

# 0.3.3
- Correction de la lecture des valeurs numériques issues des archives InfluxDB, rétablissant les données métier importées.
- Conservation des données déjà présentes : aucun nouvel import nécessaire pour ce correctif.

# 0.3.1
- Procédure de récupération complémentaire des données et réglages ESP.
- Aperçu puis confirmation pour copier les seuils de température et limites de détection, avec sauvegarde et protection des réglages locaux.
- Aucune modification des étalonnages, secrets, horaires matériels ou protections OTA de l’ESP.

# 0.3.0
- Reprise des 30 pages Aqua32, menus, thèmes et photo locale de l’aquarium.
- Moteur de calcul, saisies, corrections, planning, profil, entretiens, rapports et exports raccordés à SQLite.
- Récupération complète des collections métier InfluxDB avec sauvegarde, protection des écritures locales et comparaison transactionnelle.
- Séries automatiques et énergie lues directement dans InfluxDB.
- Eau publique récupérée par le serveur avec dates de prélèvement et sans doublons journaliers.
- Liaison HTTPS vérifiée vers l’ESP pour les équipements, la carte SD et l’OTA.

# 0.2.0
- Import manuel des archives d’analyses Aqua32 dans SQLite.
- Vérification des empreintes, dates et répartitions avant écriture.
- Sauvegarde avant ajout, transaction et relecture avant validation ; aucun doublon ni remplacement silencieux.
- Historique paginé avec filtres par eau, paramètre et provenance ; conservation des valeurs et limites sources.
- Support des options Home Assistant via les secrets existants documenté.

# 0.1.0
- Premier tableau de bord Ingress en lecture seule.
- Abonnements MQTT existants ; aucun pilotage ni publication.
- Requêtes InfluxDB directes bornées et mises en cache.
- Initialisation SQLite persistante sans import utilisateur.






