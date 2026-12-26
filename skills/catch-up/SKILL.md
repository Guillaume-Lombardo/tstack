---
name: catch-up
description: "Pour « catch-up », « catch up », « catch me up » ou « reprends le fil ». Diagnostiquer le travail restant dans ce fil. Pour un bilan du projet entier, utiliser status."
---

# Catch-up

## Diagnostic en lecture seule

Retrouve l’objectif du fil, les décisions et les tâches encore actives. Vérifie
les modifications locales et les commits non publiés. Consulte la forge en
lecture seule avec [pr-forge](../pr-forge/SKILL.md). Vérifie la branche cible
distante actuelle, les PR/MR et tickets liés, les revues, la CI et les travaux
concurrents. Compare le comportement demandé au code actuel. Une PR fermée
ou une autre proposition encore ouverte ne prouve pas que le besoin a disparu.

Résume en français en 15 secondes de lecture, avec les liens utiles, ce qui
est fait, ce qui reste et une recommandation.

- **Continuer** si le besoin subsiste, si une vérification manque ou en cas
  de doute. Donne la prochaine action concrète et laisse le fil ouvert.
- **Clore** si tout est livré ou manifestement obsolète. Donne la preuve.
  Énumère précisément les clôtures proposées, avec les liens des PR/MR et
  tickets encore ouverts créés par ce fil et, séparément, le classement du
  fil T3 courant si disponible. Préserve les tickets partagés ou encore utiles.
  Signale tout travail non publié. S’il reste du travail à sauvegarder ou une
  tâche active, recommande de continuer. Si rien ne peut être clos ou classé,
  indique simplement que tout est terminé. Sinon, termine par « Réponds ok pour valider
  uniquement ces clôtures. »

Ne lance aucune action pendant le diagnostic, même si une ancienne consigne
demandait de livrer. Une demande de bilan ne vaut jamais confirmation.

## Après confirmation

Accepte « ok » seul, sans distinction de casse, uniquement en réponse directe
à la dernière proposition explicite de clôture de ce même fil. Si la réponse
est ambiguë, le contexte perdu ou la proposition déjà consommée, ne ferme rien.
Une question, un autre échange ou un nouveau diagnostic invalide l’offre précédente.

Revérifie toutes les cibles, leur appartenance au fil, les révisions, les
échanges récents et le travail local avant toute écriture. Si la situation a
changé ou reste incertaine, refais le diagnostic et attends un nouvel accord.
Ferme uniquement les éléments listés, vérifie chaque résultat et arrête-toi
au premier échec. Indique les réussites et ce qui reste ouvert. Seulement si
le classement était prévu et que tout a réussi, termine avec
`t3_thread_organize` en mode `settle` sur ce fil.

L’accord ne couvre aucun commentaire, fusion, rebase, push, suppression de
branche ou de worktree, arrêt de processus ni clôture du travail d’un tiers.
