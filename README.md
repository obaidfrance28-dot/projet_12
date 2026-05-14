\documentclass[12pt, a4paper]{article}
\usepackage[utf8]{inputenc}
\usepackage[french]{babel}
\usepackage[T1]{fontenc}
\usepackage{geometry}
\geometry{left=2.5cm, right=2.5cm, top=2.5cm, bottom=2.5cm}
\usepackage{graphicx}
\usepackage{hyperref}
\usepackage{fancyhdr}
\usepackage{listings}
\usepackage{xcolor}
\usepackage{float}
\usepackage{caption}
\usepackage{setspace}
\usepackage{booktabs}
\usepackage{eso-pic}
\usepackage{array}

\onehalfspacing

% ================= BORDURE HAUT GAUCHE =================
\newcommand\BordureHautGauche{%
   \put(0,\LenToUnit{\paperheight}){%
       \put(-4,-520){
           \includegraphics[wight=1cm]{Bordure.png}
       }
    }
}

% ================= CONFIGURATION DES LISTINGS =================
\definecolor{codegreen}{rgb}{0,0.6,0}
\definecolor{codegray}{rgb}{0.5,0.5,0.5}
\definecolor{codepurple}{rgb}{0.58,0,0.82}
\definecolor{backcolour}{rgb}{0.95,0.95,0.92}
\definecolor{codered}{rgb}{0.75,0.0,0.0}

\lstdefinestyle{mystyle}{
    backgroundcolor=\color{backcolour},
    commentstyle=\color{codegreen}\itshape,
    keywordstyle=\color{codered}\bfseries,
    numberstyle=\tiny\color{codegray},
    stringstyle=\color{codepurple},
    basicstyle=\ttfamily\footnotesize,
    breakatwhitespace=false,
    breaklines=true,
    captionpos=b,
    keepspaces=true,
    numbers=left,
    numbersep=5pt,
    showspaces=false,
    showstringspaces=false,
    showtabs=false,
    tabsize=2,
    frame=single,
    rulecolor=\color{codegray}
}
\lstset{style=mystyle}

% ================= EN-TÊTES ET PIEDS DE PAGE =================
\pagestyle{fancy}
\fancyhf{}
\fancyhead[L]{\textit{Université Paris Nanterre}}
\fancyhead[R]{\textit{BankSim ULTRA}}
\fancyfoot[C]{\thepage}
\renewcommand{\headrulewidth}{0.4pt}
\renewcommand{\footrulewidth}{0.4pt}

% ================= HYPERLIENS =================
\hypersetup{
    colorlinks=true,
    linkcolor=blue!70!black,
    urlcolor=blue!70!black,
    citecolor=blue!70!black
}

\begin{document}

\AddToShipoutPicture*{\BordureHautGauche}

