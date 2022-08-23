This analysis has been created using the [comparedds](https://github.com/joseasoler/png2dds/blob/main/tools/comparedds/comparedds.py) tool, found in the png2dds repository.

You can find the full results, including quality metrics and individual file encoding performance for each image set at the end of this page. The comparedds tool linked above and the image sets linked below can be used to replicate these results.

## Data

### Encoders

The following encoders are being tested. All encoders are configured to produce BC7 output. bc7enc_rdo, png2dds and Texconv are configured to use the highest quality available. On the other hand, NVIDIA Texture Tools uses the fastest encoding level available and is used to compare how the CPU based algorithms of the other tools compete against a GPU algorithm.

* bc7enc_rdo v1.08
* NVIDIA Texture Tools 3.1.6
* png2dds 0.1.0
* Texconv 2022.5.10.1
 
### Tools
* NVIDIA Flip v1.2
* Imagemagick 7.1.0-44

### Hardware

Two different computers have been used to run the comparisons. Computer_1 uses a 5950X processor and a GeForce RTX 3080 GPU. Computer_2 uses a i7-9750H processor and a GeForce RTX 2070 laptop GPU.

### Image sets

The encoders are launched in batch mode to convert all source PNG files in these image sets in a single process call. bc7enc lacks a batch mode and Python scripting is used to simulate it instead. Keep in mind that this means that bc7enc_rdo is running with additional overhead in these results.

The benchmarks use the following image sets:

#### Dungeon Crawl 32x32 tiles

https://opengameart.org/content/dungeon-crawl-32x32-tiles

Only includes the 494 largest images of the tileset. The folder structure has been flattened using [FlattenFolders](https://github.com/trossr32/ps-flatten-folders).

Used to check how the tools perform when encoding a relatively large amount of small files.

#### ambientCG Bricks 075 A

https://ambientcg.com/view?id=Bricks075A

Used the 4K-PNG textures. Intended as a use case of relatively large textures which still have a commonly used resolution.

#### ambientCG Metal Plates 014

https://ambientcg.com/view?id=MetalPlates014

Used the 4K-PNG textures. Intended to see how the encoders perform with textures with high PSNR values after being encoded as DDS.

#### Webb Space Telescope Cosmic Cliffs” in the Carina Nebula (NIRCam Image)

https://webbtelescope.org/contents/media/images/2022/031/01G77PKB8NKR7S8Z6HBXMYATGJ

Used the full resolution PNG image. Checks how the encoders deal with a single, huge file. Intended for verifying if png2dds's single file performance suffers due to its focus on optimizing batch mode.

## Results

### Dungeon Crawl 32x32 tiles

#### 5950X, 3080

```
bc7enc_rdo (CPU):            4.4975631 seconds
png2dds (CPU):               0.5625048 seconds
Texconv (CPU):               6.3815721 seconds
NVIDIA Texture Tools (GPU):  0.8649952 seconds
```


#### i7-9750H, 2070

```
bc7enc_rdo (CPU):            9.6101476 seconds
png2dds (CPU):               0.9446811 seconds
Texconv (CPU):               5.1929703 seconds
NVIDIA Texture Tools (GPU):  1.9086598 seconds
```

### ambientCG Bricks 075 A

#### 5950X, 3080

```
bc7enc_rdo (CPU):           12.8408963 seconds
png2dds (CPU):              11.8115452 seconds
Texconv (CPU):              12.6415269 seconds
NVIDIA Texture Tools (GPU): 14.4629303 seconds
```

#### i7-9750H, 2070

```
bc7enc_rdo (CPU):            31.4078573 seconds
png2dds (CPU):               30.6069697 seconds
Texconv (CPU):              127.9878520 seconds
NVIDIA Texture Tools (GPU):  12.9506253 seconds
```

### ambientCG Metal Plates 014

#### 5950X, 3080

```
bc7enc_rdo (CPU):            20.2228903 seconds
png2dds (CPU):               16.9198622 seconds
Texconv (CPU):               27.8744311 seconds
NVIDIA Texture Tools (GPU):  29.6451255 seconds
```

#### i7-9750H, 2070

```
bc7enc_rdo (CPU):            48.8750309 seconds
png2dds (CPU):               46.2871747 seconds
Texconv (CPU):              292.6317803 seconds
NVIDIA Texture Tools (GPU):  24.9655226 seconds
```

### Webb Space Telescope Cosmic Cliffs” in the Carina Nebula (NIRCam Image)

#### 5950X, 3080

```
bc7enc_rdo (CPU):           40.5179429 seconds
png2dds (CPU):              28.5314212 seconds
Texconv (CPU):              35.9747645 seconds
NVIDIA Texture Tools (GPU): 34.7961205 seconds
```

#### i7-9750H, 2070

```
bc7enc_rdo (CPU):           81.0332853 seconds
png2dds (CPU):              74.1817373 seconds
Texconv (CPU):             313.6725247 seconds
NVIDIA Texture Tools (GPU): 28.3701667 seconds
```

## Full results
[00_5950X_crawl_tiles.csv](https://github.com/joseasoler/png2dds/files/9400542/00_5950X_crawl_tiles.csv)

[00_i7-9750H_crawl_tiles.csv](https://github.com/joseasoler/png2dds/files/9400543/00_i7-9750H_crawl_tiles.csv)

[01_5950X_AmbientCG_Bricks075A_4K.csv](https://github.com/joseasoler/png2dds/files/9400544/01_5950X_AmbientCG_Bricks075A_4K.csv)

[01_i7-9750H_AmbientCG_Bricks075A_4K.csv](https://github.com/joseasoler/png2dds/files/9400545/01_i7-9750H_AmbientCG_Bricks075A_4K.csv)

[02_5950X_AmbientCG_MetalPlates014_4K.csv](https://github.com/joseasoler/png2dds/files/9400546/02_5950X_AmbientCG_MetalPlates014_4K.csv)

[02_5950X_i7-9750H_AmbientCG_MetalPlates014_4K.csv](https://github.com/joseasoler/png2dds/files/9400547/02_5950X_i7-9750H_AmbientCG_MetalPlates014_4K.csv)

[03_5950X_Webb_Full_Res.csv](https://github.com/joseasoler/png2dds/files/9400548/03_5950X_Webb_Full_Res.csv)

[03_i7-9750H_Webb_Full_Res.csv](https://github.com/joseasoler/png2dds/files/9400549/03_i7-9750H_Webb_Full_Res.csv)

