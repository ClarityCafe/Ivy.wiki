Ivy is not a customer facing application so this will take more time in configuration and setting up than getting it running.

## Prerequisites

You will need [Python 3.6](https://python.org) and Ivy's Core dependencies, mainly:
 - Flask
 - `nltk`
 - [TensorFlow](https://tensorflow.org)

To install the dependencies, just run `pip install -r requirements.txt`, and it will install the requirements automatically.

## Setting up

Ivy will require you to "compile" the dataset into a model the program can use.

Keep in mind you'll need a powerful computer to compile the model! We don't recommend at all compiling the model at your laptop or Chromebook, have mercy on your laptop insurance or your parents' wallets.

### Compiling the Dataset

Compiling the dataset requires a enormous specification to train the chatbot. However, this can speed up if you use Cloud TPUs for AI training or using a powerful GPU.

to train the chatbot, clone Fern first.

```
$ git clone https://github.com/ProjectMonika/Fern
```

Copy Fern to Data inside `resources`.

```
$ cp -vRf Fern/Corpus/* resources/corpus
$ cp -vRf Fern/KnowledgeBase/* resources/knowledgebase
```

Make sure your `PYTHONPATH` is set to either 3.6 or 3.7 CPython versions. Once done, run the trainer.

```
cd chatbot
python bottrainer.py
```
Finally, check if these files exist:
- `basic.data-00000-of-00001`
- `basic.index`

If they do, drop them over to `result`, and the server is ready to use.
