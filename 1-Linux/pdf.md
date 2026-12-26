# Manipulations de fichiers PDF  

## Prérequis  

```shell
sudo apt install poppler-utils zip
```

## pdftoppm  
Extraire chaque page d'un pdf en JPEG   
```shell
pdftoppm -jpeg -jpegopt quality=90 -r 150 "<fichier>.pdf" conv/page
```

- -jpeg : extrait les pages en JPEG.  
- quality=90 : qualité d'image élevée.  
- -r 150 : résolution de 150 DPI.  

## Transformer un ensemble de JPEG en archive CBZ  

```shell
zip -0 -j "ma_bd.cbz" page-*.jpg
```

- zip -0 : évite de recompresser les images déjà compressées.  
- -j : ignore les éventuels chemins des fichiers.  
