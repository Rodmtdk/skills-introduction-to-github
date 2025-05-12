<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Manuel d'Atelier d'Usinage - [Nom de l'entreprise]</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* Styles additionnels si nécessaire */
        body {
            font-family: 'Inter', sans-serif; /* Police Inter par défaut */
        }
        h1, h2, h3 {
            margin-top: 1.5em;
            margin-bottom: 0.5em;
            font-weight: 600;
        }
        h1 { font-size: 1.875rem; /* text-3xl */ }
        h2 { font-size: 1.5rem; /* text-2xl */ }
        h3 { font-size: 1.25rem; /* text-xl */ }
        ul { list-style-type: disc; margin-left: 2em; margin-bottom: 1em; }
        p { margin-bottom: 0.75em; line-height: 1.6; }
        .content-section {
            margin-bottom: 2rem;
            padding: 1.5rem;
            background-color: #f9fafb; /* gray-50 */
            border-radius: 0.5rem; /* rounded-lg */
            box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.1), 0 1px 2px 0 rgba(0, 0, 0, 0.06); /* shadow-md */
        }
        /* Style pour la table des matières (optionnel) */
        #toc ul {
            list-style-type: none;
            padding-left: 0;
        }
        #toc > ul > li > a {
            font-weight: bold;
        }
        #toc ul ul {
            margin-left: 1.5em;
            margin-top: 0.25em;
            margin-bottom: 0.5em;
        }
         #toc a {
            text-decoration: none;
            color: #2563eb; /* blue-600 */
        }
         #toc a:hover {
            text-decoration: underline;
        }
    </style>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600&display=swap" rel="stylesheet">
