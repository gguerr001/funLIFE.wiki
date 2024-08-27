# Installation
### Download funLIFE and install dependencies

```
 git clone https://github.com/gguerr001/funLIFE.git funLIFE
 cd funLIFE/
```
funLIFE works using conda environments for easier integration of the different tools needed in the framework. Install the conda environments in `EMVS/` to run bacLIFE by running the following commands 

```
mamba env create -f ENVS/funLIFE_download.yml
mamba env create -f ENVS/funLIFE_environment.yml
mamba env create -f ENVS/antismash.yml
mamba env create -f ENVS/bigscape.yml
```
> Although it is possible to use `conda` instead of `mamba`, we strongly recommend using mamba for package installation due to its faster performance in installing all the required packages.

# Download genomes and reduce redundancy (optional)
### Download the accession names
To begin, it is necessary to activate the conda environment that contains all the required tools for establishing a connection with the NCBI database and downloading genomes.

```
conda activate funLIFE_download
cd download/
```

Retrieve a list of accesion IDs you are interested in processing with funLIFE (e.g All Mycobacterium RefSeq genomes) by extracting the SQL query (image below) from NCBI website search and integrating it in the following command:

```
esearch -db assembly -query '("Mycobacterium"[Organism] OR Mycobacterium[All Fields]) AND ("latest refseq"[filter] AND all[filter] NOT anomalous[filter])' | esummary | xtract -pattern         DocumentSummary -element AssemblyAccession > NCBI_accs.txt
```

