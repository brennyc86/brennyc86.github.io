# Startpagina

https://brennyc86.github.io/ — overzicht van mijn AI-gegenereerde apps, games en webtools (gemaakt met Claude naar mijn idee).

Mappen, elk direct te openen:
- https://brennyc86.github.io/apps/
- https://brennyc86.github.io/games/
- https://brennyc86.github.io/webtools/

Nieuwe site toevoegen: een regel in `sites.json` met naam, icoon, url, repo, omschrijving,
`soort` (`app`, `game` of `webtool`) en `status` (`experiment`, `pre-alpha`, `alpha`, `beta`, `stabiel`).
De datum van de laatste aanpassing komt automatisch uit de laatste commit van de repo.
Pages-repo's die er nog niet in staan verschijnen op de hoofdpagina onder "Automatisch gevonden";
zet een repo onder `verborgen` om hem daar weg te houden.

Gedeelde opmaak en script: `stijl.css` en `site.js`; de pagina's zelf zijn `index.html`, `apps/`, `games/` en `webtools/`.

**Bij een wijziging aan site.js of stijl.css:** verhoog `?v=` in de vier index.html-bestanden (root, apps, games, webtools), anders ziet een bezoeker tot 10 minuten de oude versie.
