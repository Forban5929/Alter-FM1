# CLAUDE.md — Firmware « ALTER » pour M-VAVE FM-1 (fork de Felucca)
Court par choix. Le détail (pourquoi, noms de fonctions, historique des étapes) : `docs/alter/HISTORIQUE.md`
(archives en bas : CLAUDE.md complet au 04/11 et au 10/11 soir = commandes détaillées + journal jour par jour). Mettre à jour CE fichier à chaque session, en le gardant court.

## >>> v1.2 (en cours) — v1.1 PUBLIÉE le 24/11 <<<
Règle (Romain 22/11) : **une liste de besoins par version (Sheet) ; on publie (Release) quand la liste est finie.** Entre deux : BETA seulement.
**Sheet : https://claude.ai/artifact/FhZkHbyXGPKKUxAC4wwPVi** (Sheets, nœud `af8de520-948a` ; onglets **« v1.2 »** = la liste
en cours, **« Tests v1.2 »** (16 essais FM-1 guidés, colonne Résultat OK/Problème/Pas fait : la lire en début de session), « v1.1 » = fait, « Audit knobs » ; colonnes # Besoin Statut Catégorie Priorité Source « Fait en » Notes ;
lire avant de coder, mettre à jour en fin de session ; l'outil Claude_Docs sait l'éditer : guide topic.sheets).
**Liste v1.2 (24/11)** : ~~balance~~ (v1.21), ~~moteurs plus différents~~ (retiré par Romain 25/11), RUMBLE (pompe creusée v1.22, à écouter),
~~MIDI Bluetooth~~ (reporté après v1.2), stems USB (v1.26, voir plus bas), **SIDECHAIN** (un cercle, ex. KICK, fait pomper les
autres : existe déjà = DUCK, Romain « parfait »), ~~SONG A B C à revoir~~ (refait v1.23-v1.25, à essayer),
essais FM-1 de ce que la v1.1 n'a eu que dans l'émulateur (mise à jour v1.01→v1.1, Backup/Restore, sons USER, MIDI OUT, CPU WAVE).
- **v1.1 = BETA v1.33, Release publiée le 25/11** (tag v1.1 = e7d410a ; Romain a choisi de publier sans essai FM-1 préalable).
  ⚠ Le site public installe le firmware construit depuis le tag : il s'affiche « v1.33 » sur la machine (la Release `alter-1.1.fwsc` dit « v1.1 »).
  Release = Chrome (releases/new?tag=vX&target=main) ; gh ne peut ni créer ni supprimer de Release ici. Le test de mise à jour (firmware.yml)
  part de la dernière Release QUI A son .fwsc (corrigé le 25/11 : avant, la Release en cours, vide, cassait le build). Détail v1.02-v1.33 : `docs/alter/HISTORIQUE.md`
  (section « Journal v1.1 ») ; notes publiques : `docs/RELEASE-NOTES.md` « ## v1.1 ». Public : Feedback visible ; **Propose… = BETA seulement**.
- **v1.21 (Romain 25/11 : niveaux + « le MASTER sature trop vite », choix « marge seule −9 dB » + « remonter » les 6 courts)** :
  fx.c `ALT_MTRIM` 1453 = **−9 dB avant le limiteur, toujours** (dans `alt_mg_now`) ; `alt_eng_post` = gain de moteur APRÈS DIST/
  INSERT/CONSOLE/RUMBLE, avec le LEVEL (ALTER ×5/3, NOISE ×1,6, RESO ×1,5, WAVE ×1,31 : STAB WARM CRUSH CLANK LARSEN SHREDDER ;
  dans les moteurs, la DIST 40 du KICK des scènes saturait plus) ; LEVEL des 47 sons rebalancés (`alter_balance.py`, `OFFSET` −9 : tous
  dans ±0,75 dB) ; `fix[]` des 4 scènes d'usine refaits (même mix qu'en v1.33, 9 dB plus bas). Mesure : `tools/alter/alter_headroom.mjs
  wasm [hits]` (peek 25 = crête à l'entrée du limiteur, remise à 0) : un son seul à son LEVEL ≤ −2,7 dB sous LIM_T (avant : jusqu'à +11),
  3 cercles −1..+4 dB (avant +8..+17) ; à LEVEL 127 (+7,5 dB) un son seul passe encore +7 dB. Tout est ~9 dB moins fort à volume égal.
  alter_fx_test : COMP du MASTER mesuré avec LEVEL −6 (était −24). **Pas écouté sur la FM-1.**