![screenshot](https://user-images.githubusercontent.com/69348873/231155408-8ccbc10e-ce6f-4e24-bf2a-81c6e8f10aad.png)


### Download and uncompress the FASTA files

```
mkdir genomes/
cd genomes/
bit-dl-ncbi-assemblies -w ../NCBI_accs.txt -f fasta -j 10
gzip -d ./*.gz
```

### Download metadata and remove redundancy at >99.9% Average Nucleotide Identity (ANI)

```
cd ../
python main_script_download.py
```

### Making sure everything is ready
Before starting funLIFE, you should have the following in your directory (`funLIFE/download/`):
-   "genomes_renamed/": Directory where the non-redundant genomes with the filenames ready for funLIFE are stored.
-   "METADATA_MERGED.txt": File with the following columns: 'scientific_name', 'NCBIid', 'cluster_membership', 'representative' and 'bacLIFE_name'

> Remember to deactivate the conda environment `funLIFE_download` if you want to jump to the next section (**"Executing funLIFE"**) right after this one!

# Executing funLIFE clustering module
### Activate funLIFE clustering module conda environment and download dependencies. 

```
conda activate antismash_funLIFE
download-antismash-databases
conda deactivate 

conda activate funLIFE_environment
python src/download_dependencies.py

```
> All required databases for the clustering module are downloaded in advance to enable their usage on servers where the computing nodes lack internet connectivity.

### Install Genmark
```
bash src/install_genemark_conda.sh

export PATH=$PATH:/path/to/conda/.conda/envs/funLIFE_environment/genemark
export GENEMARK_PATH=/path/to/conda/.conda/envs/funLIFE_environment/genemark

```

### Prepare input files
The input must be FASTA assemblies stored in the `data/` directory, all with name that should follow the format "*Genus_species_strain_O.fna*". You have some example genomes in correct name format in the `data/` directory. Remember to remove them so they are not incorporated in your analysis
```
rm data/* 
```

If genomes were downloaded as described in the previous section **'Download genomes and reduce redundancy'**, the folder directory `download/genomes_renamed/` already contains the genome files in the correct name format and they only have to be moved to the `data/` folder .
```
mv download/genomes_renamed/* data/
```
 

To run funLIFE with your own genomes they should follow the format "*Genus_species_strain_O.fna*"* and be stored in the `data/`. Then, you  must use the script *src/rename_genomes.R* to change the input genome strain names into a bacLIFE friendly format in the following way:
```
Rscript src/rename_genomes.R data/ names_equivalence.txt
```
This script changes the name of the input genome files by replacing the strain name into a barcode to avoid funLIFE crashes \
I.e Pseudomonas_fluorescens_FDAARGOS-1088_O.fna --> Pseudomonas_fluorescens_X0001.fna \
The file "names_equivalence.txt" contains the correspondent name matching and needs to be present in the main directory before running funLIFE. If you downloadede your genomes as described above, the file `names_equivalence.txt`is already present in the main folder.

> *In the genome format name, the user must avoid adding any special characters, that is not a alphabet letter, number , dash or dot. This applies specially to the strain name which also should be of less than 10 characters long.
### Executing Snakemake

The configuration file 'config.json' allow users to change some important parameters that are used during the workflow
```
{
    "threads" : 24,
    "mcl_inflation_value": 3.0,
    "linclust_identity": 0.95,
    "phylo_database" : "amphora2"
}
```
-  'threads': number of cpus or threads to use 
-  'mcl_inflation_value': The inflation value utilized in the Markov clustering process determines the level of granularity in the resulting clusters. A default value of 3.0 is employed.
-  'linclust_identity': The default sequence similarity threshold applied for clustering prior to the Markov clustering is set at 0.95, which corresponds to a 95% sequence similarity level.
- 'phylo_database': Specifies the marker database to be used in PhyloPhlan3, with the default setting being "amphora2".

funLIFE is written using the Snakemake workflow manager and it can be executed using the following command from the main directory. 

```
snakemake -j 24 --use-conda
```

> `-j` specifies the number of maximum CPU cores to use for the whole process. If this flag is ommitted, Snakemake will use all the available CPU cores in the machine

### funLIFE outputs
Two primary output are generated in the main folder. 
-   `MEGAMATRIX_renamed.txt` is a matrix where each row represents a gene cluster, and each column represents the presence of these clusters in different genomes, along with their annotations from different databases. 
-   `big_scape_binary_table_renamed.txt` is a matrix where each row represents a Gene Cluster Family (GCF) or a cluster of Biosynthetic Gene Clusters (BGCs), and each column represents the presence of these clusters in different genomes. 

Intermediate outputs are stored in the intermediate_files/ directory. Within this folder, we can find different files such as:
-   `annot/` subdirectory contains the prokka outputs for each genome. These outputs include annotation files such as `.gbk`, `.faa`, `.gff`, and `.ffn`, among others.
-   `antismash/` folder contains the antiSMASH results for each genome.
-   `BiG-SCAPE/bigscape_output/` folder contains the output files of BiG-SCAPE. funLIFE uses as default the clustering at 0.70 BiG-SCAPE distance to generate the absence/presence table `big_scape_binary_table_renamed.txt`
-   `combined_proteins/` contains a fasta file `combined_proteins.fasta` with all the proteins of all fungi used as input.
-   `clustering/` contains the intermediate files of the clustering of proteins such as diamond blastp, MMseq2 and Markov clustering results. File `protein_cluster` is a fasta file which contains the aminoacid sequences of the representative protein of each protein cluster generated. This files is used as input for functional annotations to get insights of the function of each gene cluster.  
-   `pfam_out`, `dbcan_annotation`, `eggnog_annotation`, `cog_annotation` and `kegg_annotation` folders include the results of functional annotations of the representative protein sequence of each gene cluster generated in the clustering.

### Generate metadata

To be able to run the Lifestyle prediction module and the Shiny app (next modules of the funLIFE pipeline) you have to modify the `mapping_file.txt` file. This file is generated at the end of the clustering module in the main folder. It consists of a two column tab-separated file where the first column specifies the genome name (as established in the `data/` directory) and the second column specifies the Lifestyle of that genome. Every genome lifestyle is annotated as 'Unknown' when the file is generated. User have to manually annotate the genomes with their information of interest. Genomes with no lifestyle information must be annotated as "Unknown". Note that additional columns can be added to the file with other metadata information.


# Lifestyle prediction module
The user can test the predictability of their metadata with the machine learning model random forest using the script `src/classifier.R` and specifying the location of `mapping_file.txt` and `MEGAMATRIX_renamed.txt` in addition to the column name of the metadata variable that the user wants to predict

```
Rscript classifier_src/classifier.R mapping_file.txt MEGAMATRIX_renamed.txt Lifestyle
```
ROC plots showing the model evaluation for the different classes present in the metadata column shosen are generated and stored in `classifier/`

If good accuracy is accomplished, the user can use the model for predictions of genomes labeled as 'Unknown' in the mapping file. The resulting augmented metadata is stored in the new file `mapping_file_augmented.txt`
  
# funLIFE App (Analytical module)
In order to initiate the shiny app, the following snakemake output files need to be droped in the 'Shiny_app/input/' directory.


-   `MEGAMATRIX_renamed.txt`
-   `mapping_file.txt` or `mapping_file_augmented.txt` (if `mapping_file_augmented.txt` is used, name should be changed to `mapping_file.txt` in the 'Shiny_app/input/' so it can be readed in the app)
-   `intermediate_files/BiG-SCAPE/big_scape_binary_table_renamed.txt`
-   `intermediate_files/BiG-SCAPE/annotation.txt`
-   `intermediate_files/combined_proteins/combined_proteins.fasta`
-   `names_equivalence.txt`

To be able to see the antismash user interface of each input genome within the funLIFE Shiny app, the folder `intermediate_files/antismash/` needs to be placed in the `Shiny_app/` folder. 

Users have the option to either manually relocate these files or utilize the following script from the main funLIFE directory to automatically transfer all the required files to the 'Shiny_app/input/' directory.

```
python src/prepare_app_inputs.py
```

After having prepared these input files, users should move the working directory to `Shiny_app/` and open the script `app.R` in Rstudio and click in the upper right '**run app**' button to initiate the funLIFE app and enjoy visualizing all their results!
Note that user may move the `Shiny_app/` folder and all its content to a local computer and lunch Rstudio locally.
All packages needed for the app are automatically installed when running the app if they are not installed. /
An example of the app can be found in `app_example.zip`

The funLIFE app is a comprehensive tool designed to analyze the distribution of genes and biosynthetic gene clusters across genomes. It is composed of five sections, each with specific functions and features aimed at providing users with a visual representation of the vast amounts of data generated by the analysis. Let’s look at each section of the app:

### Exploration
This first section enables the user to perform Principal Coordinate Analysis (PCoA) based on dice dissimilarity and dendrogram visualization of the gene level and Biosynthetic Gene (BGC) level absence/presence matrices, both levels being divided into different tabs in the app. Users can annotate the plots with the different columns present in the metadata file: mapping_file.txt. The gene level matrix can also be aggregated by a database ID such as COG, KEGG, DBCAN, and PROKKA. BGCs can also be visualized in a heatmap.

### Clustering
The clustering section offers different methods for clustering (knn, hdbscan, cut dendrogram) in order to generate new bacterial groups and metadata. Clustering can be performed on the two principal components (visualized in the previous section) of the chosen matrix by knn or hdbscan, and cutting the dendrogram created with the chosen matrix”. Once the clustering is done, the user can visualize the distribution of the predicted lifestyles in each cluster made in the tab 'Lifestyle Preservation'

### Pan-core analysis
Pancore analysis, provides an overview of the pancore-gene clusters or pancore-BGC clusters defined by the original metadata or the new bacterial groups new metadata generated in clustering. The COG hierarchy functional annotation of the gene clusters present in each genome is shown in the "Pan-Genome" tab. Users can group genomes by metadata categories to view the variance in functionality and number of genes. The "Core-Genome" section presents the functions of the core-gene clusters of the complete dataset as well as the core-gene clusters of metadata groups and their overlap. The number of unique genes per sample can also be extracted from the subsection “Unique Genes”, and a brief overview of the COG categories and their description can be observed in the last subsection: “About”

### Statistics
This section generates different plots to visualize the gene level and BGC level statistics between the previously established bacterial groups, generated in the Clustering section. The statistics can be done at the gene level (MCL, COG, KEGG, DBCAN, PROKKA) and at the BGC level (per Gene Cluster Family - GCF). Fisher test in combination with basic relative presence statistics are used to study the distribution of the gene clusters among the metadata.” Since these are paired tests, two groups must be selected by the user for the comparison. Once selected, the button “Go” can be pressed and the user can move onto the “Statistics” subsection, where the plots will be shown. The user also has the option to look for specific queries in the new mapping file (shown in the main page of this section) and even download those selected queries or the full table.

### Download fasta
Users can download the sequences in fasta format of a gene cluster or database id of interest of the complete dataset or specific bacteria