# CivilWire — messages aux réseaux

15 décembre 2026

---

## 1. FIDH — Alexis Deswaef

**Objet : CivilWire**

Cher Alexis,

Contente de t'avoir vu à l'AEP.

Je t'avais écrit en septembre au sujet de CivilWire. C'est une idée que j'ai depuis
longtemps : faire remonter au même endroit tout ce que publie la société civile, et
surtout ce que publient les petites organisations.

Les grandes ONG ont leurs canaux, leurs attachés de presse, leurs listes de
diffusion. Une ligue nationale qui sort un rapport le met sur son site, et il n'en
sort pas. Il n'est pas repris, il n'est pas traduit, et six mois plus tard il est
introuvable. Pendant ce temps la désinformation sur les mêmes sujets circule
partout. L'écart n'est pas un écart d'exactitude, c'est un écart de vitesse et
d'accessibilité.

CivilWire est un fil : ce que publient les organisations, par ordre chronologique,
toutes ensemble, la petite ligue à côté de la grande fédération. Chaque entrée
renvoie au document d'origine sur le site de l'organisation qui l'a produit. Rien
n'est reproduit, rien n'est réécrit.

Six langues, dont l'arabe, le persan et l'ukrainien, donc un rapport publié dans une
langue est atteignable depuis les autres. Chaque dépêche a un identifiant de
citation permanent et une copie déposée à l'Internet Archive, pour qu'un rapport
reste citable même si le site de l'organisation ferme.

Les ligues FIDH y sont parce que la FIDH les a admises. Je n'évalue pas les
organisations une par une, je m'appuie sur votre admission. Est-ce que ça vous va ?
Si non, on retire, tout ou une ligue en particulier, sans justification et sans date
limite.

Et si tu vois des erreurs, ou une ligue qui manque, dis-le moi.

Bien à toi,
Jeanne

---

## 2. OMCT (réseau francophone)

**Objet : CivilWire**

Chère [prénom],

Je vous écris au sujet de CivilWire (civilwire.org), publié par Impact Litigation
Lab. C'est une idée que j'ai depuis longtemps : faire remonter au même endroit tout
ce que publie la société civile, et surtout ce que publient les petites
organisations.

Les grandes ONG ont leurs canaux, leurs attachés de presse, leurs listes de
diffusion. Une organisation nationale qui sort un rapport le met sur son site, et il
n'en sort pas. Il n'est pas repris, il n'est pas traduit, et six mois plus tard il
est introuvable. Pendant ce temps la désinformation sur les mêmes sujets circule
partout.

CivilWire est un fil : ce que publient les organisations, par ordre chronologique,
toutes ensemble, la petite structure à côté de la grande. Chaque entrée renvoie au
document d'origine sur le site de l'organisation qui l'a produit. Rien n'est
reproduit, rien n'est réécrit.

Six langues, dont l'arabe, le persan et l'ukrainien, donc un rapport publié dans une
langue est atteignable depuis les autres. Chaque dépêche a un identifiant de
citation permanent et une copie déposée à l'Internet Archive, pour qu'un rapport
reste citable même si le site de l'organisation ferme.

Des organisations de votre réseau y sont parce que votre réseau les a admises. Je
n'évalue pas les organisations une par une, je m'appuie sur votre admission. Est-ce
que cela vous va ? Si non, on retire, tout ou une organisation en particulier, sans
justification et sans date limite.

Et si vous voyez des erreurs, ou une organisation qui manque, dites-le moi.

Bien à vous,

Jeanne Sulzer
Avocate au barreau de Paris — Impact Litigation
Impact Litigation Lab, qui publie CivilWire
contact@impactlitigationlab.org · civilwire.org

---

## 3. EDRi / IFEX (anglais)

**Subject: CivilWire**

Dear [name],

I am writing about CivilWire (civilwire.org), published by Impact Litigation Lab.
It comes from an idea I have had for a long time: to bring together in one place
everything civil society publishes, and above all what the smaller organisations
publish.

Large NGOs have their own channels, press officers and mailing lists. A national
organisation that puts out a report posts it on its site, and it goes no further. It
is not picked up, it is not translated, and six months later it cannot be found.
Meanwhile disinformation on the same subjects travels everywhere.

CivilWire is a wire: what organisations publish, in chronological order, all
together, the small group next to the large one. Each entry links back to the
original document on the site of the organisation that produced it. Nothing is
reproduced, nothing is rewritten.

Six languages, including Arabic, Persian and Ukrainian, so a report published in one
language can be reached from the others. Each dispatch has a permanent citation
identifier and a copy deposited with the Internet Archive, so a report stays citable
even if the organisation's site closes.

Organisations in your network are there because your network admitted them. I do not
assess organisations one by one, I rely on your admission. Is that all right with
you? If not, we take them out, the whole network or one organisation, with no reason
needed and no deadline.

And if you see anything wrong, or an organisation missing, tell me.

Best,

Jeanne Sulzer
Lawyer, Paris Bar — Impact Litigation
Impact Litigation Lab, which publishes CivilWire
contact@impactlitigationlab.org · civilwire.org

---

## Note : les chiffres

Aucun chiffre dans ces messages, et maintenant je sais pourquoi.

J'ai compté dans la base de production, c'est-à-dire dans ce que le site sert
vraiment. Correction de ce que je t'avais dit ce matin : les 293 organisations dans
126 pays venaient d'un fichier du code (`src/data/fidh-members.ts`), pas de l'index.

| Source | Organisations | Pays | Ligues FIDH |
|---|---|---|---|
| Lettre du 26 septembre | 377 | 125 | 190 dans 117 pays |
| `src/data/fidh-members.ts` | 293 | 126 | — |
| **Base de production, 15 décembre** | **311** | **115** | **151 dans 100 pays** |
| Page d'accueil du site (en dur) | — | 112 | — |

Le 377 de septembre, c'est le nombre de **lignes** dans `wire_sources` (378
aujourd'hui), doublons et organisations inactives compris. Le vrai nombre
d'organisations distinctes est 311 : la table contient **25 doublons exacts** — même
nom, même pays, même flux, presque tous du côté EDRi, visiblement un import passé
deux fois — plus 5 quasi-doublons où le pays ou le réseau diffère (Access Now,
Amnesty, Mnemonic, Open Future, Truth Hounds).

### Le point qui compte pour cette lettre

La lettre de septembre dit à Alexis : « La totalité des organisations membres de la
FIDH y figure désormais : cent quatre-vingt-dix ligues dans cent dix-sept pays. »

La base en contient **151, dans 100 pays**. Ce n'est pas la totalité.

Je ne sais pas si l'écart vient de ligues jamais ajoutées, de ligues retirées depuis,
ou d'un décompte de septembre qui comptait les lignes plutôt que les organisations.
Mais tu ne peux pas écrire de nouveau à la FIDH sans le savoir : la première lettre
lui a annoncé qu'elle y était en entier, et c'est faux aujourd'hui.

Donc, avant d'envoyer : soit on ajoute les ligues manquantes, soit la nouvelle lettre
dit simplement « une partie des ligues » sans chiffre. Dis-moi ce que tu préfères.

Les deux autres choses, séparément : les 25 doublons (une migration courte, ils sont
aussi interrogés deux fois à chaque collecte), et le « 112 COUNTRIES COVERED » écrit
en dur sur la page d'accueil alors que la base en donne 115.
