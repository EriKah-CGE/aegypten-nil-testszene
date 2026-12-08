# Fremde Modelle, Texturen und Himmel

Alles, was nicht in diesem Projekt selbst erzeugt wurde. Sketchfab-Modelle nur mit CC0 oder CC BY.
Epoche der Szene: Altes Reich, um 2500 v. Chr., Bauerndorf am Nil (Regeln in `CLAUDE.md`).

## Modelle

| Titel | Verwendung | Urheber | Link | Lizenz | Epochenprüfung |
|---|---|---|---|---|---|
| Realistic HD Date palm (13/78) | Dattelpalmen: Wedel, Dattelrispen, Stamm- und Kronentextur (als Blattkarten neu zusammengesetzt) | PlantCatalog | https://sketchfab.com/3d-models/f59f6acc24bd42e5a5d59fc0a5ec686b | CC BY 4.0 | Echte Dattelpalme (Phoenix dactylifera) mit hängenden Dattelrispen; im Alten Ägypten verbreitet und auf der Erlaubt-Liste. |
| Acacia tree | Akazien (nah vollständig, fern vereinfacht) | evolveduk | https://sketchfab.com/3d-models/acacia-tree-bb14c2bb679b4d0bb1c578a27e2ddabf | CC BY 4.0 | Schirmakazie (Gattung Acacia/Vachellia), im Niltal heimisch und auf der Erlaubt-Liste; reiner Baum ohne Gegenstände. |
| Wheat – FREE | Ähren für die Emmer-Bildtafeln (Felder) | Yaroslav Karas | https://sketchfab.com/3d-models/wheat-free-ddff74ac0661414a9478bd4d7581c854 | CC BY 4.0 | Begrannte Weizenähren; Emmer ist eine begrannte Weizenart und auf der Erlaubt-Liste. Verwendet nur als Ähren auf selbst gebauten Halmen. |
| Animated Realistic Goat – 3D Animal Model | zwei Ziegen im Pferch (Bewegung „idle“, Farbe in einen Atlas 1024 px gebacken) | AnimalMesh 3D | https://sketchfab.com/3d-models/animated-realistic-goat-3d-animal-model-e31e71adf1ee44bfbef6495b6d3e5462 | CC BY 4.0 | Hausziege mit kurzem Fell, ohne Halsband oder Glocke; Ziegen sind im Alten Reich belegt und auf der Erlaubt-Liste. |
| Animated Realistic Donkey – 3D Animal Model | Esel im Pferch (Bewegungen „grazing“ und „idle“, Atlas 1024 px) | AnimalMesh 3D | https://sketchfab.com/3d-models/animated-realistic-donkey-3d-animal-model-32ce1c2f276a4e27bb26b8bb99439bb7 | CC BY 4.0 | Grauer Hausesel ohne Sattel und Zaumzeug (die Variante mit modernem Sattel wurde nicht genommen); Esel sind im Alten Reich das wichtigste Lasttier und auf der Erlaubt-Liste. |
| Double Ox walk | zwei Rinder am Pflug (Jahreszeit Peret): EIN Rind übernommen, zweimal aufgestellt; feste Standhaltung aus der Laufbewegung, eigenes kleines Skelett (Kopf und Schwanz bewegen sich), Atlas 1024 px, 8.500 Dreiecke (`blender/scripts/rinder.py`) | Bazsi1986 | https://sketchfab.com/3d-models/double-ox-walk-5692c6029ceb48e692c009cc5401865e | CC BY 4.0 | Langhörnige Rinder ohne Höcker mit leierförmigen Hörnern, wie auf Grabbildern des Alten Reichs; das moderne Geschirr des Modells (Rahmenjoch, schwarze Riemen, Metallring, Schnallen, Schäkel, Kette und alle Metallteile) ist vollständig entfernt. Das Hornjoch ist selbst gebaut (siehe unten). |
| Grass Medium 02 | Grasbüschel (als Bildtafeln gerendert) | Rico Cilliers | https://polyhaven.com/a/grass_medium_02 | CC0 | Gewöhnliches Wildgras ohne erkennbare Art, keine Blüten, keine Gegenstände; zeitlos. |

