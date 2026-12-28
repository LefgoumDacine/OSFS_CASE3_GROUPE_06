
introduction:
Le cancer coloréctal est une maladie très fréquente dans nos jours, elle touche les cellules du côlon et du rectum.
Pour identifier et comprendre la maladie et aussi étudier les effets d'un traitement il faut utiliser certains marqueurs biologiques,dans cette étude on trouve EpCAM(epithelial cell adhesion molecule) qui est une protéine de surface de nombreuses cellules épithéliales et souvent étudiées dans le cancer. 
Dans ce projet, nous sommes intéresser à l'évolution du signal associé à EpCAM ainsi qu'à la viabilité des cellules avant et après traitement et également le nombre des cellules vivantes et mortes afin d'évaluer les changement liés au traitement .Pour cela on utilisons deux techniques d'imagerie:immunohistochimie(IH) et immunofluorescence(IF).
Les images biologiques de ce projet sont analysées a l'aide des outils libre qui sont fiji/imageJ,tandis que Python et Jupyter Notbook dans le but d'organiser les données,effectuer les calcules et créer des graphiques.                                                    



Objectif :
L'objectif principal de ce projet est d'étudier les changements du signal associé à EpCAM et de la viabilité cellulaire après traitement cela à partir des images de cancer coloréctal fournient dans le document.
Pour atteindre cet objectif il faut réaliser:
-Mesurer le pourcentage de surface positive au DAB des images IHC,mesurer l'intensité moyenne du signal fluorescent rouge des images IF et cela dans les conditions négative,positive et traitée.
-Compter les cellules vivantes et mortes avant et après traitement afin de calculer le pourcentatge de la viavilitée cellulaire.
-Utiliser python et Jupyter Notebook pour traiter les données,effectuer les calculs et représenter les résultats sous forme de tableaux et de graphiques.
-organiser et partager les fichiers du projet sur GitHub en respectant les principes de l'Open Science(FAIR)                          


 méthodes utilisées :
1-La méthode utiliser pour IHC
La fonction color deconvolution (H-DAB) a été utiliser pour séparer les différentes colorations présentes dans les images notamment le signal brun du DAB a ce lui si ou on a effectuer la mesure de la surface positiive au DAB
2-La méthode utiliser pour IF                                                                                                                                                                                                                                                                                                                                                                                                                                                                               Les différents cannaux de fluorescence ont été séparés afin d'isoler le canal rouge pour mesurer l'intensité moyenne de fluorescence sur le canal original sans seuillage préalable
3-La méthode utiliser pour la viabilité cellulaire
Les cellules vivantes ont été identifiées par un signal vert tandis que les cellules mortes ont été identifiées par leur signal rouge,ensuite on a effectué un comptage a l'aide de fiji et on a calculer le pourcentage de viabilité manuellement                      



 resulats:
1- les résultats de IHC :
condition.       DAB positive area%
Negative.        0
Positive.          49,96
Traitée.            21,32

2-les résultats de la viabilité des cellules :
Condition  Before.     After 

Vivantes    68.             31

Morte          5.             28

Viabilité %.  93,15.     52,54

3- Résultats IF : 
Condition.       Mean red intensity
Negative.           1,578
 
Positive              64,045

Traitée.               28,813

Viabilité (%)=[cellules vivantes/cellules vivantes+cellules mortes] × 100                                                                               


  interprétation et discussion :
l'analyse immunohistochimique (IHC) et par immunofluorescence (IF) permis de mesurer la surface positive au DAB, utilisée pour détecter EpCAM pour IHC et d'évaluer le signal de la protéine EpCAM en mesurant l'intensité moyenne de fluorescence du canal rouge. Donc pour Les trois images du contrôle négatif de IHC présentent une surface positive de 0 %, ce qui indique qu'aucun marquage DAB n'a été détecté avec le seuil utilisé. Le contrôle positif présente une surface moyenne positive de 49,96 %, contre 21,32 % pour les images traitées. Cela représente une diminution d'environ 57,3 % après traitement et pour analyse par IF montrent une intensité très faible dans le contrôle négatif (1,578), ce qui indique un faible bruit de fond. En revanche, le contrôle positif présente une intensité beaucoup plus élevée (64,045), montrant un signal fluorescent important associé à EpCAM. Après le traitement, cette intensité diminue à 28,813, soit une baisse d'environ 55 % par rapport au contrôle positif.
Concernant la viabilité cellulaire, les cellules vivantes ont été identifiées par leur fluorescence verte et les cellules mortes par leur fluorescence rouge. Avant le traitement, 68 cellules vivantes et 5 cellules mortes ont été comptabilisées, ce qui correspond à une viabilité de 93,15 %. Après le traitement, le nombre de cellules vivantes diminue à 31, tandis que celui des cellules mortes augmente à 28. La viabilité passe alors à 52,54 %. On observe donc une diminution d'environ 54,4 % du nombre de cellules vivantes et une augmentation importante de la mortalité cellulaire.                                                                   


 Dans ce projet,nous avons essayé de respecter les principes FAIR afin d'améliorer l'organisation,la transparence et la reproductibilité de notre travail scientifique

-Findable(facile à trouver) organisation des fichiers sur GitHub
-Accessible(facile à consulter) partage du dépôt et accès aux fichiers
-Interoperable(compatible avec différents outils) utilisation du format CSV et de Python
-Reusable(facile à réutiliser) documentation des méthodes et notbook
## References
 -Fiji/ImageJ documentation: https://imagej.net/software/
- Jupyter documentation: https://docs.jupyter.org/
- Git documentation: https://git-scm.com/doc
- FAIR Principles: https://www.go-fair.org/fair-principles/

