# Claudets.fr

L'IA au service des PME françaises.

## Mesure d'audience Umami (4 décembre 2026)

Décision de Pierre le 4 décembre 2026 : mesure d'audience sans bandeau de consentement, base intérêt légitime, avec droit d'opposition sur la page confidentialité.

- Script Umami Cloud (site « Claudets.fr », compte en région EU Francfort, offre Hobby, conservation 6 mois) dans le head des quatre pages : accueil, mentions légales, confidentialité, 404. Une seule occurrence par page.
- Événements par attributs natifs `data-umami-event`, avec une propriété `emplacement` (aucune donnée personnelle) :
  - `clic-calendly` : en-tete, haut-de-page, contact, barre-mobile (les liens `data-rendez-vous` reçoivent l'adresse Calendly par le script de la page).
  - `clic-email` : contact, mentions-legales, confidentialite.
  - `clic-telephone` : contact, mentions-legales.
- Non installés faute d'élément réel sur le site : `formulaire-envoye` (aucun formulaire) et `clic-offre` (les cartes de tarifs n'ont pas de bouton).
- Paramètres UTM : Umami enregistre l'adresse complète de la page, paramètres compris. Les redirections www, http et github.io conservent les paramètres.
- Politique de confidentialité : section « Mesure d'audience » et bouton « Désactiver la mesure sur ce navigateur » (clé localStorage `umami.disabled`, reconnue par Umami).
- Test local Playwright (script construit depuis les sources Umami, envois interceptés) : page vue avec UTM, 8 événements attendus, aucun cookie, aucun envoi après désactivation.

## Ouverture à l'indexation (2 décembre 2026)

Décision de Pierre le 2 décembre 2026 : le site sort du mode test.

- Adresse publique : https://claudets.fr/ (fichier CNAME, https forcé). L'ancienne adresse GitHub Pages redirige vers claudets.fr.
- meta robots passé en « index, follow » sur l'accueil, les mentions légales et la politique de confidentialité. La page 404 reste en noindex.
- robots.txt : Allow: / et lien vers le sitemap.
- sitemap.xml ajouté (accueil, mentions légales, confidentialité).
- URL canonique et og:url pointent vers https://claudets.fr/.
- Site déclaré dans Google Search Console.

## Retouches du 2 décembre 2026 (soir)

Validées par Pierre le 2 décembre 2026.

- Encadré « Mission en cours » retiré (et ses styles) : les références clients suffisent.
- Accroche : « pour un développement durable de votre entreprise » retiré.
- Bouton « Parlons de votre entreprise » et note sur l'échange offert déplacés après les trois questions. En haut de page, le bouton principal devient « Par où commencer », qui descend vers les trois questions.
- Barre « Échange de 30 min offert » sur mobile : n'apparaît qu'une fois les trois questions passées.
- Méthode : titre « Commencer petit. Vérifier. Puis étendre. » remplacé par « Observer. Installer. Mesurer. » ; l'introduction précise que l'on commence par le dirigeant, une équipe ou plusieurs à la fois selon la taille de l'entreprise.

Les sections ci-dessous décrivent l'historique de la phase de test.

## Branche v2 : proposition de refonte (30 novembre 2026)

Publiée sur `main` le 30 novembre 2026 après validation de Pierre.

Ce qui change par rapport à la V1, textes, prix et engagements identiques sauf mention :

- Sur-titre repris des mots de la FEEF : « PME et ETI fournisseurs de la distribution · alimentaire et non alimentaire ».
- Titre d'accueil : « L'IA au service des PME qui fournissent la grande distribution. » Puis : 20 ans d'expérience au service des marques et de la grande distribution.
- Carte « Dossier acheteur » animée sur la photo du haut de page (exemple, sources contrôlées, vous gardez la décision).
- Bandeau de repères sur fond sombre : 20 ans, 2 jours, 30 jours de suivi, prix écrit.
- Bandeau de logos clients en noir : Héritage, SuperGroup, Tempeos, Hudson Development, Tennis Club de Lyon (accords donnés par Pierre). Fichiers dans `assets/logos/`, récupérés sur les sites officiels puis passés en noir.
- Trois questions de dirigeant en cartes avec icônes. Onglets d'usages en pastilles avec icônes. Encadré « Mission en cours » avec les trois indicateurs suivis.
- Méthode en frise 1-2-3 animée au défilement.
- Nouvelle section sombre « Les règles sont posées avant les essais » : quatre cartes reprises de la méthode et de la FAQ, sans nouvel engagement.
- Équipe : trois repères en cartes. Témoignages avec photos de Laurent Lelimouzin et Richard Lerosey (`assets/temoins/`).
- Témoignage de Stéphanie Lachgar (Hudson Development) ajouté : trois témoignages avec photo, sans lien externe.
- Carte « Dossier acheteur » placée sous la photo, sans chevauchement.
- Bloc « Des experts choisis pour votre projet » enrichi : trois profils d'experts indépendants basés à Lyon, sans nom ni photo (ingénieur IA, automatisation n8n, IA commerciale), note 5/5 sur Malt, et quatre garanties : un seul interlocuteur, confidentialité, sécurité vérifiée, hébergement en France (les modèles d'IA restent américains, c'est dit clairement).
- Tarifs en trois cartes côte à côte, l'assistant installé mis en avant.
- FAQ en cartes, appel final sur fond orange, barre « Échange de 30 min offert » sur mobile.
- Animations désactivées si l'utilisateur a choisi de réduire les animations. Aucune bibliothèque externe, toujours une seule page HTML.


