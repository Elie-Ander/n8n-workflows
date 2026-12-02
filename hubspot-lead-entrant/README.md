# Lead entrant dans HubSpot

Une demande arrive sur le site d'un cabinet : qui est cette société, a-t-on le droit de la démarcher, vaut-elle un appel aujourd'hui ? Ce workflow répond aux trois en quelques secondes. Il lit la fiche officielle de la société, écarte ce que le RGPD interdit, note le lead sur 100 et range tout dans HubSpot. Dès 70 points, le commercial a son affaire, sa tâche de rappel, sa fiche d'appel dans Notion et une alerte sur Slack.

Il fait tourner le HubSpot de Comptoral, un cabinet d'expertise comptable fictif à Lyon. Le compte, lui, est bien réel : vous pouvez tester ce workflow en direct sur [elie.koudujob.com](https://elie.koudujob.com/a/crm-hubspot.html).

![Le workflow dans n8n](apercu.png)

## Comment il fonctionne

1. **Recevoir.** Le formulaire envoie un SIREN choisi dans l'annuaire officiel, un besoin et une échéance pris dans des listes. Aucun texte libre, et un champ piège écarte les robots.
2. **Limiter.** Trois essais par visiteur et par heure, quarante par jour : une table n8n les compte.
3. **Lire la fiche SIRENE.** L'API Recherche d'entreprises de l'État donne l'activité, l'effectif, la date de création et l'adresse.
4. **Appliquer le RGPD.** Rien n'est enregistré pour une société fermée, une entreprise individuelle (ses données sont celles d'une personne) ou une société qui refuse la prospection.
5. **Noter.** Un score sur 100 calculé par des règles écrites, sans IA : le profil sur 60 d'après la fiche SIRENE, l'intention sur 40 d'après le besoin et l'échéance. Le détail des points reste sur la fiche.
6. **Ranger dans HubSpot.** L'entreprise est créée ou mise à jour d'après son SIREN, jamais en double, avec un contact rattaché. Pour la démonstration, ce contact est fictif : la page ne demande ni nom ni adresse.
7. **Passer à l'action dès 70 points.** Une affaire en « Lead qualifié », une tâche de rappel le prochain jour ouvré à 9 h 30, une fiche d'appel dans Notion et une alerte Slack au commercial, avec les liens.
8. **Répondre.** La page reçoit le compte rendu étape par étape, avec la durée de chacune.

Testé en production le 2 décembre 2026 depuis la page : sept étapes au vert, réponse en 3,6 s.

## Pour l'installer

1. Créez une application privée HubSpot avec la lecture et l'écriture des entreprises, des contacts et des transactions, la lecture des propriétaires et les droits sur les schémas (pour créer les propriétés). Dans n8n, ajoutez son jeton comme identifiant « HubSpot App Token ».
2. Importez `preparer-hubspot.workflow.json`, choisissez l'identifiant dans « Écrire dans HubSpot » et lancez-le une fois. Il crée le groupe « Comptoral » et ses 20 propriétés : SIREN, NAF, secteur, effectif, source du lead, score, besoin, échéance, mission, motif de perte… Le bilan indique pour chacune « créé » ou « déjà présent ».
3. Renommez les étapes du pipeline des transactions, dans cet ordre : Lead qualifié (10 %), Rendez-vous fixé (25 %), Proposition envoyée (50 %), Négociation (70 %), Lettre de mission envoyée (90 %), Gagné, Perdu. Les workflows visent les identifiants internes du pipeline par défaut, qui ne changent pas quand on renomme une étape.
4. Créez la table n8n « Comptoral : essais du portfolio » : visiteur, jour, siren et resultat en texte, moment en nombre.
5. Dans Notion, créez la base des fiches d'appel : Société (titre) ; Statut, Besoin, Échéance, Secteur et Source (sélection) ; Score et Honoraires estimés (nombre) ; Rappel (date) ; Contact, Ville et SIREN (texte) ; Fiche HubSpot (URL). Partagez-la avec votre intégration Notion.
6. Pour Slack, créez une app avec le droit `chat:write` et invitez-la dans le canal du commercial.
7. Importez `workflow.json` et remplacez les quatre jetons : `ID_PORTAIL_HUBSPOT` (le numéro dans l'adresse de votre HubSpot), `ID_PROPRIETAIRE_HUBSPOT` (l'`id` renvoyé par `GET /crm/v3/owners`), `ID_BASE_FICHES_APPEL` et `ID_CANAL_SLACK`. Choisissez la table dans ses deux nœuds, vos identifiants, et l'adresse de votre site dans les origines autorisées du premier nœud. Publiez.
8. Votre formulaire envoie en POST : `siren` ; `besoin` (Tenue comptable, Création de société, Paie ou Conseil) ; `echeance` (Ce mois-ci, Ce trimestre ou Je me renseigne) ; `visiteur`, un identifiant anonyme de 16 à 64 caractères hexadécimaux gardé par le navigateur ; `site_web`, le champ piège, toujours vide. Faites passer l'appel par un relais côté serveur : l'adresse du webhook ne doit jamais apparaître dans la page.

Les liens pointent vers `app-eu1.hubspot.com`. Si votre compte HubSpot est hébergé aux États-Unis, remplacez-les par `app.hubspot.com`.

Les fiches nées des tests sont archivées au bout de 24 h par la [purge nocturne](../hubspot-purge-tests/).

Aucun appel d'IA : rien n'est facturé hors de votre n8n. L'API Recherche d'entreprises est publique et gratuite, et le HubSpot gratuit suffit.

---

Un souci pour l'installer, ou une question ? Je suis disponible sur [elie.koudujob.com](https://elie.koudujob.com) 😉

**Elie LISSODA**
