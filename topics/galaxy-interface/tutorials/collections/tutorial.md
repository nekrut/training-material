---
layout: tutorial_hands_on
redirect_from:
  - /topics/galaxy-data-manipulation/tutorials/collections/tutorial
  - /topics/galaxy-data-manipulation/tutorials/processing-many-samples-at-once/tutorial
  - /topics/galaxy-interface/tutorials/processing-many-samples-at-once/tutorial

title: "Using dataset collections"
zenodo_link: 'https://zenodo.org/record/5119008'
tags:
- collections
level: Intermediate
questions:
  - "How to manipulate large numbers of datasets at once?"
objectives:
  - "Understand and master dataset collections"
time_estimation: "30m"
key_points:
  - "Multiple datasets can be combined in a collection."
  - "This significantly simplifies the analysis."
  - "This tutorial showed how to (1) create collection, (2) run tools on a collection, (3) combine collection elements into a final analysis results."
  - "There are a variety of **Collection operation** tools allowing to perform a variety of transformations."
contributions:
  authorship:
    - nekrut
    - tflowers15
  funding:
    - unimelb
    - melbournebioinformatics
    - AustralianBioCommons

subtopic: manage

recordings:
- youtube_id: uN6nP3I7QLE
  captioners:
  - delphine-l
  date: '2023-05-09'
  length: 13M
  speakers:
  - delphine-l
- captioners:
  - annefou
  - mariipia10
  date: '2021-08-09'
  length: 11M
  youtube_id: uZUt9XIHUQo
  speakers:
  - nekrut

---

{% snippet faqs/gtn/galaxy_tested_with.md version="26.2" %}

Here we will show Galaxy features designed to help with the analysis of large numbers of samples. When you have just a few samples - clicking through them is easy. But once you've got hundreds - it becomes very annoying. In Galaxy we have introduced **Dataset collections** that allow you to combine numerous datasets in a single entity that can be easily manipulated.


# Getting data