## Figuren (MakeHuman / MPFB)

Werkzeug: MPFB 2.0.17 (MakeHuman für Blender, GPL; das Werkzeug wird nicht weitergegeben, erzeugte Figuren sind frei).
Grundpaket „makehuman_system_assets“, https://static.makehumancommunity.org/assets/assetpacks/makehuman_system_assets.html.
Kleidung (Schurz, Gürtel, Kleid mit Trägern) und Gegenstände (Holzsichel mit Feuersteinzähnen, Läuferstein des
Reibsteins in Nebets Händen, zusammengerafftes Fischernetz aus Pflanzenfaser mit Senksteinen in Idus Hand) sind selbst
gebaut (`blender/scripts/figuren.py`). Epochenprüfung: Sichel aus Holz und Feuerstein, Reibstein mit Läufer (keine
Drehmühle), Netz aus Pflanzenfaser mit Steingewichten; alles im Alten Reich belegt, kein Metall.

| Titel | Verwendung | Urheber | Link | Lizenz | Epochenprüfung |
|---|---|---|---|---|---|
| MakeHuman-Grundkörper (Basemesh) mit Skelett „game_engine“ | Körper und Skelett aller Figuren (ausgedünnt) | MakeHuman-Team (Data Collection AB) | https://www.makehumancommunity.org | CC0 | Neutraler menschlicher Körper ohne Kleidung oder Schmuck; Körperbau, Alter und Hautfarbe eingestellt. |
| Haut „middleage_african_male“ | Haut von Kai (etwas aufgehellt und wärmer) | MakeHuman-Team | wie oben | CC0 | Braune Haut ohne Tätowierung oder Schmuck; passt zur Regel „Hautfarbe braun“. |
| Haut „middleage_african_female“ | Haut von Nebet (etwas aufgehellt und wärmer) | MakeHuman-Team | wie oben | CC0 | Braune Haut ohne Tätowierung oder Schmuck. |
| Haut „old_african_male“ | Haut von Idu (älterer Mann, Falten) | MakeHuman-Team | wie oben | CC0 | Braune, faltige Haut ohne Schmuck. |
| Haar „short02“ | kurzes Haar von Kai (dunkel) und Idu (dunkel mit grauen Strähnen) | MakeHuman-Team | wie oben | CC0 | Kurzes, ungeordnetes Haar ohne Frisurmode der Neuzeit; umgefärbt. |
| Haar „long01“ | Nebets Haar, auf Schulterlänge gerade abgeschnitten | MakeHuman-Team | wie oben | CC0 | Glattes Haar mit Mittelscheitel; gekürzt entspricht es Frauendarstellungen des Alten Reichs. |
| Brauen „eyebrow001“, „eyebrow006“, „eyebrow010“, Augen „low-poly“/„brown“ | Gesichter | MakeHuman-Team | wie oben | CC0 | Natürliche Brauen und braune Augen; zeitlos. |


Die Zeitdrohne („Heute wissen wir“) ist selbst in Blender gebaut und als Bild gerendert (`blender/figuren/drohne.blend`).
Epochenprüfung: bewusst ein Gerät der Gegenwart, das nur am Bildrand erscheint und nie im Dorf; es steht für die
Ebene „Heute wissen wir“.

Dreschplatz (selbst gebaut, `dorf.py`): zwei kurze Worfelkellen aus hellem Holz und eine Holzgabel mit drei Zinken.
Epochenprüfung: Worfelkellen (paarweise benutzte Holzschaufeln) und Holzgabeln sind in Grabbildern des Alten Reichs beim
Dreschen und Worfeln dargestellt; kein Metall. Reibstein und Läufer aus Granit (selbst erzeugte Textur).

