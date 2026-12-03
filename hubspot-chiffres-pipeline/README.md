# Chiffres du pipeline en direct

Un tableau de bord HubSpot ne se partage pas sur un site public. Ce workflow en sort les chiffres utiles et les sert à une page web : pipeline pondéré, taux de gain, affaires par étape, sources des leads, et une carte des sociétés suivies, sans aucun nom. Il garde le résultat cinq minutes, pour ne jamais solliciter HubSpot à chaque visite.

Il alimente la page du HubSpot de Comptoral, un cabinet d'expertise comptable fictif à Lyon : les chiffres sont visibles en direct sur [elie.koudujob.com](https://elie.koudujob.com/a/crm-hubspot.html).

![Le workflow dans n8n](apercu.png)

## Comment il fonctionne

1. **Recevoir.** La page demande les chiffres par un appel GET. Seule l'origine de votre site est acceptée.
2. **Lire le cache.** Si les chiffres ont moins de cinq minutes, ils repartent tout de suite.
3. **Lire HubSpot.** Les étapes du pipeline avec leur probabilité, les affaires, les leads et les sociétés.
4. **Calculer.** Le montant ouvert et le pipeline pondéré, les signatures, le taux de gain, la répartition par étape et par source, les leads chauds à rappeler : score de 70 ou plus, pas encore traités et pas déjà clients, comme dans la vue HubSpot.
5. **Dessiner la carte.** Pour chaque société : son statut, son secteur, sa ville et son code postal, et ce que le workflow du matin vient de lui faire. Jamais son nom.
6. **Répondre.** Un JSON prêt à afficher, gardé cinq minutes dans les données du workflow.

La page de démonstration l'appelle à chaque visite, à travers un relais côté serveur.

## Pour l'installer

1. Créez une application privée HubSpot avec la lecture des entreprises, des contacts et des transactions, et ajoutez son jeton dans n8n comme identifiant « HubSpot App Token ».
2. Importez `workflow.json` et choisissez l'identifiant dans les nœuds HTTP.
3. Dans le premier nœud, remplacez l'origine autorisée par l'adresse de votre site. Publiez.
4. Appelez le webhook depuis un relais côté serveur, et gardez seulement les champs que la page affiche.

Les calculs supposent les étapes et les propriétés du [lead entrant](../hubspot-lead-entrant/) : score du lead, source du lead, secteur d'activité.

Aucun appel d'IA : rien n'est facturé hors de votre n8n.

---

Un souci pour l'installer, ou une question ? Je suis disponible sur [elie.koudujob.com](https://elie.koudujob.com) 😉

**Elie LISSODA**