% ================= PAGE DE GARDE =================
\begin{titlepage}
    \centering
    \includegraphics[width=0.45\textwidth]{logoM.png.png}\\[0.5cm]
    {\scshape\Large Université Paris Nanterre\par}
    \vspace{0.2cm}
    {\large L1 MIASHS \par}
    \vspace{0.8cm}
    {\Huge\bfseries Rapport de Projet Informatique\par}
    \vspace{0.3cm}
    {\large Simulateur de Banque Graphique en C \par}
    \begin{flushleft}
    \large
    \textbf{Petite Blague :}\\
    \textit{Pourquoi les développeurs préfèrent-ils le mode sombre ?\\
    Parce que la lumière attire les bugs(Insectes).}\\[1.5cm]

    \textbf{Membres du groupe :}\\[0.3cm]
    \begin{tabular}{ll}
        Yao Thib-Samuel KOUTO  & N° Étudiant : 44012943 \\
        Obaid Dafa Allah       & N° Étudiant : 45014769 \\
    \end{tabular}\\[1.5cm]

    \textbf{Code source du projet :}\\
    \href{https://github.com/obaidfrance28-dot}{\texttt{M.Delbot est le meilleur des prof}}\\[7cm]

    \textbf{Année universitaire :} 2025-2026
    \end{flushleft} 
\end{titlepage}

% ================= TABLE DES MATIÈRES =================
\tableofcontents
\newpage

% ================= INTRODUCTION =================
\section{Introduction}
\label{sec:intro}

Dans le cadre de la validation de l'unité d'enseignement \textit{Informatique S2} de la Licence 1 MIASHS, ce rapport présente le développement de \textbf{BankSim ULTRA}, une application de simulation de gestion bancaire entièrement réalisée en langage C.

Contrairement aux simulateurs traditionnels fonctionnant en ligne de commande, ce projet se distingue par une \textbf{interface graphique 2D temps réel}, des animations dynamiques et une gestion robuste de la persistance des données via un fichier CSV. L'objectif principal était de démontrer que le langage C, couplé à la bibliothèque multimédia SDL2, est capable de produire un logiciel à la fois fonctionnel et esthétiquement abouti.

Le simulateur permet à un utilisateur de créer des comptes bancaires, d'effectuer des transactions (dépôts, retraits, virements) et de visualiser l'évolution de son solde au travers d'une carte bancaire virtuelle interactive et d'un graphique d'historique intégré.

% ================= ENVIRONNEMENT DE TRAVAIL =================
\section{Environnement de travail}
\label{sec:env}

Le projet a été développé et testé dans l'environnement suivant :

\begin{itemize}
    \item \textbf{Éditeur de code :} Geany
    \item \textbf{Langage :} C 
    \item \textbf{Bibliothèques externes :} SDL2, SDL2\_ttf, Math.h
\end{itemize}

% ================= DESCRIPTION ET OBJECTIFS =================
\section{Description du projet et objectifs}
\label{sec:desc}

\subsection{Cahier des charges fonctionnel}
\label{subsec:cahier}

Le projet visait à reproduire le fonctionnement de base d'un Distributeur Automatique de Billets  augmenté d'une interface de gestion complète, avec les spécifications suivantes :

\begin{itemize}
    \item \textbf{Gestion des comptes :} Création avec génération automatique d'un identifiant bancaire simulé sur 12 chiffres et d'un code PIN à 4 chiffres.
    \item \textbf{Authentification :} Sécurisation de l'accès par la combinaison numéro de compte / code secret.
    \item \textbf{Transactions :} Dépôt, retrait et virement entre comptes, avec vérification du solde disponible avant toute opération.
    \item \textbf{Historique :} Sauvegarde et affichage des 20 dernières transactions par compte utilisateur.
    \item \textbf{Persistance des données :} Sauvegarde et chargement automatiques depuis un fichier \texttt{Data.csv} à chaque modification.
    \item \textbf{Tableau de bord :} Visualisation de la masse monétaire globale et liste de tous les comptes enregistrés.
\end{itemize}

\subsection{Objectifs techniques et esthétiques}
\label{subsec:objectifs}

L'ambition de ce projet était de dépasser le cadre purement fonctionnel pour proposer une expérience utilisateur de qualité professionnelle :

\begin{itemize}
    \item \textbf{Interface graphique :} Fenêtre de résolution 1100×740 pixels avec navigation par onglets.
    \item \textbf{Design soigné :} Palette de couleurs cohérente, dégradés, polices vectorielles TrueType et éléments d'interface arrondis.
    \item \textbf{Animations :} Système de particules flottantes en arrière-plan et grille hexagonale procédurale.
    \item \textbf{Carte bancaire virtuelle :} Rendu procédural d'une carte (puce, réseau, hologramme) généré dynamiquement à partir des données du compte.
    \item \textbf{Cache de textures :} Optimisation du rendu textuel par un cache LRU évitant la recréation de textures à chaque image.
    \item \textbf{Fluidité :} Boucle principale cadencée à 60 FPS avec limitation active du CPU.
\end{itemize}

% ================= BIBLIOTHÈQUES ET TECHNOLOGIES =================
\section{Bibliothèques, outils et technologies}
\label{sec:biblio_tech}

Pour atteindre les objectifs graphiques tout en restant dans l'écosystème C, les bibliothèques et outils suivants ont été utilisés :

\begin{table}[H]
\centering
\caption{Récapitulatif des technologies utilisées}
\renewcommand{\arraystretch}{1.4}

\begin{tabular}{|>{\bfseries}p{3.5cm}|p{10cm}|}
  \hline
 Technologie & Rôle dans le projet \\
  \hline
  SDL2          & Gestion de la fenêtre, du contexte de rendu 2D (\textit{renderer}), capture des événements clavier et souris. \\
  \hline
  SDL2\_ttf     & Rendu des polices TrueType (Arial, DejaVu) pour une interface lisible et vectorielle. \\
  \hline
  Math.h        & Calculs trigonométriques pour les animations circulaires, les arcs et les dégradés de couleurs. \\
  \hline
  Standard C    & Manipulation des chaînes de caractères (\texttt{string.h}), gestion des fichiers CSV (\texttt{stdio.h}), génération de nombres aléatoires, horodatage. \\
  \hline
\end{tabular}
\end{table}

% ================= TRAVAIL RÉALISÉ =================
\section{Travail réalisé}
\label{sec:travail}

\subsection{Architecture logicielle et structures de données}
\label{subsec:archi}

Le programme repose sur une \textbf{boucle principale de jeu} (\texttt{while(running)}) qui alterne trois phases : la capture des entrées (\texttt{SDL\_PollEvent}), la mise à jour des animations, et le rendu graphique (\texttt{SDL\_RenderPresent}). Cette architecture garantit une réactivité constante de l'interface.

La donnée centrale est encapsulée dans la structure \texttt{Compte} :

\begin{itemize}
    \item \textbf{Identifiants :} \texttt{char numero[13]}, \texttt{char code\_acces[5]}
    \item \textbf{État civil :} \texttt{nom}, \texttt{prenom}, \texttt{naissance}, \texttt{email}
    \item \textbf{Finances :} \texttt{float solde}
    \item \textbf{Historique :} Tableau circulaire de \texttt{Transaction} limité à \texttt{MAX\_HISTORY} (20 entrées), avec décalage automatique lorsque la limite est atteinte.
\end{itemize}

\textbf{Gestion de la persistance :} Un module CSV assure la sauvegarde automatique après chaque opération modifiant le solde. Le fichier \texttt{Data.csv} est chargé au démarrage pour restaurer l'état de tous les comptes.

\textbf{Cache de textures (optimisation) :} Un cache LRU de 256 entrées (\texttt{TCacheEntry}) évite de recréer une texture SDL à chaque image pour le même texte. Ce mécanisme réduit significativement la charge CPU lors du rendu des listes et tableaux.

\subsection{Moteur de rendu graphique}
\label{subsec:rendu}

Le code implémente un ensemble de fonctions de rendu avancées qui dépassent les primitives de base de SDL2 :

\begin{itemize}
    \item \texttt{draw\_gradient\_rect} : Dégradé vertical par interpolation linéaire de couleurs, utilisé pour les en-têtes et boutons.
    \item \texttt{draw\_rounded\_rect} : Rectangles à coins arrondis via un algorithme de découpe scanline, sans dessin pixel par pixel.
    \item \texttt{draw\_filled\_circle} : Cercles pleins par l'algorithme de Bresenham, utilisés pour les avatars et indicateurs.
    \item \texttt{draw\_bank\_card} : Assemblage procédural d'une carte bancaire complète (dégradé de fond, puce simulée en or, cercles holographiques transparents, informations du titulaire).
    \item \textbf{Système de particules :} Tableau de structures \texttt{Particle} avec position, vélocité et transparence, créant un arrière-plan animé et vivant.
    \item \textbf{Sparkline :} Mini-graphique de l'évolution du solde calculé dynamiquement à partir de l'historique de transactions.
\end{itemize}

\subsubsection*{Exemple de code : Rendu de la Sparkline}

Voici la logique de normalisation des données pour l'affichage du mini-graphique d'évolution du solde :

\begin{lstlisting}[language=C, caption={Normalisation et rendu du graphique d'évolution du solde}, label={lst:spark}]
/* Recherche du minimum et du maximum sur l'historique */
float mn = c->history[0].solde_apres;
float mx = mn;
for (int i = 1; i < c->nb_transactions; i++) {
    if (c->history[i].solde_apres < mn)
        mn = c->history[i].solde_apres;
    if (c->history[i].solde_apres > mx)
        mx = c->history[i].solde_apres;
}
/* Eviter une division par zero si toutes les valeurs sont egales */
if (mx - mn < 1.0f)
    mx = mn + 1.0f;

/* Calcul de la position Y normalisee a l'ecran */
float py = y + h - h * (c->history[i].solde_apres - mn) / (mx - mn);
\end{lstlisting}

\subsection{Fonctionnalités bancaires implémentées}
\label{subsec:fonctions}

\begin{table}[H]
\centering
\caption{État des fonctionnalités réalisées}
\renewcommand{\arraystretch}{1.4}
\begin{tabular}{>{\bfseries}p{3.5cm} c p{7.5cm}}
\toprule
Fonctionnalité & État & Détails techniques \\
\midrule
Création de compte  & \textcolor{codegreen}{\textbf{Fait}} & Validation des champs obligatoires (nom, prénom, email), génération aléatoire de l'IBAN simulé et du code PIN, unicité garantie. \\
Connexion           & \textcolor{codegreen}{\textbf{Fait}} & Vérification du couple Numéro/PIN. Indicateur visuel de session active dans le header. \\
Dépôt / Retrait     & \textcolor{codegreen}{\textbf{Fait}} & Mise à jour immédiate du solde, enregistrement dans l'historique, sauvegarde CSV. \\
Virement            & \textcolor{codegreen}{\textbf{Fait}} & Vérification d'existence du destinataire, contrôle de la provision suffisante, interdiction d'auto-virement. \\
Suppression compte  & \textcolor{codegreen}{\textbf{Fait}} & Double confirmation avant suppression définitive du compte courant. \\
Tableau de bord     & \textcolor{codegreen}{\textbf{Fait}} & Affichage de la masse monétaire totale et liste paginée de tous les comptes. \\
Historique          & \textcolor{codegreen}{\textbf{Fait}} & Tableau circulaire des 20 dernières transactions avec type, date, montant et solde. \\
\bottomrule
\end{tabular}
\end{table}

% ================= DIFFICULTÉS =================
\section{Difficultés rencontrées}
\label{sec:difficultes}

La réalisation de ce projet a présenté plusieurs défis techniques significatifs :

\begin{enumerate}

\item \textbf{Prise en main de SDL2 :}
La bibliothèque SDL2 était entièrement nouvelle pour les deux membres du groupe. La compréhension du modèle de rendu (renderer/texture/surface), de la boucle d'événements et de la gestion du double buffering a nécessité un temps d'apprentissage important avant de pouvoir produire les premières lignes graphiques fonctionnelles.

\item \textbf{Organisation du code en fichier unique :}
L'intention initiale était de structurer le projet en plusieurs fichiers d'en-tête (\texttt{.h}) et de source (\texttt{.c}). Cependant, la complexité de la gestion des dépendances circulaires et la configuration du système de compilation nous ont conduits à regrouper l'intégralité du code dans un seul fichier \texttt{.c}, au détriment de la modularité.

\item \textbf{Implémentation manuelle des champs de saisie :}
Contrairement aux frameworks de haut niveau, SDL2 ne fournit aucun widget de saisie natif. Il a fallu implémenter entièrement la gestion du curseur clignotant, de la sélection de texte et de la suppression de caractères en synchronisant les événements \texttt{SDL\_TEXTINPUT} et \texttt{SDL\_KEYDOWN} avec le calcul de la largeur de texte via \texttt{TTF\_SizeUTF8}.

\item \textbf{Performances et fluidité à 60 FPS :}
Le rendu en temps réel de la grille hexagonale, des particules animées et des multiples dégradés est coûteux en CPU. Des optimisations ont été nécessaires, notamment la mise en place du cache de textures LRU et la limitation du nombre de primitives dessinées par la fonction \texttt{draw\_hex\_grid}, pour maintenir une fluidité constante de 60 images par seconde.

\item \textbf{Persistance de l'historique des transactions :}
Le format CSV ne supporte pas nativement le stockage de tableaux imbriqués. La solution retenue a été de conserver uniquement les données brutes des comptes (solde, identifiants, informations personnelles) dans le CSV, l'historique des transactions étant reconstruit en mémoire à chaque session.

\item \textbf{Portabilité des polices de caractères :}
La police Arial, utilisée initialement, est absente par défaut sur les systèmes Linux. Une détection automatique multi-plateforme a été implémentée pour chercher parmi plusieurs alternatives (DejaVuSans, LiberationSans, Ubuntu) avant de signaler l'erreur à l'utilisateur avec la commande d'installation appropriée.

\end{enumerate}

% ================= BILAN =================
\section{Bilan}
\label{sec:bilan}

\subsection{Conclusion}
\label{subsec:concl}

Ce projet démontre qu'avec une maîtrise des pointeurs, des structures et de la bibliothèque SDL2, le langage C reste un outil puissant pour le développement d'applications de bureau modernes dotées d'une interface graphique riche.

L'ensemble des fonctionnalités bancaires de base est opérationnel, et l'interface possède une identité visuelle cohérente grâce à l'intégration des animations, des dégradés et des composants graphiques personnalisés. Ce projet a permis de consolider des compétences essentielles en \textbf{gestion de projet logiciel}, en \textbf{algorithmique graphique} et en \textbf{débogage bas niveau}, tout en nous confrontant aux contraintes réelles du développement en C sans filet de sécurité.

\subsection{Perspectives d'amélioration}
\label{subsec:persp}

Plusieurs axes d'amélioration sont envisageables pour une version future :

\begin{itemize}
    \item \textbf{Sécurité :} Implémentation d'un chiffrement du fichier \texttt{Data.csv} (XOR ou AES) pour ne plus stocker les codes PIN en clair.
    \item \textbf{Architecture :} Refactorisation du code en plusieurs modules (\texttt{.h} / \texttt{.c}) pour améliorer la lisibilité et la maintenabilité.
    \item \textbf{Audio :} Intégration de la bibliothèque \texttt{SDL2\_mixer} pour des retours sonores lors des interactions.
    \item \textbf{Réseau :} Portage de la logique métier vers un modèle Client/Serveur avec sockets TCP pour une simulation multi-utilisateurs.
    \item \textbf{Authentification simplifiée :} Permettre la connexion avec le seul code PIN, sans saisie du numéro de compte complet.
    \item \textbf{Persistance complète :} Sauvegarde de l'historique des transactions dans un format adapté (JSON ou base de données SQLite).
\end{itemize}

% ================= BIBLIOGRAPHIE =================
\section{Bibliographie et webographie}
\label{sec:references}

\begin{description}
    \item[{[SDL2]}] \textit{SDL2 Official Documentation}. Simple DirectMedia Layer. [En ligne]. Disponible sur : \url{https://wiki.libsdl.org/SDL2/FrontPage}

    \item[{[LAZYFOO]}] Lazy Foo' Productions. \textit{Beginning Game Programming v2.0 — SDL2 Tutorials}. [En ligne]. Disponible sur : \url{https://lazyfoo.net/tutorials/SDL/}

    \item[{[TTF]}] \textit{SDL\_ttf Documentation}. [En ligne]. Disponible sur : \url{https://wiki.libsdl.org/SDL2_ttf/FrontPage}

    \item[{[LAM94]}] L. LAMPORT. \textit{\LaTeX{} : A Document Preparation System}. Addison-Wesley, 1994.
\end{description}

% ================= ANNEXES =================
\appendix

\section{Cahier des charges détaillé}
\label{annexe:cahier}

\textbf{Interface utilisateur :}
\begin{itemize}
    \item Barre de navigation supérieure avec 8 onglets : Accueil, Comptes, Ouvrir, Connexion, Dépôt, Retrait, Virement, Mon Compte.
    \item Messages flash animés (succès en vert, erreur en rouge) avec disparition progressive.
    \item Indicateur de session active dans le header (numéro de compte connecté).
\end{itemize}

\textbf{Règles métier :}
\begin{itemize}
    \item Numéro de compte unique de 12 chiffres, généré aléatoirement avec vérification d'unicité.
    \item Code PIN de 4 chiffres, généré automatiquement et affiché à la création.
    \item Impossibilité de virer de l'argent vers son propre compte.
    \item Absence de découvert autorisé : tout retrait ou virement supérieur au solde est refusé.
    \item Limite de 100 comptes simultanés (\texttt{MAX\_COMPTES = 100}).
\end{itemize}

\section{Exemples d'éxécution}
Voici quelques éxécutions de notre programme :
\begin{figure}[H]
    \centering
    \includegraphics[width=0.9\textwidth]{banksim_ultra.11.png}
    \caption{Écran d'accueil de BankSim ULTRA}
    \label{fig:accueil}
\end{figure}

\begin{figure}[H]
    \centering
    \includegraphics[width=0.9\textwidth]{compte.png}
    \caption{Liste des comptes}
    \label{fig:dashboard}
\end{figure}

\begin{figure}[H]
    \centering
    \includegraphics[width=0.9\textwidth]{banksim_ultra.22.png}
    \caption{Vue du tableau de bord }
    \label{fig:dashboard}
\end{figure}

\begin{figure}[H]
    \centering
    \includegraphics[width=0.9\textwidth]{banksim_ultra.connect1.png}
    \caption{Écran de connexion avec saisie sécurisée}
    \label{fig:connexion}
\end{figure}

\begin{figure}[H]
    \centering
    \includegraphics[width=0.9\textwidth]{banksim_ultra3.png}
    \caption{Vue du compte utilisateur avec carte bancaire virtuelle et historique}
    \label{fig:moncompte}
\end{figure}
\section{Manuel utilisateur}
\label{annexe:manuel}

\begin{enumerate}
    \item \textbf{Premier lancement :} Le fichier \texttt{Data.csv} est créé automatiquement dans le répertoire courant. Aucun compte n'existe initialement.
    \item \textbf{Créer un compte :} Aller dans l'onglet \textbf{Ouvrir}. Remplir les champs obligatoires (Nom, Prénom, Email). Cliquer sur \textit{Créer}. \textbf{Noter précieusement} le numéro de compte et le code PIN affichés : ils ne sont pas récupérables.
    \item \textbf{Se connecter :} Aller dans l'onglet \textbf{Connexion}. Saisir le numéro de compte et le code PIN.
    \item \textbf{Effectuer des opérations :} Une fois connecté, utiliser les onglets \textbf{Dépôt}, \textbf{Retrait} ou \textbf{Virement}. Pour un virement, le numéro du compte destinataire est requis.
    \item \textbf{Consulter son compte :} L'onglet \textbf{Mon Compte} affiche la carte bancaire virtuelle, les informations personnelles et l'historique des 20 dernières opérations.
    \item \textbf{Se déconnecter :} Cliquer sur le bouton de déconnexion dans le header(Quitter).
\end{enumerate}

\end{document}
