**Welcome to the abkhazia wiki!**

The abkhazia library makes it easy to obtain simple baselines for supervised ASR (using [kaldi](http://kaldi.sourceforge.net/)) and ABX tasks (using [ABXpy](https://github.com/bootphon/ABXpy)) on the large corpora of speech recordings typically used in speech engineering, linguistics or cognitive science research.

To this end, the abkhazia library defines a standard format for speech corpora (largely inspired from the typical format used for kaldi recipes) and provides scripts for performing various tasks on a corpus that has been put in the standard format, including:
* Checking that the standard format has been respected and verifying the internal consistency of the data
* Extracting some standard statistics about the composition of the corpus 
* Training supervised ASR models on the corpus with kaldi
* Computing ABX discriminability scores in various ABX tasks defined on the corpus 

The abkhazia library also comes with a set of recipes for specific corpora, which can be applied to the raw distribution of these corpora directly to obtain a version in standard format. The only requirement is to have access to the raw distributions. Unfortunately, unlike most other domains, large speech corpora are most of the time not freely available. 

# Data preparation
 
The first step is to format your corpus in a standardized way. Note that many corpora are constituted from many homogenous subparts, when this is the case, it is recommended to treat each homogeneous subset of interest as a separate corpus for standard ABX and kaldi analyses. For example in the [CSJ](http://www.ninjal.ac.jp/english/products/csj/) corpus, spontaneous presentations from academics (files whos names starts with an 'A'), spontaneous presentations from laymen ('S' files), readings ('R' files) and dialogs ('D' files) should be considered as separate corporas.

 What you need:
  - Speech recordings as wavefiles
  - A list of utterances with a description of their location in the wavefiles
  - A list containing the speaker associated to each utterance
  - A transcription of each utterance in word units  
  - A phone inventory mapped to IPA
  - A phonetic dictionary using that inventory and comprising all word units used in the transcription
  - (Optional) The previous files in the list are sufficient for training ASR models with kaldi, however for ABX experiments we also need time-alignments for each phone or each word. If they are not provided directly, a surrogate will be obtained through forced-alignment using the kaldi-trained ASR models
  - (Optional) A language model, either in OpenFST text or binary format or in ARPA-MIT N-gram format
  - (Optional) Syllabification of each utterance

For each item in the list, we detail precisely what is required __**[[HERE|data_preparation]]**__. File formats are often, but not always, identical to kaldi standard file formats (see http://kaldi.sourceforge.net/data_prep.html)

Standard recipes to create all of these files from the raw distribution of a corpus can be found in the _corpora_ folder. To execute a recipe, open a terminal go to the folder named after the desired corpus in the _corpora_ folder. Then go the _bin_ folder inside that folder and run the data_prep.py script with the path to the raw distribution of the corpus on your system as argument. To run the script you need to have a python distribution on your system possibly with some third-party libraries (the [Anaconda](https://store.continuum.io/cshop/anaconda/) distribution should contain everything needed to run the script out-of-the-box). The standardized version of the corpus will be created in the _data_ folder of the corpus-specific folder. 

# Data validation and statistics

Once your corpus is in standard format, you can use _bin/validate_corpus.py_ to check its consistency with abkhazia guidelines.

You can use _corpus_stats.py_ to output some statistics about the corpus.

# Kaldi experiments

# ABX experiments

