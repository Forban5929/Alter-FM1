# Essais ALTER v1.2 sur la FM-1 (version v1.2.27)

Source : onglet « Tests v1.2 » du [tableau](https://claude.ai/artifact/FhZkHbyXGPKKUxAC4wwPVi), lu le 22/12, mis à jour ici pour la v1.2.27.
Les numéros sont les mêmes que dans le tableau. **Aucun essai ci-dessous n'est vérifié sur la machine** : c'est le but.

## Comment renvoyer les résultats

Au choix :

1. **Dans le tableau** (le mieux) : onglet « Tests v1.2 », colonne **Résultat** (OK / Problème / Pas fait) et **Ton commentaire**.
   Pour les essais à refaire (2, 7, 8, 10, 11), remplace l'ancien résultat et mets « v1.2.27 » au début du commentaire.
2. **Par message** : `12 OK`, `13 problème : …`, `14 pas fait`. Les essais 31 à 34 (nouveaux) peuvent venir de la même façon.

Pour un problème, dis : ce que tu as fait (les touches, dans l'ordre), ce que tu attendais, ce qui s'est passé.
Une photo de l'écran ou une courte vidéo aide. Pas besoin de tout faire d'un coup.

## ⚠ Avant d'installer S4-Circles (l'autre firmware) : faire un Backup

S4-Circles écrit dans des zones mémoire qu'ALTER utilise aussi (lu dans le code, **pas testé** sur la machine). Peuvent être perdus :

- tes **réglages ALTER** (MIDI LEARN, SYSTEM, calibration des knobs…) ;
- tes **scènes USER C13 à C16**.

Avant de changer de firmware : page compagnon › **Backup…**. Il contient les scènes A B C, les sons USER, SONG, MIDI LEARN
et SYSTEM. Il ne contient **pas** : les banques EDIT / LFO / GLO de PERFORM, les cibles MACRO changées à la main, la calibration
des knobs, les autres réglages du menu. Au retour sur ALTER : **Restore…**.

## Avant de commencer

- Installer la BETA : https://forban5929.github.io/Alter-FM1/beta/install/
- Au démarrage, l'écran doit dire **v1.2.27**.
- Page compagnon BETA : https://forban5929.github.io/Alter-FM1/beta/editor/ (Chrome). Faire un **Backup…** avant.
- Déjà OK, inutile de refaire : 1, 3, 4, 5, 6, 9. En passant, regarde les lumières A B C (mi-allumées, la lettre qui joue
  clignote plein) et qu'une scène avec chaîne se charge chaîne **ON** (corrigés depuis tes commentaires 5 et 9).

## A. À refaire (corrigés en v1.2.27)

| # | Essai | Comment faire | Ce qui doit arriver |
|---|---|---|---|
| 2 | Niveaux du MASTER | Scène TECHNO, PLAY, puis 3 cercles forts. Monter le MASTER. | 3 dB plus fort qu'avant. Pas de saturation numérique. |
| 7 | SONG : écrire la chaîne | Remplir A, B, C. PLAY. ARP tenu + REC. Jouer A, B, C. Pendant qu'une lettre joue, changer HITS / ROT / LEN. Taper ARP. | La chaîne boucle. Tes changements sont gardés dans la lettre qui jouait. |
| 8 | SONG : la page | ARP tenu 0,5 s. SELECT = un bloc. KNOB 1 = lettre, 2 = mesures, 3 = cercles, 4 = transposition. Taper B (ajoute un bloc). OCT− tenu + ARP. ARP seul. | KNOB 3 coupe des cercles (bloc en 3 bandes, sombre = muet). KNOB 4 : −12 à +12. OCT− + ARP enlève le bloc. ARP seul = chaîne ON / OFF. |
| 10 | USB : 8 canaux | Brancher. Windows › Son › Enregistrement › FM-1 › propriétés. Ableton : entrées 1/2, 3/4, 5/6, 7/8, enregistrer. | Windows dit **8 canaux**. 1-2 = mix, 3-4 = cercle I, 5-6 = II, 7-8 = III (les effets sont dans le mix). |
| 11 | Son USB habituel | Page compagnon : Listen, puis Rec WAV. OBS si tu t'en sers. | Le mix, propre : pas de craquement ni de saturation. |

## B. Essais 12 à 30

| # | Essai | Comment faire | Ce qui doit arriver |
|---|---|---|---|
| 12 | Backup / Restore | Page : Backup… Changer une scène. Restore… en cochant seulement sa banque. | La scène revient ; le reste ne bouge pas. La FM-1 se tait ~20 s. |
| 13 | Sons USER | SAVE, onglet SOUNDS : tenir SAVE sur U01, nommer, SAVE. Changer de son, retaper U01. | Le son revient en entier. |
| 14 | MIDI OUT | SYSTEM › SETUP › MIDI OUT = CLOCK (CLOCK = INT). Ableton en Sync. Puis NOTES. | Ableton suit tempo et START / STOP. NOTES : cercles 1 2 3 sur canaux 1 2 3. |
| 15 | Processeur avec WAVE | CPU METER ON. 3 sons WAVE + DELAY + REVERB + MASTER FILTER, 16/16. | Pas de coupure. Noter le % et le chiffre F (images par seconde). |
| 16 | REC + PLAY | Appuyer les deux ensemble, au casque. Tourner un knob au 1er tour. Taper REC. | 4 clics, départ avec REC ; clic pendant le 1er tour puis silence. Knob enregistré. Pas de clic dans l'USB. |
| 17 | UNDO / REDO | PLAY, CHAOS (DÉ 1+2+3), puis OCT− + PLAY, deux fois. | « UNDO CHAOS » : l'ancienne scène revient. 2e fois : le tirage revient. La musique continue. |
| 18 | TAPE STOP | PLAY. Tenir TAPE STOP (noire du milieu, 2e octave) 2-3 s, lâcher. | Ralentit jusqu'à l'arrêt en 4 temps, remonte en 4 temps. |
| 19 | PERFORM : banques | PLAY tenu 3 s. KNOB 1-4. Taper FX, SEL, ENV, SEQ, deux fois le même. HOME. | La page s'ouvre, la musique continue. KNOB 1-3 = cercles, 4 = global. 2e appui = MACRO. HOME = retour. |
| 20 | PERFORM : clavier | MUTE (blanches 1-3), sélection (noires 1-3), FILTRE A / B, DUB, TAPE STOP, PREV / NEXT SC, TEMP, RATE − +, FILL, MONTÉE tenue 4 mesures. | Chaque touche fait ce que dit le guide. MONTÉE : « BAR n » puis retour au 1 (filtre seulement si MASTER FILTER allumé). |
| 21 | PERFORM : fluidité | CPU METER ON, 3 cercles forts + effets. | Le pas en cours brille, pas de saccade. Noter F et %. |
| 22 | Banques EDIT / LFO / GLO | Sur PERFORM : EDIT tenu 1 s, KNOB 1 = réglage de cercle, KNOB 4 = global, lâcher. Éteindre, rallumer. | « KEPT » ; le choix reste après redémarrage. |
| 23 | MACRO par cercle | OCT+ tenu, PRESET = onglet I, KNOB 1 = MACRO, KNOB 2 = recette. SAVE, charger une autre scène, revenir. | Seul le cercle I bouge. Au retour : recette et position reviennent. CHAOS / NEW = 0. |
| 24 | Combinaisons déplacées | EDIT tenu, aller à l'onglet LOCKS. REC tenu 3 s. Essayer OCT− + HOME et A tenu + B. | LOCKS s'ouvre. REC 1 s = un cercle effacé, 3 s = tout. Les deux anciennes combinaisons ne font plus rien. |
| 25 | Aide à l'écran | Tenir OCT−, puis REC, A, un DÉ. Puis SYSTEM › SETUP › HINTS OFF. | Un cadre d'aide après 0,4 s. OFF : plus de cadre. |
| 26 | RUMBLE après STOP | KICK, RUMBLE haut, PLAY puis STOP. | Le grondement s'éteint en ~1,5 s. |
| 27 | Page : double-clic | Double-clic sur un rond, un fader, une valeur. | Retour à 0 (milieu pour EQ et −/+). |
| 28 | OCT− + knob | Tenir OCT−, tourner un knob à droite puis à gauche. Aussi FX (DRIVE) et MIXER (LEVEL). | Saut au maximum puis à 0. |
| 29 | Tes sons + ENV | Choisir KICK, STAB, GRIND, WARM, PAD à la main. KICK 16/16, PAD 1 coup par mesure. STOP. | Sons comme envoyés. Kicks nets, PAD qui tient et s'éteint doucement. Noter le % avec les pads. |
| 30 | Jam 20-30 min | Comme en live : CHAOS, SONG, PERFORM, TAPE STOP, UNDO, USB. | Pas de plantage, pas de scène perdue. |

## C. Ce qui manquait dans le tableau (ajouts proposés, v1.2.21 à v1.2.26)

| # | Essai | Comment faire | Ce qui doit arriver |
|---|---|---|---|
| 31 | Menu SEQ | SEQ tenu. KNOB 1 = pas, 2 = valeur, 3 / 4 = plage bas / haut. Aussi en tenant des touches de pas. | Le pas choisi est encadré ; les valeurs suivent les knobs. |
| 32 | Onglet FACTORY | SAVE, onglet FACTORY. Charger NEW, une scène d'usine, une case EMPTY. (« Propose scene… » dans la page : seulement si tu veux envoyer une scène.) | Les scènes se chargent ; EMPTY ne change rien. |
| 33 | DÉ sur un cercle vide | Mettre HITS à 0, lancer le DÉ. Puis DENSITY −. | Des coups apparaissent ; DENSITY − les retire. |
| 34 | Hasard différent | Scène avec CHANCE ou RANGE. PLAY, écouter. Éteindre, rallumer, refaire. | La suite n'est pas la même qu'avant l'extinction. |

## Ce qui manque encore

- Le bug « LEN réduite + REC = plus moyen d'ajouter des HITS » : pas d'essai tant qu'on n'a pas tes gestes exacts (question à part).
- MIDI LEARN avec un contrôleur et la prise MIDI TRS : pas d'essai v1.2 prévu.