Pflug und Hornjoch (selbst gebaut, `pflanzen.py`, `pflug_template`): hölzerner Hakenpflug mit Schar, zwei Griffen
(Sterzen) und langer Deichsel; Hornjoch als gerader Holzbalken quer vor den Hörnern beider Rinder, mit hellen Stricken an
den Hörnern festgebunden, die Deichsel mit Stricken an der Mitte des Balkens. Epochenprüfung: Grabbilder des Alten Reichs
zeigen Rinderpaare mit einem an den Hörnern festgebundenen Balken vor einem hölzernen Hakenpflug; kein Metall, kein Rad,
kein Leder mit Schnallen. Kais Hacke (Achet, `figuren.py`): Stiel und Blatt aus Holz im spitzen Winkel, mit Strick verbunden.

Fundstücke „Heute wissen wir“ (selbst gebaut, `build_scene.py`): zwei geflochtene Körbe mit Nilerde und Wüstensand,
Holzpfahl mit eingeritzten Flutmarken, Fußgängerbrücke über den Kanal aus zwei Baumstämmen mit Querbohlen
(Holz, ohne Metall und Geländer). Epochenprüfung: Körbe erlaubt; die Flutstände wurden im Alten Reich Jahr für Jahr
festgehalten (Annalen, Palermostein), ein einfacher Holzpfahl ist eine vorsichtige Darstellung (die steinernen
Nilmesser sind jünger).

**Kapitel 2 „Wer hat das Sagen?“ (Abschnitt A):** keine fremden Modelle. Seni (Feldmesser) und Meru (Schreiber) aus
denselben MakeHuman-Grundpaketen wie oben (Häute „middleage_african_male“ bzw. „young_african_male“, Haar „short02“,
Brauen „eyebrow004“/„eyebrow010“, alle CC0). Selbst gebaut (`figuren.py`, `requisiten_k2.py`):
- Amtsstab (gerader Holzstab) und Seilrolle; Messseil aus Pflanzenfaser mit Knoten in gleichen Abständen, zwei
  Holzpflöcke. Epochenprüfung: Feldvermessung mit geknotetem Seil („Seilspanner“) ist in Ägypten belegt, die
  Grabbilder mit Messseil sind jünger (Neues Reich), das Verfahren gilt aber schon für das Alte Reich; kein Metall.
- Grenzstein aus Kalkstein, roh behauen, **ohne Zeichen** (keine Schrift, damit keine falsche Hieroglyphe).
- Schreibplatz: Schilfmatte, Schreibpalette aus Holz mit schwarzer und roter Farbmulde und Binse, Wassernapf aus Ton,
  Papyrusrolle auf dem Schoß, Binse hinter dem Ohr; Hohlmaß aus Holz und zwei geflochtene Körbe. Epochenprüfung:
  Palette mit zwei Mulden, Binse und Wassernapf zeigt die Schreiberstatue im Louvre (Altes Reich, 4. oder 5. Dynastie); der
  Schneidersitz folgt ihr. Kornmaße und Körbe sind in Grabbildern des Alten Reichs beim Abmessen der Ernte dargestellt.
- Tonsiegel mit Schnur am Kornspeicher, ohne lesbares Zeichen. Epochenprüfung: Tonverschlüsse mit Siegelabdruck an
  Türen und Behältern sind seit der Frühzeit belegt.

**Kapitel 2, Abschnitt B (Halle des Wesirs):** keine fremden Modelle.

