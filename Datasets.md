# Introduction
On this page, we will list and discuss the different datasets and corpora used to build the different semantic and NLP models for Amharic.

***

# Corpus
Details about the corpus that is used to build the different semantic models are available [here](https://github.com/uhh-lt/amharicmodels/tree/master/corpus). You can download the corpus from the [Mendeley Dataset Repository](https://data.mendeley.com/datasets/dtywyf3sth/1)

***

# NLP Datasets
***

## Named Entity Recognition
The Amharic named entity dataset is annotated within the SAY project at New Mexico State University’s Computing Research Laboratory was used. The data is annotated with six classes, namely `person`, `location`, `organization`, `time`, `title`, and `others`. 

There are a total of `4237` sentences where `5480` tokens out of `109,676` tokens are annotated as named entities. The dataset is represented in `XML format` (for the different named entity classes) and is openly available in this [GitHub](https://github.com/geezorg/data/tree/master/amharic/tagged/nmsu-say) repository. We have converted the data into the `CONLL` data format

This is the first benchmark dataset (split into train/development/test sets) with the SOTA results based on our [paper](https://www.mdpi.com/1999-5903/13/11/275)

The dataset can be downloaded from [here](https://github.com/uhh-lt/amharicmodels/tree/master/data/NER)

***

## POS tagging
The POS tagged benchmark dataset is prepared from the work of  Gashaw and Shashirekha (2018). Below are the different training, development, and test set splits

| Type | number of sentences|
|---|---|
[Training set](https://github.com/uhh-lt/amharicmodels/blob/master/data/POS/train_set.tsv) | 29521|
[Development set](https://github.com/uhh-lt/amharicmodels/blob/master/data/POS/dev_set.tsv) | 1678|
[Test set](https://github.com/uhh-lt/amharicmodels/blob/master/data/POS/test_set.tsv) | 1687 |


***
## Amharic Sentiment classification
![](https://raw.githubusercontent.com/uhh-lt/ASAB/main/sentiment_XC5_icon.ico)
[ASAB](https://github.com/uhh-lt/ASAB): is the first of its kind to conduct surveys based on a specific reward scheme, which is mobile card vouchers.
The datasets, codes, and annotation tools for Amharic sentiment analysis are described in [this GitHub Page](https://github.com/uhh-lt/ASAB)

You can read our paper entitled [Exploring Amharic Sentiment Analysis from Social Media Texts: Building Annotation Tools and Classification Models](https://aclanthology.org/2020.coling-main.91/) for more details.

***
## Amharic Question Classification
We presented the first data on the Amharic question classification task. The data is collected from [@AskAnythingEthiopia](https://t.me/askAnythingEthiopia) Telegram public channel. Below are the different types of Amharic question classification datasets, Amharic and Amharic that are transliterated from English scripts. 

Both Amharic and the transliterated dataset are split into train and test. 
Also this [here](https://github.com/uhh-lt/amharicmodels/blob/master/data/QA/Translitrated/MixedQAclassification.tsv) file contains both the Latin script and the transliterated. If you want to reproduce our results, use the split transliterated train and test.

| Question Type | Number of Questions|
|---|---|
[Amharic](https://github.com/uhh-lt/amharicmodels/tree/master/data/QA/Amharic) |7,967|
[Translitrated](https://github.com/uhh-lt/amharicmodels/tree/master/data/QA/Translitrated) | 23,541|

***
## Amharic⇔English Machine Translation
This MT data is the first of large scale MT data.

You can read our paper entitled [The Effect of Normalization for Bi-directional Amharic-English Neural Machine Translation](https://arxiv.org/abs/2210.15224) for more details.