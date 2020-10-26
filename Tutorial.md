# AXIOME3-GUI Usage Tutorial

## Input preparation
Prior to following this tutorial, please download input files (FASTQ files, manifest file, metadata file) [here](https://drive.google.com/drive/folders/1gNgV43MtoocF2OVcAXGknE4kJSYIFnFK?usp=sharing)

After downloading input files for the tutorial, make sure to...

1. Place the FASTQ files in the directory of your choice

   Make sure to have FASTQ files on the __same machine as the AXIOME3_GUI app is installed__

   *If you installed the app on a local computer, store the data on the local computer*

   *If you installed the app on a remote server, store the data on the remote server*

2. Modify 'sample_manifest.txt' file
   ```
   sample-id,absolute-filepath,direction
   sample1,ABSOLUTE_PATH_TO_DIR/sample1_forward.fastq.gz,forward
   sample1,ABSOLUTE_PATH_TO_DIR/sample1_reverse.fastq.gz,reverse
   sample2,ABSOLUTE_PATH_TO_DIR/sample2_forward.fastq.gz,forward
   sample2,ABSOLUTE_PATH_TO_DIR/sample2_reverse.fastq.gz,reverse
   sample3,ABSOLUTE_PATH_TO_DIR/sample3_forward.fastq.gz,forward
   sample3,ABSOLUTE_PATH_TO_DIR/sample3_reverse.fastq.gz,reverse
   ```

   Replace `ABSOLUTE_PATH_TO_DIR` with the path to directory FASTQ files are in (if you install the app on a remote server, FASTQ files MUST BE stored on the remote server, and replace `ABSOLUTE_PATH_TO_DIR` with the path to directory __on the server__)

   For example, if you place FASTQ files in `/home/some_user/my_dir`, manifest file would look like the following:
   ```
   sample-id,absolute-filepath,direction
   sample1,/home/some_user/my_dir/sample1_forward.fastq.gz,forward
   sample1,/home/some_user/my_dir/sample1_reverse.fastq.gz,reverse
   sample2,/home/some_user/my_dir/sample2_forward.fastq.gz,forward
   sample2,/home/some_user/my_dir/sample2_reverse.fastq.gz,reverse
   sample3,/home/some_user/my_dir/sample3_forward.fastq.gz,forward
   sample3,/home/some_user/my_dir/sample3_reverse.fastq.gz,reverse
   ```

## Input Upload
### Input file(s)
1. Manifest file
2. FASTQ files (stored on the same machine AXIOME3_GUI app is installed)

### Steps
1. Upload manifest file
2. Choose options
   1. Sample Type: Currently, AXIOME3 only supports paired-end reads
   2. Input Format: 
   3. multiple run

![Input upload step 1](https://github.com/neufeld/AXIOME3-GUI/blob/master/tutorial_img/input_upload_step1.png)

## Denoise
### Input file(s)

## Analysis
### Input file(s)

## Extension
### Input file(s)
