## Extension

## Input preparation
Prior to following this tutorial, please download input files [here](https://drive.google.com/drive/folders/1FiL_X6FimpFHaM_1yojoLbmitjuBm9uF?usp=sharing)

You should have following files:
1. PCoA files (weighted/unweighted UniFrac, Bray-Curtis, Jaccard) (.qza)
2. Feature table (labelled as merged_table.qza)
3. Taxonomic classification result (labelled as taxonomy.qza)
4. Metadata file (.tsv)
5. Environmental metadata file (.tsv)

## Custom PCoA plot
PCoA is used to project samples into multidimensional space while maximally preserving the original dissimilarity relationship between the samples.

While QIIME2 offers a way to visusalize ordination via emperor plot, you may use AXIOME3 to generate more customizable PCoA plot.

### Input(s)
1. QIIME2 archived PCoA artifact (.qza) (output from "Analysis" module)
   AXIOME3 generates four different types of PCoA ordinations,
   1. Unweighted UniFrac (named as 'unweighted_unifrac_pcoa.qza')
   2. Weighted UniFrac (named as 'weighted_unifrac_pcoa.qza')
   3. Bray-Curtis (named as 'bray_curtis_pcoa.qza')
   4. Jaccard (named as 'jaccard_pcoa.qza')
2. Metadata file [(refer to the sample metadata file)](#input-preparation) (it will be used to overlay metadata groups on PCoA ordination)

### Steps
For the tutorial, we will be using `bray_curtis_pcoa.qza` that was generated in the `Analysis` module, and `metadata.tsv`.

1. Upload input files
   ![pcoa input](https://github.com/neufeld/AXIOME3-GUI/blob/master/tutorial_img/pcoa_input.png)
2. Choose options
   1. Fill variable: First metadata column to visualize. It will be represented as different colours.
      Type metadata column name you want to visualize (case sensitive). We will use `Type` for this option.
   2. Fill variable data type: Fill variable data type; numeric or categorical?
   3. Shape variable (optional): Second metadata column to visualize. It will be represented as different shapes. We will use 'Group1' for this option.
   4. Colour set: Colour pallette to use to visualize the `Fill variable`. We will use `Paired` (default option).
   5. You may furthur customize point and plot related options in the `Points Config` and `Plot Layout Config` tabs. (we will skip this for tutorial, but feel free to play around with it)

   ![pcoa step](https://github.com/neufeld/AXIOME3-GUI/blob/master/tutorial_img/pcoa_option.png)

3. Start analysis

When it's done running it should look like the following

![pcoa plot](https://github.com/neufeld/AXIOME3-GUI/blob/master/tutorial_img/pcoa_done.png)

Feel free to use other PCoA ordinations generated from different distance metrics.
## Triplot
### Input(s)
1. Feature table (output of 'Denoise' module)

   - You may use the sample feature table for the tutorial [(click here to download)](https://drive.google.com/file/d/1JRjQ5iHYzV55pyPsxzgtm3QmsJRK1Jjw/view?usp=sharing)
2. Taxonomic classification result (output of 'Analysis' module)

   - You may use the sample taxonomic classification file for the tutorial [(labelled as 'taxonomy.qza')](#input-preparation)
3. Metadata file [(refer to the sample metadata file)](#input-preparation)

   - It will be used to overlay metadata groups on triplot ordination
4. Environmental metadata file [(refer to the sample environmental metadata file)](#input-preparation)

   - It will be used to project environmental variables onto triplot ordination

### Steps
1. Upload input files
   ![triplot input](https://github.com/neufeld/AXIOME3-GUI/blob/master/tutorial_img/triplot_input.png)
2. Choose options
   ![triplot step](https://github.com/neufeld/AXIOME3-GUI/blob/master/tutorial_img/triplot_option.png)

3. Start analysis

When it's done running it should look like the following
   ![triplot done](https://github.com/neufeld/AXIOME3-GUI/blob/master/tutorial_img/triplot_done.png)

## Bubble plot
### Input(s)
1. Feature table (output of 'Denoise' module)

   - You may use the sample feature table for the tutorial [(labelled as 'merged_table.qza')](#input-preparation)
2. Taxonomic classification result (output of 'Analysis' module)

   - You may use the sample taxonomic classification file for the tutorial [(labelled as 'taxonomy.qza')](#input-preparation)
3. Metadata file [(refer to the sample metadata file)](#input-preparation)

   - It will be used to overlay metadata groups on triplot ordination

### Steps
1. Upload input files
   ![bubbleplot input](https://github.com/neufeld/AXIOME3-GUI/blob/master/tutorial_img/bubbleplot_input.png)
2. Choose options
   ![bubbleplot step](https://github.com/neufeld/AXIOME3-GUI/blob/master/tutorial_img/bubbleplot_option.png)

3. Start analysis

When it's done running it should look like the following
   ![bubbleplot done](https://github.com/neufeld/AXIOME3-GUI/blob/master/tutorial_img/bubbleplot_done.png)
