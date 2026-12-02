# Veille BODACC du lundi

Une société qui vient de naître cherche presque toujours un expert-comptable. Le BODACC publie chaque création, mais personne n'a le temps de le lire. Chaque lundi, ce workflow le lit à la place du cabinet : il garde les sociétés du Rhône qui valent un appel, les fait entrer dans HubSpot et prépare les dix appels de la semaine.

Il fait partie des cinq workflows qui font tourner le HubSpot de Comptoral, un cabinet d'expertise comptable fictif à Lyon, dans un compte bien réel. La démonstration est en ligne sur [elie.koudujob.com](https://elie.koudujob.com/a/crm-hubspot.html).

![Le workflow dans n8n](apercu.png)

## Comment il fonctionne

1. **Déclencher.** Chaque lundi à 8 h, ou à la main pour un essai.
2. **Lire le BODACC.** Les créations de sociétés publiées ces sept derniers jours dans le Rhône, sur l'open data de la DILA.
3. **Écarter les personnes.** Les entrepreneurs individuels sortent tout de suite : leurs données sont celles d'une personne.
4. **Lire la fiche SIRENE.** L'API Recherche d'entreprises donne l'activité, l'effectif et la date de création. Une société fermée ou opposée à la prospection est écartée.
5. **Noter le profil.** Une note sur 60, calculée par des règles écrites, sans IA.
6. **Écarter les doublons.** Une société dont le SIREN est déjà dans HubSpot n'est pas recréée.
7. **Créer les leads.** Les nouvelles sociétés entrent dans HubSpot en « Lead », avec la source « Veille BODACC ».
8. **Préparer les appels.** Les dix meilleurs profils reçoivent une tâche d'appel pour le lendemain à 10 h, avec la date de parution, la ville et le code NAF.
9. **Rendre compte.** Le bilan de la semaine s'écrit dans Notion, et le commercial en reçoit l'essentiel sur Slack, avec le lien.

Premier passage réel : 608 annonces lues, 10 sociétés gardées, 4 nouvelles dans HubSpot.

## Pour l'installer

1. Préparez HubSpot comme indiqué dans le [lead entrant](../hubspot-lead-entrant/) : identifiant, propriétés et étapes du pipeline.
2. Dans Notion, créez la base « veille BODACC » : Semaine (titre), Lundi (date), puis Créations publiées, Gardées, Écartées, Déjà au CRM, Ajoutées au CRM et Tâches d'appel (nombre). Partagez-la avec votre intégration Notion.
3. Pour Slack, créez une app avec le droit `chat:write` et invitez-la dans le canal du commercial.
4. Importez `workflow.json` et remplacez les quatre jetons : `ID_PORTAIL_HUBSPOT` (le numéro dans l'adresse de votre HubSpot), `ID_PROPRIETAIRE_HUBSPOT` (l'`id` renvoyé par `GET /crm/v3/owners`), `ID_BASE_VEILLE` et `ID_CANAL_SLACK`. Choisissez vos identifiants et publiez.

Pour un autre département, remplacez `69` dans le nœud « Fixer la semaine ».

Les données BODACC et SIRENE sont publiées sous Licence Ouverte. Aucune personne physique n'est enregistrée.

Aucun appel d'IA ni d'API payante : rien n'est facturé hors de votre n8n.

---

Un souci pour l'installer, ou une question ? Je suis disponible sur [elie.koudujob.com](https://elie.koudujob.com) 😉

**Elie LISSODA**