| Titel | Verwendung | Urheber | Link | Lizenz | Epochenprüfung |
|---|---|---|---|---|---|
| Haar „bob02“ (MakeHuman-Grundpaket) | Perücke des Wesirs Iunu: gerade geschnitten, fast schwarz umgefärbt | MakeHuman-Team | https://www.makehumancommunity.org | CC0 | Glatte, gerade geschnittene Perücke, wie sie Beamte des Alten Reichs auf Statuen und Reliefs tragen; kein Königskopftuch, keine Krone. |
| Haut „middleage_african_male“, Brauen „eyebrow006“/„eyebrow002“ | Iunu und Hesi | MakeHuman-Team | wie oben | CC0 | Braune Haut ohne Schmuck; Hesi ist kahl geschoren wie Priester auf Darstellungen des Alten Reichs. |
| Foto „Le Scribe accroupi - Musée du Louvre Antiquités égyptiennes E 3023.jpg“ | Bild im Datenfund H7 (`public/bilder/schreiberstatue.webp`, 917 × 1024 px) | Shonagon (Wikimedia Commons) | https://commons.wikimedia.org/wiki/File:Le_Scribe_accroupi_-_Mus%C3%A9e_du_Louvre_Antiquit%C3%A9s_%C3%A9gyptiennes_E_3023.jpg | CC0 | Echtes Fundstück aus dem Alten Reich (4. oder 5. Dynastie); gehört zur Ebene „Heute wissen wir“ und erscheint nur im Datenfund, nicht in der Welt. |

Selbst gebaut (`blender/scripts/halle.py`, `tools/halle_texturen.py`, `figuren.py`):
- Halle aus Lehmziegeln mit Kalkputz, Flachdach aus Palmstämmen und Schilfmatten, hohe Fensterschlitze mit Steinpfosten,
  Holzsäulen auf Steinbasen, Podest mit zwei Stufen, Regal mit Papyrusrollen, Truhen und Tonkrügen, Holzbank, Schilfmatten,
  Hof mit Lehmmauern. Epochenprüfung: Flachdach, Lehmziegel, Holzsäulen und Fensterschlitze unter der Decke entsprechen
  Wohn- und Amtsbauten des Alten Reichs; keine Kuppel, kein Bogen, keine griechischen oder römischen Säulen.
- Stuhl mit Tierbeinen (Stierbeine aus Holz) und Wesirstab (gerader Holzstab). Epochenprüfung: Stühle mit Tierbeinen sind
  aus Gräbern des Alten Reichs bekannt (zum Beispiel Grabausstattung der Hetepheres) und auf Reliefs dargestellt.
- Breiter Halskragen aus blauen und grünen Perlen, ohne Gold (Iunu), und Pantherfell über der Schulter (Hesi). Epochenprüfung: Breitkragen tragen hohe Beamte auf
  Statuen des Alten Reichs; das Pantherfell ist die Amtstracht des Sem-Priesters, schon im Alten Reich dargestellt. Das Fell
  ist selbst gemalt (Rosetten), kein Foto.
- Wandbild (`tools/halle_texturen.py`, Abgabe von Getreide): eine große Figur mit Stab (Wesir), daneben kleine Bauern mit
  Körben und Säcken in zwei Bildstreifen, Kornhaufen, Farbband. Epochenprüfung: Bedeutungsgröße und Bildstreifen wie in
  Gräbern des Alten Reichs; **ohne Schrift**, ohne Königskopftuch und ohne Krone.

**Kapitel 2 neu, Schritt N (Hauptstadt: Hafen und Werkstatthof):** keine fremden Modelle. Satit, Neferu, Ankhu, Pepi,
Nachti, Eset und der Träger aus denselben MakeHuman-Grundpaketen (Häute „middleage_african_male/female“,
„young_african_male“, Haar „short02“ bzw. „long01“ (Eset, schulterlang geschnitten), Brauen „eyebrow001/002/004/006/010“,
alle CC0); Satit mit selbst gebautem Kopftuch. Alles andere selbst gebaut (`blender/scripts/stadt.py`,
`figuren_k2.py`); Texturen aus dem Projekt (Lehmputz, Ziegel, Boden) und der neue Sockelstreifen (`stadtsockel`,
selbst berechnet). Epochenprüfung je Gegenstand:
- Weiße Mauer mit Nischen und Torbau mit geradem Holzsturz (kein Bogen): Nischenfassade wie an Königsbauten der Frühzeit
  und des Alten Reichs; „Weiße Mauern“ = Name von Memphis (H6).
