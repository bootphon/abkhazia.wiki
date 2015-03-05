Welcome to the abkhazia wiki!


====== Guidelines for performing standard ABX and kaldi experiments on speech corpora ======

===== Data preparation =====
 
The first step is to format your corpus in a standardized way. Note that many corpora are constituted from many homogenous subparts, when this is the case, it is recommended to treat each homogeneous subset of interest as a separate corpus for standard ABX and kaldi analyses. For example in the CSJ corpus, spontaneous presentations from academics ('A' files), spontaneous presentations from laymen ('S' files), readings ('R' files) and dialogs ('D' files) should be considered as separate corporas.

 You need:
  - Speech recordings as wavefiles
  - A list of utterances with a description of their location in the wavefiles
  - A list containing the speaker associated to each utterance
  - A transcription of each utterance in word units  
  - A phone inventory mapped to IPA
  - A phonetic dictionary using that inventory and comprising all word units used in the transcription
  - (Optional) The previous files in the list are sufficient for training ASR models with kaldi, however for ABX experiments we also need time-alignments for each phone or each word. If they are not provided directly, a surrogate will be obtained through forced-alignment using the kaldi-trained ASR models
  - (Optional) A language model, either in OpenFST text or binary format or in ARPA-MIT N-gram format
  - (Optional) Syllabification of each utterance

For each item in the list, we detail precisely what is required __**[[science:teams:models:abkhazia:data_preparation|HERE]]**__. File formats are often, but not always, identical to kaldi standard file formats (see [[science:teams:models:kaldi|kaldi tutorial]] and http://kaldi.sourceforge.net/data_prep.html)


===== Data validation and statistics =====

Once your corpus is in standard format, you can use //validate_corpus.py// to check its consistency with abkhazia guidelines.

You can use //corpus_stats.py// to output some statistics about the corpus.

===== Kaldi experiments =====

===== ABX experiments =====

