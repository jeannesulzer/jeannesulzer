# Pourquoi le wire ne collecte plus depuis le 23 novembre — et le correctif

Branche : `claude/fix-feed-parser-import` sur `jeannesulzer/civilwire`
Commit : `9c95b26`

## Ce qui se passe

La dernière dépêche entrée dans `news_articles` date du **23 novembre 2026**.
Rien depuis, soit 22 jours. Le cron tourne bien — il a tourné ce matin à 08:15 et
s'est enregistré dans `collection_runs` — mais il ne ramène rien.

Dans `wire_sources`, sur 341 sources actives :

- 157 ont été interrogées aujourd'hui, et **les 157 sont revenues `no_feed`** ;
- parmi elles, 102 ont pourtant une adresse de flux valide déjà stockée dans
  `rss_url` (`https://edri.org/feed`, `https://cpj.org/feed`…) ;
- les 99 sources prioritaires : 97 interrogées, **97 en `no_feed`**, 0 insérée ;
- les 2 restantes n'ont pas de `website`, ce qui explique les 16 « failed »
  du rapport de run.

157 flux valides qui échouent tous le même jour, ce n'est pas 157 sites cassés.

## La cause

Le 6 octobre, le commit `eacc555` a sorti `parseFeed` de
`scrape-ngo-feeds/index.ts` pour le mettre dans `_shared/feed-parser.ts`.
**L'import n'a jamais été ajouté.** Les deux appels sont restés :

```ts
const items = parseFeed(text);   // ligne 121
const items = parseFeed(text);   // ligne 141
```

En Deno, c'est une `ReferenceError` au moment de l'appel. Et les deux appels
sont à l'intérieur de :

```ts
try { ... } catch { /* try next */ }
```

L'erreur est donc avalée. Chaque URL candidate ressemble à un flux sans
articles, `tryRss` finit par `return { items: [] }`, et la source est
enregistrée `no_feed`. Aucune alerte, aucune trace : le wire s'est tu le jour
où ce déploiement est passé en production, et a continué à se déclarer en bon
état.

## Le correctif

Une ligne :

```ts
import { parseFeed } from "../_shared/feed-parser.ts";
```

Plus la suppression d'un commentaire orphelin (`// crude RSS/Atom parser`)
resté là où la fonction se trouvait avant le 6 octobre.

## Le garde-fou

`src/test/edge-function-imports.test.ts` : pour chaque fonction edge, le test
lit le fichier et vérifie que tout nom exporté par `_shared` et utilisé dans le
fichier y est aussi importé. Vérifié dans les deux sens — vert avec l'import,
rouge sans, en nommant `parseFeed`.

Rien ne pouvait attraper ce bug avant : `tsc` ne couvre que `src/`
(`tsconfig.app.json`), les fonctions sont en Deno et le dépôt ne lance aucun
`deno check`.

## Ce qu'il faut faire

1. Merger la branche `claude/fix-feed-parser-import`.
2. **Redéployer `scrape-ngo-feeds`.** C'est le seul point qui compte : le
   correctif ne sert à rien tant que la fonction déployée est l'ancienne.
3. Déclencher une collecte à la main, sans attendre le prochain cron.
4. Vérifier ensuite, et me donner le résultat :

```sql
-- doit renvoyer une date d'aujourd'hui
select max(created_at) from news_articles;

-- doit montrer des 'read', plus seulement des 'no_feed'
select last_outcome, count(*) from wire_sources where active group by 1;

-- la nouvelle ligne de collection_runs doit avoir inserted > 0
select * from collection_runs order by started_at desc limit 1;
```

Ne pas toucher aux 184 sources jamais interrogées pour l'instant : elles sont
hors fenêtre du cron, c'est un autre sujet et il faut d'abord voir ce que donne
une collecte qui marche.

## À noter au passage

Le site affiche « 112 COUNTRIES COVERED » en dur dans la page d'accueil. En
comptant dans les données, j'arrive à 126. À corriger, mais séparément.
