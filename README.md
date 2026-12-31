# <img src="images/fexpdf.png" alt="" width="42" align="absmiddle"> FexPDF

**Le lecteur PDF conçu pour les plans de construction.**

Sur Windows et Mac, mesurez à l’échelle, annotez vos plans et calculez vos quantités. Survolez un repère reconnu pour ouvrir une coupe, examiner un détail ou retrouver une semelle dans son tableau.

**[Installer depuis le Microsoft Store](https://apps.microsoft.com/detail/9ngr03sxz4tf?hl=fr-CA&gl=CA)** · [Télécharger pour Windows ou Mac](#télécharger-la-dernière-version) · [Nouveautés](https://github.com/Fex-debug/FexPDF-Releases/releases/latest)

## Du plan de fondation au détail

- **Coupes et détails.** Avec l’outil **Main**, survolez un repère. FexPDF ouvre automatiquement l’aperçu correspondant. Épinglez-le, zoomez sur un assemblage et déplacez-vous dans la coupe sans déplacer le plan.
- **Semelles et colonnes.** Lorsque le tableau est reconnu, la ligne du type survolé apparaît avec ses en-têtes. Lisez les dimensions et les armatures à côté du repère.
- **Annotations.** Cotez un mur, tracez un nuage de révision ou reliez une note à plusieurs endroits. Ajoutez des hachures de béton ou de maçonnerie et des motifs de treillis ou de pontage métallique.
- **Révisions.** Comparez deux feuilles côte à côte ou par superposition. Gardez une copie modifiable, exportez une copie aplatie ou signez le document.

La reconnaissance des renvois dépend du texte, des symboles et de la mise en page du PDF.

## Mesurer une dalle et calculer le volume de béton

Ouvrez le plan d’exercice inclus. Calibrez la feuille sur la cote de **12 000 mm**, puis vérifiez l’échelle sur celle de **8 000 mm**.

| 1. Tracer le contour de la dalle | 2. Calculer les quantités |
| --- | --- |
| [![Surface de la dalle de 12 m sur 8 m dans FexPDF](images/mesure-dalle.png)](images/mesure-dalle.png) | [![Calcul des supports et du volume de béton à partir de la surface](images/quantites-beton.png)](images/quantites-beton.png) |
| La surface de **96 m²** et le périmètre de **40 m** s’affichent sur le plan. | Dans **Chantier → Dalle et supports**, entrez **200 mm** d’épaisseur pour obtenir **19,2 m³** de béton. |

Les mesures sont disponibles en unités métriques et impériales. Déduisez les ouvertures du tracé pour obtenir la surface nette.

## Télécharger la dernière version

Sur Windows x64, le [Microsoft Store](https://apps.microsoft.com/detail/9ngr03sxz4tf?hl=fr-CA&gl=CA) prend en charge l’installation et les mises à jour. Pour les éditions distribuées sur GitHub, choisissez le fichier adapté à votre ordinateur. Si FexPDF est déjà installé, consultez [Mettre FexPDF à jour](#mettre-fexpdf-à-jour).

| Système | Fichier | Installation |
| --- | --- | --- |
| Windows x64 | [Installateur](https://github.com/Fex-debug/FexPDF-Releases/releases/latest/download/FexPDF_Windows_x64.exe) | Fermez FexPDF, puis lancez l’installateur pour votre compte. |
| Windows x64 | [Édition portable](https://github.com/Fex-debug/FexPDF-Releases/releases/latest/download/FexPDF_Windows_Portable_x64.zip) | Extrayez tout le ZIP dans un nouveau dossier, puis ouvrez `FexPDF.exe`. |
| Mac avec puce Apple et macOS 15 ou ultérieur | [Application Mac](https://github.com/Fex-debug/FexPDF-Releases/releases/latest/download/FexPDF_Mac_Apple_Silicon.zip) | Extrayez le ZIP, fermez FexPDF, puis copiez `FexPDF.app` dans Applications. |

Windows nécessite .NET Framework 4.8 et Microsoft Edge WebView2. Consultez les [notes de la dernière version](https://github.com/Fex-debug/FexPDF-Releases/releases/latest) pour connaître les limites de chaque édition et télécharger les [empreintes SHA-256](https://github.com/Fex-debug/FexPDF-Releases/releases/latest/download/SHA256SUMS.txt).

## Mettre FexPDF à jour

**Édition Microsoft Store.** Les mises à jour passent par le Microsoft Store. Pour les vérifier manuellement, ouvrez sa bibliothèque.

**Éditions GitHub pour Windows et Mac.** À partir de la 3.0.13, FexPDF recherche une nouvelle version en arrière-plan au démarrage. Si une mise à jour est disponible, cliquez sur **Mise à jour** dans l’accueil ou sur la flèche de téléchargement dans la barre du lecteur. Lisez les changements avant de choisir **Plus tard** ou **Mettre à jour et redémarrer**. Enregistrez d’abord vos documents.

Retrouvez les descriptions dans **Aide → Nouveautés**. Pour désactiver la vérification au démarrage, ouvrez **Préférences → Fichiers et mémoire → Mises à jour**. La vérification interroge GitHub sans envoyer vos documents ni vos certificats.

Dans les versions 3.0.10 à 3.0.12, ouvrez **Aide → Vérifier les mises à jour…** puis **Vérifier**. La mise à jour se fait dans le dossier existant, qui doit être accessible en écriture.

Avec les versions 3.0.8 et 3.0.9, téléchargez et installez la dernière version manuellement une fois. Sur Mac, remplacez l’application dans Applications. Sous Windows, utilisez le même dossier d’installation.

[Historique des versions](https://github.com/Fex-debug/FexPDF-Releases/releases) · [Confidentialité de l’édition Store](CONFIDENTIALITE.md) · [Questions générales](https://github.com/Fex-debug/FexPDF-Releases/issues)

Les questions sur GitHub sont publiques. Gardez vos plans, vos signatures et vos renseignements personnels hors des publications.
