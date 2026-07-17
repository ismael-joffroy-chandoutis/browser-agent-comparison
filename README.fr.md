[English](README.md) · **Français**

# Piloter un navigateur avec un agent IA : quatre approches comparées (2026)

Quand un agent IA doit agir sur le web, il existe quatre façons de lui donner la main sur un navigateur ou un poste. Elles n'ont ni la même vitesse, ni le même rapport à vos sessions connectées, ni le même coût. Choisir la mauvaise, c'est payer des tokens pour rien ou se battre contre un mur d'authentification. Voici comment elles se départagent, et laquelle prendre selon le cas.

## Tableau comparatif

| Outil | Vitesse | Session / cookies connectés | Déterminisme | Coût en tokens | Cas idéal | Limite principale |
|---|---|---|---|---|---|---|
| **Extension navigateur (type Claude for Chrome)** | Lente (raisonnement LLM + rendu en direct) | Excellent : hérite de l'instance déjà connectée | Faible à moyen (agent non déterministe) | Élevé (analyse DOM + captures) | Tâches sur des comptes déjà ouverts | Liée à un navigateur, déclenchement manuel, pas d'autonomie en arrière-plan |
| **Playwright** | Ultra-rapide (code direct, pas de latence LLM) | Moyen : profil persistant ou import de session à gérer soi-même | 100 % déterministe (tant que le site ne bouge pas) | Nul pour l'interaction de base | Scraping et tests sur sites stables | Fragile aux changements d'interface, aucun raisonnement |
| **Browser Use V3** | Moyenne (optimisé DOM, ralenti par la boucle LLM) | Bon : profils locaux ou sessions cloud persistantes | Moyen à élevé (le nouveau *Browser Harness* s'auto-corrige en Python) | Élevé (consommation DOM importante) | Agents web autonomes, multi-pages, sites dynamiques | Coût LLM récurrent, intégration SDK plus lourde |
| **Computer use (pixels)** | Très lente (capture → analyse visuelle → clic aux coordonnées) | Parfait : tout le bureau et toutes les fenêtres ouvertes | Faible (erreurs de coordonnées, OCR) | Extrême (chaque capture = milliers de tokens visuels) | Applications natives, sites blindés anti-bot | Coût et lenteur, environnement isolé requis |

## Quel outil pour quel cas

**Site derrière authentification (dashboards, SaaS, comptes MFA).**
Une extension navigateur est la plus simple : elle hérite directement de la session déjà ouverte, sans manipuler ni exporter de cookies. Si vous voulez lancer une tâche autonome sans bloquer votre écran, Browser Use V3 avec un profil local est l'alternative.

**Page publique à scripter (scraping, veille, tests).**
Playwright, sans hésiter. Déterministe et gratuit en tokens : inutile de faire raisonner un LLM sur des actions répétitives et prévisibles. Sa faiblesse, la fragilité aux changements d'interface, se gère avec des sélecteurs robustes.

**Application native de bureau.**
Computer use est le seul à sortir du navigateur (Finder, client lourd, app de bureau). À réserver aux tâches courtes et ciblées : c'est lent et cher.

## La nouveauté 2026 : le Browser Harness de Browser Use V3

L'évolution notable de l'année est le passage de Browser Use à une V3 dotée d'un *Browser Harness* capable de s'auto-corriger en écrivant du Python à la volée. C'est ce qui la rapproche d'un véritable agent web autonome, là où Playwright reste un exécuteur aveugle et où une extension dépend d'un déclenchement humain. En contrepartie, la facture en tokens grimpe.

## En une phrase

Session connectée → extension navigateur · page publique à scripter → Playwright · agent web autonome en fond → Browser Use V3 · application native → computer use.

---

Comparaison établie en juillet 2026. Les versions et capacités des outils évoluent vite : vérifiez l'état courant avant de vous engager sur un choix d'architecture.

## Licence

Ce texte est publié sous licence [CC BY-SA 4.0](LICENSE). Voir le fichier `LICENSE` pour le résumé et le lien vers le texte légal complet.

Copyright (c) 2026 Ismaël Joffroy Chandoutis.
