# Le pipeline HubSpot qui vit tout seul

Un CRM de démonstration se fige vite : les mêmes affaires, les mêmes chiffres, mois après mois. Celui-ci bouge chaque jour ouvré comme celui d'un vrai cabinet. Les affaires avancent, se gagnent ou se perdent, les leads chauds sont rappelés, de nouvelles sociétés arrivent, et le tableau de bord HubSpot se met à jour tout seul.

Il fait vivre le HubSpot de Comptoral, un cabinet d'expertise comptable fictif à Lyon, dans un compte bien réel. Le pipeline du jour se lit en direct sur [elie.koudujob.com](https://elie.koudujob.com/a/crm-hubspot.html).

> À brancher uniquement sur un compte de démonstration : il fait avancer et perdre des affaires au hasard.

![Le workflow dans n8n](apercu.png)

## Comment il fonctionne

1. **Déclencher.** Chaque jour ouvré à 8 h.
2. **Lire le CRM.** Les affaires ouvertes, les leads chauds sans affaire, les contacts et les entreprises sans suite depuis un an.
3. **Trouver de nouvelles sociétés.** L'API Recherche d'entreprises propose de vraies sociétés actives du Rhône, de moins de 50 salariés, dans une vingtaine d'activités. Celles déjà suivies sont écartées.
4. **Décider la journée.** Des taux écrits, sans IA : chaque étape a sa chance d'avancer et sa chance de se perdre, pour près de 45 % d'affaires gagnées et six semaines de cycle en moyenne. Le motif de perte dépend de l'étape. Un à trois nouveaux leads arrivent.
5. **Écrire, première passe.** Ce qui ne dépend d'aucun identifiant : étapes, statuts, cycles de vie, nouvelles fiches. La tâche en cours se ferme, la suivante s'ouvre, toujours un jour ouvré à 9 h. Une affaire gagnée ajoute sa mission aux métiers souscrits de la société : c'est la base des ventes croisées.
6. **Écrire, seconde passe.** Les fiches créées ont leur identifiant : le contact rejoint son entreprise, l'affaire ses fiches, puis viennent les tâches et les notes des affaires closes.
7. **Faire le ménage.** Un lead sans suite depuis un an quitte le CRM.
8. **Rendre compte.** Le bilan du jour. Si HubSpot refuse une seule écriture, l'exécution échoue : l'erreur se voit tout de suite dans n8n.

En service chaque jour ouvré depuis le 2 décembre 2026 sur le compte de Comptoral.

## Pour l'installer

1. Préparez HubSpot comme indiqué dans le [lead entrant](../hubspot-lead-entrant/) : identifiant, propriétés et étapes du pipeline. L'application privée doit aussi pouvoir créer des tâches et des notes.
2. Importez `workflow.json` et remplacez `ID_PROPRIETAIRE_HUBSPOT` (l'`id` renvoyé par `GET /crm/v3/owners`) dans « Décider la journée » et « Préparer la première passe ».
3. Dans « Décider la journée », la constante `IMPORT` porte la date de votre import : les affaires plus anciennes peuvent bouger dès le premier passage.
4. Choisissez votre identifiant HubSpot dans les nœuds HTTP et publiez.

Pour une autre région ou d'autres activités, modifiez l'adresse du nœud « Chercher des sociétés du Rhône ».

Aucun appel d'IA ni d'API payante : rien n'est facturé hors de votre n8n.

---

Un souci pour l'installer, ou une question ? Je suis disponible sur [elie.koudujob.com](https://elie.koudujob.com) 😉

**Elie LISSODA**
