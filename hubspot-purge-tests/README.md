# Purge nocturne des fiches de test

Une démonstration ouverte au public remplit vite un CRM de fiches d'essai. Chaque nuit, ce workflow les retrouve et les archive, dans HubSpot comme dans Notion. Les fiches du cabinet ne sont jamais touchées : seule la source « Test du portfolio » est visée.

Il garde propre le HubSpot de Comptoral, un cabinet d'expertise comptable fictif à Lyon, que les visiteurs testent en direct sur [elie.koudujob.com](https://elie.koudujob.com/a/crm-hubspot.html).

![Le workflow dans n8n](apercu.png)

## Comment il fonctionne

1. **Déclencher.** Chaque nuit à 3 h.
2. **Fixer la limite.** Seul ce qui a plus de 24 h part : un test du jour reste visible jusqu'au lendemain.
3. **Vider le compteur.** Les essais de plus de 24 h quittent la table qui limite les tests.
4. **Chercher.** Les affaires, contacts et entreprises dont la source est « Test du portfolio », puis les tâches de rappel de ces contacts.
5. **Archiver dans HubSpot.** Un lot par type de fiche, les tâches avec leurs contacts. Un lot vide n'est pas envoyé.
6. **Archiver dans Notion.** Les fiches d'appel de test de plus de 24 h.

Les fiches archivées restent récupérables 90 jours dans HubSpot et 30 jours dans Notion.

## Pour l'installer

1. Installez d'abord le [lead entrant](../hubspot-lead-entrant/) : même identifiant HubSpot, même table d'essais, même base Notion.
2. Importez `workflow.json`, choisissez la table dans « Vider les essais de plus de 24 h » et vos identifiants HubSpot et Notion.
3. Remplacez `ID_BASE_FICHES_APPEL` par l'identifiant de la base des fiches d'appel. Publiez.

Aucun appel d'IA : rien n'est facturé hors de votre n8n.

---

Un souci pour l'installer, ou une question ? Je suis disponible sur [elie.koudujob.com](https://elie.koudujob.com) 😉

**Elie LISSODA**