First, we need to upload datasets. Cut and paste the following URLs to Galaxy upload tool (see a {% icon tip %} **Tip** on how to do this [below](#tip-upload-fastqsanger-datasets-via-links)).

```
https://zenodo.org/record/5119008/files/M117-bl_1.fq.gz
https://zenodo.org/record/5119008/files/M117-bl_2.fq.gz
https://zenodo.org/record/5119008/files/M117-ch_1.fq.gz
https://zenodo.org/record/5119008/files/M117-ch_2.fq.gz
https://zenodo.org/record/5119008/files/M117C1-bl_1.fq.gz
https://zenodo.org/record/5119008/files/M117C1-bl_2.fq.gz
https://zenodo.org/record/5119008/files/M117C1-ch_1.fq.gz
https://zenodo.org/record/5119008/files/M117C1-ch_2.fq.gz
```

> <hands-on-title>Set format to `fastqsanger.gz`</hands-on-title>
> The above datasets are in `fastqsanger.gz` format. Galaxy is fairly good at correctly identifying the datatype/format for imported/uploaded datasets. However, if Galaxy does not default to the correct datatype, this can be set manually. Another option available is to specify the datatype when uploading/importing the datasets. The {% icon tip %} **Tip** sections below explains how to upload these data and set the correct format. There is a variety of [fastq format flavors](https://en.wikipedia.org/wiki/FASTQ_format) and it can be difficult to guess them automatically.
>
> {% snippet faqs/galaxy/datasets_import_via_link.md format="fastqsanger.gz" %}
>
> {% snippet faqs/galaxy/datasets_change_datatype.md datatype="fastqsanger.gz" %}
>
{: .hands_on}

## About these datasets

These datasets represent genomic DNA (enriched for mitochondria via a long range PCR) isolated from blood (`bl`) and cheek (buccal swab, `ch`) of mother (`M117`) and her child (`M117C1`) that was sequenced on an Illumina miSeq machine as paired-read library (250-bp reads; see our [2014](http://www.pnas.org/content/111/43/15474.abstract) manuscript for **Methods**):

- `M117-bl_1` - family 117, mother, *forward* (**F**) reads from **blood**
- `M117-bl_2` - family 117, mother, *reverse* (**R**) reads from **blood**
- `M117-ch_1` - family 117, mother, *forward* (**F**) reads from **cheek**
- `M117-ch_2` - family 117, mother, *reverse* (**R**) reads from **cheek**
- `M117C1-bl_1`- family 117, child, *forward* (**F**) reads from **blood**
- `M117C1-bl_2`- family 117, child, *reverse* (**R**) reads from **blood**
- `M117C1-ch_1`- family 117, child, *forward* (**F**) reads from **cheek**
- `M117C1-ch_2`- family 117, child, *reverse* (**R**) reads from **cheek**

# Creating a paired dataset collection

You can see that there are eight datasets forming four pairs. Obviously, we can manipulate them one-by-one (e.g. start four mapping jobs, call variants four times and so on), but this will unnecessarily tedious. Moreover, imagine if you have 100s or 1,000s of pairs: it will be impossible to process them individually.

This is exactly why we developed collections. Dataset collections allow combining multiple datasets into a single entity. Thus, instead of dealing with four, a hundred, or a thousand of individual datasets you have only one item in Galaxy history to deal with.

Because our data is *paired* we need to create a hierarchical collection called a **Paired Dataset Collection** or **Paired Collection**. In such collections there are two layers. The first layer corresponds to individual samples (e.g. `M117-bl`). The second layer represent `forward` and `reverse` reads corresponding to each sample:


![paired collection](../../images/collections/paired_collection.svg "The logic of Paired Collection. Here <em>N</em> datasets are bundled into a paired collection with two layers. The first layer corresponds to samples and the second to forward and reverse reads within each sample.")


## Selecting Datasets and Building a Collection

To begin creating a collection we need to select datasets we would like to bundle. This is done using checkbox button {% icon galaxy-selector %} of Galaxy's history menu. Figure 2 below shows selecting all eight datasets and opening the selection dropdown on `usegalaxy.org`.

![selecting multiple datasets for list builder](../../images/collections/collections_select_datasets_build.png "Selecting multiple datasets and opening the collection builder menu in Galaxy's history panel.")

After selecting the datasets to be included in the collection, there are two options for building the collection: (1) **Auto Build List** and (2) **Advanced Build List**. Selecting **Advanced Build List** opens the Galaxy collection builder at the first step, which shows all six collection builder options (Figure 3). In this case Galaxy has automatically identified that the selected datasets are paired-end (as the dataset names contain `_1` and `_2`) and has pre-selected the **List of Paired Datasets** option, indicated by the box outlined in dark blue. If the selected datasets are not recognised as paired-end by Galaxy, then the **Flat List** option will be selected by default.

![collection list builder type selection](../../images/collections/collections_list_builder_select_type.png "Step 1 of the List Builder on usegalaxy.org with List of Paired Datasets automatically selected.")

> <comment-title>Using Auto Build List</comment-title>
>
> If using the **Auto Build List** option after selecting datasets, the collection builder will determine if the selected datasets are best suited for the **Flat List** or **List of Paired Datasets** option based on the dataset names and skip directly to the builder step. If all datasets have paired-end indicators (e.g. `_F` and `_R`, `_1` and `_2`, or `.1` and `.2`) and Galaxy is able to match up pairs of datasets with identical names only differing by the paired-end indicator, then Galaxy will select **List of Paired Datasets**. Alternatively, if there are no paired-end indicators identified, then Galaxy will select **Flat List**.
>
{: .comment}

> <comment-title>A Note on Galaxy Terminology</comment-title>
>
> Within Galaxy the terms "Collection" and "List" are used interchangeably.
> 
{: .comment}

> <comment-title>Collection/List Builder</comment-title>
>
> There are six options for creating collections available through the Galaxy **List Builder**:
> - **Flat List**: This option creates a simple flat list of files. If your data isn't nested and does not contain paired datasets, this is the option to choose.
> - **List of Paired Datasets**: This option creates a list of paired datasets (e.g., paired-end data from Illumina and ElementBio); use this option if all of your data should be paired off.
> - **Rule Builder**: The rule builder allows building arbitrarily nested collections of data with reproducible metadata parsing and other advanced features.
> - **Mixed List of Paired and Unpaired Datasets**: For studies that have a mix of paired and unpaired data, this may be the right choice. Existing tools and workflows may have to be updated to allow this modality though.
> - **Nested List of Datasets**: A nested list of datasets. This type of collection is a list where each element is in turn a list of datasets. The outer list identifier might group samples together by condition, sample type, etc.
> - **Nested List of Dataset Pairs**: A nested list of dataset pairs. This type of collection is a list where each element is in turn a list of pairs of datasets.
>
> The most commonly used options are **Flat List** and **List of Paired Datasets**.
> 
{: .comment}

After selecting the type of **List Builder**, in this instance **List of Paired Datasets**, click **Next** at the bottom of the page to progress to the **Auto Pairing** page (Figure 4). In this case Galaxy automatically assigned pairs using the `_1` and `_2` endings of dataset names. The paired datasets are shown under **Auto-matched Pairs**. Let's however pretend that this did not happen. Delete the text in the two **Filter text** text boxes (free text boxes pre-filled with `_1` and `_2`). The interface will change into its unpaired state (all datasets will be listed under **Un-matched Datasets**).

![auto pairing step in list builder](../../images/collections/collections_list_builder_pairing.png "Step 2 (Auto Pairing) of the List Builder on usegalaxy.org matching forward (_1) and reverse (_2) pairs.")

Here datasets containing the first (forward) and the second (reverse) read are differentiated by having `_1` and `_2` in the filename. We can use this feature in the dataset collection builder to pair our datasets. Type `_1` in the left **Filter text** text box and `_2` in the right. You will see that the dataset collection builder will automatically pair the datasets once both filters are set. Once all datasets have been assigned to a pair, click on **Next** at the bottom of the page to progress to the **Builder** page.

The **Builder** page (Figure 5) again shows the datasets to be assigned to each pair and the corresponding *List Identifier* that will be used in the created collection (this will generally be the base of the dataset name, i.e. without the paired-end indicator). There are also options to remove the extensions from the dataset names (e.g. `.fq.gz`) and to hide the original dataset elements in the history, which are both toggled on by default. The new collection must be given a name before it can be created. Type `M117-collection` in the **Name** text box and create the collection by clicking **Build**. A new collection item will appear in the history and the original `.fq.gz` datasets will be hidden.

![using collection builder](../../images/collections/collections_create_collection.png "Step 3 (Builder) of the List Builder on usegalaxy.org with M117-collection named and ready to build.")

## Viewing Datasets in a Paired-end Collection

Clicking on a collection in the history will expand it to show the four pairs it contains. Clicking individual pairs will expand them further to reveal **forward** and **reverse** datasets, as shown below in Figure 6.

![expanding collection](../../images/collections/collections_viewing_datasets.png "Clicking a paired collection in the history panel and opening a pair reveals its forward and reverse datasets.")

# Processing data organized as a collection

By now we see that a collection can be used to bundle a large number of items into a single history item. Galaxy tools take collection as input. Let's map reads contained in collection `M117-collection` against human mitochondrial genome. Before we can do this we need to upload mitochondrial genome using the following URL (see a {% icon tip %} **Tip** on how to do this [below](#tip-importing-via-links)):

```
https://zenodo.org/record/5119008/files/chrM.fa.gz
```

> <hands-on-title>Set format to `fasta.gz`</hands-on-title>
> The above dataset is in `fasta.gz` format. The {% icon tip %} **Tip** section below explains how to upload these data and set the correct format.
>
> {% snippet faqs/galaxy/datasets_import_via_link.md reset_form="True" link="https://zenodo.org/record/5119008/files/chrM.fa.gz" format="fasta.gz" %}
{: .hands_on}

## Mapping reads

{% tool Map with BWA-MEM %} is a widely used sequence aligner for short-read sequencing datasets such as those we are analysing in this tutorial. (You can find the tool by typing `BWA MEM` in the search box at the top left corner of Galaxy interface).

> <hands-on-title>Map sequencing reads to reference genome</hands-on-title>
>
> Run {% tool [Map with BWA-MEM](toolshed.g2.bx.psu.edu/repos/devteam/bwa/bwa_mem/0.7.19+galaxy2) %} with the following parameters:
>    - *"Will you select a reference genome from your history or use a built-in index?"*: `Use a genome from history and build index`
>        - {% icon param-file %} *"Use the following dataset as the reference sequence"*: `chrM.fa.gz` (The mitochondrial genome we just uploaded)
>    - *"Single or Paired-end reads"*: `Paired Collection`
>        - {% icon param-file %} *"Select a paired collection"*: `M117-collection` (the collection we built at the beginning of this tutorial.)
>    - *"Set read groups information?"*: `Do not set`
>    - *"Select analysis mode"*: `1.Simple Illumina mode`
>    - *"BAM sorting mode"*: `Sort by chromosomal coordinates`
>
> The interface should look like this:
>
> ![bwa_mem_interface](../../images/collections/bwa_mem_interface_coll_tut.png "Tool interface")
>
>    - Click **Run Tool** button
>
{: .hands_on}

You will see jobs being submitted and new datasets appearing in the history. Because our collection contains four paired datasets Galaxy will actually generate four separate {% tool Map with BWA-MEM %} jobs. In the end this {% tool Map with BWA-MEM %} run will produce a new collection containing four (4) BAM datasets. Let's look at this collection by clicking on it (panel **A** in the figure below). You can see that now this collection is no longer paired (compared to the collection we created in the beginning of this tutorial). This is because {% tool Map with BWA-MEM %} takes forward and reverse data as input, but produces only a single BAM dataset as the output. So what we have in the result is a *list* of four dataset (BAM files; panel **B**). If you click on any of the datasets you will see that it is indeed a BAM dataset (panel **C**).

![bwa_memCollection_ABC](../../images/collections/collection_expansion.svg)

## Calling variants

After we mapped reads against the mitochondrial genome, we can now call variants. In this step a variant calling tool {% tool Call variants with LoFreq %} will take a collection of BAM datasets (the one produced by {% tool Map with BWA-MEM %}), identify differences between reads and the reference, and output these differences as a collection of [VCF](https://en.wikipedia.org/wiki/Variant_Call_Format) datasets.

> <hands-on-title>Call variants  </hands-on-title>
>
> Run {% tool [Call variants](toolshed.g2.bx.psu.edu/repos/iuc/lofreq_call/lofreq_call/2.1.5+galaxy3) %} with the following parameters:
>    - {% icon param-file %} *"Input reads in BAM format"*: `Map with BWA-MEM...` (output of {% tool Map with BWA-MEM %})
>    - *"Choose the source for the reference genome"*: `History`
>        - {% icon param-file %} *"Reference"*: `chrM.fa.gz (as fasta)` (Input dataset)
>    - *"Call variants across"*: `Whole reference`
>    - *"Types of variants to call"*: `SNVs and indels`
>
> The interface should look like this:
>
> ------
>
> ![lofreq_interface](../../images/collections/lofreq_interface.png)
>
> ------
>
>    - Click **Run Tool** button
>
{: .hands_on}

## Create table of variants using **SnpSift Extract Fields**

We will now convert VCF datasets into tab delimited format as it will be easier to work with. This will be done with {% tool SnpSift %}: a tool specifically designed for manipulation of tab-delimited data.


> <hands-on-title>Create table of variants</hands-on-title>
>
> Run {% tool [SnpSift Extract Fields](toolshed.g2.bx.psu.edu/repos/iuc/snpsift/snpSift_extractFields/5.4.0c+galaxy1) %} with the following parameters:
>    - {% icon param-file %} *"Variant input file in VCF format"*: `Call variants on collection...` (output of {% tool Call variants with LoFreq %})
>    - *"Fields to extract"*: `CHROM POS REF ALT QUAL DP AF SB DP4`
>    - *"One effect per line"*: `Yes`
>    - *"multiple field separator"*: leave blank (default)
>    - *"empty field text"*: leave blank (default)
>
> The interface should look like this:
>
> ------
>
> ![snpsift_interface](../../images/collections/snpsift_interface.png)
>
> ------
>
>    - Click **Run Tool** button
>
{: .hands_on}


As a result of this operation we now have a collection of four tab delimited files. Yet, ultimately we want to summaize these data as one final table. The next step does just that.

## Collapse data into a single dataset

We now extracted meaningful fields from VCF datasets. But they still exist as a collection. To move towards secondary analysis we need to **collapse** this collection into a single dataset with {% tool Collapse Collection %}. For more information about collapsing collections see this video:

{% include _includes/youtube.html id="ypuFZ1RKMIY" title="Collapsing collections" %}

> <hands-on-title>Collapse a collection</hands-on-title>
>
> Run {% tool [Collapse Collection](toolshed.g2.bx.psu.edu/repos/nml/collapse_collections/collapse_dataset/5.1.0) %} with the following parameters:
>    - {% icon param-collection %} *"Collection of files to collapse into single dataset"*: `SnpSift Extract Fields ...` (output of {% tool SnpSift Extract Fields %})
>    - "*Keep one header line*": `Yes`
>    - "*Prepend File name*": `Yes`
>    - "*Where to add dataset name*": `Same line and each line in dataset`
>
> The interface should look like this:
>
> ------
>
> ![collapse_collection_interface](../../images/collections/collapse_collection.png)
>
> ------
>
>    - Click **Run Tool** button
>
{: .hands_on}

You can see that this tool takes lines from all collection elements (in our case we have four), adds element name as the first column, and pastes everything together. So if we have a collection as an input:

> <code-in-title>A collection with four items</code-in-title>
> A collection element named `M117-bl.fq`:
>
>```
>CHROM	POS	REF	ALT	QUAL	DP	AF	SB	DP4
>chrM	152	T	C	3707.0	1242	0.995974	0	2,2,540,697
>chrM	16519	T	C	35149.0	1033	0.998064	0	1,1,611,420
>```
>
> A collection element named `M117-ch.fq`:
>
>```
>CHROM	POS	REF	ALT	QUAL	DP	AF	SB	DP4
>chrM	152	T	C	4098.0	1440	0.998611	0	0,1,575,863
>chrM	16519	T	C	36574.0	1039	0.995188	2	3,0,713,321
>```
>
> A collection element named `M117C1-bl.fq`:
>
>```
>CHROM	POS	REF	ALT	QUAL	DP	AF	SB	DP4
>chrM	152	T	C	4888.0	1235	1.0	0	0,0,548,687
>chrM	16519	T	C	35220.0	1042	0.99904	0	0,0,598,443
>```
>
> A collection element named `M117C1-ch.fq`:
>
>```
>CHROM	POS	REF	ALT	QUAL	DP	AF	SB	DP4
>chrM	152	T	C	2757.0	1413	0.997169	0	2,2,576,833
>chrM	16455	G	A	54.0	100	0.04	0	89,7,4,0
>chrM	16519	T	C	36363.0	1061	0.99246	6	3,4,691,362
>```
>
{: .code-in}

We will have a single dataset as the output:

> <code-out-title>A single dataset</code-out-title>
>
> then the {% tool Collapse Collection %} will produce this:
>
>```
>Sample	CHROM	POS	REF	ALT	QUAL	DP	AF	SB	DP4
>M117-bl.fq	chrM	152	T	C	3707.0	1242	0.995974	0	2,2,540,697
>M117-bl.fq	chrM	16519	T	C	35149.0	1033	0.998064	0	1,1,611,420
>M117-ch.fq	chrM	152	T	C	4098.0	1440	0.998611	0	0,1,575,863
>M117-ch.fq	chrM	16519	T	C	36574.0	1039	0.995188	2	3,0,713,321
>M117C1-bl.fq	chrM	152	T	C	4888.0	1235	1.0	0	0,0,548,687
>M117C1-bl.fq	chrM	16519	T	C	35220.0	1042	0.99904	0	0,0,598,443
>M117C1-ch.fq	chrM	152	T	C	2757.0	1413	0.997169	0	2,2,576,833
>M117C1-ch.fq	chrM	16455	G	A	54.0	100	0.04	0	89,7,4,0
>M117C1-ch.fq	chrM	16519	T	C	36363.0	1061	0.99246	6	3,4,691,362
>```
{: .code-out}

you can see that added a column with dataset ID taken from collection element name.

## We did not fake this:
The history described in this page is accessible directly from here:

* History [**Collections (full analysis)**](https://usegalaxy.org/u/cartman/h/collection-tutorial)

From there you can import histories to make them your own.


# Collection operations

In this brief analysis we took four paired datasets, created a collection, analyzed this collection, and finally created a single report. Such a "lifecycle" is shown in the figure below. Here we started with eight fastq datasets representing four paired-end samples. A paired collection was reduced to a list of BAM datasets by {% tool [Map with BWA-MEM](toolshed.g2.bx.psu.edu/repos/devteam/bwa/bwa_mem/0.7.19+galaxy2) %}. Variant calling by {% tool [Call variants](toolshed.g2.bx.psu.edu/repos/iuc/lofreq_call/lofreq_call/2.1.5+galaxy3) %} and field extraction with {% tool [SnpSift Extract Fields](toolshed.g2.bx.psu.edu/repos/iuc/snpsift/snpSift_extractFields/5.4.0c+galaxy1) %} maintained collection structure: these tools processed four individual datasets changing their formats from BAM to VCF, and from VCF to tab-delimited. Finally, we collapsed the collection by merging its content into a single dataset.

![Collection lifecycle](../../images/collections/collection_lifecycle.svg "Collection lifecycle. Arrows = individual fastq datasets; Four shades of yellow = four samples analyzed in this example.")

The last step of our analysis, collapsing a collection, is an example of a *collection operation*. On `usegalaxy.org`, the **Collection Operations** section of the tool panel organizes all 27 collection tools into six categories:

- **Build** — create new collections from individual datasets, sample sheets, or split files
- **Restructure** — change nesting depth, merge collections, split mixed collections, or join columns across elements
- **Filter** — remove failed, empty, null, or unwanted elements from a collection
- **Pair and Combine** — zip/unzip pairs, compute cross products, harmonize two collections, or collapse a collection into one dataset
- **Sort and Label** — reorder elements, apply tags, or rename element identifiers
- **Extract** — pull datasets, identifiers, or sample sheet metadata out of a collection, or apply rule-based transformations

Below is a complete reference to every tool in the **Collection Operations** section as it appears on `usegalaxy.org`.

## Build

### Build list

{% tool [Build list](__BUILD_LIST__) %} creates a new list collection from individual datasets or existing collections.

This tool combines individual datasets or collections into a new collection. You can build a flat list from individual datasets (case **A**), combine a collection with individual datasets to create a nested collection (case **B**), or combine two or more equal-length collections into a nested collection (case **C**).

![Build list](../../images/collections/build_list.svg "Build list: creating a flat or nested list collection from datasets or existing collections.")

### Duplicate file to collection

{% tool [Duplicate file to collection](__DUPLICATE_FILE_TO_COLLECTION__) %} creates a list collection by duplicating a single dataset *N* times.

Given one input dataset, a copy count *N*, and a base name, this tool produces a list collection containing *N* identical copies numbered automatically (for example, `sample_1`, `sample_2`, `sample_3`). This is useful when a workflow or downstream tool expects a list collection input rather than a single dataset, without having to upload the same file multiple times.

![Duplicate file to collection](../../images/collections/duplicate_file_to_collection.svg "Duplicate file to collection: repeating a single dataset N times into a list collection.")

### Convert sample sheet

{% tool [Convert sample sheet](__CONVERT_SAMPLE_SHEET__) %} strips sample sheet metadata and produces a regular list collection.

A Galaxy sample sheet pairs each dataset with structured metadata columns (such as replicate, condition, or tissue). This tool removes the metadata layer and outputs the corresponding standard list collection (`list`, `list:paired`, etc.) without modifying the underlying datasets, allowing use with tools or workflows that do not accept sample sheets directly.

![Convert sample sheet](../../images/collections/convert_sample_sheet.svg "Convert sample sheet: stripping metadata from a sample sheet to produce a standard list collection.")

### Split file

{% tool [Split file](toolshed.g2.bx.psu.edu/repos/bgruening/split_file_to_collection/split_file_to_collection/0.5.2) %} splits a single file into a dataset collection.

This tool partitions a single input dataset (such as a FASTA, FASTQ, tabular, or generic text file) into multiple chunks — by number of output files, number of records/lines per chunk, or a regular expression — and packages the resulting chunks into a list collection for parallel downstream processing.

## Restructure

### Flatten collection

{% tool [Flatten collection](__FLATTEN__) %} collapses a nested collection into a simple flat list.

This tool takes a nested collection — such as a list of lists (`list:list`), a list of dataset pairs (`list:paired`), or deeper hierarchies — and flattens it into a single `list`. Element identifiers from each nesting level are joined together using a configurable separator (`_` by default, or `:` / `-`) to form unique flat identifiers.

![Flatten collection](../../images/collections/flatten.svg "Flatten collection: collapsing a nested collection hierarchy into a single flat list.")

### Nest collection

{% tool [Nest collection](__NEST__) %} wraps each element of a collection inside its own inner list, adding one nesting level.

This tool takes a collection (for example, a `list` with elements `[A, B, C]`) and produces a nested collection (`list:list`) where each top-level element becomes a single-element inner list (`[A -> [A], B -> [B], C -> [C]]`). It is useful for matching the nesting depth expected by a downstream tool or workflow.

![Nest collection](../../images/collections/nest.svg "Nest collection: adding a nesting level by wrapping each element in its own inner list.")

### Merge collections

{% tool [Merge collections](__MERGE_COLLECTION__) %} concatenates two or more collections into a single collection.

Elements from the first collection appear first, followed by elements from the second, and so on. When input collections share identical element identifiers, the **Advanced Options** conflict-handling menu controls how duplicates are resolved:

- **Keep first instance** (default) — retains only the first occurrence of a duplicated identifier and drops later ones.
- **Keep last instance** — retains the last occurrence of a duplicated identifier.
- **Append suffix to conflicted element identifiers** — keeps all occurrences and appends `_1`, `_2`, etc. to every conflicted identifier.
- **Append suffix to conflicted element identifiers after first one encountered** — leaves the first occurrence unchanged and appends `_2`, `_3`, etc. to subsequent duplicates.
- **Append suffix to every element identifier** — appends `_1`, `_2`, etc. to every element identifier regardless of whether it conflicts.
- **Fail collection creation** — triggers an error if any duplicate identifiers are encountered.

![Merge collections](../../images/collections/merge.svg "Merge collections: combining multiple collections into one with configurable duplicate-identifier handling.")

### Split Paired and Unpaired

{% tool [Split Paired and Unpaired](__SPLIT_PAIRED_AND_UNPAIRED__) %} separates a mixed collection (`list:paired_or_unpaired`) into two separate collections:

- **Paired output** (`list:paired`) — elements containing both `forward` and `reverse` datasets.
- **Unpaired output** (`list`) — single (unpaired) elements.

This allows routing paired-end and single-end samples from a mixed study to separate branches of a workflow.

![Split Paired and Unpaired](../../images/collections/split_paired_unpaired.svg "Split Paired and Unpaired: separating paired and unpaired elements into distinct collections.")

### Column join

{% tool [Column join](toolshed.g2.bx.psu.edu/repos/iuc/collection_column_join/collection_column_join/0.0.3) %} merges tabular elements of a collection side-by-side on a shared key column.

Given a collection of tabular datasets (for example, per-sample count tables), merging on the first column computes the union of keys across all elements and places the corresponding values from each sample into adjacent columns of a single combined table.

![Column join](../../images/collections/join_on_column.svg "Column join: joining tabular collection elements side-by-side on a shared key column.")

## Filter

### Filter failed datasets

{% tool [Filter failed datasets](__FILTER_FAILED_DATASETS__) %} removes datasets in the failed (red) error state from a collection.

When one or more samples fail during a multi-sample analysis, this tool strips the failed elements (or optionally replaces them with a fallback dataset) so downstream steps can continue on the remaining elements without restarting the entire analysis.

![Filter failed datasets](../../images/collections/filter_error.svg "Filter failed datasets: removing failed (error) datasets from a collection.")

### Filter empty datasets

{% tool [Filter empty datasets](__FILTER_EMPTY_DATASETS__) %} removes empty (zero-byte) datasets from a collection.

A dataset is considered empty if it contains zero bytes of actual data (including compressed archives that decompress to nothing). Removing empty elements (or optionally replacing them with a fallback dataset) prevents downstream tools from failing on empty inputs.

![Filter empty datasets](../../images/collections/filter_empty.svg "Filter empty datasets: removing empty (zero-byte) datasets from a collection.")

### Filter null elements

{% tool [Filter null elements](__FILTER_NULL__) %} removes null (missing) placeholder elements from a collection.

Null elements appear when a conditional workflow step is skipped for certain samples or when an expression tool outputs `null`. This tool removes those placeholders (or optionally replaces them with a fallback dataset) so downstream tools receive only valid datasets.

![Filter null elements](../../images/collections/filter_null.svg "Filter null elements: removing null placeholder elements from a collection.")

### Keep success

{% tool [Keep success](__KEEP_SUCCESS_DATASETS__) %} retains only datasets in the success (green/`ok`) state from a collection.

This is stricter than **Filter failed datasets**: in addition to removing failed (red) datasets, **Keep success** also removes elements in any other non-`ok` state, such as paused (gray) or queued/running elements (with an optional replacement dataset).

![Keep success](../../images/collections/keep_success.svg "Keep success: retaining only datasets in the ok (green) state.")

### Filter collection

{% tool [Filter collection](__FILTER_FROM_FILE__) %} splits a collection into *filtered* and *discarded* collections using a list of element identifiers supplied in a text file (one identifier per line).

The **How should the elements to remove be determined?** dropdown offers two modes:

- **Remove if identifiers are ABSENT from file** — keeps only elements whose identifiers appear in the file; all others go to the *discarded* collection.
- **Remove if identifiers are PRESENT in file** — removes elements whose identifiers appear in the file (placing them in *discarded*) and keeps all others.

![Filter collection](../../images/collections/filter_from_file.svg "Filter collection: keeping or removing collection elements based on a file of identifiers.")

## Pair and Combine

### Zip collections

{% tool [Zip collections](__ZIP_COLLECTION__) %} combines two datasets (or two matching list collections of `forward` and `reverse` reads) into a paired collection.

The first input becomes the **forward** element and the second becomes the **reverse** element. This is the inverse of **Unzip collection**.

![Zip collections](../../images/collections/zip.svg "Zip collections: pairing forward and reverse inputs into a paired collection.")

### Unzip collection

{% tool [Unzip collection](__UNZIP_COLLECTION__) %} splits a paired collection into two separate outputs containing the **forward** and **reverse** datasets respectively.

When mapped over a `list:paired` collection, it produces two flat lists — one of forward reads and one of reverse reads. This is the inverse of **Zip collections**.

![Unzip collection](../../images/collections/unzip.svg "Unzip collection: splitting a paired collection into separate forward and reverse outputs.")

### Flat Cross Product

{% tool [Flat Cross Product](__CROSS_PRODUCT_FLAT__) %} generates two flat list collections that encode every pairwise combination (all-vs-all Cartesian product) of two input collections.

Given input lists of lengths *n* and *m*, both output lists have length *n × m*. Feeding these two aligned outputs into any two-input tool lets Galaxy's element-wise matching evaluate every `(A_i, B_j)` pair exactly once, producing a flat output list whose identifiers combine the input identifiers with a chosen separator.

![Flat Cross Product](../../images/collections/cross_product_flat.svg "Flat Cross Product: producing two aligned flat lists representing all pairwise combinations of two collections.")

### Nested Cross Product

{% tool [Nested Cross Product](__CROSS_PRODUCT_NESTED__) %} generates two nested collections (`list:list`) encoding the all-vs-all Cartesian product of two input collections, organized by the first input.

The outer list has one element per element of Input A, and each inner list contains all elements of Input B. When passed to a two-input tool, Galaxy matches elements at each nesting level so the output preserves the two-level `(Input A -> Input B)` hierarchy.

![Nested Cross Product](../../images/collections/cross_product_nested.svg "Nested Cross Product: producing two nested lists representing all pairwise combinations organized by the first collection.")

### Harmonize two collections

{% tool [Harmonize two collections](__HARMONIZELISTS__) %} aligns two collections so that both outputs contain the exact same set of element identifiers in the exact same order.

It performs two steps:
1. **Intersection** — elements whose identifiers appear in only one of the two input collections are removed from both outputs.
2. **Reordering** — both outputs are ordered to match the element order of the **first** input collection.

This guarantees safe element-wise pairing when passing two collections to a downstream tool.

![Harmonize two collections](../../images/collections/harmonize.svg "Harmonize two collections: intersecting and reordering two collections so their identifiers match.")

### Collapse Collection

{% tool [Collapse Collection](toolshed.g2.bx.psu.edu/repos/nml/collapse_collections/collapse_dataset/5.1.0) %} concatenates all elements of a collection head-to-tail into a single dataset in collection order.

Its **Keep one header line** and **Prepend File name** options make it ideal for assembling a single summary table from per-sample outputs (as we did in the final step of this tutorial). Dataset identifiers can be placed in three ways via **Where to add dataset name**:
- **A**: `Same line and each line in dataset` (used in this tutorial)
- **B**: `Same line and only once per dataset`
- **C**: `Line Above`

![Collapse collection](../../images/collections/collapse_collection.svg "Collapse Collection: concatenating collection elements into one dataset with optional identifier prepending.")

## Sort and Label

### Sort collection

{% tool [Sort collection](__SORTLIST__) %} reorders elements of a collection without modifying the underlying datasets.

Three sort modes are available:
- **Alphabetical** — sorts element identifiers lexicographically.
- **Numeric** — ignores non-numeric characters and sorts by the numeric portion of each identifier (for example, `Horse123`, `Mule176`, `Donkey543`).
- **From file** — reorders elements to match the exact order listed in a single-column text file of identifiers.

![Sort collection](../../images/collections/sort.svg "Sort collection: reordering collection elements alphabetically, numerically, or from a file.")

### Tag elements

{% tool [Tag elements](__TAG_FROM_FILE__) %} assigns tags to collection elements using a two-column tab-delimited mapping file (column 1 = element identifier, column 2 = comma-separated tags).

The file does not need to list every element — only matching identifiers are tagged, while unlisted elements keep their existing tags. Prepend tags with `#` (or `name:`) to create propagating name tags, or with `group:` to create group tags.

> <tip-title>More about tags</tip-title>
> Galaxy allows tagging datasets to facilitate analyses. There are several types of tags including simple tags, name tags, and group tags. **Simple** tags allow you to attach an alternative label to a dataset, making it easier to find later. **Name** tags (`#tag`) track propagation of a dataset through an analysis: all datasets derived from an initial dataset labeled with a name tag inherit it. **Group** tags (`group:tag`) label groups of datasets — useful, for example, in differential expression analysis to mark "treatment" and "control" groups.
>
> To learn more about tags go to the [training site]({% link search.md %}?query=tags).
{: .tip}

![Tag elements](../../images/collections/tag_from_file.svg "Tag elements: applying simple, name, and group tags to collection elements from a tabular file.")

### Relabel identifiers

{% tool [Relabel identifiers](__RELABEL_FROM_FILE__) %} renames element identifiers in a collection using a supplied file, without modifying the datasets themselves.

The **How should the new labels be specified?** dropdown provides three modes:
1. **Use lines in a simple text file as new identifiers.** — assigns new names line-by-line in order.
2. **Map original identifiers to new ones using a two-column table.** — maps old identifiers (column 1) to new identifiers (column 2), independent of row order.
3. **Use any two columns of a table for identifier mapping.** — selects any two columns from a multi-column tabular file as the old and new identifiers.

![Relabel identifiers](../../images/collections/relabel.svg "Relabel identifiers: renaming collection element identifiers from a list or mapping table.")

## Extract

### Extract dataset

{% tool [Extract dataset](__EXTRACT_DATASET__) %} pulls a single dataset out of a collection into your history as a standalone dataset (or collapses the innermost level of a nested collection).

You can select which element to extract in three ways:
- **The first dataset** — extracts the first element of the collection.
- **Select by index** — extracts the element at a 0-based numeric position.
- **Select by element identifier** — extracts the element whose name matches the specified identifier.

![Extract dataset](../../images/collections/extract_dataset.svg "Extract dataset: pulling a single dataset out of a collection by position or identifier.")

### Sample sheet to tabular

{% tool [Sample sheet to tabular](__SAMPLE_SHEET_TO_TABULAR__) %} exports the structured metadata attached to a sample sheet collection as a tab-separated table.

The first column is always the element identifier (sample name), and the remaining columns match the sample sheet's metadata column definitions. This makes sample metadata directly usable by downstream statistical, plotting, or reporting tools.

![Sample sheet to tabular](../../images/collections/sample_sheet_to_tabular.svg "Sample sheet to tabular: exporting sample sheet metadata into a tabular dataset.")

### Apply rules

{% tool [Apply rules](__APPLY_RULES__) %} reorganizes a collection by applying a chain of rules (filter, sort, rename, nest, flatten, tag) through Galaxy's interactive Rule Builder.

It lets you manipulate element identifiers and nesting structure as columns in a spreadsheet, combining the capabilities of many simpler collection operations into a single reproducible, workflow-compatible step when simpler tools cannot express the desired reorganization.

![Apply rules](../../images/collections/apply_rules.svg "Apply rules: applying multi-step rule-based transformations to reorganize a collection.")

### Extract element identifiers

{% tool [Extract element identifiers](toolshed.g2.bx.psu.edu/repos/iuc/collection_element_identifiers/collection_element_identifiers/0.0.3) %} writes the element identifiers of a list collection to a plain text dataset (one identifier per line, in collection order).

This is handy for inspecting collection membership, building mapping tables for **Relabel identifiers** or **Tag elements**, or passing sample names into downstream scripts and reports.

<!-- GTN:IGNORE:002 -->