- **v1.22 (Romain 25/11 : RUMBLE « la pompe pas assez creusée »)** : alter_fx.c `RMB_DEPTH` 1 % (était 5 %), `RMB_HOLD` 15 % du temps
  (était 8 %), remontée r(2−r) (était r²) pleine à 75 % (`RMB_RAMP`) ; `tools/alter/alter_rumble_pump.mjs wasm [amt]` (RUMBLE seul = avec − sans) :
  reste bas ~130 ms (était ~50), revenu à −3 dB à 280 ms (était 100). Le creux mesuré plafonne ~19 dB (un reste non pompé dans la
  différence, sans doute l'alignement du cercle). **Pas écouté.**
- **SONG refait (Romain 25/11, maquettes https://claude.ai/artifact/SN4zLmu5ZGL7ywFR9tZVHP : itérations 1+2+3 retenues)** ; Romain :
  « une chaîne = juste un pattern différent et nombre de triggers, même chance mêmes settings » → **un slot = HITS ROT LEN par cercle**
  (alter_song.c `sg_slot_t`, 10 o), **slots + chaîne DANS la scène** (`SG_REC` 48 o à la fin d'alt_ub.s / alt_blob_t / copie de plantage ;
  `sg_rec_get/put`, factory/NEW = vides ; scène d'avant = ceux de la machine ; objets 10..13 lus une fois au démarrage, convertis).
  **v1.23 = étape 1** : touche vide tapée = capture (rien ne change à l'oreille), pleine = joue à la mesure, tenue seule 1 s = remplacée
  (par ce qui jouait à l'appui, `asg.snap`) ; **un slot est une photo** (plus d'édition gardée dans le slot qui joue, `sg_keep` retiré) ;
  SAVE + A = capture. Pool libéré : ~9 Ko (sg_slot 3×3080 o + tampons). Test `tools/alter/alter_song_test.mjs` (peek 26 HITS|LEN|ROT|slot,
  27 used|n|on|link). **v1.24 = étape 2** : maillon = slot | (mesures − 1) << 2 (**1..16**, `SG_LINK`, `sg_bars` ; avant 0..3 = 1 2 4 8 :
  converti au démarrage ; LINK 22 et page compagnon suivis) ; **ARP tenu + REC** = chaîne écrite en jouant (alter_song.c `sg_rec` 1 demandé /
  2 écrit, `sg_rec_close`, compté à chaque barre ; 16 mesures max par maillon, coupé ; fin = ARP tapé / ARP + REC / 16 maillons, à la
  barre, puis la chaîne joue depuis le 1er maillon) ; pendant l'écriture : ARP clignote, point rouge, une touche = ce slot (vide :
  capture + demandé) ; vue des cercles : **ligne de temps verticale à droite** (blocs = mesures, celui qui joue plein, trait = la
  mesure en cours ; remplace la liste des maillons) ; web_alter_song 5 = sg_rec, 16+k = maillon k. **v1.25 = étape 3** : page SONG
  (`alt_sg_scene`) = ligne de temps horizontale (blocs ∝ mesures, choisi cadré, joué plein, trait = mesure, « BAR n/total ») ; sur la page
  A B C tapées = un bloc de plus (`alt_sg_page_key`, 4 mesures, slot vide capturé), SELECT bloc, KNOB 1 slot, KNOB 2 mesures, **KNOB 3
  déplacer** (était « LINKS »), KNOB 4 ON/OFF, **OCT− tenu + SELECT = enlever**. Tests alter_song_test (page). **Rien essayé sur la FM-1.**
- **Feedback** : `web/alter/feedback.js` → relais Vercel `https://alter-feedback.vercel.app/api/feedback` (`tools/alter/feedback-relay/`,
  projet alter-feedback, équipe rominou1) → Issue `a-trier` + `feedback` + `cat-…` + `v-…`. Redéployer = nouveau déploiement
  avec le fichier. **En début de session** : `gh api 'repos/Forban5929/alter-fm1/issues?labels=a-trier'`, résumer à Romain,
  ajouter au Sheet ce qu'il accepte, retirer `a-trier` ; scènes proposées : `alter_scene_intake.py` ; sons proposés : `python3 tools/alter/alter_sound_intake.py` → montrer,
  intégrer tel quel (remplacer : garder fx[] et la place ; nouveau : fin d'ALT_PRE), tests, fermer l'Issue.
- Outils de mesure du son : `alter_knob_audit.mjs` + `alter_knob_report.mjs` (audit), `alter_param_probe.mjs`, `alter_balance.py`
  (LUFS), `alter_scene_fix.mjs`, `alter_upgrade_test.mjs OLD.wasm NEW.wasm` (la mise à jour garde tout), `alter_midiout_test.mjs`.
- Garde-fous : **pool libre ~8,6 Ko, seuil CI 8 Ko** (plus rien en .pool sans libérer) ; marge image ~64 Ko ; RAM .data+.bss 63,2/72 Ko.
- **v1.26-v1.27 STEMS USB (Romain 25/11 : « toujours 10 canaux », pistes « 1-2 master, 3-8 cercles, 9-10 effets »)** : **felucca-bsp mis à
  jour 5942e68 → 2bd9dbe** (sous-module ; seul changement côté ALTER : console.c `uac.fill_lo`) ; felucca.c `FELUCCA_UAC_CH 10` +
  `FELUCCA_UAC_RING_ATTR` .pool (anneau ~7,7 Ko) ; fx.c `ALT_STEMS` : `stem_begin` (bloc, `uac_ch_frame`), `STEM_PART` (somme du cercle
  après − avant, les 2 cœurs, SPREAD compris), 9-10 = wet + côté stéréo HALL ; au gain du master (`stem_mg`), AVANT MASTER FILTER/
  bloc MASTER/limiteur ; rien si personne n'enregistre. Web : `ALT_STEMS_WEB` (anneau de test, `web_stem_peak`) ; test
  `tools/alter/alter_stems_test.mjs`. **Pas essayé sur la FM-1** (OBS, page compagnon « Listen », Windows avec 10 canaux : à vérifier).
  MIDI Bluetooth : reporté après la v1.2 (Romain).
- **Chantiers live v1.2 (Romain 25/11, maquettes https://claude.ai/artifact/86M3edMxXWDVTBxjXh1MP4 , Sheet lignes 8-10, RIEN codé)** :
  **PERFORM** (planche 1b) = pas de cercle choisi : KNOB 1-3 = cercles I II III, KNOB 4 = MASTER ; bouton tapé = banque : ouverture MACRO
  (cercle + scène), FX = envoi REVERB / taille, SEL (bouton SCL du code) = envoi DELAY / feedback, ENV = DECAY / DUCK,
  SEQ = DENSITÉ / SWING, EDIT LFO GLO = personnalisables (tenu 1 s = choisir les cibles, liste MIDI LEARN) ; HOME sortir, REC enregistre
  les mouvements, PLAY. Pas de volumes. **Clavier PERFORM (Romain 25/11 21h, figé)** : noires (index 0-10 = touches 1 3 5 8 10 13 15 17 20
  22 25) MUTE I II III (tapé = au 1, tenu = tout de suite) · FILTRE A / B (MASTER FILTER glisse en 2 pas, les deux = centre) · DUB DELAY ·
  DUB REVERB · **TAPE STOP** (remplace DESTROY partout, Sheet ligne 11) · PREV SC · NEXT SC (au 1) · **TEMP** (noire seule : tenu = tout
  ce que tu tournes revient au lâché) ; blanches 0-15 : A B C (pattern du prochain tour, PAS de chaîne) · 3-6 libres · ÉCHO FIGÉ (7) ·
  8-9 libres · RATE − / + (10-11 : 1/4 1/8 1/16 1/32) · FILL I II III (12-14, tenu = ce cercle seul, un coup par pas) · MONTÉE (15, tenue :
  compte des mesures, drop au 1). Refusés : NUDGE, SOLO, scènes 1-8, KILL, DESTROY, slot FILL, ROLL sur PERFORM. Bouton « SCL » du code
  = **SEL** sur la machine (à droite de FX) = banque DELAY.
  « Il faudra de bonnes idées pour que ce soit bien en live. » **UNDO** = le DERNIER gros geste seulement, OCT− + PLAY, tout de suite,
  2e appui = REDO (Romain OK 25/11). **Combinaisons** : 5 retirées (NEW SCENE gardé) + aide à l'écran + carte A5.
- **v1.28 (Romain 25/11) : UNDO + TAPE STOP** (étape 1 des chantiers live). **UNDO** : alter_store.c `alt_undo_mark(nom)` avant chaque gros
  geste (acx_do CHAOS/TOTAL, DÉ tapé, DÉ tenu = CLEAN, `alt_load_sound`, `alt_row_load` NEW/SCENE, `alt_sg_ask` SLOT ; marques à < 800 ms
  = un seul geste) → `alt_und_a` (.pool) = copie comme la copie de plantage (record, CONSOLE, tirages, MACRO, SONG, gains) ; OCT− + PLAY
  (alter_ui_input, PLAY ne lance plus le transport) = `alt_undo` : échange (scratch `alt_und_b` en RAM) → UNDO/REDO en va-et-vient,
  « UNDO CHAOS » à l'écran ; les MUTE restent (le joueur, pas la scène). Peek 28 = ok|redo<<1|ms<<8|die<<30. **TAPE STOP** (touche 17,
  à la place de DESTROY, `AF_TAPE` = ancien bit AF_DESTROY ; DESTROY retiré, ses REC d'avant (AFR_DST) ne jouent plus) : alter_play.c
  `ts_tick` = vitesse des cercles Q16 → 0 en 16 doubles-croches (v1.29 : 4 temps, et 4 temps pour repartir), `alt_tape_q8` (voice.c, bend −24 demi-tons) + `alt_tape_g` (fx.c
  alt_mg_block, fondu sur le dernier quart) ; lâché = remonte en 4 temps et **repart d'où il est (v1.2.11 : plus de recalage sur la grille ; les cercles restent
  en retard sur l'horloge/le Rytm du temps perdu)** ; pas enregistré par REC. Tests emu « UNDO » et « TAPE STOP ». **Pas essayé sur la FM-1.**
- **v1.2.10 (Romain 25/11) : PERFORM étape A** : `alter_perform.c` (`aper`, QP_PERF 17, carte « XXII ») ; **PLAY tenu 3 s** (`aper_play` :
  arrêté = départ à l'appui ; en lecture = arrêt au RELÂCHÉ si < 3 s, sinon la page s'ouvre et la musique continue) ; banques par bouton
  tapé (`aper_buttons`, les boutons ne font rien d'autre sur la page, la boucle des pages est sautée) : MACRO (K1-3 « SOON » = MACRO par
  cercle à faire, K4 = MACRO scène), FX REVERB/SIZE, SEL DELAY/FEEDBK, ENV DECAY (suit le mode : FREE P_DEC, PERC AE_PDEC, STAB AE_SLEN)
  /DUCK (nouveau global LEARN `ALG_DUCK` = amx[AMX_DUCK], ajouté à la fin), SEQ HITS/SWING, EDIT/LFO/GLO = banques fixes provisoires ;
  réglages via `alm_get/alm_set`. Écran néon : roue de 3 bandes (`aper_scene`, cellules = alt_arc, pas en cours rempli, couronne),
  bandeau 4 knobs en barres de 10 cases. Peek 29 = page | banque<<8 | valeur knob c<<16. Test `alter_perform_test.mjs` (dans le site).
  **v1.2.12 = étape B, le clavier** (alter_perform.c `APK`, `aper_keys` remplace la boucle des touches sur la page, `aper_poll` à
  chaque tour, `aper_led`) : MUTE tapé = au 1 (`aper.mq`, règle d'acx_poll), tenu 250 ms = tout de suite ; FILTRE A/B = MORPH
  (`afl_morph`) glisse en 2 doubles-croches et **reste** (Romain) ; DUB sur les 3 cercles (`alt_dub_all`) ; PREV/NEXT SC au 1
  (`alt_row_cur` dans alter_store.c) ; TEMP (liste banque/knob/valeur) ; A B C = `alt_sg_key` + `asg.wr = 0` ; FILL = roll du
  cercle (`alt_ptgt`, `alt_prate` dans alter_play.c `alt_roll_period`) ; **MONTÉE = filtre + reverb seuls** (Romain) : FREQ (de 40
  au plus) et envois REVERB (jusqu'à 110) montent en 4 mesures, « BAR n » puis « DROP n », tout revient au 1 (**ne fait rien
  côté filtre si le MASTER FILTER est éteint**) ; **ÉCHO FIGÉ retiré par Romain** (blanches 3-9 libres). Peeks 30-32.
  Cases jouées remplies de la couleur du cercle, coups légèrement remplis (Romain : « juste le contour »).
  **v1.2.13 (Romain 22h44)** : MUTE I II III = blanches 0 2 4 **comme la page normale, tout de suite** (la note continue) ;
  noires 1 3 5 = **sélection CERCLE I II III** (`aper.sel`, bits, 0 = ALL ; toggle, 2 cercles possibles, aucun = ALL) qui vise
  DUB (`alt_dub_mask`), FILL (**une seule touche**, k21 ; `alt_ptgt` = masque, rolls sur chaque cercle choisi) et la reverb de
  MONTÉE (`up_sel`) ; A B C = blanches après un espace (k7 9 11) ; roue : **I dehors** comme la vue normale, cercles non
  choisis plus sombres, « ALL / II / I+III » au centre. « On définira plus précisément plus tard » ce que vise la sélection.
  **v1.2.12 aussi** : RUMBLE s'éteint en ~1,5 s sans kick depuis 2,5 temps (`rmb.gn`, avant : restait à −58 dB pour toujours ;
  `tools/alter/alter_rumble_stop.mjs`) ; page compagnon : **double-clic sur un réglage = remis à 0** (le milieu pour EQ et −/+ ;
  `dflt`/`dblReset`).
  **Fait** : MACRO par cercle (v1.2.15), EDIT/LFO/GLO à soi (v1.2.16). **Pas essayé sur la FM-1.**
- **v1.2.14 (Romain 26/11, Sheet ligne 17) : REC + PLAY ensemble** (l'un ou l'autre d'abord, REC < 400 ms après PLAY `ALT_RECPLAY_MS`) →
  `transport_req = 4` (seq.c : stop si besoin, **décompte 1 mesure** `cin_begin_n(1)` de Felucca, toujours, même CLICK OFF), `ar_on = 1`,
  puis le clic forcé sur le **1er tour du cercle le plus long** (`alt_clk_n` = max LEN en 1/16, décompté dans click_tick, 0 au stop) ;
  ensuite REC normal (REC tapé = off). Le clic = click.c de Felucca : **casque/sortie seulement, jamais USB ni enregistrement**, niveau
  = SYSTEM › AUDIO CLICK LEVEL. Horloge externe : pas de décompte (Start). Peek 33 = cin_left | alt_clk_n<<8 | clics<<16.
  Test `tools/alter/alter_recplay_test.mjs` (dans le site). **Pas essayé sur la FM-1.**
- **v1.2.15 (Romain 26/11, Sheet ligne 13) : MACRO par cercle** (choix : recettes au choix, page MACRO existante, CHAOS/NEW = 0 cibles
  gardées, **scène = recette + position seulement**). alter_macro.c : `amc_m[4]` (0 = scène, 1..3 = I II III), `#define amc
  amc_m[amc_cur]`, `AMC_AT(i, …)` pour les entrées extérieures ; recettes de cercle `AMC_RC` (SPACE = REV DLY CHORUS RELEASE, DARK
  = HIGH MID COMP LOW, DESTROY = DRIVE INSERT COMP SON 4) ; page : **PRESET = onglet SCENE/I/II/III** (`amc_ui.tab`), ALGO sans effet
  sur un cercle, jauge à la couleur du cercle. MIDI LEARN : **ligne de cercle 30 « MACRO »** (`ALK_MAC`, toujours la dernière, exclue
  des cibles `AMC_NCTT`) ; PERFORM banque MACRO K1-3 = cette ligne (plus « SOON »). **Stockage : l'objet scène était plein (7 o libres
  par scène)** → `mcc[AMC_CREC=5]` (valeur|edited<<7 ×3, recettes 2 bits) à la fin d'alt_ub.s / alt_blob_t ; **cibles éditées =
  machine** (`amc_row` = favorites.factory[4], `AMC_ROW_OK`, settings_save) ; **taille v1.2.14 = arrondie à 4** (`ALT_UB_N_MCC`,
  `ALT_BLOB_OLD3` via offsetof : sinon les vieilles scènes ne se chargent plus — vérifié par alter_upgrade_test v1.2.14→v1.2.15 ; son
  échec « SONG cases pleines » existait déjà avant). Peek 34 = MACRO du cercle c. Tests `alter_cmacro_test.mjs` (dans le site),
  `alter_blob_upgrade.mjs OLD NEW` (fichier patch ancien). Backup de la page : les cibles machine (factory[4]) ne sont pas dedans.
  **Pas essayé sur la FM-1.**
- **v1.2.16 (Romain 27/11, Sheet ligne 14 = #13 fini) : banques EDIT / LFO / GLO à soi** (choix : comme les autres banques = 1 réglage
  de cercle K1-3 + 1 GLOBAL K4 ; bouton tenu 1 s sur PERFORM ; toute la machine). alter_perform.c `aper_bt/aper_bg` (row =
  **favorites.factory[0]**, [0] `APER_ROW_OK` 0xB7, [1+2j] ligne de cercle, [2+2j] GLOBAL de EDIT LFO GLO ; sinon APER_B) ; tenu
  `APER_EDIT_MS` → `aper.ed` (« CHOOSE » au centre, les knobs parcourent ALM_CT / ALG, `aper_ed_turn`, rien ne bouge) ; lâché =
  settings_save + « KEPT » ; noms = `alm_cname` coupés (6 / 8 car.). Peek 35 = ed | bank<<4 | t<<8 | g<<16. Test `alter_pbank_test.mjs`
  (dans le site ; vérifie aussi après redémarrage). Backup de la page : factory[0] pas dedans. **Pas essayé sur la FM-1.**
- **v1.2.17 (Romain 27/11, Sheet ligne 13 = #12) : écran PERFORM NÉON** (choix parmi la maquette E1 : « pas en cours qui brille » +
  « lueur sur les coups » ; refusés : en-tête minimal + BAR, bandeau du bas façon maquette). alter_perform.c `aper_halo` (2 contours
  autour, ±1 px / ±2 px, un peu plus larges, 45/18 % ou 60/26 %) ; pas en cours = plein clair (ALT_INK sur un coup, couleur du
  cercle sinon) + halo ; coup = contour vif + halo + remplissage léger 1 rayon sur 2 (22 %). Plus de dessin qu'avant : **images/s
  à regarder sur la FM-1** (CPU METER). **Pas essayé sur la FM-1.**
- **v1.2.18 (Romain 25/11 planche 3 « moins de combinaisons », Sheet ligne 11 = #10)** : **5 combinaisons retirées** : OCT−+HOME (RANDOM
  reste dans SYSTEM), OCT−+OCT++DÉ (LOCKS → **DEEP, dernier onglet LOCKS** `DP_LCK` qui ouvre la page LOCKS du cercle choisi),
  OCT−+OCT++REC (→ **REC tenu 3 s** `ALT_REC_ALL_MS`, 1 s = le cercle), A tenu + B C (chaîne rapide : retirée, `asg.bn` reste 1), SAVE
  tenu + C D E (`alt_sg_save_key` retirée ; touche vide tapée = capture). **HINTS** : `ahint` (alter_ui.c, avant alt_scene ; alt_scene =
  alt_scene0 + `alt_hint_draw`) : OCT− seul / REC / A B C / DÉ tenus `ALT_HINT_MS` 400 ms sur la vue PLAY = panneau en bas (anglais) ;
  pas d'aide pour ARP (sa page SONG s'ouvre à 0,5 s avec sa propre aide) ; SYSTEM › SETUP › **HINTS** (`alt_sys[14]`, 0 = ON). Peek 36 =
  ahint.id ; op 37 = HINTS (a 1 = OFF). Tests : `alter_hint_test.mjs` ; emu_test et song_test refaits sans les combinaisons. Guide + MANUAL
  à jour. **Carte aide-mémoire FAITE 27/11** (anglais, A4 recto-verso : face 1 vue PLAY, face 2 PERFORM) = canvas Design https://claude.ai/artifact/2bnMYqnJF6PqrxmRoBjEkf (Main + Perform, export PDF) ; à tenir à jour si un geste change. **Pas essayé sur la FM-1.**
- **v1.2.19 (Romain 27/11, Sheet ligne 19 = #18) : OCT− tenu + un KNOB = saut à 0 (gauche) / au max (droite)**, partout (« comme
  le clic knob d'Elektron ») : panel.c `panel_jump` (posé par alter_ui_input : OCT− seul) → `panel_enc` renvoie ±`PANEL_JUMP` (1000) pour
  K1-4 ; chaque réglage borne (clamp) ; file vers l'audio : `alt_qd` = 127 / −128 → alt_take = toute la plage ; ROT et SCALE (qui
  bouclent) traités à part ; les listes (signe seul : WAVE, RATE, DEST, PROG…) avancent d'un cran. Aide OCT− : « + KNOB 0 / MAX », partie
  dès qu'un knob tourne (`panel_jumped`). Test `alter_jump_test.mjs` (dans le site). **Pas essayé sur la FM-1.**
- **v1.2.20 (Romain 28/11) : ses 9 sons ALTER proposés (Issues #2-11) + ENV refait.** alter_sounds.c : THUD ANVIL STAB PIPES RUST GRIND
  WARM PAD KICK remplacés, LEVEL = celui envoyé − les dB de sa note (« début d'une nouvelle mise au volume ») ; nouveaux champs
  `own` (AP_MODE / AP_FX / AP_CHORD) + `chord` : **choisi à la main** (alter_ui.c `alt_pick_sound` : PRESETS, page compagnon ; pas les
  scènes ni les tirages) = son mode, ses effets (v1.18 les avait retirés pour tous), son accord (PAD = TRIAD). RUMBLE +2 dB pour tous
  (`RMB_GAIN` 755/100) ; bug : `rmb.gn` restait à 4095 (−77 dB pour toujours avec le nouveau KICK) → descend à 0. **ENV** (voice.c
  `alt_vfresh`/`alt_vpend`) : une note sur une voix qui sonne encore = fondu d'un bloc puis départ à neuf au bloc suivant (avant :
  attaque depuis la queue, sans la chute du KICK, −10 dB sur 5 ms) ; PERC/STAB = « coupe nette » (alt_on coupe ce qui sonne) ;
  FREE = plus de limite de 4 pas ni de fondu 12 ms : tenu jusqu'au coup suivant (un tour max), puis SON release, les queues
  sous les coups suivants (3 voix, la plus vieille s'efface). Test `alter_env_test.mjs` (dans le site) ; emu_test/fx_test adaptés aux
  nouveaux sons (vieux THUD/STAB par op 17, RING du KICK coupé pour compter, fx_test ramène le mix au niveau v1.2.19). Op 38 = son
  choisi à la main, peek 37 = mode d'un cercle. **Scènes d'usine pas rééquilibrées** (fix[] d'avant). **Pas écouté sur la FM-1** ;
  CPU : FREE peut faire sonner 3 voix par cercle (avant ~1).
- **v1.2.21 (Romain 28/11) : menu SEQ (SEQ tenu)** : KNOB 1 = pas choisi (`au.cur`, fait le tour du LEN, une touche de pas le
  choisit aussi), KNOB 2 = valeur du couloir, KNOB 3/4 = PLAGE bas/haut ; **mêmes knobs avec des touches tenues** (sur tous les pas
  tenus, sinon le pas choisi) ; bas d'écran `alt_seq_foot` : flèches ◀ ▶ / ▲ ▼ (triangles `alt_tri`), LOW/HIGH en chiffres ; cadre
  couleur du cercle = pas choisi, « STEP n » au-dessus. LEN HITS ROT PROB = SEQ tapé (page rapide). SHUFFLE (2 pas + KNOB 2) retiré
  (`alt_lane_shuffle` gardée, inutilisée). emu_test/jump_test refaits. **Pas essayé sur la FM-1.**
- **v1.2.22 (Romain 28/11) : scène d'usine HOUSE = son fichier patch entier** (my-patch.alter.json → `alter_blob_house.h`,
  1916 o d'alt_blob_t) : alt_scene_t `.blob/.blob_n` → alter_store.c `alt_scene_blob` (comme le BLOB de la page : tout, LFO,
  couloirs, pas ajoutés, REC, CONSOLE, MACRO, SONG ; pas de fix[]). Refaire une scène d'usine depuis un fichier patch = même
  chose (base64 « scene » → tableau C). emu_test charge TECHNO à la place de HOUSE. **v1.2.23 : HOUSE remise comme avant (Romain : « pas la
  scène house »)** ; le mécanisme `.blob` reste, sans scène qui s'en sert ; le patch est dans l'historique git (alter_blob_house.h, v1.2.22).
- **v1.2.24 (Romain 28/11 : « les scènes d'usine = des vitrines », 8 places dans un onglet à part, intégrées TELLES QUELLES)** :
  SAVE = onglets **FACTORY** (NEW + `ALT_NFACT` 8 places ; vides = « EMPTY », rien chargé, `ALT_FACT_OK`) | A | B | C | SOUNDS
  (`alt_tab_row/alt_tab_n`, `au.row[5]`) ; numérotation des lignes inchangée (0 NEW, 1..8 usine, puis USER). Page BETA :
  **« Propose scene… »** (à côté de Save, `proposeScene`) = BLOB entier + nom (10) + sous-titre (28) + remplace/nouvelle + note
  → relais → Issue « SCENE PROPOSED ». **Intégrer** : `python3 tools/alter/alter_scene_intake.py N` → `firmware/src/alter_fs_<nom>.h`
  + la ligne ALT_SCENE (`.blob`), #include, **FACTORY_SCENES** de web/alter/editor.html = noms dans l'ordre (alter_env_test le
  vérifie), tests, fermer l'Issue. Vérifié : un 5e scène .blob se charge à l'identique (66/66). emu_test/fx_test : `row()` passe
  par l'onglet A (l'ancien row 5 = A01). **Pas essayé sur la FM-1.**
- **v1.2.25 (Romain 28/11) : DÉ sur un cercle à HITS 0** (« pas de note de base, le dé ne rajoute plus rien », la règle v0.71
  « HITS 0 = silence ») : alter_seq.c le dé tire ses propres coups (1..LEN/2) marqués `AS_D0` (dhits ≥ 64, `as_dh`), qui jouent ;
  DENSITY − les retire. Test dans alter_env_test. Bug « LEN réduite + 1 coup REC = plus moyen d'ajouter des HITS » : **pas
  reproduit** dans l'émulateur (REC + TRIG, LEN −10, HITS + : OK) → demander à Romain les gestes exacts.
- **v1.2.26 (Romain 28/11 : « les RANGE … résultats toujours similaires »)** : mesuré : chaque passage tire bien une nouvelle valeur,
  MAIS `alt_seq.rng` partait de la même graine (0xA17E5) à chaque allumage → mêmes suites (RANGE, CHANCE, PROB, TURING) à chaque
  session. Fix : alter_ui_input pose `alt_seed_in` (temps en ms de chaque touche/bouton) → alter_tick_ le mélange dans rng. Test
  dans alter_env_test (deux PLAY à des moments différents = deux suites). **Pas essayé sur la FM-1.**
- **v1.2.27 (Romain 04/12, 1ers retours « Tests v1.2 », essais 2 5 7 8 9 10 11)** : MASTER `ALT_MTRIM` **−6 dB** (2052 ; alter_balance
  OFFSET −6) + limiteur à attaque immédiate (`lim_env = a` : plus de dépassement dans le soft clip = la « saturation numérique ») ;
  LEDs A B C = mi-niveau toujours, slot joué clignote plein, demandé plus vite ; **page SONG** : K1 SLOT, K2 BARS, **K3 CERCLES**
  (ALL, I+II… NONE, `SG_PLAYS` ; bloc dessiné en 3 bandes I II III), **K4 TRANSPOSE** −12..+12, **OCT− + ARP = enlever** (OCT− +
  SELECT ne fait plus rien), chaîne ON/OFF = ARP tapé seulement ; maillon **16 bits** (`sg_chain`/`asg.chain` : slot | bars<<2 |
  muets<<6 | transpose<<9, `SG_SET`, `sg_mute`/`sg_tr` appliqués aux événements dans alter_step) ; **record SONG format 2** (b[0] = 2,
  bits serrés `sg_bw/sg_br`, 45/48 o ; format 1 toujours lu) ; LINK SONG : la page ne voit que slot+bars (muets/transpose gardés à
  la même place) ; **écriture ARP + REC** : HITS ROT LEN changés pendant qu'un slot joue = gardés dans ce slot (`sg_fill` à chaque
  barre) ; **scène avec chaîne = chargée ON** (depuis son 1er maillon). **USB : 8 canaux** (1-2 master, 3-8 cercles ; effets dans le
  master), **copie corrigée de bsp usb.c = `firmware/alter_bsp/usb.c`** (incluse par felucca.c ; loader + tests gardent celle du
  sous-module) : wChannelConfig 0 (Windows voyait 2 canaux et lisait le flux de travers = son sale) + wMaxPacketSize ×7/6 (bit
  stuffing, leçon de ChoralRoot docs/USB-AUDIO.md) + bcdDevice +20.00 ; message pour Felucca : `docs/alter/felucca-bsp-uac-note.md`
  (pas envoyé). Tests : song_test (page, chaîne, sauvegarde), stems_test (8 canaux), emu_test (NEW avant TRIGGER). **Rien essayé sur la FM-1.**
- **27/11 soir : onglet « Tests v1.2 » refait** pour la BETA v1.2.18 = 28 essais (16-27 = nouveautés v1.2.14-18, 28 = jam) ; Sheet #7 « En cours ».
- `alt_sys[11]` (ancien THEME SPLIT, retiré v1.13) peut valoir 1 sur la FM-1 de Romain : le remettre à 0 avant de le reprendre.

## Utilisateur
- Romain, non-développeur, techno live indus (Analog Rytm pour les drums). Français simple, honnêteté (vérifié / pas vérifié).
- Choix de design/direction → AskUserQuestion AVANT de coder. Retours de jam = issues/listes : résumer, clarifier, puis coder.
- A sa FM-1 (puce flash UC25HQ80 0xB36014), PC Windows. Installe par https://forban5929.github.io/Alter-FM1/install/
  (secours : OCT− + OCT+ tenus 5 s = UBOOT + kit /secours/ ; n'installer que des firmwares qui connaissent 0xB36014).

## Démarrer une session (≈ 2 min)
1. `add_repo Forban5929/alter-fm1` (push) · `git clone --depth 1` · `git fetch --depth 40 origin etape-3d:etape-3d` ·
   `git checkout etape-3d` · `git submodule update --init --depth 1`. **Travail sur `etape-3d`** ; `main` (vitrine GitHub) :
   **seulement à une Release** (`git push origin etape-3d:main`, avance rapide) — depuis la v1.1, plus à chaque envoi.
2. Construire + tester :
   - `sh tools/alter/wasm/build_emu.sh` (→ `build/emu/`, ~30 s ; `mkdir -p build/alter build/host` avant les cc)
   - `node tools/alter/alter_emu_test.mjs build/emu/felucca.wasm build/emu/alter_play.wav` · `node tools/alter/alter_fx_test.mjs build/emu/felucca.wasm`
   - `cc -std=c99 -O2 -Wall -o build/alter/alter_seq_test tools/alter/alter_seq_test.c && build/alter/alter_seq_test`
   - `node tools/alter/alter_link_test.mjs build/emu/felucca.wasm` · `node tools/alter/alter_learn_test.mjs build/emu/felucca.wasm`
     · `node tools/alter/alter_smooth_test.mjs build/emu/felucca.wasm` (bandes = redessin complet, coût ON/OFF)
     · `node tools/alter/alter_boot_test.mjs build/emu/felucca.wasm` (démarrage + veille) · `alter_macro_test.mjs` (MACRO) · `node web/emu/emu_test.mjs …` (**4 échecs VOULUS**)
   - 2 cœurs (GitHub le lance) : `cc -std=gnu99 -O1 -w -fsanitize=thread -DFELUCCA_CPU2=1 -Ibuild/gen -Ifirmware/src -Ifirmware/hal -Itests -Ifirmware/bsp/chip -Ifirmware/bsp/boards/fm1 tests/dualcore_test.c -o build/host/dualcore_test -lpthread -lm`
   - `node tools/alter/alter_save_test.mjs build/emu/felucca.wasm` (sauver/rappeler, tirages, PROG) · `cc -O2 -o build/alter/alter_dvm_test tools/alter/alter_dvm_test.c && build/alter/alter_dvm_test`
   - Page compagnon : servir `/tmp/site` (build/emu + web/alter → editor/) par `python3 -m http.server`, piloter Chrome headless
     par CDP (`--remote-debugging-port`, script type /tmp/cdp.mjs à refaire : Runtime.evaluate + Page.captureScreenshot) ;
     pas de sortie son en headless (AudioContext suspendu), getUserMedia à remplacer par un oscillateur.
   - Syntaxe FM-1 : `clang --target=wasm32 -fsyntax-only -std=gnu99 -w -Werror=implicit-function-declaration -Werror=undefined-internal -nostdlibinc -isystem tools/alter/wasm/include -isystem $(clang -print-resource-dir)/include -Ibuild/gen -Ifirmware/src -Ifirmware/hal -Ifirmware/bsp/chip -Ifirmware/bsp/boards/fm1 firmware/src/felucca.c`
3. Outils : `alter_render.mjs wasm DIR` (WAV + niveaux de tous les sons), `alter_shot.mjs wasm DIR "w:500 B:GLO+ w:700 B:GLO- s:nom"`
   (captures), `alter_knob_probe.mjs`. Ops de test `web_alter` : liste en tête de `alt_web_cmd` (alter_ui.c) ;
   **34** = copie/reprise de plantage, **17** = un réglage de piste (a = cercle | P_id<<8, 255<<8 = RUMBLE), **18** = RUMBLE coupé (les tests comptent les coups à l'audio), **19** = une PLAGE, **21** LEN, **22** CHAOS TOTAL, **23** SAVE scène a, **24** LOAD (b&1 patt, b&2 NEW), **25** save ancien format, **26** PROG, **27** LFO.
   Peek 13 = empreinte tirage/pas d'un cercle, 14 = treg|tfreeze<<16|dé<<17|prog<<24, 15 = note. `alter_save_test.mjs` (sauver/rappeler), `alter_fxcost.mjs` (coût par effet, bruité).
   `web_alter_peek` : 11 CONSOLE, 12 mute/hits/sel/playing/REC, 100+P un param, 400+i un lien MIDI LEARN ; `web_midi(st,d1,d2)` = MIDI USB.
4. **Version** (Romain 25/11) : `FELUCCA_VERSION` (felucca.c) = « v1.2.27 » ; **les BETA portent le numéro de la version en cours + un chiffre** :
   v1.2 → v1.21, v1.22 … v1.29, puis **v1.2.10, v1.2.11…** ; v1.3 → v1.31… ; à monter à CHAQUE envoi, avant le commit.
   Le journal ci-dessus est déjà renommé (v1.21-v1.27 = anciennement v1.34-v1.40 dans le code et les commits) (les « v1.02-v1.33 » plus bas/dans HISTORIQUE = BETA de la v1.1).
   Release : le site public réécrit FELUCCA_VERSION avec le tag (site_build.sh) → la machine affiche « v1.2 » (v1.1 affichait v1.33). Affichée : démarrage, SYSTEM > ABOUT (en gros + date/heure de build, UTC), page émulateur, /version.txt.
5. **Deux sites (v1.02, 22/11)** : pousser sur `etape-3d` → pages.yml construit (tools/alter/site_build.sh, 2 fois) :
   **racine = dernière Release** (tag vX.YY le plus haut ; ce que voient les gens) et **/beta/ = etape-3d** (bandeau rouge
   BETA, `site_beta_banner.py` ; tests emu lancés seulement pour la beta). Une Release (firmware.yml) relance pages.yml →
   la racine passe à la nouvelle version. Romain + testeurs : https://forban5929.github.io/Alter-FM1/beta/ (…/beta/editor/,
   …/beta/install/). Version : /version.txt et /beta/version.txt. Le cloud ne télécharge pas les artifacts ni le compilateur JieLi : **rien n'est mesuré sur la FM-1 depuis le cloud.**

## Règles techniques (vérifiées)
- JieLi AC79 pi32v2 : **entiers seulement** (Q15/Q24), pas de float/malloc/math.h ; 44,1 kHz, blocs de 32.
- Un seul fichier compilé `firmware/src/felucca.c` (inclut tout) ; navigateur : `web/emu/felucca_web.c` + `tests/hostsim.c`.
- RAM ~16 Ko libres (gros tampons → `__attribute__((section(".pool")))`, ~19 Ko libres ; CI exige 4 Ko RAM / 8 Ko pool). Sous-modules `firmware/engines`, `firmware/bsp` : ne pas modifier leur code (bsp mis à jour vers l'amont 2bd9dbe en v1.39) ; **exception v1.2.27 : `firmware/alter_bsp/usb.c` = copie corrigée de chip/usb.c (à refaire si on met le bsp à jour)**.
- Mise à jour USB : identité **`FM-1_956`** (v1.01 ; v0.79-v1.0 : 929, PRIS par Wanderer sur le Hub ; 900 = Felucca) ;
  le loader dit « ota-FM-1_956 » (firmware/loader/loader.c ; la page d'installation ne compare que « FM-1 » ; le kit de
  secours accepte 956, 929 et 900). make_site.py exige FM-1_9xx. Vérifier un numéro : thefirmwarehub.com/submit/ « Is my identity free? ». Garder « FM-1 » dans le nom USB. GPL-3.0 : garder la page ABOUT.
- 2e cœur : une partie ne touche que l'état de SON cercle (tout état par cercle, jamais partagé dans mix_part).
- Page compagnon (`web/alter/`, protocole `docs/alter/LINK.md`, **v4** + BLOB + MIXER) + guide (`web/alter/guide.html`, à tenir à jour) :
  **jamais prompt/alert/confirm**.
- CI (tools/build.py) refuse les littéraux qui ressemblent à des adresses (0x1xxxx, 0x4xxxx, 0x5xxxx, 0x20xxxxx… `MMIO_LIT`) et
  certaines constantes (−(1<<22) : liste `ROM_CONST_OK`). Les sauvegardes : ne jamais changer `as_circ_t`/`as_cfg_t` (slots SONG)
  ni `alt_us_t`/`alt_blob_t` sans garder la lecture des anciens objets/fichiers (taille lue, champs ajoutés à la FIN).

## Carte du code ALTER (`firmware/src/alter_*`)
`alter_seq.c` séquenceur pur (cercles, dés `as_draw_w`, couloirs) · `alter_play.c` côté audio (fills, modes, file UI→audio) ·
`alter_ui.c` vue PLAY + menus · **`alter_learn.c` MIDI LEARN** (+ `midi_control.c alm_midi` côté audio) · `alter_fxpage.c` page FX · `alter_fx.c` presets FX, MASTER, **RUMBLE** · **`alter_console.c`
CONSOLE** (EQ + COMP par cercle, appelée dans fx.c mix_part/mix_spread après DIST+INSERT) · `alter_filter.c`
MASTER FILTER · `alter_lfo.c` · `alter_sounds.c` sons + scènes d'usine · `alter_store.c` SAVE/LOAD · `alter_persist.c`
réglages flash · `eng_alter.c` / `eng_reso.c` moteurs · `fx.c` (Felucca + nos ajouts : delay MODE/TAPE, glisse des envois,
gain MASTER + vumètre). Moteurs (numéro, index ALT_ENGS) : ALTER 14 (0), PHYS 9 (1), NOISE 11 (2), RESO 10 (3),
**PLATE 12 (4)** `eng_plate.c`, **CORDE 2 (5)** `eng_corde.c`, **RING 3 (6)** `eng_ring.c`, **WAVE 5 (7)** `eng_wave.c` (NENGINES 15 fixe, libres :
0 1 4 6-8 13 — 13 = alt_sys en flash, ne pas prendre ; 1 = DIGITAL réservé). Knobs 1-4 des nouveaux = MATR SPRD RES DIRT ;
RES en durée (même longueur à toutes les notes, via reso_exp2). Ajouter un moteur : core.h ENGI_x + NENG_SHOWN, engines.c
(include + table + ENGINE_ORDER), alter_ui.c ALT_ENGS/ALT_NENG, alter_play.c ALT_TIMB_x, sons à la FIN d'ALT_PRE,
alter_render.mjs ENG, alter_link_test (nombre), tests/dualcore_test.c + hostsim.c (liste).

## L'instrument en bref (détail des touches : guide.html ; détail technique : archive HISTORIQUE)
- 3 cercles euclidiens (CERCLE = noires F# G# A#), 7 moteurs, dés (DÉ / OCT−+DÉ vélo+chance+LEN / OCT++DÉ hauteur+jets / CHAOS /
  CHAOS TOTAL = tout, LEN 5-16), TURING (B = LOCK), REC des mouvements, ROLL, DUB, TAPE STOP, UNDO (OCT− + PLAY), SONG A B C + chaîne (C D E hautes).
- Pages : PLAY (SMOOTH, une ligne par cercle — **look validé, ne plus y toucher sans demande**), SEQ, FX (DELAY TAPE, REVERB),
  LFO (vague qui défile vers la barre de gauche + point), ENV, SCL (SCALE ROOT CHORD **PROG**), DEEP (tous les réglages,
  DICE DOSE), MIXER (GLO : LEVEL, MASTER, CONSOLE par cercle DRIVE EQ COMP), SYSTEM (HOME tenu : SETUP, LEARN, AUDIO, RANDOM,
  ABOUT avec la version).
- Mémoire : **48 scènes USER** (banques A B C, objets 14-29 + 32-39 ; 30 = marqueur de migration ; patterns retirés), chaque
  scène = tout + NOM + CONSOLE + tirages (TURING figé au rappel). Slots SONG objets 10-13. Réglages `alt_sys` = factory[13],
  liens MIDI LEARN factory[5..8] (codes à ne jamais réordonner).
- Page compagnon : sons, rythmes, modulation, **MIXER (table de mixage)**, effets, song ; fichier patch = scène entière (BLOB) →
  liste USER sur la 1re case vide ; **son USB** (Listen, Rec WAV, vumètre) ; taille AUTO d'après la fenêtre ; scroll thémé.
- Mesures FM-1 connues : écran 28F 24MS (09/11, avant les dernières versions) ; CPU > 60 % avec 3 cercles + effets (09/11).

## Historique 1.0 (v1.0 21/11, v1.01 22/11, **v1.1 24/11**)
**Release : pousser un tag `vX.Y` (sur le commit testé) → firmware.yml construit `--release X.Y` et publie la Release
GitHub (paquet, app, SHA256SUMS, licences ; notes = section « ## vX.Y » de docs/RELEASE-NOTES.md).** v1.0 = v0.79 + le texte
de version ; v1.01 = v1.0 + identité FM-1_956 (installée V15 → ALTER, Felucca → ALTER, retour V15 : OK le 21/11 par Romain).
**Retours de tests FM-1 (10/11, Sheet)** : tests 1-5 OK ; **CPU = problème n° 1** : 67/85 % 27F 31MS avec tous les effets,
et avec 3 LFO + envois FX sur les pas : 18F 50MS, **CUT 393** (2C était actif). v0.51 (choix de Romain) : **MASTER FILTER simple façon Felucca** (1 étage TPT, coefficients 1 fois par bloc, sauf FM :
tous les 8 ; RES max k = 0.12, ne crie plus ; presets SHERMAN → ENV WAH, SCREAM → PEAK ; MORPH A/B et les 11 réglages gardés,
côté droit sur le 2e cœur). L'ancien filtre « Sherman » archivé : `docs/alter/idees/filtre-sherman/` + branche git `idee-filtre-sherman` (v0.50 complète).
**Règle de Romain : ce qui est à 0 / éteint ne doit rien coûter** (filtre : DRIVE 0, 12 dB, MOD/MODTYP 64 + FM 0, bandes à 0,
MIX plein ; reverb : rien envoyé + traîne < 4 pendant 3 s → lignes vidées, plus calculée ; delay/chorus/DIST/CONSOLE déjà).
Profil natif (callgrind, /tmp/prof : felucca_web.c compilé en natif) : moteur ALTER ~29 % de l'audio, filtre 21 % → ~10 %
(sans DRIVE ~6 %), reverb ~9 %, master_out ~5 %. pi32v2 : 32x32→64 et MAC en 1 instruction (désassemblage dans le CI).
11/11 Romain (v0.51) : CHAOS TOTAL + 16/16 coups + MASTER FILTER + envois par pas + DIST x3 → 9F 100MS, 200+ CUT.
Vérifié (natif) : des coups denses n'empilent PAS de voix (une voix redéclenchée par cercle) → la « protection de charge »
(couper les traînes) n'aurait rien changé : retirée avant envoi. v0.52 : **ligne de profil sur la FM-1** sous la ligne CPU
(fx.c `apf_pct`, % du temps audio par ~1 s) : P parties de ce cœur, W attente du 2e cœur, X delay/chorus/reverb,
F MASTER FILTER, M master + sortie. Demander à Romain ces 5 chiffres (2C ON puis OFF) avant toute autre optimisation.
Mesure FM-1 (v0.52, « un peu tout ») : P39 W0 X12 F8 M8 (= 67 %), CUT 999. Les CUT étaient surtout la protection de Felucca
(audio.c shed : rendu + TIMER5 > 85 % deux demi-blocs de suite → une voix effacée), pas des trous. v0.53 : seuil à 95 %, la
2e ligne dit S (voix effacées) L (vrais trous, DMA en retard) P W X F M et T (TIMER5 imbriqué, %). W0 = le 2e cœur attend :
il a de la marge (piste : lui donner plus). tests/audio_test.c (Felucca, hors CI) : 8 échecs déjà là avant.
Mesure v0.53 : S et L > 500, T5. **Plan de refonte « robuste en live » : `docs/alter/REFONTE.md`** (à lire en premier ;
cause principale trouvée : `mix_split` ignore le travail fixe du cœur 0 et compte PLATE/CORDE/RING à 0 ; pics = ×1,5 la moyenne).
Références de Romain : Felucca et JIANT (github.com/juanjiant-bit/JIANT : prof.c, cpu_safe.c, FELUCCA_HOTRAM).
**v0.54 (REFONTE 1+2, Romain : « let's go »)** : `mix_split` mesuré (fx.c `part_tk` = pire temps récent de chaque cercle en
ticks TIMER4, `fix_tk[0/1]` = travail fixe de chaque cœur, tous les cercles peuvent aller au 2e cœur, hystérésis 1/16) ;
sans timer (tests hôte) l'ancienne table, corrigée. Ligne 2 : P W X F M **C** (travail du 2e cœur) T ; S/L en rouge sur une
3e ligne. Simulé (/tmp/prof/split.c) : cœur 0 88 % → 51 %. **À mesurer par Romain** ; ensuite REFONTE 3 (paliers) + 6.
**v0.55 : banc de test** (demande de Romain : tester sa vraie FM-1 depuis son navigateur). LINK : 30 DIAG (version, CPU,
F/MS, S, L, P W X F M C T, split, % par cercle, fixes, moteurs), 31 TEST (op, a, b en 5×7 bits = `alt_web_cmd` sur la machine),
32 PEEK (`alt_peek`). Page `web/alter/test.html` → https://forban5929.github.io/Alter-FM1/editor/test.html : Romain clique
« Connect the FM-1 » ; puis par Claude in Chrome (javascript_tool) : `await alt.diag()`, `alt.cmd(op,a,b)`, `alt.peek(c,w)`,
`alt.act(c,a)`, `alt.worst()`, `alt.watch(n)`, `alt.hist`. À retirer ou garder caché pour la 1.0 (TEST surtout).
**Banc de test branché le 11/11 14h** (onglet de Romain sur editor/test.html ; permission MIDI déjà accordée : Claude clique
« Connect » lui-même par javascript). 1re mesure v0.55 pire scène : W 22-29 %, L monte, 6-16F, parts 23/33/17 %, fix0 ~25 %.
Erreur v0.54 : les FX/filtre/master passent APRÈS les parties (ils ont besoin de leur somme) → ne pas les compter dans le
partage. v0.56 : `split_load` = max(parties cœur 0 + passage, parties cœur 1) seulement. Piste suivante : faire tourner les
bus FX du bloc N pendant les parties du bloc N+1 (1 bloc de retard sur les effets) pour paralléliser vraiment.
Mesure v0.56 (banc, pire scène ALTER RING RING) : CPU 73-84 %, pic 100+, L 1 → 36 en 8 s, 5-9F ; parts ~30-45 % chacune,
fixe ~28 % séquentiel. **v0.57 : bus FX en pipeline** (fx.c `bus_block` : delay/chorus/reverb sur les envois du bloc
d'avant, `fx_ps` → `fx_wet`, sur le 2e cœur AVEC ses parties ; 1 cœur : avant les parties ; 1 bloc = 0,73 ms de retard sur
les échos seulement). `c1_job` = bus + parties (vide aussi les sommes de mx[1]). rev_switch a son propre tampon. split :
cœur 1 = bus + ses parties. Dualcore identique (TSAN), fx test « keeps the MASTER » seuil 0.08 → 0.04.
Mesure v0.57 (banc, 4 tirages CHAOS TOTAL) : une scène légère 35-55 % sans trous ; les lourdes 65-76 % moy., pics 85-115 %,
L +2..+11 en 8 s, 5-20F. Un cercle seul monte à 45-54 % d'un bloc → **le moteur ALTER** (3 voix × 6 osc × 2 formes).
v0.58 : `alt_render` saute les osc à niveau 0 (hors METAL) et la 2e forme quand frac = 0 : identique au bit (10 tirages),
coût du moteur ÷ 2 (natif). À faire si besoin : même chose pour RING/CORDE/PLATE ; puis JIANT HOTRAM (code chaud en RAM).
**Mesure v0.58 (banc, 6 tirages CHAOS TOTAL + 16/16 + tous effets + filtre) : 0 trou (L), 0 voix effacée (S)** ;
CPU moy. max 56-74 %, pics 82-91 %, 8-24F ; un cercle jusqu'à 37-50 %. Le plus lourd : CORDE ×2 + ALTER (74 %, 8F).
Reste : marge faible (pics ~90) → même nettoyage CORDE/RING/PLATE ; écran (8-24F sous charge) → REFONTE 4.
v0.59 (Romain : « marge son d'abord ») : divisions 64 bits PAR ÉCHANTILLON retirées (logicielles sur pi32v2, alter_divdi.c) :
DIRT de CORDE (1), PLATE (4 lignes), RING (1 + softclip(bias) par bloc), RESO (jusqu'à 8). Valeurs bornées → 32 bits,
identique au bit (24 tirages, 7 moteurs : /tmp/prof/esum.c). Règle : **jamais de `(int64_t) … /` dans une boucle par échantillon** (et v0.75 : une division par une valeur du bloc → `dvm_div`).
Mesures v0.59 sur la FM-1, effets coupés : les 3 cercles seuls ≈ 33-38 % moy., pics ~60 ; MASTER FILTER +13, bus +12..24.
v0.60 : **code du son rangé en tête de flash** (build.py `audio_sections`, app.ld `.text.a.*`, size_fns `isr_reach` suit les
tables ; ALTER_LAYOUT=0 = comme avant), d'après JIANT 0.9.12 : **pas de gain visible** au banc (même coût moteurs).
Banc : `alt.worst(seed)` tire aussi DIST par cercle, DELAY, REVERB, filtre A/B + MORPH qui balaie ; `alt.bench(n, s, seed0)`
(lancer sans await, lire window.br ; `alt.cmd` à envelopper d'un réessai, réponses lentes sous charge). 8 scènes v0.60 :
moy. 37-65 %, **pics 82-105 %**, L 0-5 / 8 s, X (bus) 19-24, P 25-40, F 8-12. Piste suivante : HOTRAM (RAMTEXT : 21 Ko libres).
Coût par effet mesuré au banc (v0.60, 3 cercles THUD 16/16, effets un à un ; base 42 %) : presets DELAY/REVERB ≈ pareils,
DIST +4..10, **MASTER FILTER +17..22 %** (F seul 7-11 : le filtre ralentit tout le reste = cache flash saturé).
**v0.61 (Romain : piste 1) : code chaud du cœur 0 en RAM** (build.py `HOT_FNS` mix_block, mix_part0, afl_block, afl_side0,
am_master = 17,4 Ko ; copies cœur 0 `mix_part0`/`afl_side0`, le cœur 1 garde les copies flash comme JIANT) ; app.ld : RAM à
0x01C00000, POOL 0x01C12000, **RAMTEXT 0x01C6C000 (32 Ko, haut du pool)** pour que les appels (±4 Mio) atteignent la flash :
marge ~110 Ko de croissance d'image (CI vérifie). ALTER_HOTRAM=0 = comme avant. Pile 2e cœur 52 %. **À mesurer sur la FM-1.**
**Mesure v0.61 (banc) : gros gain** : filtre +4..10 % (était +17..22), 8 pires scènes moy. 27-58 %, **pics 47-77 %** (étaient
82-105), 20-27F, **0 trou, 0 voix effacée**. Le goulot était bien le cache de la flash.
**v0.62 : filet de sécurité (REFONTE 3, choix de Romain « écran puis traînes »)** : audio.c `alt_gov_half` (charge de chaque
demi-bloc > 80/88/93 % deux fois de suite → niveau +1, gardé 2 s puis −1) ; fx.c `alt_gov` : 1 écran à 25 img/s (main.c),
2 une note déjà relâchée finie en 1 bloc tous les 4 demi-blocs (`alt_gov_tail`), 3 MASTER FILTER sans DRIVE en 12 dB. Le
shed de Felucca (95 %) reste derrière. G sur la 3e ligne CPU ; DIAG + banc : G, Gup, Gtail (fin de la réponse 30).
Mesure v0.62 (banc, 8 pires scènes) : pics 60-77 %, 0 trou, filet jamais déclenché (G0). Romain : « écran fluide » ensuite.
Écran sous charge : 20-30 img/s, MS 20-50 (dessin + interruptions son). LCD = SPI 12 MHz (lcd.c LCD_BAUD 4), DMA sondé.
v0.63 : mesures écran au banc (DIAG fin : dw di dl kpx loops = ms d'une image, dont son, dont attente LCD ; kpx ; tours de
boucle/s) + test op 30 = diviseur SPI de l'écran à chaud (2..8). Prochaine étape : REFONTE 4 selon ces chiffres.
Mesure v0.63 sous charge : une image ≈ 22 ms = son 9-14 + attente LCD 7-10 + dessin 3-5 ; ~8 kpx/image ; boucle 15-20 ms →
l'ancienne règle « 28 ms depuis la dernière image » tombait 1 tour sur 2 = 25 img/s. **v0.64** : `alt_frame_due` (une image
due toutes les 33 ms, 30/s en moyenne) pour SMOOTH et la vague LFO ; **LCD à 20 MHz** (lcd.c LCD_BAUD 2 ; Romain : écran
propre à 20 MHz, testé à chaud au banc).
Mesure v0.64 (banc, 8 pires scènes) : **25-29 img/s** (étaient 20-27), attente LCD 2-7 ms (7-10), pics 60-79 %, 0 trou, G0.
Reste pour l'écran : le son prend ~10 ms de chaque image (même cœur) ; pistes : moins de pixels par image (kpx 5-9), double
tampon (dessiner pendant l'envoi), dessin sur le 2e cœur (risqué).
Romain : écran assez fluide → **v0.65 : CHAOS / CHAOS TOTAL avec glitch** (choisi sur maquette https://claude.ai/artifact/TcLMHhqFVi9boA77avYUJD :
« glitch, après une mesure entière ») : alter_ui.c `alt_chaos_req` (touches + MIDI LEARN ; la page compagnon reste immédiate),
en lecture le tirage attend la 2e barre de mesure (`acx.at`, fait pendant la dernière double-croche avant le 1 : `acx_poll`),
écran entier en glitch (`acx_frame`/`acx_glitch` ~18 img/s, plus fort à l'approche du 1, + 320 ms sur la nouvelle scène) ;
à l'arrêt : tout de suite ; ré-appui pendant l'attente = annulé ; TOTAL < 3 s après le tirage = annulation comme avant.
Test op 31 (b 0 CHAOS, 1 TOTAL, comme les touches) ; op 22 reste immédiat (banc). Test emu « CHAOS TOTAL playing ».
Bug trouvé en v0.66 : l'attente était vérifiée dans le dessin → `acx_poll` maintenant dans alter_ui_input (à chaque tour).
**v0.66 (Romain) : OCT− + HOME → SYSTEM › RANDOM** (`alt_sys_open_rand`) ; lignes ALL FX, DIST INSERT, DELAY, REVERB
(`alt_sys[9]` = bits LAISSÉS par CHAOS TOTAL, 0 = tout tiré) ; **CHAOS ne tire plus aucun effet** (`alt_fx_keep/alt_fx_back` :
DIST+INSERT, envois DLY/REV/CHOR et couloirs de pas remis) ; TOTAL remet ceux coupés (+ réglages delay/reverb globaux gardés).
Test ops : 31 b2 = CHAOS tout de suite, 32 = alt_sys[9] ; peek 17 = attente CHAOS. Test emu « CHAOS keeps every effect »
(machine à part : les tests d'avant laissent REC/mouvements) ; test TURING passe par op 22.
**v0.67 (Romain : « CHAOS reset tous les FX à zéro »)** : CHAOS met à 0 DIST, INSERT, envois CHORUS/DELAY/REVERB et les
couloirs de pas DELAY/REVERB (`alt_fx_zero`) ; TOTAL inchangé (tire les effets laissés ON dans RANDOM).
**v0.68 (Romain)** : CHAOS respecte les LOCKS du cercle (SOUND = pas de nouveau son ; RHYTHM = type, HITS, ROT, PROB, TURING,
RATCH ; LENGTH ; VELOCITY ; CHANCE ; PITCH = racine + couloir ; THROWS = couloirs de pas DELAY/REVERB gardés) et tire
EUCLID ou TURING (`alt_tur_draw`) ; CHAOS TOTAL ignore toujours les LOCKS. Test op 33 = LOCKS d'un cercle. Test link BLOB :
un cercle TURING comparé sur son type seul (il avance en jouant).
**v0.69 (ménage 1.0, choix de Romain)** : lignes CPU cachées par défaut, **SYSTEM › SETUP › CPU METER** (`alt_sys[10]`,
1 = affichées ; la mesure tourne toujours pour le banc) ; banc gardé (mesure + pilotage, test.html sans lien) ; ABOUT :
« (C) 2026 Forban5929 », « Built on Felucca (C) Leo Kuroshita », crédits ALTER (Basimilus sans lien, écrit avec Claude).
**v0.70 (Romain)** : CPU METER OFF = **rien mesuré** (fx.c `alt_prof` : `APF_ADD`, apf_end ; UI : alt_cpu_poll, alt_fps_tick) ;
restent (utiles au son) : part_tk/fix_tk (partage des cœurs), filet `alt_gov`, shed. **Pour le banc : allumer CPU METER sur la
machine** (sinon DIAG renvoie 0). **Un seul TURING par tirage** (CHAOS : les TURING verrouillés comptent ; TOTAL aussi).
**v0.71 (Romain)** : CHAOS = aucun LFO ni matrice (tous remis à 0), dé lancé avec `AS_DW_NOTHR` (plus de « jets » delay/reverb :
c'étaient eux les barres SENDS de la page FX, via alt_offset pendant les coups). DENSITY − (`as_density`, UI `alt_dens_press`) :
enlève d'abord les « extra » du dé (dhits) puis les pas ajoutés (TRIGGER + REC, `add`), puis HITS ; HITS 0 = silence même avec
le dé (`as_repat`) ; le bouton HITS affiche les coups qui jouent. Page d'installation : la version en grand (« ALTER v0.71 »).
Banc : si le panneau latéral est fermé, ouvrir son propre onglet test.html (tabs_context createIfEmpty) et cliquer Connect
par javascript (permission MIDI déjà accordée au site).
Test ops ajoutés : web_alter 29 = HITS d'un cercle ; peek 16 = voix qui sonnent d'un cercle.
**v0.72 (REFONTE 6, Romain : filet du plantage)** : le repli sur 1 cœur existait déjà (Felucca `FM1_CPU1_FALLBACK` :
plantage avec le 2e cœur actif → 2e cœur barré jusqu'à l'extinction). Ajouté : **copie de la scène jouée toutes les 3 s**
(alter_store.c `alt_crs` en `.noinit`, 1868 o, somme FNV ; pas avant 5 s de jeu ; reprise une seule fois) → au démarrage
après plantage/chien de garde (`boot_clean` de main.c, pas si `fm1_crash.early`) la scène revient (« CRASH: SCENE BACK »,
transport arrêté) ; écran rouge 1,5 s (était 4) + « RESTART, SCENE KEPT » ; ABOUT : bloc **LAST CRASH** (nombre, VEC, PC,
secondes de jeu, chien de garde, 2e cœur coupé). Test op 34 (a 1 = copie, 2 = reprise) ; alter_save_test. **Pas vérifié sur la FM-1.**
**Tests FM-1 v0.72 (11/11, onglet « v0.72 ») : 18/20 OK** (CPU, CHAOS, LOCKS, RANDOM, DENSITY, sauvegardes, extinctions,
SONG, FX, MIXER, page, patch) ; restent 19 (BCR32) et 20 (jam 30 min). **v0.73** : page LOCKS, SELECT ou une touche
CERCLE = un autre cercle (couleur du cercle, sélection suit, sa touche CERCLE allumée) ; peek 18 = LOCKS | lockc<<8.
**v0.74 (Romain, maquette https://claude.ai/artifact/7KF2zSNpU1VBwS3NHZDfKm piste E sans allumage ni cadre)** : animation de
démarrage (alter_ui.c `alt_splash_draw`, 1,5 s : 3 cercles gravés or, aiguille d'or qui révèle couleurs + graduations + ruban
ALTER lettre par lettre, coup de glitch `acx_glitch`, version) ; main.c `alt_boot_splash` (toute touche passe ; après plantage :
image finale direct) ; LEDs à nous (`alt_splash_leds`, `boot_anim` remplace le balayage Felucca) ; draw_splash = fond seul.
**Veille** : ui.c `SCR_SEAL` (SCREEN OFF écoulé → `alt_seal_frame` 1 min, cercles sombres qui respirent et dérivent, 10 img/s,
puis vraiment noir ; une touche réveille, `alt_redraw_all`). Test op 35 = veille ; `tools/alter/alter_boot_test.mjs` ;
emu_test/link_test démarrent 2 s (animation).
**v0.75 (Romain : marge CPU)** : `eng_dvm.h` (division par une valeur fixe du bloc = 1 multiplication 32x32→64, exacte :
`alter_dvm_test.c` vérifie 1,1 milliard de quotients) dans PLATE (4 DIRT + exciteur), CORDE (DIRT + exciteur), RING (DIRT),
RESO (exciteur) ; RING ne calcule plus que les 2 formes d'onde qu'il mélange (−13 % d'instructions natif). Identique au bit
(/tmp/prof/esum.c 24 tirages, engp.c 16 cas). Gain des divisions **à mesurer au banc** (callgrind compte 1 div = 1 instruction).
**v0.76 (Romain : LEARN dans la page)** : LINK 24 LEARN (alter_link.c `lk_learn` ; LINK.md) ; alter_learn.c `alm_page_arm`
/ `alm_page_poll` (attente de la page, 20 s, `alm_pwait`, `alm_last`), `alm_cname`, `alm_valid`, `alm_clear_all` ; page :
onglet **Learn (XXI)** (groupes, Learn / Clear par ligne, Clear every link via dialogue, aide) ; `window.altSim` = le simulateur
de ?demo (tests CDP : `altSim.web_midi(0xB0, 21, 80)`). Testé : alter_link_test (7) + Chrome headless.
**v0.77 (Romain : MACRO, toute la scène, recettes + modifiables, OCT+ tenu + KNOB 1)** : `alter_macro.c` (`amc`) ; 4 lignes
= cibles MIDI LEARN (ligne de cercle ALM_CT × I/II/III/I-III, ou GLOBAL) + quantité −64..63 ; recettes TENSION SPACE DARK
DESTROY ; base = valeur à MACRO 0, réglage tourné à la main = nouvelle place (`w`/`w0`) ; `alm_get` (alter_learn.c) ;
GLOBAL de LEARN « MACRO » (ALG_MACRO, ajouté à la fin) ; gardée dans la scène (`alt_ub.s.mc`, BLOB `mc` à la fin, fichier
ancien accepté `ALT_BLOB_OLD`, copie de plantage) ; CHAOS / TOTAL / NEW / usine = 0 (`amc_zero`). Peek 19 (état), 20-23
(lignes). Test : `tools/alter/alter_macro_test.mjs`. Attention : les REC de mouvements bougent aussi les cibles.
**v0.78 (Romain : PROG + vague LFO dans la page)** : LINK variable de cercle **PROG** (`LV_PROG`, ajoutée à la fin de LK_V,
groupe SCALE : onglet Rhythms) ; page MODULATION : la vague défile vers une barre à gauche, le point sur la barre (`waveDots`,
comme la machine) ; S&H/SLEW acceptent les phases négatives. Vérifié Chrome headless (?demo + op 27).
LOCKS refaits en v0.48 (7 verrous
= les dés : RHYTHM LENGTH VELOCITY CHANCE PITCH THROWS SOUND ; bits 1 2 32 gardés, anciens 4 8 16 64 relus LEN CHANCE SOUND
THROWS) ; UPDATE (OCT− + OCT+ 5 s) seulement s'ils sont tenus SEULS (main.c `combo`, pas testable dans l'émulateur).
Tout ce qui précède est codé et testé **dans l'émulateur / Chrome headless**. Romain a validé sur sa FM-1 : LFO fluide (v0.42),
son USB dans la page (v0.44). **Pas encore vérifié sur la FM-1** : économies CPU (v0.41), tirages sauvés + PROG + LEN, banque C,
fichier patch entier, MIXER de la page, MIDI LEARN (BCR32), TRS MIDI (câble en cause, en pause).

## Feuille de route vers la 1.0 (proposée à Romain le 10/11 ; ordre à confirmer avec lui)
1. **Tests sur la FM-1** (le plus important) : liste FAITE (10/11, 44 tests, Sheet https://claude.ai/artifact/4wMzoCU4XtT5LgPXGqZvES ;
   la relire avant de coder : ses lignes « Problème » = le travail suivant ; **onglet « v0.72 » = session guidée de 20 tests : 19/19 OK** (21/11 : jam 30 min RAS ; test 19 BCR32 abandonné par Romain,
   MIDI LEARN à essayer plus tard avec un autre contrôleur)) ;
   relever « nnF xxMS » et le % CPU avec filtre + comp + dist + delay + reverb ; longues jams sans plantage ni perte de scène
   (extinctions au milieu) ; sauver/charger A B C ; patch entier aller-retour ; MIDI LEARN avec le BCR32.
2. **CPU si coupures encore** : moteurs ~28 %, MASTER FILTER 15 %, rev_hall 7 % (profil navigateur) ; pistes : reverb sautée
   quand vide, filtre moins cher à son identique, dessin sur le 2e cœur.
3. ~~Compatibilité des autres FM-1~~ **FAIT v0.47** : Felucca (à jour au 04/11) n'accepte que 0x856014 + 0xB36014, nous pareil.
   Puce inconnue → écran « UNKNOWN FLASH 0x… » 6 s au démarrage, ligne dans ABOUT, « USB UPDATE OFF: UBOOT » au lieu du
   silence, outil de secours qui affiche l'ID (`flash_unknown`/`flash_jedec` dans ui_menu.c). Écran de démarrage pas vu en vrai.
4. **Sortie GitHub** : FAIT (10/11) : `build.py --release X.Y` garde `FM-1_900` (Felucca mettait FM-1_9XY, refusé par
   make_install) → `alter-X.Y.fwsc` + dossier release ; essai à chaque push (firmware.yml, `--release 1.0-ci`) ; brouillon
   `docs/RELEASE-NOTES.md` ; retour M-VAVE = lien The Firmware Hub sur la page d'installation (déjà là).
   `main` rattrapé le 10/11 (avance rapide). 12/11 : notes de version complétées (Live safety, Known limits), README statut
   v0.7x, message à Leo rédigé (Romain l'envoie). RESTE : la Release v1.0 **après** le test d'installation du Hub.
   **The Firmware Hub (21/11, v0.79)** : https://thefirmwarehub.com/submit/ ; identité `FM-1_956` (depuis v1.01) ; `fmhub.json` à la racine
   (kinds groove, image `assets/fmhub.png` **1024×1024** = l’écran PLAY redessiné en vecteur, coupé DAY | NIGHT, T d’ALTER sur la coupure (Romain 24/11 ; source `tools/alter/hub_card/screen_card_split.py` qui importe `screen_card.py` → HTML, positions du titre mesurées dans le navigateur → SVG, rendu Playwright + polices Cinzel/Space Grotesk/JetBrains Mono du dépôt google/fonts, PNG 256 couleurs pour rester < 300 Ko) ; **le Hub n'accepte que du carré** 240..1024, ≤ 300 Ko (le 1024×512 a été refusé ; Felucca 1200×600 = fiche gérée par le Hub) ; changer l'image = commit sur main puis merge main dans etape-3d; liens play/editor/guide) ; pas de fichier son dans le dépôt.
   Test d'installation OK (21/11, v0.79) ; Release v1.0 publiée (tag v1.0, identité 929 = prise !) → v1.01 (956) ;
   le tag ne peut pas être poussé d'ici : Romain (ou Claude in Chrome, connecté) crée la Release sur github.com
   (releases/new?tag=vX&target=main), firmware.yml remplit titre, notes et fichiers (`--release` accepte X.YY depuis v1.01).
   **Release v1.01 publiée (22/11, FM-1_956, alter-1.01.fwsc)** ; formulaire du Hub rempli dans Chrome, envoi à faire (email).
   **Miniature du Hub (22/11, Romain : C « le glitch »)** : `assets/fmhub.png` 1024×1024 dessinée (source `tools/alter/hub_card/`) ;
   poussée seule sur `main` avec l'accord de Romain (le Hub lit `main`), puis main fusionné dans etape-3d.
5. **Documentation** : README réécrit pour ALTER + `docs/MANUAL.md` (anglais, 17 sections, d'après guide.html + le code)
   FAITS le 10/11 (v0.47). À tenir à jour avec guide.html. Reste : notes de version ; vidéo/audio de jam (Romain).
6. ~~Ménage~~ **FAIT v0.69** ; filet du plantage **FAIT v0.72** (CPU METER, ABOUT, textes écran déjà en anglais).
7. **Légal / politesse** : GPL + ABOUT déjà OK ; note sur l'aide de l'IA (comme Felucca) ; « inspiré de Basimilus », sans
   laisser croire à un lien avec Noise Engineering ; prévenir Leo Kuroshita (Felucca) avant l'annonce ; Issues GitHub ouvertes.

## Idées (après la 1.0, si Romain le demande)
~~Macro~~ (v0.77) ; ~~LEARN dans la page compagnon~~ (v0.76) ; DENSITY/ROT continus ; ~~PROG + vague LFO dans la page~~ (v0.78) ;
MACRO dans la page compagnon. (SIDECHAIN et SONG A B C : dans la liste v1.2.)
