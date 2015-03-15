## Edició ##

  * Curs: 2014-2015
  * Quadrimestre: 1 (octubre-febrer)
  * Entrevistats: 7
      1. Joana Giménez (ESPA 4)
      1. Joana Rigo (Anglès i Informàtica)
      1. Maribel Sánchez (ESPA 4)
      1. Maribel Gil (anglès)
      1. Eli
      1. Rocío Coca (CFGS)
      1. ? (Accés a UIB)
  * Característiques destacades: primera edició d'aquest projecte.

## Estructura del vídeo ##

  * Introducció: títol del projecte i música d'introducció
  * Després posam qualque cosa com "#1 Joana" i apareix la primera persona entrevistada.
  * Surten les preguntes escrites i parlades
  * A continuació la persona respon.
  * Surten els crèdits del vídeo: material utilitzat, persones involucrades, etc. Codi BIDI amb la web de referència al final de tot.

## Banda sonora #

### Sons d'introducció ###

El so hauria de ser una espècie del so de la introducció d'[aquest](https://www.youtube.com/watch?v=JbvXVSIZ6yw) vídeo. Després d'una votació popular, el so [Oriental Intro/End](http://www.freesound.org/people/Soughtaftersounds/sounds/145451/) ha estat el triat ((c) 2012 Soughtaftersounds CC-BY 3.0).

### Música del final (crèdits) ###

Pels crèdits, els possibles sons són:
  1. [Pumped](https://musopen.org/music/872/justin-mahar/pumped/)
  1. [The Grind](https://musopen.org/music/1652/justin-mahar/the-grind/)
  1. [Dream Loop](https://www.jamendo.com/en/track/1172227/dream-loop)
  1. [Business sound](https://www.jamendo.com/en/track/1177373/business-music)

N'hi ha moltes més a triar: [jamendo](https://www.jamendo.com/en/search?qs=q=intro%20AND%20tags_idstr:%22orchestral%22)

## Crèdits ##

  * Vídeo: Ainhoa Huici
  * Tria de preguntes: Clara Jansà
  * Tria de sons d'introducció: Candelaria de Llano, Maria Bonet, Margalida Vicens, Ainhoa Huici
  * Coordinador: Xavier Bordoy

## Tipologia del vídeo ##

  * El vídeo s'ha filmat amb el mòbil de n'Ainhoa. Té una resolució de `1280x720` amb 30 FPS (`ffmpeg -i <video>`).

## Animació de la introducció ##

  * Eina utilitzada: `synfig` 0.64.3
  * Color del CEPA Sud: `92000b`
  * Gravat amb format `YUV420p` (`arxiu` -> `mostra`) i convertit a `mpeg` mitjançant
```
ffmpeg -i prova.yuv -qscale 0 prova.avi
```
  * altura: -190 -> 52px

## Muntatge del vídeo ##

  * Ús de OpenShot
  * El vídeo de na Joana i de na Maria Rigo està rotat. Per desrotar-ho, aplicar: `$ ffmpeg -i videomariarigo.mp4 -qscale 0 -vf "transpose=1" videomariarigo-rotat.avi`. Ens els pròxims vídeo hem de rotar el mòbil de n'Ainhoa a l'esquerra 90º.
  * Per substituir el vídeo a osp: `sed -i 's/video\ joana.mp4/video-joana-rotate.ogg/g' jo\ també.osp`