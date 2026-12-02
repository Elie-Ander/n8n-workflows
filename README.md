# Workflows n8n

Je m'appelle Elie LISSODA et je construis des automatisations marketing, commerciales et internes avec n8n et l'IA. Voici vingt-cinq workflows que j'ai conçus pour de vrais besoins : être cité par les IA, suivre ses chiffres sans y passer la matinée, trouver et relancer des prospects, garder un CRM propre, faire tourner un vrai HubSpot de bout en bout, piloter un recrutement, trier les demandes au Legal, lire des factures, surveiller ses automatisations.

Chacun est prêt à importer. Dans n8n, des notes de couleur expliquent chaque étape. Sur GitHub, le README du dossier dit ce qu'il fait, comment l'installer, et ce qui a été testé.

## Les workflows

### Visibilité SEO et GEO

| Workflow | Ce qu'il fait | Outils |
|---|---|---|
| [Veille GEO](veille-geo/) | Mesure comment ChatGPT, Claude, Perplexity et Gemini citent une marque et ses concurrents, compare chaque passage au précédent et range les réponses dans Notion | ChatGPT, Claude, Perplexity, Gemini, Notion |
| [Audit SEO et GEO d'une page](audit-seo-geo/) | Note une page sur 100 (SEO, lisibilité par les IA, signaux GEO) et fait rédiger les actions prioritaires | Claude |
| [Usine de contenu GEO](usine-contenu-geo/) | Transforme une question en article sourcé, noté, corrigé et vérifié, puis le dépose en brouillon | Perplexity, ChatGPT, Claude, Gemini, WordPress, Notion |

### Marketing et pilotage

| Workflow | Ce qu'il fait | Outils |
|---|---|---|
| [Reporting marketing hebdomadaire](reporting-marketing-hebdo/) | Compare chaque lundi GA4, Search Console et Google Ads à la semaine précédente, fait rédiger la synthèse et l'envoie par e-mail | GA4, Search Console, Google Ads, Claude, Gmail |
| [Assistant marketing](assistant-marketing/) | Un chat où Claude interroge lui-même GA4 et Search Console, puis répond avec la période et la source de chaque chiffre | Agent Claude, GA4, Search Console |
| [Mesure du temps gagné](temps-gagne/) | Chiffre chaque mois les heures et les euros économisés par les automatisations, workflow par workflow | API n8n, Gmail |

### Ventes et CRM

| Workflow | Ce qu'il fait | Outils |
|---|---|---|
| [Qualification de leads](qualification-leads/) | Lit le site du prospect, note chaque demande sur 100, crée la fiche HubSpot et alerte le commercial quand le lead est chaud | Claude, HubSpot, Gmail |
| [Recherche de prospects](recherche-prospects/) | Trouve de vraies entreprises qui correspondent à une cible, vérifie leur site et range chaque prospect dans Notion avec une phrase d'approche | Claude, Notion |
| [Signaux d'achat](signaux-achat/) | Repère chaque semaine les comptes qui lèvent des fonds, recrutent ou changent de dirigeant, les note et crée la tâche dans HubSpot | Perplexity, Claude, HubSpot, Telegram |
| [Relances personnalisées par IA](relances-personnalisees/) | Écrit une séquence de trois messages pour chaque prospect et l'arrête dès qu'il répond | Claude, Gmail, Telegram |
| [Qualité des données CRM](qualite-donnees-crm/) | Remet en forme e-mails et téléphones, regroupe les doublons, note la base sur 100 et corrige HubSpot par lots | HubSpot, Gmail |
| [Migration de contacts](migration-contacts/) | Déplace des contacts d'un outil à l'autre : champs mis en correspondance, données nettoyées, consentements relus, test à blanc et rapport d'écarts | Tables n8n |
| [Agent WhatsApp : conversations et alertes](agent-whatsapp/) | Reçoit les échanges d'un agent WhatsApp, range chacun dans une table et vous alerte sur Telegram quand l'agent passe la main à une personne | Tables n8n, Telegram |

### HubSpot en conditions réelles : le cabinet Comptoral

Comptoral est un cabinet d'expertise comptable fictif à Lyon, mais son HubSpot est bien réel. Ces cinq workflows le font tourner, et vous pouvez le tester en direct sur [elie.koudujob.com](https://elie.koudujob.com/a/crm-hubspot.html).

| Workflow | Ce qu'il fait | Outils |
|---|---|---|
| [Lead entrant dans HubSpot](hubspot-lead-entrant/) | Lit la fiche SIRENE d'une société, écarte ce que le RGPD interdit, note le lead sur 100, le range dans HubSpot sans doublon et, dès 70 points, crée l'affaire, la tâche de rappel, la fiche d'appel et l'alerte au commercial | HubSpot, SIRENE, Notion, Slack |
| [Veille BODACC du lundi](hubspot-veille-bodacc/) | Lit chaque lundi les créations de sociétés du Rhône, garde celles qui valent un appel, les fait entrer dans HubSpot et prépare les dix appels de la semaine | BODACC, SIRENE, HubSpot, Notion, Slack |
| [Le pipeline qui vit tout seul](hubspot-pipeline-vivant/) | Fait avancer, gagner ou perdre les affaires d'un CRM de démonstration chaque jour ouvré, avec des taux écrits et de vraies sociétés | HubSpot, SIRENE |
| [Chiffres du pipeline en direct](hubspot-chiffres-pipeline/) | Sert à une page web le pipeline pondéré, le taux de gain, les sources et une carte des sociétés sans aucun nom, gardés cinq minutes | HubSpot |
| [Purge nocturne des fiches de test](hubspot-purge-tests/) | Archive chaque nuit les fiches nées des tests de la démo, dans HubSpot comme dans Notion, sans jamais toucher celles du cabinet | HubSpot, Notion, Tables n8n |

### People et Legal

| Workflow | Ce qu'il fait | Outils |
|---|---|---|
| [Point recrutement du lundi](point-recrutement-lundi/) | Calcule chaque lundi l'entonnoir, les délais et les candidats bloqués, fait rédiger le point par Claude sans qu'il invente un chiffre, l'envoie par e-mail et dans Slack, et crée les relances dans Notion | Tables n8n, Claude, Gmail, Slack, Notion |
| [Demandes au Legal](demandes-legal/) | Reçoit les demandes par un formulaire web, les fait classer par Claude, fixe l'urgence par des règles écrites, crée la fiche Notion, donne son délai au demandeur, prévient le Legal dans Slack et relance avant l'échéance | Claude, Notion, Slack |

### Documents, IA et fiabilité

| Workflow | Ce qu'il fait | Outils |
|---|---|---|
| [Extraction de factures et de devis](extraction-documents/) | Extrait les données d'un PDF, recontrôle montants, SIRET et IBAN, repère les doublons et n'alerte que si un regard humain est nécessaire | Claude, Telegram |
| [RAG Bastion](rag-bastion/) | Répond à partir des documents de l'entreprise, cite le passage mot pour mot, masque les identifiants, écarte les consignes cachées d'un document et refuse quand la preuve manque | Claude, OpenAI (vecteurs), Tables n8n |
| [Assistant RAG sur documents internes](assistant-rag/) | Répond aux questions des équipes à partir des documents de l'entreprise et cite chaque source | Agent Claude, OpenAI (vecteurs) |
| [Débogueur automatique](debogueur-automatique/) | Vous écrit sur Telegram dès la panne, masque les secrets, relance ce qui est passager, fait expliquer la cause par Claude et propose la correction, validée d'un bouton | API n8n, Claude, Telegram |
| [Surveillance des workflows](surveillance-workflows/) | Classe chaque erreur, relance les pannes passagères, évite les alertes en double et envoie un bilan chaque matin | API n8n, Telegram |

## Importer un workflow

1. Téléchargez le fichier `workflow.json` du dossier qui vous intéresse.
2. Dans n8n, ouvrez un nouveau workflow, puis le menu **Import from File**.
3. Créez vos identifiants et vos tables : aucun n'est inclus. Le README du dossier donne la liste.

Les workflows sont construits sur une version récente de n8n. Si un nœud s'affiche avec un point d'interrogation, mettez votre n8n à jour.

## Sécurité

Aucun fichier de ce dépôt ne contient de clé, de jeton, d'identifiant de connexion ni d'adresse d'instance. Chaque export est nettoyé, puis contrôlé automatiquement avant d'être publié.

---

Un souci pour installer un workflow, ou une idée d'automatisation pour votre équipe ? Je suis disponible sur [elie.koudujob.com](https://elie.koudujob.com) 😉

**Elie LISSODA**  
SEO & GEO et automatisation marketing, Lyon  
Certifications : n8n Foundations Professional Certificate, HubSpot Revenue Operations (2026)