## État au 27 novembre 2026

- Dépôt concerné : artru-consulting/IA-PME-ALIMENTAIRE-FRANCE-
- URL de test : https://artru-consulting.github.io/IA-PME-ALIMENTAIRE-FRANCE-/
- GitHub Pages : branche main, dossier racine.
- Site en test : meta robots noindex, nofollow et robots.txt Disallow: / conservés.
- PDF Qualiopi conservé : assets/certificat_qualiopi_25FOR01091.2.pdf.
- Aucun fichier CNAME ajouté.
- La version préparée le 26 novembre a été déposée sur GitHub par Pierre le 27 novembre. La page publiée a été consultée dans le navigateur.
- Les trois ajouts et le témoignage de Laurent Lelimouzin ont été relus. Pierre a validé leur publication le 27 novembre.

## Version publiée

- Négociations annuelles en première question et premier onglet, actif par défaut.
- Photos inversées et chargées depuis assets, avec leurs dimensions réelles.
- Diagnostic par équipe : deux personnes représentatives, plafond de 1 750 € HT par service.
- Encadré Mission en cours, sans nom de client ni résultat annoncé.
- Expertises simplifiées et présentation de l'équipe sans répétition du pilotage.
- FAQ remplacée par les sept questions demandées.
- Rendez-vous de découverte de 30 minutes. L'adresse Calendly est centralisée dans le lien #rendez-vous-decouverte. Les autres boutons la reprennent en JavaScript ; sans JavaScript, ils mènent à la section contact.
- Chiffres sans zéro barré : Aileron est auto-hébergée et limitée aux caractères U+0030-0039. Les lettres restent en Atkinson. Licence et origine dans assets/fonts/LICENSE-Aileron.txt.

## Ajouts du 27 novembre

- Positionnement ouvert aux fabricants et distributeurs de produits alimentaires et non alimentaires. Accroche : « L’IA qui travaille vraiment dans votre PME. » Les questions s'adressent à un dirigeant de PME et les dossiers de négociation sont présentés par client. Les métadonnées de partage reprennent ce positionnement.
- Sous le rendez-vous du haut de page : préciser qu'un réglage ou un logiciel peut suffire, sans recourir à l'IA.
- FAQ : essais à côté du fonctionnement habituel, validation de la mise en service et retour au fonctionnement précédent ; comptes et accès maîtrisés par le client, documentation et éléments remis pour permettre la reprise. Les vérifications sur les données mentionnent aussi l'entraînement des modèles.
- Méthode : date du premier essai et étapes de mise en service fixées après le diagnostic. Aucun délai de démarrage imposé à tous les projets.
- Les deux nouvelles questions complètent les sept existantes. L'accordéon reste natif, sans changement de script ni de style.
- Deux blocs de témoignages, citations en italique et cinq étoiles jaunes chacun. Le texte complet de Laurent Lelimouzin est repris depuis la capture fournie par Pierre, avec son attribution et le lien vers https://artruconsulting.com/. Le témoignage de Richard Lerosey, directeur général d'Héritage, est repris mot pour mot du texte fourni par Pierre. Aucun résultat chiffré ajouté.
- Aucune nouvelle garantie chiffrée. Prix et engagements existants conservés.

## Vérifications avant validation

Contrôles du code et des fichiers passés : liens locaux et ancres, dimensions des images, FAQ, texte, intégrité de robots.txt et du PDF, absence de CNAME. Les tarifs et le script restent identiques à la version précédente. Le script réel avait aussi été exécuté avec une simulation du DOM pour vérifier les onglets, le clavier, le menu et les liens de rendez-vous.

Vérifications dans l'aperçu local le 27 novembre : captures pleine page à 1440 px et 390 px, lisibilité du haut de page, du témoignage et des tarifs, photos chargées, absence de débordement horizontal sur mobile, onglets au clic et au clavier, menu mobile et ouverture des nouvelles questions au clic et au clavier. Les zéros des prix et du téléphone sont normaux. Aucun message d'erreur ou d'avertissement dans la console de l'aperçu du navigateur intégré.

La mise en forme des deux témoignages a aussi été vérifiée à 1440 px et 390 px : deux colonnes sur ordinateur, une colonne sur mobile, citations en italique, cinq étoiles jaunes par bloc et noms lisibles. Aucun débordement horizontal ni erreur de console observés dans l'aperçu.

La nouvelle accroche et le texte destiné aux fabricants et distributeurs ont été vérifiés à 1440 px et 390 px. Aucun débordement horizontal ni erreur de console observés. Le premier onglet reste « Négociations & direction » et le lien de rendez-vous reste celui de 30 minutes.

Le lien Calendly a été ouvert : la page affiche bien « Claudets · Échange découverte IA · 30 min ». Les adresses tel: et mailto: ont été vérifiées sans déclencher d'appel ni de message. Captures, diff et compte rendu sont conservés dans le dossier de revue du 27 novembre, à côté de la copie du dépôt.

La comparaison avec main distant a été faite le 27 novembre : index.html et README.md étaient identiques aux fichiers de base de la revue. Cette retouche modifie uniquement ces deux fichiers.

Message de commit de la version préparée le 26 novembre :

Négociations en premier, photos inversées, diagnostic par équipe, expertises simplifiées, zéros corrigés
