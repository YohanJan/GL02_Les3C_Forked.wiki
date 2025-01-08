[Home](https://github.com/YohanJan/GL02_Les3C_Forked/wiki)
# Présentation

Bienvenue dans le guide utilisateur de l'application Les3C !! Au sein de ce guide vous allez apprendre comment installer, puis utiliser cette application afin de créer et utiliser vos examens au format GIFT utilisables dans le cadre éducatif.

# Installer l'application
1. Rendez-vous sur la [page d'accueil](https://github.com/YohanJan/GL02_Les3C_Forked) du projet et cliquez sur Code.
1. Copiez l'URL HTTPS fournie.
1. Naviguez vers le dossier où vous souhaitez télécharger l'application.
1. Ouvrez un terminal (Windows : dans la barre de recherche, tapez cmd et appuyez sur Entrée ; Mac/Linux : utilisez le terminal).
1. Tapez la commande suivante :
1. git clone [URL_COPIÉE] (Remplacez [URL_COPIÉE] par l'URL que vous avez copiée précédemment).
1. Le projet sera téléchargé dans un nouveau dossier correspondant au nom du dépôt.

# Lancer l'application
1. Ouvrez Visual Studio Code ou un autre éditeur de code similaire.
1. Sélectionnez le dossier où vous avez téléchargé l'application.
1. Dans le terminal intégré (ou un terminal externe), assurez-vous d'être dans le bon dossier, puis exécutez la commande suivante :
1. node app.js
1. L'application devrait maintenant être lancée. Suivez les instructions affichées pour naviguer dans le programme.

# Menu Principal
## 1. Afficher toutes les questions
### Description : Affiche toutes les questions disponibles dans la banque de questions.
### Étapes :
1. Sélectionnez l'option 1.
1. Une liste de questions est affichée. Chaque question est identifiée par un numéro.
1. Vous pouvez :
1. Entrer le numéro d’une question pour afficher ses détails (texte, réponses, type de question).
1. Ajouter une question au test temporaire en cours.
1. Consulter les questions ajoutées au test ou revenir au menu principal.
## 2. Rechercher des questions par mot-clé
### Description : Trouvez des questions spécifiques en recherchant un mot-clé.
### Étapes :
1. Sélectionnez l'option 2.
1. Entrez un mot-clé (par exemple : "algèbre", "physique").
1. Une liste de questions contenant ce mot-clé est affichée.
1. Reprenez votre navigation dans le menu principal.
## 3. Créer un fichier d’examen
### Description : Assemblez un examen à partir des questions ajoutées au test temporaire.
### Conditions :
Un minimum de 15 questions est requis pour l'examen.
Un maximum de 20 questions est autorisé.
### Étapes :
1. Sélectionnez l'option 3.
1. Si le test temporaire contient un nombre valide de questions, entrez un nom pour l'examen.
1. Le fichier GIFT correspondant sera généré dans le dossier /exams.
## 4. Générer un fichier VCard
### Description : Crée une carte de visite numérique contenant des informations personnelles.
### Étapes :
1. Sélectionnez l'option 4.
1. Fournissez les informations demandées : prénom, nom, email, téléphone.
1. Entrez un nom pour le fichier.
1. Le fichier .vcf est généré dans le dossier /vcard.
## 5. Simuler un examen
### Description : Passez un examen à partir d’un fichier dans le dossier /exams.
### Étapes :
1. Sélectionnez l'option 5.
1. Une liste des fichiers d’examen disponibles est affichée.
1. Choisissez le fichier souhaité en entrant son numéro.
1. L’examen démarre (fonctionnalité en cours d’implémentation).
## 6. Comparer son histogramme à la banque de questions
### Description : Comparez la répartition des types de questions dans un examen avec celle de la banque nationale.
### Étapes :
1. Sélectionnez l'option 6.
1. Une liste des fichiers d’examen disponibles est affichée.
1. Choisissez un fichier d'examen.
1. Un histogramme comparatif est affiché dans la console, montrant la répartition des types de questions.
## 7. Déplacer un fichier GIFT dans /data/
### Description : Importez un fichier GIFT vers la banque nationale de questions.
### Étapes :
1. Sélectionnez l'option 7.
1. Entrez le chemin du fichier GIFT à déplacer.
1. Le fichier est transféré dans le dossier /data.
## 8. Visualiser un histogramme des types de questions
### Description : Visualisez un histogramme de la répartition des types de questions pour un fichier d’examen.
### Étapes :
1. Sélectionnez l'option 8.
1. Une liste des fichiers d’examen disponibles est affichée.
1. Choisissez un fichier d’examen.
1. La répartition des types de questions dans cet examen est affichée sous forme d’histogramme.
## 9. Quitter
### Description : Quittez l’application.
### Étapes :
* Depuis le menu cliquez sur 9
* En ca de bug de l'application cliquez suer Ctrl + C dans le terminal ou sur q pour arrêter le processus en cours.