- Reihe großer Kuppelspeicher auf einem Sockel mit Treppe, Luken und Tonsiegeln: Speicherreihen aus Grabbildern und
  Modellen bekannt; Tonverschlüsse seit der Frühzeit belegt.
- Anlegestelle aus Holz mit Pfahlreihe, zwei Papyrusboote, ein Lastschiff aus Holz mit eingerolltem Rechtecksegel und zwei Steuerrudern
  am Heck (erlaubt laut CLAUDE.md); Kornsäcke aus Leinen und Tonkrüge am Ufer (Grabreliefs, z. B. Ti).
- Markt mit Tüchern auf dem Boden, Körben mit Zwiebeln, Lauch, Feigen, Fisch, Krügen und Stoffballen; Tauschhandel ohne
  Münzen (Grab des Niankhchnum und Chnumhotep, 5. Dynastie). Händlerin Eset laut Konzept (in diesen Szenen handeln
  überwiegend Männer, vertretbar).
- Bäckerei: Teigtrog, Reibstein (keine Drehmühle), kegelförmige Brotformen in der Glut, Bierkrüge mit Lehmstopfen
  (Reliefs des Ti, Bäckereien bei Giseh).
- Töpferei: niedrige, von Hand gedrehte Scheibe (keine Fußscheibe), Reihen trocknender Krüge, hoher Lehmofen (Ti).
- Tischlerei: Brett an einen Pfosten geschnürt, Kupfersäge, Dechsel, Meißel, Bogenbohrer, halbfertige Truhe und Stuhl, Bretter (Ti,
  Möbel der Hetepheres); kein Eisen.
- Goldschmiede: Glutbecken mit Tiegel, Blasrohre mit Tondüse, Waage mit Steingewichten, Gussformen (Reliefs des
  Mereruka und Ti); Pepi trägt keinen Schmuck.
- Aufseher Nachti mit Stab auf einer Lehmziegel-Erhöhung (Arbeitsszenen; Erhöhung als Spielhilfe), Tisch mit Krug und
  kegelförmigen Broten als Lohn (H9; Brot und Bier als Lohn in Listen der Arbeitersiedlung Giseh).
- Vorhalle mit vier eckigen Pfeilern (wie Taltempel des Chephren), keine runden Säulen; Schattendächer aus Matten auf
  Holzpfosten; Dattelpalmen mit Rispen; ferne Stadt aus Lehmziegelhäusern mit Flachdach, eine glatte Pyramide aus
  hellem Kalkstein weit im Südwesten (Giseh und Sakkara liegen westlich der Hauptstadt).
- Bilder der Personen für die Pyramide (`public/bilder/personen/*.webp`): selbst gerendert aus den Figuren.

Nicht verwendet: das Zusatzpaket „faceunits01“ (Gesichtsformen), weil auf seiner Seite keine Lizenz angegeben ist.
Das Blinzeln ist selbst gebaut.

## Texturen und Himmel

