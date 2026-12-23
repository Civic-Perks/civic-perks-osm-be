# Belgium — OpenStreetMap places and cities

The named places and the cities of **Belgium** (BE), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 728,677 places in 55 part(s) of this repository
- 15,538 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- 86,808 transport stops and 7,224 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **15 cities**, **359 towns** and 15,164 smaller settlements, 15,538 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Aalst | city | 50.9383 | 4.0392 |
| Antwerpen | city | 51.2211 | 4.3997 |
| Brugge | city | 51.2086 | 3.2268 |
| Bruxelles - Brussel | city | 50.8467 | 4.3525 |
| Charleroi | city | 50.4116 | 4.4445 |
| Gent | city | 51.0538 | 3.7250 |
| Hasselt | city | 50.9304 | 5.3378 |
| Kortrijk | city | 50.8276 | 3.2660 |
| Leuven | city | 50.8792 | 4.7012 |
| Liège | city | 50.6451 | 5.5736 |
| Mechelen | city | 51.0281 | 4.4803 |
| Mons | city | 50.4550 | 3.9520 |
| Namur | city | 50.4665 | 4.8662 |
| Oostende | city | 51.2259 | 2.9195 |
| Tournai | city | 50.6056 | 3.3878 |
| Aalter | town | 51.0839 | 3.4485 |
| Aarschot | town | 50.9843 | 4.8364 |
| Aartselaar | town | 51.1333 | 4.3870 |
| Aiseau-Presles | town | 50.4164 | 4.5712 |
| Alken | town | 50.8755 | 5.3080 |
| Amay | town | 50.5498 | 5.3241 |
| Andenne | town | 50.4894 | 5.0965 |
| Anderlecht | town | 50.8391 | 4.3296 |
| Anderlues | town | 50.4078 | 4.2701 |
| Ans | town | 50.6529 | 5.5406 |
| Anzegem | town | 50.8325 | 3.4784 |
| Arendonk | town | 51.3202 | 5.0865 |
| Arlon | town | 49.6835 | 5.8168 |
| Asse | town | 50.9094 | 4.2016 |
| Assenede | town | 51.2276 | 3.7533 |
| Ath | town | 50.6311 | 3.7769 |
| Aubange | town | 49.5672 | 5.8045 |
| Auderghem - Oudergem | town | 50.8172 | 4.4271 |
| Aywaille | town | 50.4759 | 5.6763 |
| Baarle | town | 51.4426 | 4.9309 |
| Balen | town | 51.1708 | 5.1697 |
| Bastogne | town | 50.0023 | 5.7173 |
| Beaumont | town | 50.2355 | 4.2383 |
| Beauraing | town | 50.1103 | 4.9549 |
| Beauvechain | town | 50.7809 | 4.7717 |
| Beernem | town | 51.1406 | 3.3347 |
| Beerse | town | 51.3191 | 4.8564 |
| Beersel | town | 50.7661 | 4.3079 |
| Begijnendijk | town | 51.0194 | 4.7821 |
| Berchem | town | 51.1944 | 4.4330 |
| Berchem-Sainte-Agathe - Sint-Agatha-Berchem | town | 50.8649 | 4.2947 |
| Beringen | town | 51.0490 | 5.2267 |
| Berlaar | town | 51.1179 | 4.6575 |
| Berlare | town | 51.0252 | 4.0035 |
| Bertem | town | 50.8660 | 4.6306 |
| Beveren | town | 51.2126 | 4.2578 |
| Beyne-Heusay | town | 50.6221 | 5.6534 |
| Bilzen | town | 50.8708 | 5.5181 |
| Binche | town | 50.4103 | 4.1652 |
| Blankenberge | town | 51.3113 | 3.1323 |
| Blaton | town | 50.5010 | 3.6606 |
| Blegny | town | 50.6727 | 5.7252 |
| Bocholt | town | 51.1730 | 5.5776 |
| Boechout | town | 51.1636 | 4.4964 |
| Bonheiden | town | 51.0253 | 4.5484 |
| Boom | town | 51.0874 | 4.3667 |
| Boortmeerbeek | town | 50.9816 | 4.5729 |
| Borgerhout | town | 51.2129 | 4.4462 |
| Borgloon | town | 50.8025 | 5.3436 |
| Bornem | town | 51.0953 | 4.2341 |
| Borsbeek | town | 51.1929 | 4.4889 |
| Bouillon | town | 49.7950 | 5.0672 |
| Boussu | town | 50.4331 | 3.7961 |
| Boutersem | town | 50.8400 | 4.8321 |
| Braine-l'Alleud | town | 50.6829 | 4.3693 |
| Braine-le-Comte | town | 50.6107 | 4.1361 |
| Brasschaat | town | 51.2901 | 4.4917 |
| Brecht | town | 51.3485 | 4.6399 |
| Bredene | town | 51.2409 | 2.9648 |
| Bree | town | 51.1416 | 5.5975 |
| Buggenhout | town | 51.0152 | 4.2023 |
| Chapelle-lez-Herlaimont | town | 50.4713 | 4.2805 |
| Chaudfontaine | town | 50.5848 | 5.6470 |
| Chaumont-Gistoux | town | 50.6840 | 4.6974 |
| Chimay | town | 50.0479 | 4.3173 |
| Châtelet | town | 50.4046 | 4.5244 |
| Ciney | town | 50.2965 | 5.1009 |
| Colfontaine | town | 50.4057 | 3.8514 |
| Comines-Warneton - Komen-Waasten | town | 50.7687 | 2.9998 |
| Couillet | town | 50.3912 | 4.4686 |
| Courcelles | town | 50.4575 | 4.3760 |
| Court-Saint-Etienne | town | 50.6443 | 4.5686 |
| Couvin | town | 50.0524 | 4.4969 |
| De Haan | town | 51.2751 | 3.0317 |
| De Panne | town | 51.0988 | 2.5924 |
| De Pinte | town | 50.9924 | 3.6496 |
| Deinze | town | 50.9842 | 3.5270 |
| Denderleeuw | town | 50.8835 | 4.0816 |
| Dendermonde | town | 51.0312 | 4.0981 |
| Dessel | town | 51.2391 | 5.1128 |
| Destelbergen | town | 51.0556 | 3.7979 |
| Deurne | town | 51.2085 | 4.4719 |
| Diepenbeek | town | 50.9079 | 5.4200 |
| Diest | town | 50.9844 | 5.0504 |
| Diksmuide | town | 51.0333 | 2.8647 |
| Dilbeek | town | 50.8481 | 4.2663 |
| Dinant | town | 50.2592 | 4.9131 |
| Dison | town | 50.6114 | 5.8547 |
| Dour | town | 50.3964 | 3.7787 |
| Duffel | town | 51.0957 | 4.5062 |
| Durbuy | town | 50.3524 | 5.4562 |
| Edegem | town | 51.1548 | 4.4458 |
| Eeklo | town | 51.1845 | 3.5666 |
| Eghezée | town | 50.5917 | 4.9066 |
| Ekeren | town | 51.2782 | 4.4210 |
| Enghien - Edingen | town | 50.6957 | 4.0412 |
| Esneux | town | 50.5336 | 5.5686 |
| Essen | town | 51.4679 | 4.4698 |
| Estaimpuis | town | 50.7060 | 3.2640 |
| Etterbeek | town | 50.8361 | 4.3862 |
| Eupen | town | 50.6306 | 6.0313 |
| Evere | town | 50.8720 | 4.4034 |
| Evergem | town | 51.1088 | 3.7079 |
| Farciennes | town | 50.4318 | 4.5465 |
| Ferrières | town | 50.4002 | 5.6064 |
| Fleurus | town | 50.4829 | 4.5497 |
| Florennes | town | 50.2514 | 4.6030 |
| Florenville | town | 49.6993 | 5.3101 |
| Flémalle | town | 50.5994 | 5.4700 |
| Fléron | town | 50.6168 | 5.6832 |
| Fontaine-l'Évêque | town | 50.4107 | 4.3248 |
| Forest - Vorst | town | 50.8118 | 4.3181 |
| Fosses-la-Ville | town | 50.3959 | 4.6979 |
| Frameries | town | 50.4096 | 3.8933 |
| Ganshoren | town | 50.8703 | 4.3078 |
| Gavere | town | 50.9292 | 3.6614 |
| Geel | town | 51.1611 | 4.9903 |
| Gembloux | town | 50.5597 | 4.6943 |
| Genappe | town | 50.6109 | 4.4511 |
| Genk | town | 50.9655 | 5.5001 |
| Gentbrugge | town | 51.0447 | 3.7589 |
| Geraardsbergen | town | 50.7716 | 3.8827 |
| Gerpinnes | town | 50.3378 | 4.5277 |
| Gilly | town | 50.4240 | 4.4860 |
| Gistel | town | 51.1543 | 2.9615 |
| Gosselies | town | 50.4654 | 4.4302 |
| Grez-Doiceau | town | 50.7386 | 4.6962 |
| Grimbergen | town | 50.9325 | 4.3718 |
| Grobbendonk | town | 51.1920 | 4.7385 |
| Grâce-Hollogne | town | 50.6323 | 5.4768 |
| Haacht | town | 50.9770 | 4.6383 |
| Haaltert | town | 50.9023 | 4.0058 |
| Halen | town | 50.9479 | 5.1143 |
| Halle | town | 50.7360 | 4.2374 |
| Ham-sur-Heure-Nalinnes | town | 50.3172 | 4.3803 |
| Hamme | town | 51.0978 | 4.1377 |
| Hannut | town | 50.6725 | 5.0780 |
| Harelbeke | town | 50.8575 | 3.3114 |
| Heist-op-den-Berg | town | 51.0760 | 4.7287 |
| Hemiksem | town | 51.1430 | 4.3410 |
| Herent | town | 50.9070 | 4.6738 |
| Herentals | town | 51.1765 | 4.8363 |
| Herenthout | town | 51.1392 | 4.7544 |
| Herk-de-Stad | town | 50.9407 | 5.1660 |
| Herselt | town | 51.0535 | 4.8833 |
| Herstal | town | 50.6650 | 5.6300 |
| Herve | town | 50.6392 | 5.7931 |
| Heverlee | town | 50.8646 | 4.6938 |
| Hoboken | town | 51.1795 | 4.3618 |
| Hoeilaart | town | 50.7675 | 4.4744 |
| Holsbeek | town | 50.9216 | 4.7571 |
| Hoogstraten | town | 51.4013 | 4.7617 |
| Houffalize | town | 50.1324 | 5.7887 |
| Houthulst | town | 50.9774 | 2.9524 |
| Huldenberg | town | 50.7893 | 4.5834 |
| Hulshout | town | 51.0754 | 4.7885 |
| Huy | town | 50.5181 | 5.2408 |
| Ieper | town | 50.8522 | 2.8846 |
| Ingelmunster | town | 50.9203 | 3.2550 |
| Ixelles - Elsene | town | 50.8331 | 4.3668 |
| Izegem | town | 50.9198 | 3.2154 |
| Jambes | town | 50.4590 | 4.8723 |
| Jemeppe-sur-Meuse | town | 50.6181 | 5.4997 |
| Jemeppe-sur-Sambre | town | 50.4656 | 4.6687 |
| Jette | town | 50.8760 | 4.3246 |
| Jodoigne | town | 50.7242 | 4.8680 |
| Jurbise | town | 50.5325 | 3.9113 |
| Kalmthout | town | 51.3828 | 4.4765 |
| Kampenhout | town | 50.9413 | 4.5496 |
| Kapellen | town | 51.3150 | 4.4295 |
| Kasterlee | town | 51.2408 | 4.9678 |
| Keerbergen | town | 51.0037 | 4.6291 |
| Kelmis - La Calamine | town | 50.7155 | 6.0133 |
| Kinrooi | town | 51.1450 | 5.7414 |
| Knokke-Heist | town | 51.3434 | 3.2885 |
| Koekelberg | town | 50.8606 | 4.3316 |
| Koksijde | town | 51.1188 | 2.6349 |
| Kontich | town | 51.1353 | 4.4455 |
| Kortenberg | town | 50.8859 | 4.5391 |
| Kraainem | town | 50.8610 | 4.4663 |
| Kruibeke | town | 51.1712 | 4.3091 |
| Kuurne | town | 50.8523 | 3.2865 |
| La Hulpe | town | 50.7314 | 4.4894 |
| La Louvière | town | 50.4794 | 4.1856 |
| La Roche-en-Ardenne | town | 50.1816 | 5.5759 |
| Laarne | town | 51.0297 | 3.8505 |
| Lanaken | town | 50.8893 | 5.6513 |
| Landen | town | 50.7530 | 5.0813 |
| Lasne | town | 50.6860 | 4.4844 |
| Le Rœulx | town | 50.5017 | 4.1089 |
| Lebbeke | town | 51.0004 | 4.1308 |
| Lede | town | 50.9661 | 3.9780 |
| Leopoldsburg | town | 51.1193 | 5.2627 |
| Les Bons Villers | town | 50.5226 | 4.4764 |
| Lessines | town | 50.7123 | 3.8301 |
| Leuze-en-Hainaut | town | 50.6005 | 3.6214 |
| Libramont-Chevigny | town | 49.9156 | 5.3762 |
| Liedekerke | town | 50.8711 | 4.0861 |
| Lier | town | 51.1311 | 4.5697 |
| Lille | town | 51.2382 | 4.8242 |
| Lobbes | town | 50.3460 | 4.2655 |
| Lochristi | town | 51.0969 | 3.8356 |
| Lokeren | town | 51.1044 | 3.9899 |
| Lommel | town | 51.2306 | 5.3077 |
| Londerzeel | town | 51.0021 | 4.3028 |
| Louvain-la-Neuve | town | 50.6682 | 4.6129 |
| Lubbeek | town | 50.8816 | 4.8416 |
| Lummen | town | 50.9862 | 5.1919 |
| Maaseik | town | 51.0947 | 5.7917 |
| Maasmechelen | town | 50.9634 | 5.6960 |
| Machelen | town | 50.9127 | 4.4329 |
| Maldegem | town | 51.2089 | 3.4452 |
| Malmedy | town | 50.4265 | 6.0276 |
| Manage | town | 50.5040 | 4.2356 |
| Marche-en-Famenne | town | 50.2271 | 5.3420 |
| Marcinelle | town | 50.3977 | 4.4443 |
| Meerhout | town | 51.1317 | 5.0772 |
| Meise | town | 50.9342 | 4.3287 |
| Melle | town | 51.0030 | 3.7989 |
| Menen | town | 50.7960 | 3.1209 |
| Merchtem | town | 50.9594 | 4.2336 |
| Merelbeke | town | 50.9943 | 3.7459 |
| Merksem | town | 51.2439 | 4.4397 |
| Mesen - Messines | town | 50.7654 | 2.8984 |
| Mettet | town | 50.3212 | 4.6585 |
| Middelkerke | town | 51.1865 | 2.8230 |
| Mol | town | 51.1840 | 5.1155 |
| Molenbeek-Saint-Jean - Sint-Jans-Molenbeek | town | 50.8546 | 4.3386 |
| Mont-sur-Marchienne | town | 50.3879 | 4.4041 |
| Montegnée | town | 50.6423 | 5.5186 |
| Montigny-le-Tilleul | town | 50.3789 | 4.3793 |
| Moorslede | town | 50.8914 | 3.0630 |
| Morlanwelz | town | 50.4551 | 4.2425 |
| Morlanwelz-Mariemont | town | 50.4560 | 4.2421 |
| Mortsel | town | 51.1704 | 4.4567 |
| Mouscron - Moeskroen | town | 50.7437 | 3.2143 |
| Nazareth | town | 50.9598 | 3.5963 |
| Neufchâteau | town | 49.8405 | 5.4355 |
| Nieuwpoort | town | 51.1294 | 2.7517 |
| Nijlen | town | 51.1610 | 4.6703 |
| Ninove | town | 50.8354 | 4.0242 |
| Nivelles | town | 50.5977 | 4.3236 |
| Olen | town | 51.1439 | 4.8597 |
| Oosterzele | town | 50.9456 | 3.8033 |
| Oostkamp | town | 51.1532 | 3.2344 |
| Opwijk | town | 50.9691 | 4.1897 |
| Orp-Jauche | town | 50.7001 | 4.9892 |
| Ottignies-Louvain-la-Neuve | town | 50.6654 | 4.5674 |
| Oud-Heverlee | town | 50.8376 | 4.6629 |
| Oud-Turnhout | town | 51.3178 | 4.9817 |
| Oudenaarde | town | 50.8434 | 3.6041 |
| Oudenburg | town | 51.1842 | 3.0049 |
| Ougrée | town | 50.5911 | 5.5440 |
| Oupeye | town | 50.7092 | 5.6451 |
| Overijse | town | 50.7702 | 4.5352 |
| Peer | town | 51.1319 | 5.4546 |
| Pepinster | town | 50.5675 | 5.8037 |
| Philippeville | town | 50.1963 | 4.5436 |
| Pont-à-Celles | town | 50.5123 | 4.3617 |
| Poperinge | town | 50.8557 | 2.7265 |
| Profondeville | town | 50.3762 | 4.8675 |
| Putte | town | 51.0571 | 4.6311 |
| Péruwelz | town | 50.5080 | 3.5909 |
| Quaregnon | town | 50.4422 | 3.8637 |
| Raeren | town | 50.6761 | 6.1108 |
| Ranst | town | 51.1897 | 4.5633 |
| Ravels | town | 51.3717 | 4.9956 |
| Retie | town | 51.2676 | 5.0844 |
| Riemst | town | 50.8116 | 5.5979 |
| Rijkevorsel | town | 51.3504 | 4.7585 |
| Rixensart | town | 50.7123 | 4.5216 |
| Rochefort | town | 50.1589 | 5.2233 |
| Roeselare | town | 50.9449 | 3.1244 |
| Ronse - Renaix | town | 50.7475 | 3.6021 |
| Rotselaar | town | 50.9515 | 4.7094 |
| Rumst | town | 51.0793 | 4.4241 |
| Saint-Ghislain | town | 50.4477 | 3.8195 |
| Saint-Gilles - Sint-Gillis | town | 50.8250 | 4.3455 |
| Saint-Hubert | town | 50.0251 | 5.3739 |
| Saint-Josse-ten-Noode - Sint-Joost-ten-Node | town | 50.8498 | 4.3746 |
| Saint-Nicolas | town | 50.6317 | 5.5376 |
| Sambreville | town | 50.4491 | 4.6108 |
| Sankt Vith | town | 50.2804 | 6.1259 |
| Schaerbeek - Schaarbeek | town | 50.8676 | 4.3737 |
| Schilde | town | 51.2389 | 4.5815 |
| Schoten | town | 51.2516 | 4.4980 |
| Seneffe | town | 50.5293 | 4.2567 |
| Seraing | town | 50.6152 | 5.5089 |
| Sint-Genesius-Rode - Rhode-Saint-Genèse | town | 50.7450 | 4.3464 |
| Sint-Gillis-Waas | town | 51.2180 | 4.1286 |
| Sint-Katelijne-Waver | town | 51.0699 | 4.5322 |
| Sint-Lievens-Houtem | town | 50.9205 | 3.8589 |
| Sint-Martens-Latem | town | 51.0210 | 3.6397 |
| Sint-Niklaas | town | 51.1647 | 4.1395 |
| Sint-Pieters-Leeuw | town | 50.7800 | 4.2444 |
| Sint-Truiden | town | 50.8153 | 5.1859 |
| Soignies | town | 50.5792 | 4.0686 |
| Soumagne | town | 50.6331 | 5.7318 |
| Spa | town | 50.4921 | 5.8628 |
| Sprimont | town | 50.5055 | 5.6617 |
| Stabroek | town | 51.3327 | 4.3681 |
| Staden | town | 50.9747 | 3.0146 |
| Stavelot | town | 50.3942 | 5.9310 |
| Steenokkerzeel | town | 50.9094 | 4.5111 |
| Stekene | town | 51.2062 | 4.0397 |
| Temse | town | 51.1254 | 4.2133 |
| Ternat | town | 50.8713 | 4.1757 |
| Tervuren | town | 50.8242 | 4.5139 |
| Tessenderlo | town | 51.0676 | 5.0879 |
| Theux | town | 50.5359 | 5.8237 |
| Thuin | town | 50.3397 | 4.2870 |
| Tielt | town | 51.0003 | 3.3273 |
| Tienen | town | 50.8075 | 4.9372 |
| Tongeren | town | 50.7806 | 5.4639 |
| Torhout | town | 51.0648 | 3.1016 |
| Tremelo | town | 50.9919 | 4.7041 |
| Trooz | town | 50.5728 | 5.6884 |
| Tubize | town | 50.6930 | 4.2047 |
| Turnhout | town | 51.3234 | 4.9485 |
| Uccle - Ukkel | town | 50.8035 | 4.3338 |
| Verviers | town | 50.5932 | 5.8678 |
| Veurne | town | 51.0724 | 2.6621 |
| Villers-la-Ville | town | 50.5727 | 4.5343 |
| Vilvoorde | town | 50.9287 | 4.4231 |
| Virton | town | 49.5677 | 5.5330 |
| Visé | town | 50.7348 | 5.6936 |
| Vosselaar | town | 51.3129 | 4.8878 |
| Waasmunster | town | 51.1097 | 4.0842 |
| Walcourt | town | 50.2514 | 4.4314 |
| Wanze | town | 50.5369 | 5.2144 |
| Waregem | town | 50.8868 | 3.4324 |
| Waremme | town | 50.6977 | 5.2546 |
| Waterloo | town | 50.7175 | 4.3978 |
| Watermael-Boitsfort - Watermaal-Bosvoorde | town | 50.7981 | 4.4176 |
| Wavre | town | 50.7170 | 4.6104 |
| Wemmel | town | 50.9088 | 4.3035 |
| Wervik | town | 50.7782 | 3.0440 |
| Westerlo | town | 51.0867 | 4.9169 |
| Wetteren | town | 51.0069 | 3.8855 |
| Wichelen | town | 51.0061 | 3.9743 |
| Willebroek | town | 51.0607 | 4.3589 |
| Wilrijk | town | 51.1701 | 4.3943 |
| Woluwe-Saint-Lambert - Sint-Lambrechts-Woluwe | town | 50.8430 | 4.4257 |
| Woluwe-Saint-Pierre - Sint-Pieters-Woluwe | town | 50.8370 | 4.4275 |
| Wommelgem | town | 51.2031 | 4.5238 |
| Wuustwezel | town | 51.3920 | 4.5991 |
| Zandhoven | town | 51.2148 | 4.6595 |
| Zaventem | town | 50.8806 | 4.4730 |
| Zele | town | 51.0684 | 4.0386 |
| Zelzate | town | 51.2000 | 3.8105 |
| Zemst | town | 50.9842 | 4.4651 |
| Zoersel | town | 51.2717 | 4.7133 |
| Zonhoven | town | 50.9910 | 5.3678 |
| Zonnebeke | town | 50.8732 | 2.9875 |
| Zottegem | town | 50.8695 | 3.8093 |
| Zoutleeuw | town | 50.8332 | 5.1031 |
| Zulte | town | 50.9207 | 3.4486 |
| Zwijndrecht | town | 51.2185 | 4.3303 |
| Écaussinnes | town | 50.5697 | 4.1753 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
