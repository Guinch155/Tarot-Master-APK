<div align="center">

<img src="docs/images/banniere.webp" alt="Les trois bouts du tarot : le 21, le Petit et l'Excuse" width="560">

# Petit au Bout

**Joue au tarot, ou compte les points d'une vraie partie.**
À 3, 4 ou 5 joueurs, sur Android.

[![Version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FGuinch155%2FTarot-Master-APK%2Fmain%2Fversion.json&query=%24.nom&label=version&color=c4261d)](CHANGELOG.md)
[![Licence](https://img.shields.io/badge/licence-gratuit%20%C2%B7%20non%20commercial-2ea44f)](LICENSE.md)
![Plateforme](https://img.shields.io/badge/plateforme-Android%207%2B-555)
![Langue](https://img.shields.io/badge/langue-fran%C3%A7ais-555)

### [⬇️ Télécharger l'APK](https://github.com/Guinch155/Tarot-Master-APK/raw/main/Petit-au-Bout.apk)

<img src="docs/images/intro.webp" alt="Vidéo d'ouverture : le joueur abat le Petit sur le dernier pli" width="270">

<sub>La vidéo d'ouverture : le Petit, joué au dernier pli.</sub>

</div>

---

Deux usages, au choix dès l'accueil. **Jouer au tarot** en famille, chacun sur son téléphone, ou contre les robots : la feuille de scores se remplit toute seule. **Compter les points** d'une partie avec de vraies cartes : tu indiques le preneur, le contrat, les bouts et les points, l'appli calcule le reste. Les calculs suivent le **règlement de la Fédération Française de Tarot**. Pas de compte, pas de publicité. Tes parties comptées restent sur ton téléphone ; une table en famille passe par un serveur, qui garde les prénoms, les images de profil, les scores et le chat de la table.

## Sommaire

- [Aperçu](#apercu)
- [Installer](#installer)
- [Ce que fait Petit au Bout](#fonctions)
- [Comment les points sont calculés](#calculs)
- [Limites à connaître](#limites)
- [Confidentialité](#confidentialite)
- [Questions fréquentes](#faq)
- [Licence](#licence)

<a id="apercu"></a>

## 📸 Aperçu

<table>
<tr>
<td width="33%"><img src="docs/images/jeu.webp" alt="La table de jeu"><br><b>Jouer</b> : ta main, le pli et tes adversaires, avec un jeu de 78 cartes dessiné pour l'appli.</td>
<td width="33%"><img src="docs/images/chien.webp" alt="Le chien"><br><b>Le chien</b> : retourné sur le tapis avant l'écart.</td>
<td width="33%"><img src="docs/images/petit-au-bout.webp" alt="Le petit au bout"><br><b>Le petit au bout</b> : gros plan et éclats dorés.</td>
</tr>
<tr>
<td width="33%"><img src="docs/images/scores.webp" alt="Feuille de marque"><br><b>Feuille de marque</b> : le détail de chaque donne, et le total en grand en bas.</td>
<td width="33%"><img src="docs/images/donne.webp" alt="Saisie d'une donne"><br><b>Compter les points</b> : une question par écran, puis un récapitulatif avant d'enregistrer.</td>
<td width="33%"><img src="docs/images/calcul.webp" alt="Détail du calcul"><br><b>Voir le calcul</b> : chaque score expliqué ligne par ligne.</td>
</tr>
</table>

<p align="center"><img src="docs/images/paysage.webp" alt="La table en paysage" width="640"></p>

<sub>Joueurs et scores inventés.</sub>

<a id="installer"></a>

## ⬇️ Installer

1. Télécharge **[Petit-au-Bout.apk](https://github.com/Guinch155/Tarot-Master-APK/raw/main/Petit-au-Bout.apk)** sur ton téléphone (Android 7 ou plus récent).
2. Ouvre le fichier et autorise l'installation (« sources inconnues »). Play Protect peut afficher un avertissement, car l'appli ne vient pas du Play Store.

**Mettre à jour** : l'appli te propose elle-même les nouvelles versions. Touche **Mettre à jour**, puis confirme. Tu peux aussi installer le nouvel APK **par-dessus** l'ancien : tes parties sont conservées. **Ne désinstalle pas** l'appli avant, ça efface tout.

<a id="fonctions"></a>

## ✨ Ce que fait Petit au Bout

| | |
|---|---|
| 🃏 **Jouer** | Contre 2, 3 ou 4 robots : enchères, chien, écart, roi appelé, poignées, chelem |
| 🧮 **Compter** | Contrats, bouts, petit au bout, poignées, chelem, et misères en option |
| 🔎 **Comprendre** | Détail de chaque score, et aide « ? » à chaque étape |
| 📖 **Apprendre** | Règles complètes, adaptées au nombre de joueurs, accessibles pendant le comptage |
| ✏️ **Corriger** | Chaque donne se modifie ou se supprime, et les totaux suivent |
| 📤 **Partager** | Classement envoyé par message |

- **Robots honnêtes** : ils ne voient que leur main et les cartes déjà jouées.
- **Donne interrompue** : tu la reprends là où tu l'avais laissée.
- **Points de l'attaque ou de la défense** : compte le tas le plus petit, l'appli déduit l'autre.
- **Demi-points** acceptés à 3 et 5 joueurs. Ils reviennent au camp gagnant.
- **Donneur** suivi automatiquement, même quand tout le monde passe.
- **Écran allumé** pendant la partie.
- **Plusieurs parties** gardées et reprises quand tu veux. Un appui long sur l'accueil permet d'en supprimer plusieurs.

<p align="center"><img src="docs/images/accueil.webp" alt="Accueil" width="240"> <img src="docs/images/regles.webp" alt="Règles du tarot" width="240"></p>

<a id="calculs"></a>

## 🧮 Comment les points sont calculés

**(25 + écart) × coefficient + primes**

| Bouts de l'attaque | Points à faire | | Contrat | Coefficient |
|---|---|---|---|---|
| Aucun | 56 | | Petite | × 1 |
| 1 | 51 | | Garde | × 2 |
| 2 | 41 | | Garde sans | × 4 |
| 3 | 36 | | Garde contre | × 6 |

- **Petit au bout** : 10 points × le coefficient, pour le camp qui gagne le dernier pli.
- **Poignées** : 20, 30 ou 40 points, pour le camp qui gagne la donne.
- **Chelem** : +400 annoncé et réussi, +200 réussi sans l'annoncer, −200 annoncé et raté.

Les calculs sont vérifiés avec les exemples chiffrés du règlement et sur plus de 500 000 combinaisons : la somme des scores est toujours nulle.

<a id="limites"></a>

## ⚠️ Limites à connaître

- Pas encore de partie en ligne à plusieurs téléphones.
- Pas de version iPhone ni ordinateur.
- Pas de jeu à 6 joueurs ou plus, ni de joueur « mort ».
- Les parties ne passent pas d'un téléphone à l'autre dans l'appli.

<a id="confidentialite"></a>

## 🔒 Confidentialité

- Tes parties sont enregistrées **sur ton téléphone**. Selon tes réglages, la sauvegarde d'Android peut en garder une copie dans ton compte Google.
- Aucun compte, aucune publicité, aucune mesure d'audience.
- **Internet** sert aux mises à jour sur GitHub et aux tables en famille. Sans connexion, le comptage et les parties contre les robots marchent normalement.
- L'appli refuse une mise à jour abîmée, et Android refuse celle qui n'a pas la même signature.

<a id="faq"></a>

## ❓ Questions fréquentes

**Pourquoi « Petit au Bout » ?** C'est la prime la plus savoureuse du tarot : gagner le dernier pli où tombe le Petit, le 1 d'atout.

**Je me suis trompé dans une donne.** Touche-la sur la feuille de marque, puis **Modifier**.

**On compte les misères chez nous.** Active l'option en créant la partie : 10 points reçus de chaque adversaire.

**Je ne veux pas voir la vidéo.** Touche l'écran, elle s'arrête.

<a id="licence"></a>

## 📄 Licence

**[Licence de Petit au Bout 1.0](LICENSE.md)** : PolyForm Noncommercial 1.0.0, avec des conditions supplémentaires.

- ✅ **Gratuit pour un usage non commercial** : utiliser et partager l'appli avec ta famille, tes amis ou ton club.
- ❌ **Usage commercial uniquement avec accord**. Contact : Telegram **@Guinch_Roze**.
- ❌ **Pas de copie débloquée** si une fonction devient payante un jour. Aujourd'hui, il n'y en a aucune.

Nouveautés version par version : [CHANGELOG.md](CHANGELOG.md).

<div align="center"><sub>Conçu et développé par Guinch · © 2026</sub></div>