</head>
<body class="bg-gray-100 p-4 md:p-8">

    <div class="max-w-4xl mx-auto bg-white p-6 md:p-10 rounded-lg shadow-lg">

        <header class="text-center border-b pb-4 mb-6">
            <h1 class="text-3xl font-bold text-gray-800">MANUEL D'ATELIER D'USINAGE</h1>
            <p class="text-xl text-gray-600">[Nom de l'entreprise/Atelier]</p>
            <p class="text-sm text-gray-500 mt-2">Version : [Numéro de version] | Date d'entrée en vigueur : [JJ/MM/AAAA]</p>
        </header>

        <nav id="toc" class="mb-8 p-4 bg-blue-50 rounded-md border border-blue-200">
            <h2 class="text-xl font-semibold mb-3 text-blue-800">Table des Matières</h2>
            <ul>
                <li><a href="#introduction">1. Introduction</a>
                    <ul>
                        <li><a href="#intro-objectif">1.1. Objectif du Manuel</a></li>
                        <li><a href="#intro-champ">1.2. Champ d'Application</a></li>
                        <li><a href="#intro-responsabilites">1.3. Responsabilités</a></li>
                        </ul>
                </li>
                <li><a href="#regles-generales">2. Règles Générales et Organisation</a></li>
                <li><a href="#securite">3. Sécurité et Santé au Travail</a>
                     <ul>
                        <li><a href="#secu-principes">3.1. Principes Fondamentaux</a></li>
                        <li><a href="#secu-epi">3.2. Équipements de Protection Individuelle (EPI)</a></li>
                        <li><a href="#secu-machines">3.3. Sécurité Machines</a></li>
                        </ul>
                </li>
                 <li><a href="#procedures-op">4. Procédures Opérationnelles Standard (POS)</a>
                     <ul>
                        <li><a href="#pos-tours">4.1. Tours</a></li>
                        <li><a href="#pos-fraiseuses">4.2. Fraiseuses</a></li>
                         </ul>
                </li>
                <li><a href="#gestion-outillage">5. Gestion de l'Outillage</a></li>
                <li><a href="#gestion-matieres">6. Gestion des Matières Premières</a></li>
                <li><a href="#qualite-controle">7. Qualité et Contrôle Métrologique</a></li>
                <li><a href="#maintenance">8. Maintenance de Premier Niveau</a></li>
                <li><a href="#urgence">9. Procédures d'Urgence</a></li>
                <li><a href="#annexes">10. Annexes</a></li>
            </ul>
            </nav>

        <section id="introduction" class="content-section">
            <h2 class="border-b pb-2 mb-4">1. Introduction</h2>

            <h3 id="intro-objectif">1.1. Objectif du Manuel</h3>
            <p>[Décrire ici le but principal de ce manuel : sécurité, qualité, standardisation, formation...]</p>

            <h3 id="intro-champ">1.2. Champ d'Application</h3>
            <p>[Préciser à qui s'adresse ce manuel (tous les employés, opérateurs, etc.) et quelles activités/zones il couvre.]</p>

            <h3 id="intro-responsabilites">1.3. Responsabilités</h3>
            <p>[Définir les responsabilités de la direction, des superviseurs, des opérateurs concernant l'application de ce manuel.]</p>

             <p>[...]</p>
        </section>

        <section id="regles-generales" class="content-section">
            <h2 class="border-b pb-2 mb-4">2. Règles Générales et Organisation de l'Atelier</h2>
            <h3>2.1. Horaires de Travail</h3>
            <p>[Indiquer les horaires standards, pauses, etc.]</p>
            <h3>2.2. Plan de l'Atelier et Zones de Travail</h3>
            <p>[Décrire l'organisation spatiale ou insérer un lien/image du plan. Définir les zones spécifiques.]</p>
            <h3>2.3. Ordre et Propreté (Méthode 5S ou similaire)</h3>
            <p>[Expliquer les attentes en matière de rangement, nettoyage des postes de travail et de l'atelier.]</p>
            <p>[...]</p>
        </section>

        <section id="securite" class="content-section">
            <h2 class="border-b pb-2 mb-4 text-red-700">3. Sécurité et Santé au Travail (SECTION CRITIQUE)</h2>

            <h3 id="secu-principes">3.1. Principes Fondamentaux de Sécurité</h3>
            <p>[Énoncer les règles d'or de la sécurité dans l'atelier.]</p>

            <h3 id="secu-epi">3.2. Équipements de Protection Individuelle (EPI)</h3>
            <p>Les EPI suivants sont obligatoires en permanence dans l'atelier :</p>
            <ul>
                <li>Lunettes de sécurité</li>
                <li>Chaussures de sécurité</li>
                <li>Vêtements de travail adaptés (pas amples)</li>
            </ul>
            <p>EPI spécifiques selon les tâches :</p>
            <ul>
                <li>Protections auditives (zones bruyantes, utilisation de certains outils)</li>
                <li>Gants (types spécifiques pour manutention, manipulation produits chimiques - **Attention : Interdiction de porter des gants près des pièces tournantes des machines !**)</li>
                <li>Masques respiratoires (si nécessaire)</li>
                 </ul>
            <p>[Décrire où obtenir les EPI, comment les entretenir, quand les remplacer.]</p>

            <h3 id="secu-machines">3.3. Sécurité Machines</h3>
            <ul>
                <li>Utilisation systématique des protecteurs et carters.</li>
                <li>Localisation et connaissance des arrêts d'urgence.</li>
                <li>Procédure de consignation (LOTO) obligatoire avant toute intervention (maintenance, nettoyage, déblocage). [Détailler la procédure ou faire référence à une procédure séparée].</li>
                <li>Interdiction de laisser une machine sans surveillance en fonctionnement.</li>
                 </ul>
             <p>[Détailler la manutention, produits chimiques, incendie, risques électriques, premiers secours...]</p>
        </section>

        <section id="procedures-op" class="content-section">
            <h2 class="border-b pb-2 mb-4">4. Procédures Opérationnelles Standard (POS) par Type de Machine</h2>

            <h3 id="pos-tours">4.1. Tours (Conventionnels et/ou CNC)</h3>
            <h4>4.1.1. Description et Commandes</h4>
            <p>[Description générale, localisation des commandes principales.]</p>
            <h4>4.1.2. Contrôles avant démarrage</h4>
            <p>[Liste des vérifications à faire avant de mettre la machine sous tension.]</p>
            <h4>4.1.3. Montage Pièce</h4>
            <p>[Instructions pour mandrins, pinces, entre-pointes. Sécurité du montage.]</p>
            <h4>4.1.4. Montage Outils</h4>
            <p>[Instructions pour la tourelle, porte-outils. Réglage de la hauteur.]</p>
            <h4>4.1.5. Paramètres de Coupe</h4>
            <p>[Comment sélectionner Vc, f, ap. Référence aux tableaux/abaques.]</p>
            <p>[Détailler les opérations, arrosage, contrôles, arrêt, spécificités CNC...]</p>

            <h3 id="pos-fraiseuses">4.2. Fraiseuses (Conventionnelles et/ou CNC)</h3>
            <p>[Structure similaire à 4.1, adaptée au fraisage : étaux, bridage, montage outils, types de fraises, opérations spécifiques...]</p>

            <p>[...]</p>
        </section>

        <section id="gestion-outillage" class="content-section">
            <h2 class="border-b pb-2 mb-4">5. Gestion de l'Outillage</h2>
            <p>[Décrire le processus de stockage, demande, retour, sélection, montage, inspection et gestion des outils coupants et porte-outils.]</p>
            <p>[...]</p>
        </section>

        <section id="gestion-matieres" class="content-section">
            <h2 class="border-b pb-2 mb-4">6. Gestion des Matières Premières</h2>
            <p>[Décrire la réception, identification, stockage, traçabilité, débit et gestion des chutes.]</p>
            <p>[...]</p>
        </section>

        <section id="qualite-controle" class="content-section">
            <h2 class="border-b pb-2 mb-4">7. Qualité et Contrôle Métrologique</h2>
            <h3>7.1. Lecture de Plans et Spécifications</h3>
            <p>[Importance de la compréhension des plans, tolérances, états de surface.]</p>
            <h3>7.2. Utilisation des Instruments de Mesure</h3>
            <p>[Instructions pour pied à coulisse, micromètre, comparateur, etc. Précautions d'emploi.]</p>
            <h3>7.3. Calibration et Vérification</h3>
            <p>[Qui est responsable ? Fréquence ?]</p>
            <h3>7.4. Procédures de Contrôle</h3>
            <p>[Autocontrôle, contrôle première pièce, contrôles volants, contrôle final.]</p>
            <h3>7.5. Enregistrement des contrôles</h3>
            <p>[Utilisation des fiches suiveuses, rapports.]</p>
             <h3>7.6. Traitement des Non-Conformités</h3>
            <p>[Procédure à suivre en cas de détection de pièce non conforme.]</p>
            <p>[...]</p>
        </section>

        <section id="maintenance" class="content-section">
            <h2 class="border-b pb-2 mb-4">8. Maintenance de Premier Niveau</h2>
            <p>[Décrire les tâches de maintenance préventive à la charge de l'opérateur : nettoyage, niveaux, graissage de base, inspection visuelle.]</p>
            <p>[Procédure de signalement des pannes.]</p>
            <p>[...]</p>
        </section>

        <section id="urgence" class="content-section">
            <h2 class="border-b pb-2 mb-4 text-red-700">9. Procédures d'Urgence</h2>
            <p>[Détailler la conduite à tenir en cas d'accident, incendie, déversement, panne majeure, coupure de courant.]</p>
            <p>[Inclure les numéros d'urgence et contacts clés.]</p>
            <p>[...]</p>
        </section>

        <section id="annexes" class="content-section">
            <h2 class="border-b pb-2 mb-4">10. Annexes</h2>
            <p>[Lister ici les documents ou informations complémentaires : glossaire, tableaux de coupe, exemples de fiches, plan, liste EPI, FDS... Vous pouvez créer des liens vers d'autres fichiers si nécessaire.]</p>
            <ul>
                <li>10.1. Glossaire</li>
                <li>10.2. Tableaux de coupe (ou lien vers)</li>
                <li>10.3. Exemples de fiches</li>
                <li>10.4. Plan de l'atelier (ou lien vers)</li>
                 </ul>
        </section>

        <footer class="text-center text-sm text-gray-500 mt-10 pt-4 border-t">
            Manuel d'Atelier d'Usinage - [Nom de l'entreprise] | Dernière révision : [Date]
        </footer>

    </div>

</body>
</html>
