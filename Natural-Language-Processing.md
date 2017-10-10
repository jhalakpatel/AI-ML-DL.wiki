# Natural Language Processing Basics

### Word Embeddings:
1. [Sebastian Ruders Blog on NLP](http://ruder.io/word-embeddings-1/)

### Word2Vec
1. [Overview and Insights to Word2Vec](https://blog.acolyer.org/2016/04/21/the-amazing-power-of-word-vectors/)

2. [Skip Gram Word2Vec Tutorial](http://mccormickml.com/assets/word2vec/Alex_Minnaar_Word2Vec_Tutorial_Part_I_The_Skip-Gram_Model.pdf)
![Skip Gram Network Arch](http://mccormickml.com/assets/word2vec/skip_gram_net_arch.png)

3. [Contiguous Bag of Words Tutorial](http://mccormickml.com/assets/word2vec/Alex_Minnaar_Word2Vec_Tutorial_Part_II_The_Continuous_Bag-of-Words_Model.pdf)

4. [Kaggle NLP Word2Vec](https://www.kaggle.com/c/word2vec-nlp-tutorial)

5. [Word2Vec with Negative Sampling](http://mccormickml.com/2017/01/11/word2vec-tutorial-part-2-negative-sampling/)

### CBOW and Skip Gram 
Both CBOW and Skip Gram are used to learn an underlying representation of any word i.e. text to number (vector) conversion. AS learning word representation is unsupervised, we need some way to "create" labels to train the model. Skip-gram and CBOW are two ways of creating those "[FAKE TASK](https://arxiv.org/pdf/1411.2738v3.pdf)" for the neural network. They are like output layers of the neural network, where we create labels for the input words and in turn, we learn the word embeddings.

Any bag-of-words model assumes that we can learn what a word means by looking at the words that tend to appear near it. The CBOW model trains each word against its context. It asks "given this set of context words, what missing word is likely to also appear at the same time?"
Skip-gram trains each the context against the word. It asks "given this single word, what are the other words that are likely to appear near it at the same time?"

### Math
1. [Euclidean Distance vs Cosine Distance](https://www.quora.com/Why-is-cosine-similarity-better-in-measuring-similarity-between-vectors-than-Euclidean-in-Vector-Space-model)