| Titel | Verwendung | Urheber | Link | Lizenz | Epochenprüfung |
|---|---|---|---|---|---|
| Quarry 01 (Pure Sky) | Himmel (HDRI) | Jarod Guest, Sergej Majboroda | https://polyhaven.com/a/quarry_01_puresky | CC0 | Reiner Himmel ohne Landschaft, Bauwerke oder Gegenstände; zeitlos. |
| Marble Cliff 03 | Fels der fernen Wüstenhänge | Amal Kumar | https://polyhaven.com/a/marble_cliff_03 | CC0 | Natürlicher geschichteter Fels, nur als Oberfläche; zeitlos. |
| Sand 01 | Boden: Wüstensand (einziger rot-gelber Boden) | Rob Tuytel | https://polyhaven.com/a/sand_01 | CC0 | Natürlicher, festgetretener Sand; keine Spuren von Rädern oder Gegenständen. |
| Mud Cracked Dry Riverbed 002 | Boden: rissiger Schlamm in Senken, am Kanal und am Ufer, graubraun umgefärbt | Poly Haven | https://polyhaven.com/a/mud_cracked_dry_riverbed_002 | CC0 | Rissiger, getrockneter Flussschlamm ohne Spuren oder Gegenstände; zeitlos. |
| Dry Mud Field 001 | Boden: festgetretene, staubige Erde (Hof, Wege, Dämme), graubraun umgefärbt | Rico Cilliers, Rob Tuytel | https://polyhaven.com/a/dry_mud_field_001 | CC0 | Trockene, festgetretene Erde. Die Beschreibung nennt „subtle track marks“; in der verwendeten Kachelgröße sind keine Rad- oder Reifenspuren erkennbar. |
| Farm Soil | Boden: Ackerboden im Feld; auch Grundlage der selbst gemalten Stoppeltextur | Amal Kumar | https://polyhaven.com/a/farm_soil | CC0 | Krümelige, dunkle Erde wie Nilschlamm auf dem Feld; zeitlos. |

## Ton (Kapitel 1 Abschnitt E, Kapitel 2 Abschnitt C)

Erzeugt mit ElevenLabs über das Konto des Nutzers (Text-to-Speech `eleven_multilingual_v2`, Sound Effects).
Stimmen aus der Stimmenliste des Kontos; Einstellungen und IDs in `docs/kapitel1/abschnitt_E/bericht.md` und
`docs/kapitel2/abschnitt_C/bericht.md`.

