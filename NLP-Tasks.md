# Tasks

## Sentiment
The classification model based on the FLAIR contextual embeddings is released at the LT group data and model repository.

You can download the model from [here](http://ltdata1.informatik.uni-hamburg.de/amharic/taskmodels/sent/final-model.pt)

Or, use the following python code to download the model. Make sure to install the required `flair` and `wget` modules.

* `pip install wget`
* `pip install flair`

Then load the model and use it as follows
```
import wget

am_sent_model = wget.download("http://ltdata1.informatik.uni-hamburg.de/amharic/taskmodels/sent/final-model.pt")

# create example sentence
sentence = Sentence('ስንት ምስኪን ነበር ያኔ:: አንዱ ሲኒየር ነን ካፌ ላድርጋችሁ ብሎን ስንት ምግብ አዘን አብሮ የበላውን ክፈሉ ብሎን ጠፍቷል')

# predict class and print
classifier.predict(sentence)

print(sentence.labels)
```

You should see the following output
![](https://github.com/uhh-lt/amharicmodels/blob/master/images/am-sent-example.png)

## POS Tagging
## NER
We have published the best model, which was based on FLAIR embedding to the LT group data repository.
To use the Amharic named entity recognizer, run the following script

*  First download the model from [here](http://ltdata1.informatik.uni-hamburg.de/amharic/taskmodels/ner/final-model.pt). Or run the following code

`pip install wget`

`am_ner_model = wget.download("http://ltdata1.informatik.uni-hamburg.de/amharic/taskmodels/ner/final-model.pt")`
* make sure you have flair install in your environment

`pip install flair`

* Use the model as follows
```
from flair.data import Sentence
from flair.models import SequenceTagger

# load the model you trained
model = SequenceTagger.load(am_ner_model)
# or if you manually download the final-model.pt file do it as follows, make sure to put the correct path
# model = SequenceTagger.load('final-model.pt')


# create example sentence
sentence = Sentence('አበበ በሶ በለ ።')

# predict tags and print
model.predict(sentence)

print(sentence.to_tagged_string())

```
You should see the following output, detecting the person's name correctly.
![](https://github.com/uhh-lt/amharicmodels/blob/master/images/am-ner-example.png)

## Similarit 
## Hate Speech