<!-- Markdown comments are html ones -->

# Problemes G30 i G50 #

Mecànica: Curs 2026-27 Q1 (Tardor)

<!--
![pissarra](pissarra.jpg)
-->

[Grau en Enginyeria en Tecnologies Industrials](https://etseib.upc.edu/ca/estudis/graus/fitxa-geti)  
[Dep. d'Enginyeria Mecànica](https://em.upc.edu/ca), [UPC-BarcelonaTech](http://www.upc.edu)

Benvinguts! En aquesta pàgina hi trobareu material relatiu als grups G30 i G50 de problemes de Mecànica: els exercicis que farem, resolucions, un FAQ, el formulari oficial, abreviacions que utilitzo, o transparències de classe quan calguin, entre d'altres. És ESSENCIAL que treballeu els exercicis per la vostra banda abans de consultar les solucions aquí penjades.


[Full informatiu](full_informatiu.pdf) - [Bones pràctiques](bones_practiques.pdf) - [Enunciats cinemàtica](https://atenea.upc.edu/pluginfile.php/7097793/mod_resource/content/28/2026-27%20QT%20Material%20pre-parcials.pdf) i [dinàmica](https://atenea.upc.edu/pluginfile.php/7097794/mod_resource/content/31/2026-27%20QT%20Material%20post-parcials%20-%20estudiants.pdf)

## Índex

[Wikimec](https://mec.etseib.upc.edu) - [FAQ](faqp.html) - [Formulari](formulari.pdf) - [Abreviacions](abreviacions.pdf) 

<!-- 
- [Catàleg forces](cataleg-forces.pdf)
-->



| Preparcials | Postparcials |
| ----------  | ------------ |
| [2P: Bases i derivació analítica](#2p-bases-i-derivació-analítica) | [8P: Molles i amortidors + Enllaç PS](#8p-molles-i-amortidors-i-enllaç-partícula-superfície) |
| [3P: Derivació + Angles d'Euler](#3p-derivació--angles-deuler)  | [9P: Oscil·lacions i punts d'equilibri](#9p-oscillacions-i-punts-dequilibri)   |
| [4P: Composició de moviments](#4p-composició-de-moviments) | [10P: Geometria de masses](#10p-geometria-de-masses) |
| [5P: CSR 3D](#5p-cinemàtica-del-sòlid-rígid-3d)        | [11P: Teoremes vectorials I](#11p-teoremes-vectorials-i) |
| [6P: CSR 2D + Cinemàtica de vehicles](#6p-csr-2d--cinemàtica-de-vehicles)                    | [12P: Teoremes vectorials II](#12p-teoremes-vectorials-ii) |
| [7P: Exercicis globals de cinemàtica](#7p-exercicis-globals-de-cinemàtica) | [14P: Teoremes vectorials III](#14p-teoremes-vectorials-iii) |
| Examen Parcial: 27 octubre, 11:00   | [15P: Teoremes vectorials IV](#15p-teoremes-vectorials-iv) |


**Aclariment:** Tal com hem numerat les sessions (vegeu "Planificació docent" al [full informatiu](full_informatiu.pdf)), aquest quadrimestre no hi haurà sessions 1P ni 13P, però el contingut del curs és anàleg al de cursos anteriors, amb l'excepció que aquest quadrimestre no fem dinàmica en referències no galileanes.

## Recomanacions

Abans de cada sessió:

1. Estudieu bé la teoria impartida aquella setmana.
2. Llegiu amb cura els enunciats, entenent com es mou el sistema.
2. Intenteu resoldre les parts que pugueu.

<!-- 
Durant la sessió:

1. Preneu apunts breus.
2. Pregunteu dubtes que us sorgeixin. 
-->

Després de la sessió: 
1. Refeu els exercicis vosaltres, entenent-los a fons.
2. Resoleu els apartats que s'hagin deixat com a deures.
3. Contrasteu les vostres solucions amb les penjades.
4. Feu el treball autònom que es proposa a Atenea.


## 2P: Bases i derivació analítica

[Solucions 2P](problemes/2P_sols.pdf) - Conté la teoria de derivació analítica i solucions als exercicis de la sessió 2P.

[Repàs del producte vectorial](problemes/producte_vectorial.pdf)

[Exercicis extra de l'antena telescòpica](problemes/2P_extra.pdf) - Feu-los per reforçar tots els conceptes vistos fins ara, i en particular els de posició, orientació, diagrama de moviments relatius, i derivació temporal (geomètrica o analítica).



## 3P: Derivació + angles d'Euler

Recomanació: Estudieu a fons la [teoria de rotacions d'Euler](https://mec.etseib.upc.edu/ca/index.php?title=C1._Configuraci%C3%B3_d%27un_sistema_mec%C3%A0nic#C1.4_Orientaci%C3%B3_d'un_s%C3%B2lid_r%C3%ADgid_amb_moviment_a_l'espai:~:text=Rotacions-,d%27Euler,-Les%20rotacions%20d%E2%80%99Euler) de Wikimec.

[Solucions 3P](problemes/3P_sols.pdf) - Actualitzat 29/09/2026, 14:05.

Quan hagueu consolidat [3P_sols.pdf](problemes/3P_sols.pdf), feu [aquests exercicis extra d'angles d'Euler](problemes/3P_extra.pdf). Mostren que la derivada analítica pot ser traïdora. Us caldrà tenir clara la [distinció entre vector general i vector particularitzat](problemes/3P_foto_peli.pdf), que ja s'ha treballat a teoria, però que repassarem a problemes la setmana vinent.

Vídeos:
* [Moviment del bloc sobre semicilindre](https://youtu.be/tAMvFMHxPk0).
* [Pilotatge amb línia de control](https://www.youtube.com/watch?v=wZavLFRsMHg&t=179s).
* Angles d'Euler [al giroscopi](https://www.youtube.com/watch?v=ON0VWB34Dso) i en [una roda](https://www.youtube.com/watch?v=EGT6BGDy-hw).

## 4P: Composició de moviments

[Solucions 4P](problemes/4P_sols.pdf) + [Diapositives de 4P](problemes/4P_slides.pdf)

[Solució a l'exercici de la sínia de la sessió 4T](problemes/4T_sinia.pdf) - Al G50 no es va poder fer. Feu-lo: és molt aclaridor! En aquest exercici, molts dieu que la cabina gira respecte del terra, però no és cert. La cabina només es trasllada respecte T, ja que manté el sostre paral·lel a T (si negligim les petites oscil·lacions que la cabina pugui tenir). Es diu que la cabina fa una **translació circular** (vegeu Exemple C2-6.4 de Wikimec, "Moviment d'una sínia"). Conseqüència: la trajectòria de qualsevol punt P de la cabina és la mateixa que la de Q, però traslladada amb el vector QP, que és constant. Per tant [tots els punts de la cabina tenen la mateixa velocitat respecte de T](problemes/4P_sinia.pdf) (la de Q). Això implica que la velocitat d'arrossegament de qualsevol punt P de la cabina és igual a la velocitat absoluta de Q.

[Exercicis extra relacionats amb composició de moviments](problemes/4P_extra.pdf).

[Taula dels enllaços més habituals](https://mec.etseib.upc.edu/ca/index.php?title=C2._Moviment_d%27un_sistema_mec%C3%A0nic#C2.8_Enlla%C3%A7os_habituals_en_els_sistemes_mec%C3%A0nics) - Cal saber-se-la!


## 5P: Cinemàtica del sòlid rígid 3D

[Solucions 5P](problemes/5P_sols.pdf)

[Exercicis extra de CSR 3D](problemes/5P_extra.pdf).



## 6P: CSR 2D + cinemàtica de vehicles

La teoria d'aquesta sessió és a l'apartat C5 de Wikimec.

[Solucions 6P](problemes/6P_sols.pdf).

[Exercicis extra de CSR 2D](problemes/6P_extra.pdf). Al treball autònom d'Atenea hi ha més exercicis resolts de cinemàtica de vehicles.

Animacions relatives a alguns exercicis de 6P: 

* [Disc rodolant](https://www.geogebra.org/classic/tkb7md6s): "Play" a baix a l'esquerra.
* [Barra vermella que no gira](https://www.geogebra.org/classic/qfk7haxt): "Play" a baix a l'esquerra. S'ha suposat una barra infinita i que no hi ha col·lisions entre sòlids.
* [Bicicleta](https://www.geogebra.org/material/iframe/id/fyx5j2wy/width/850/height/500/border/888888/sfsb/true/smb/false/stb/false/stbh/false/ai/false/asb/false/sri/false/rc/false/ld/false/sdz/false/ctl/false): Desplaceu el punt H per veure la trajectòria de l'extrem P del pedal. Fixeu-vos que la trajectòria de P, i per tant el seu radi de curvatura, són sempre els mateixos independentment de la velocitat de H. És per aquest motiu que hem resolt l'exercici suposant que les rodes giren amb òmega constant respecte T (no altera el resultat, i simplifica els càlculs).

## 7P: Exercicis globals de cinemàtica

[Solucions 7P](problemes/7P_sols.pdf).

[Exercicis extra de cinemàtica](problemes/7P_extra.pdf).


## 8P: Molles i amortidors, i enllaç partícula-superfície

Transparències de la teoria [amb notes explicatives](problemes/8P_slides_with_notes.pdf) i [sense](problemes/8P_slides.pdf). La mateixa teoria és a Wikimec: Seccions D2.4, D2.5, D2.7 i D2.8.

[Lliçó 8P completa](problemes/8P_sols.pdf) (amb la teoria i les resolucions d'exercicis).

[Exercicis extra de molles i amortidors](problemes/8P_extra.pdf).

## 9P: Oscil·lacions i punts d'equilibri

[Solucions 9P](problemes/9P_sols.pdf). Actualitzat 21 NOV, 22:25

## 10P: Geometria de masses

[Transparències per dur a classe](problemes/10P_handouts.pdf). Dueu-les impreses, i completeu-les mentre explico.

[Lliçó 10P completa](problemes/10P_sols.pdf) (teoria + exercicis resolts). Actualitzada 21 NOV, 21:40.

## 11P: Teoremes vectorials I

[Solucions 11P](problemes/11P_sols.pdf) 

[Construcció i anàlisi del DGI del pèndol esfèric](problemes/11P_pendol.pdf) - Transparències comentades


## 12P: Teoremes vectorials II

[Solucions 12P](problemes/12P_sols.pdf)

[Transparències de suport](problemes/12P_slides.pdf)

[Exercici extra de la politja amb massa de 2.5 kg penjant](problemes/12P_extra.pdf)


## 14P: Teoremes vectorials III


[Enunciats](problemes/14P_enunciats.pdf) + [Solucions 14P](problemes/14P_sols.pdf). Nota: començo explicant com es troben els fulls de ruta pel pèndol d'Euler, i com es pot generalitzar el mètode per a cadenes obertes de llargària arbitrària, però la resolució d'aquest pèndol és a [12P_sols.pdf](problemes/12P_sols.pdf).


[Transparències de suport](problemes/14P_slides.pdf) - Vegeu versions comentades de les primeres transparències a [14P_sols.pdf](problemes/14P_sols.pdf).


## 15P: Teoremes vectorials IV

[Enunciats 15P](problemes/15P_enunciats.pdf) + [Solucions 15P](problemes/15P_sols.pdf)

[Transparències de classe](problemes/15P_slides.pdf)

Problemes globals extra, per practicar:

* [PG Gener 2026](Examens/Finals/pglobal_final_gener_2026_sol.pdf)
* [PG REAVA 2015](Examens/Finals/pglobal_reava_juliol_2015.pdf)

## Bibliografia

Wikimec:

* [https://mec.etseib.upc.edu](https://mec.etseib.upc.edu)

<!-- 
* [https://mec.etseib.upc.edu/en](https://mec.etseib.upc.edu/en) (Anglès)
-->

Exercicis resolts:

* Tots els de la [Wikimec](https://mec.etseib.upc.edu) i del treball autònom d'Atenea.

* J. Agulló i Batlle, ["Mecànica: resolucions de qüestions i problemes"](https://drive.google.com/file/d/1Pnyjt3wqPv5TnCYW_k2xzqRdjOkGmIhm/view). Publicacions OK Punt, 2005.

Llibres de referència:

* J. Agulló i Batlle, A. Barjau Condomines, ["Rigid body kinematics"](https://discovery.upc.edu/discovery/fulldisplay?docid=alma991001807209706711&context=L&vid=34CSUC_UPC:VU1&lang=ca&search_scope=MyInst_and_CI&adaptor=Local%20Search%20Engine&tab=Everything&query=any,contains,rigid%20body%20kinematics), Cambridge University Press, 2020.  
* J. Agulló i Batlle, A. Barjau Condomines, ["Rigid body Dynamics"](https://discovery.upc.edu/discovery/fulldisplay?docid=alma991005056379406711&context=L&vid=34CSUC_UPC:VU1&lang=ca&search_scope=MyInst_and_CI&adaptor=Local%20Search%20Engine&tab=Everything&query=any,contains,rigid%20body%20dynamics&offset=0), Cambridge University Press, 2022.

* J. Agulló i Batlle, ["Mecànica de la partícula i del sòlid rígid"](https://drive.google.com/file/d/1N22VNGK_2FQnVZzZuqxPn2JlbAflULm6/view), Publicacions OK punt, 2002.  

## Enllaços
* [Wikimec](https://mec.etseib.upc.edu)
* [Formulari](formulari.pdf)
* [Full informatiu](full_informatiu.pdf)
* [Guia de bones pràctiques](bones_practiques.pdf)
* [Horaris i aules](horaris.pdf)
* [Calendari ETSEIB 2026-27](calendari.pdf)
* [Planificació classes 2026-27](planificacio.pdf)
* [FAQ](faqp.html)
* Edicions anteriors: [[2025-26 Q2](Arxiu/2025-26-Q2/index.md)] - [[2025-26 Q1](Arxiu/2025-26-Q1/index.md)] - [[2024-25 Q2](Arxiu/2024-25-Q2/index.md)]

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>