| Titel | Verwendung | Urheber | Lizenz | Epochenprüfung |
|---|---|---|---|---|
| Stimme „Hans – Deep Warm German“ (43H9TfBpRZiNdzjX9Acg) | Kai, K1 bis K11 | ElevenLabs-Stimmenbibliothek | Nutzung nach den ElevenLabs-Bedingungen des Kontos | Nur gesprochener Text aus `kapitel1.json`, keine Musik, keine modernen Geräusche. |
| Stimme „Mona – Warm Alto-Voice, Calm & Friendly“ (sa2Ndyhs1V7h8EXKT9mV) | Nebet, N1 bis N7 (N7 je Jahreszeit) | ElevenLabs-Stimmenbibliothek | wie oben | wie oben |
| Stimme „Klaus“ (emaquQTrA3oQcKQqyEHg) | Idu, I1 bis I5 (I5 je Jahreszeit; seit 02.12.2026, vorher „Heribert deutsch“) | im ElevenLabs-Konto erzeugte Stimme | wie oben | wie oben |
| Stimme „Clemens Hartmann 4 – Breaking News“ (gnF5qCDI1EmWwqRYMHxn) | Seni, S1 bis S4 | ElevenLabs-Stimmenbibliothek | wie oben | Nur gesprochener Text aus `kapitel2.json`. |
| Stimme „Lennard – Warm & Trustworthy“ (HNYELfQMgCeL9N0RGyxo) | Meru, M1 bis M8 | ElevenLabs-Stimmenbibliothek | wie oben | wie oben |
| Stimme „Vitali – Deep German Narrator“ (NncRzVbOpx5d3mnv8Ss4) | Iunu, W1 bis W4 | ElevenLabs-Stimmenbibliothek | wie oben | wie oben |
| Stimme „Richard“ (YD1c4fsz9cn8S3rlDqYu) | Hesi, P1 bis P3 | ElevenLabs-Stimmenbibliothek | wie oben | wie oben |
| Stimme „Pauli – authentic & optimistic“ (S87WJpstXs0Ge2ukRiXJ) | Satit, B1 bis B3 (seit 08.12.2026, Schritt T) | ElevenLabs-Stimmenbibliothek | wie oben | wie oben |
| Stimme „Daniel – Warm & deep male voice“ (lGyV3dMVqInrWSRAnaaq) | Neferu, T1 bis T3 | ElevenLabs-Stimmenbibliothek | wie oben | wie oben |
| Stimme „Markus Kästler – Rich, Masculine & Confident“ (AbeORHEnJy68TSXZpg3m) | Ankhu, Z1 bis Z3 | ElevenLabs-Stimmenbibliothek | wie oben | wie oben |
| Stimme „Heribert deutsch“ (yR6YPi6ytQSGBZ0uKFQl) | Pepi, G1 bis G3 (bis 02.12.2026 Idu) | ElevenLabs-Stimmenbibliothek | wie oben | wie oben |
| Stimme „Russell – Steady, Natural and Direct“ (dT6sKgPdhCdttFiM2eHs) | Nachti, A1 bis A3 | ElevenLabs-Stimmenbibliothek | wie oben | wie oben |
| Stimme „ENNIAH – Friendly & Motivating“ (WHaUUVTDq47Yqc9aDbkH) | Eset, E1 bis E3 | ElevenLabs-Stimmenbibliothek | wie oben | wie oben |
| Stimme „Anneke – German Non-Fiction Educational“ (m1xJVQ4AuvhAWXoSQdeA) | Datenfunde H1 bis H9, Einleitungen EIN1 und EIN2 | ElevenLabs-Stimmenbibliothek | wie oben | Erzählstimme der Gegenwart („Heute wissen wir“), darf modern klingen. |
| Wasser, ruhiger Strom (`public/audio/wasser.mp3`, seit 07.12.2026) | Umgebung, Schleife 64 s | ElevenLabs Sound Effects (zwei Proben: gleichmäßiges Flussrauschen, sanftes Anschwappen am Schilf), zusammengesetzt mit `tools/wasser_neu.py` | wie oben | Breiter, langsamer Fluss mit Schilfufer; kein Motor, keine Stimmen, keine Maschinen, kein Plätschern eines Bachs (gemessen: kaum Energie über 2 kHz, keine schnellen Spitzen). Die frühere Fassung (23 s, Wellen am Ufer) liegt nur noch zum Vergleich in `docs/kapitel1/abschnitt_F/proben/`. |
| Leichter Wind (`public/audio/wind.mp3`) | Umgebung, Schleife 19 s; in der Halle allein, leiser und gedämpft | wie oben | wie oben | Wind in Schilf und Palmblättern; zeitlos. |
| Vögel (`public/audio/voegel.mp3`) | Umgebung, Schleife 37 s, einzelne Rufe locker verteilt | wie oben | wie oben | Beschrieben als kleine Singvögel in Palmen, ausdrücklich ohne Hahn und ohne Hühner (Hühner sind im Alten Reich nicht erlaubt). Nur maschinell geprüft, nicht von Menschen abgehört: bitte in der Hörprobe gegenhören. |
| Piepen der Zeitdrohne | Signal | im Browser erzeugt (`Ton.piep`) | – | Bedienelement der Gegenwart, gehört nicht zur Zeit. |

## Selbst erzeugt

Die Nil-Tamariske ist aus selbst gezeichneten Zweigkarten gebaut (`tools/kulisse_texturen.py`, ersetzt das frühere
Modell „French tamarisk“ von PlantCatalog), ebenso die fernen Getreidefelder (Feldseite, Feldoberseite).
Papyrus (dreikantiger, blattloser Stängel mit Dolde) und Schilfrohr (Halme, Blätter, Rispe) sind in Blender
nachgebildet und auf Blattkarten gerendert, weil auf Sketchfab und Poly Haven kein passendes Modell zu finden war
(`blender/scripts/pflanzen_karten.py`). Alle übrigen Modelle und Texturen entstehen per Skript in diesem Projekt
(`blender/scripts/build_scene.py`, `blender/scripts/pflanzen.py`, `tools/make_textures.py`,
`tools/requisiten_texturen.py`: Ton, Garbenhalme, Ähren, Papyrusbündel des Boots, Seil, Fischernetz).
