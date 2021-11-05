# Introduction
On this page, we will list and discuss the different datasets and corpora used to build the different semantic and NLP models for Amharic.

***

# Corpus

***

# NLP Datasets
***

## Named Entity Recognition
***

# Benchmark dataset for Amharic NER
The Amharic named entity dataset is annotated within the SAY project at New Mexico State University’s Computing Research Laboratory was used. The data is annotated with six classes, namely `person`, `location`, `organization`, `time`, `title`, and `others`. 

There are a total of `4237` sentences where `5480` tokens out of `109,676` tokens are annotated as named entities. The dataset is represented in `XML format` (for the different named entity classes) and is openly available in this [GitHub](https://github.com/geezorg/data/tree/master/amharic/tagged/nmsu-say) repository. We have converted the data into the `CONLL` data format

This is the first benchmark dataset (split into train/development/test sets) with the SOTA results based on our [paper](https://www.mdpi.com/1999-5903/13/11/275)

The dataset can be downloaded from [here](https://github.com/uhh-lt/amharicmodels/tree/master/data/NER)

## POS tagging
The POS tagged benchmark dataset is prepared from the work of  Gashaw and Shashirekha 2018. Below are the different training, development, and test set splits

| Type | number of sentences|
|---|---|
[Training set](https://github.com/uhh-lt/amharicmodels/blob/master/data/POS/train_set.tsv) | 29521|
[Development set](https://github.com/uhh-lt/amharicmodels/blob/master/data/POS/dev_set.tsv) | 1678|
[Test set](https://github.com/uhh-lt/amharicmodels/blob/master/data/POS/test_set.tsv) | 1687 |