# Other Lists of Links #

* [Awesome RNNs](https://github.com/kjw0612/awesome-rnn)
* [Awesome deep learning](https://github.com/ChristosChristofidis/awesome-deep-learning)
* A [comparison of deep learning software at Wikipedia](https://en.wikipedia.org/wiki/Comparison_of_deep_learning_software).
* [Neural network papers](https://github.com/robertsdionne/neural-network-papers)
* [Torch tutorials](https://github.com/carpedm20/awesome-torch) and [learning torch](https://github.com/chetannaik/learning_torch)

# General Deep Learning Frameworks and Libraries #

* [Brainstorm](https://github.com/IDSIA/brainstorm) (IDSIA)
* [Caffe](http://caffe.berkeleyvision.org) (Berkeley)
* [Chainer](http://chainer.org)
* [CNTK](https://github.com/microsoft/cntk) (Microsoft)
* [Deeplearning4j](https://deeplearning4j.org) (Java)
* [Dynet/CNN](https://github.com/clab/cnn) (CMU)
* [Kaldi](https://github.com/kaldi-asr/kaldi) (speech recognition)
* [Leaf](https://github.com/autumnai/leaf) (ML framework)
* [NLPnet](https://github.com/erickrf/nlpnet)
* [MXnet](http://mxnet.io) influenced by [cxxnet](https://github.com/dmlc/cxxnet), [minerva](https://github.com/dmlc/minerva) and [purine2](https://github.com/purine/purine2)
* [Paddle](https://github.com/baidu/Paddle) (Baidu)
* [OpenNN](http://opennn.net)
* [TensorFlow](https://github.com/tensorflow/tensorflow) (Google)
    * [Keras](https://keras.io)
    * [NeuralMonkey](https://github.com/ufal/neuralmonkey)
    * [TFLearn](https://github.com/tflearn/tflearn)
* [Theano](https://github.com/Theano/Theano) (MILA and others)
    * [Blocks](https://github.com/mila-udem/blocks)
    * [Keras](https://keras.io)
    * [Lasagne](https://github.com/Lasagne/Lasagne)
    * [NNBlocks](https://github.com/NNBlocks/NNBlocks)
* [Torch](https://github.com/torch/distro) (IDIAP/Facebook and others)
    * [PyTorch](https://github.com/pytorch/pytorch)


# Neural Machine Translation Implementations

A list of NMT implementations based on https://github.com/jonsafari/nmt-list

| Software | Who | Backend | Comments |
| -------- | --- | ------- | -------- |
| [attention is all you need](https://github.com/soskek/attention_is_all_you_need) | [Sosuke Kobayashi](https://soskek.github.io) | [Chainer](https://github.com/chainer/chainer/) | implementation of [transformer model](https://arxiv.org/abs/1706.03762) |
| [AmuNMT decoder](https://github.com/emjotde/amunmt) | [Marcin Junczys-Dowmunt](https://github.com/emjotde) | Custom | compatible with Nematus models |
| [Blocks](https://github.com/mila-udem/blocks) [NMT](https://github.com/mila-udem/blocks-examples/tree/master/machine_translation) | [MILA](https://github.com/mila-udem) | [Theano](https://github.com/Theano/Theano) | [docs](http://blocks.readthedocs.io) |
| [dl4mt-tutorial](https://github.com/nyu-dl/dl4mt-tutorial) | [Kyunghyun Cho](https://github.com/kyunghyuncho), [Orhan](https://github.com/orhanf) | [Theano](https://github.com/Theano/Theano) | |
| [DCNMT](https://github.com/swordyork/dcnmt) | [https://github.com/SwordYork](Sword York) | [Theano](https://github.com/Theano/Theano) | based on [Blocks](https://github.com/mila-udem/blocks) |
| [groundhog](https://github.com/lisa-groundhog/GroundHog/tree/master/experiments/nmt) | [Kyunghyun Cho](https://github.com/kyunghyuncho), [Orhan Firat](https://github.com/orhanf) | [Theano](https://github.com/Theano/Theano) | discontinued |
| [HNMT](https://github.com/robertostling/hnmt) | [Robert Östling](https://github.com/robertostling) | [Theano](https://github.com/Theano/Theano) | [BNAS](https://github.com/robertostling/bnas) |
| [Kyoto NMT](https://github.com/fabiencro/knmt) | [fabiencro](https://github.com/fabiencro) | [Chainer](http://chainer.org/) | |
| [lamtram](https://github.com/neubig/lamtram) | [Graham Neubig](https://github.com/neubig) | [Dynet/CNN](https://github.com/clab/cnn) | |
| [mantis](https://github.com/trevorcohn/mantis) | [Trevor Cohn](https://github.com/trevorcohn) | [Dynet/CNN](https://github.com/clab/cnn) | |
| [marian-nmt](https://github.com/marian-nmt/marian) | [marian](https://github.com/marian-nmt) | | fast C++ NMT |
| [ModernMT](https://github.com/ModernMT/MMT) | [David Caroselli](https://github.com/davidecaroselli) | | |
| [Nematus](https://github.com/rsennrich/nematus) | [Rico Sennrich](https://github.com/rsennrich), [Kyunghyun Cho](https://github.com/kyunghyuncho), [Orhan Firat](https://github.com/orhanf) | [Theano](https://github.com/Theano/Theano) | |
| [Neural Monkey](https://github.com/ufal/neuralmonkey) | Jindřich Helcl Jindřich Libovický | [TensorFlow](https://github.com/tensorflow/tensorflow) | [doc](http://neural-monkey.readthedocs.io/en/latest/), [tutorial](http://neural-monkey.readthedocs.io/en/latest/tutorial.html) |
| [nmt.hybrid](https://github.com/lmthang/nmt.hybrid) | [Thang Luong](https://github.com/lmthang) | Matlab | also [word-based](https://github.com/lmthang/nmt.matlab) |
| [nmtpy](https://github.com/lium-lst/nmtpy) | [LIUM](https://github.com/lium-lst) | [Theano](https://github.com/Theano/Theano) |  |
| [NMT](https://github.com/tuzhaopeng/NMT) | [Zhaopeng Tu](http://www.zptu.net) | [Theano](https://github.com/Theano/Theano) | based on [groundhog](https://github.com/lisa-groundhog/GroundHog) |
| [NMT-Coverage](https://github.com/tuzhaopeng/NMT-Coverage) | [Zhaopeng Tu](http://www.zptu.net) | [Theano](https://github.com/Theano/Theano) | based on [groundhog](https://github.com/lisa-groundhog/GroundHog) |
| [NMTkit](https://github.com/odashi/nmtkit) | [Yusuke Oda](https://github.com/odashi) | [DyNet](https://github.com/clab/dynet) | |
| [OpenNMT](http://opennmt.net/) | [Yoon Kim](http://www.people.fas.harvard.edu/~yoonkim/) | [Torch](http://torch.ch) | [SYSTRAN's Pure NMT](https://demo-pnmt.systran.net/production#/translation)  |
| [Paddle](https://github.com/baidu/Paddle/tree/master/demo/seqToseq/translation) | [Baidu](https://github.com/baidu) | [Paddle](https://github.com/baidu/Paddle) | demo |
| Keras [seq2seq](https://github.com/farizrahman4u/seq2seq) | [Fariz Rahman](https://github.com/farizrahman4u) | [Keras](https://github.com/fchollet/keras) | |
| TensorFlow [seq2seq](https://www.tensorflow.org/versions/master/tutorials/seq2seq/index.html) | Google | [TensorFlow](https://github.com/tensorflow/tensorflow) | MT demo |
| [seq2seq-attn](https://github.com/harvardnlp/seq2seq-attn) | [Yoon Kim](https://github.com/yoonkim) | [Torch](https://github.com/torch/distro) | |
| [nmt-android](https://github.com/harvardnlp/nmt-android) | [Yoon Kim](https://github.com/yoonkim) | [Torch](https://github.com/torch/distro) | NMT for Android|
| [SGNMT](https://github.com/ucam-smt/sgnmt) | [Cambridge](https://github.com/ucam-smt) | [Blocks](https://github.com/mila-udem/blocks), [Theano](https://github.com/Theano/Theano), [TensorFlow](https://github.com/tensorflow/tensorflow) | |
| [sockeye](https://github.com/awslabs/sockeye) | [awslabs](https://github.com/awslabs) | [mxnet](https://github.com/apache/incubator-mxnet) | |
| [tardis](https://github.com/ketranm/tardis) | [Ke Tran](https://github.com/ketranm) | [Torch](https://github.com/torch/distro) | |
| [tensor2tensor](https://github.com/tensorflow/tensor2tensor) | Google | [TensorFlow](https://github.com/tensorflow/tensorflow) | |
| [textsum](https://github.com/tensorflow/models/tree/master/textsum) | Google | [TensorFlow](https://github.com/tensorflow/tensorflow) | text sum demo |
| [im2txt](https://github.com/tensorflow/models/tree/master/im2txt) | Google | [TensorFlow](https://github.com/tensorflow/tensorflow) | image-to-text |
| [xnmt](https://github.com/neulab/xnmt) | [Graham Neubig](https://github.com/neubig) | [DyNet](https://github.com/clab/dynet) | |

# Workflows for training NMT

* [tape4nmt](https://github.com/shuoyangd/tape4nmt) ([ducttape](https://github.com/jhclark/ducttape) workflow)