## Contextualized semantic Models

In this section, we will present the two contextual embedding models that are built the [Amharic corps](https://github.com/uhh-lt/amharicmodels/tree/master/corpus)
### RoBERTa
The RoBERTa model is already available in the [Huggingface repository](https://huggingface.co/uhhlt/am-roberta)

You can download and use the model as follows:

```
from transformers import AutoTokenizer, AutoModelForMaskedLM
  
tokenizer = AutoTokenizer.from_pretrained("uhhlt/am-roberta")

model = AutoModelForMaskedLM.from_pretrained("uhhlt/am-roberta")

```

### FLAIR