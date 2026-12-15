# URL de don — candidats à vérifier

15 décembre 2026. **Aucune de ces URL ne doit entrer en base avant que vous l'ayez ouverte.**

Les sites des ONG ne sont pas joignables depuis ma session : le proxy les refuse.
Ces URL viennent donc de la recherche, pas de la page elle-même. Je ne les ai pas
ouvertes. C'est exactement la raison pour laquelle la règle posée dans
`SupportLink.tsx` dit « affiché seulement là où c'est vérifié à la main ».

Rappel des contraintes que la base impose (migration `20261214090000`) : l'URL doit
commencer par `https://` et ne contenir ni `utm_`, ni `fbclid`, ni `gclid`, ni
raccourcisseur (bit.ly, tinyurl, t.co, lnkd.in, goo.gl, ow.ly). Tous les candidats
ci-dessous passent.

---

## A. Sur le domaine de l'organisation — les plus solides

| Organisation | Candidat |
|---|---|
| Amnesty International | `https://www.amnesty.org/en/donate/` |
| ARTICLE 19 | `https://www.article19.org/donate` |
| Committee to Protect Journalists | `https://cpj.org/donate` |
| Syrian Network for Human Rights | `https://snhr.org/donate/` |
| European Digital Rights (EDRi) | `https://edri.org/take-action/donate/` |
| ECCHR | `https://www.ecchr.eu/en/donate-online/` |
| La Quadrature du Net | `https://www.laquadrature.net/support` |
| Human Rights Watch | `https://www.hrw.org/donate-now` |
| Electronic Frontier Foundation | `https://www.eff.org/join` |

Deux remarques sur cette liste :

- **HRW** a aussi un portail `donate.hrw.org/page/<numéro>/donate/`. Ces numéros
  sont des identifiants de campagne : ils changent et expirent. `hrw.org/donate-now`
  est sur le domaine principal, donc plus stable.
- **EFF** appelle sa page de don une adhésion. Le formulaire est sur
  `supporters.eff.org/donate`, mais c'est `eff.org/join` que l'organisation
  donne elle-même comme point d'entrée.

## B. Sur un sous-domaine de don — à vous de trancher

| Organisation | Candidat |
|---|---|
| Reporters sans frontières | `https://donate.rsf.org/` |
| Access Now | `https://donate.accessnow.org` |

Techniquement propres, et ce sont bien leurs domaines. Mais c'est une décision :
est-ce qu'un sous-domaine de collecte compte comme « directement sur son site » au
sens de votre règle ? Je dirais oui — ce n'est pas un intermédiaire, c'est eux.

## C. Aucune page de don trouvée — il faut aller voir

| Organisation | État |
|---|---|
| Al-Haq | Rien sur `alhaq.org` dans les résultats |
| B'Tselem | Rien sur `btselem.org`. Un canal américain existe, via une plateforme tierce |
| Mwatana for Human Rights | Rien sur `mwatana.org` |
| TRIAL International | Un bouton « Donate » sur la page d'accueil, mais l'URL n'est pas ressortie |
| Privacy International | La page existe mais les URL ressorties sont des identifiants internes instables |

---

## Deux choses que la recherche a fait apparaître

### 1. Un piège de domaine, et il est sérieux

**`accessnow.com` n'est pas Access Now.** C'est une organisation d'accessibilité
pour les personnes handicapées, sans rapport. Access Now, l'organisation de droits
numériques, c'est `accessnow.org`. Une lettre de différence, et l'argent d'un
lecteur part ailleurs.

C'est précisément le genre d'erreur que la vérification à la main existe pour
attraper, et c'est un argument pour ne jamais remplir `donation_url` depuis une
recherche sans ouvrir la page.

### 2. Publier un lien de don n'est pas le même acte qu'indexer une publication

Indexer ce qu'une ONG publie, c'est de la documentation. Afficher un bouton qui
collecte de l'argent pour elle, c'est autre chose, et ça engage autrement.

Le cas concret, et je vous le signale parce que vous êtes mieux placée que moi
pour le peser : **Al-Haq** est désignée comme entité terroriste par Israël, et la
Commission européenne a suspendu son financement en mai 2021 dans l'attente d'une
enquête de l'OLAF. Je n'ai pas vérifié où en est ce dossier aujourd'hui, ni ce
qu'a conclu l'OLAF, et je ne me prononce pas sur le fond.

Ce que je dis est plus étroit : indexer les rapports d'Al-Haq, CivilWire le fait
déjà et c'est défendable sans réserve. Afficher un lien de don vers elle est une
décision distincte, avec sa propre exposition, et elle vous appartient
entièrement. Il peut y en avoir d'autres dans le répertoire — 293 organisations
dans 126 pays, dont des structures clandestines.

Ça ne plaide pas contre la fonctionnalité. Ça plaide pour que la liste des
`donation_url` soit plus courte que la liste des sources, et choisie, et non
dérivée automatiquement de l'annuaire.

---

## Ce que je fais ensuite

Dites-moi lesquelles vous validez, dans la section A, B, ou après être allée voir
celles de C. J'écris une migration qui ne pose que celles-là, avec
`donation_checked_at` à la date du jour, et le lien n'apparaît que pour elles.

Je peux aussi continuer la recherche sur le reste du répertoire — il y a une
quinzaine d'autres sources prioritaires, notamment Bellingcat, Statewatch,
Panoptykon, Internews, l'ISD, Debunk.org, Detector Media, le DFRLab, Privacy
International, l'ICJ et la Coalition pour la CPI.
