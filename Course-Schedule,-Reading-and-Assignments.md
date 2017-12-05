### (5 September 2017) Practical Deep Learning: How a combination of algorithms and GPUs rescued this tortured approach
  * _Reading_: 
    * [Hinton _et al._, A Fast Learning Algorithm for Deep Belief Nets, Neural Computation 18, 1527–1554 (2006)](http://www.mitpressjournals.org/doi/pdfplus/10.1162/neco.2006.18.7.1527)
  * _Lecture_: [[Lecture 1: Intro and How to Read a Paper]]
  * Exercise: GPU accelerated deep learning bakeoff.  Let's repeat the training and classificiation of a recent competition based and some of the more prevalent tools, such as MxNET, Caffe, TensorFlow, Theano/Keras.
    * Divide into groups
    * Select a reference data sets
    * Pick a platform
    * Go

### (7 September 2017) Practical Deep Learning: How a combination of algorithms and GPUs rescued this tortured approach
  * _Reading_: 
      * [Hinton _et al._, ImageNet Classification with Deep Convolutional Neural Networks, NIPS 2012.](http://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks)
  * _Project 1_ [[Deep Learning on GPUs]]


### (12 September 2017) Tensor Processing Unit

The roofline paper is background for performance evaluation of the TPU.
  * _Reading_: 
      * [Jouppi _et al_. In-Datacenter Performance Analysis of a Tensor Processing Unit. ISCA, 2017.](https://arxiv.org/ftp/arxiv/papers/1704/1704.04760.pdf)
      * [Williams _et al_. Roofline: An Insightful Visual Performance Model for Floating-Point Programs and Multicore Architectures, CACM](http://escholarship.org/uc/item/5tz795vq)

### (19 September 2017) MxNet and Declarative v. Imperative

  * _Reading_: 
      * [Chen _et al_. MXNet: A Flexible and Efficient Machine Learning
Library for Heterogeneous Distributed Systems. arXiv:1512.01274v1, 3 Dec 2015](https://arxiv.org/pdf/1512.01274.pdf)
      * Read introduction of [Hellerstein, J. The Declarative Imperative
Experiences and Conjectures in Distributed Logic. SIGMOD 2010](http://db.cs.berkeley.edu/papers/sigrec10-declimperative.pdf)

### (21 September 2017) Parameter Server: An accelerated distributed framework for ML

  * _Reading_: 
      * [M. Li et al. Scaling Distributed Machine Learning with the Parameter Server. OSDI, 2014.](https://www.cs.cmu.edu/~muli/file/parameter_server_osdi14.pdf)

### (26 September 2017) Getting Big. HogWild!
  * _Reading_: 
      * [F. Niu et al. Hogwild!: A Lock-Free Approach to Parallelizing Stochastic
Gradient Descent. NIPS, 2011.](https://papers.nips.cc/paper/4390-hogwild-a-lock-free-approach-to-parallelizing-stochastic-gradient-descent.pdf)
  * _Project 2_ [[Cloud Platforms for ML]]

### (28 Septemeber 2017) Go do that Voodoo
  * _Reading_: 
      * [H. Pirk et al. Voodoo - A Vector Algebra for Portable Database Performance on Modern Hardware. VLDB, 9(14), 2016.](http://www.vldb.org/pvldb/vol9/p1707-pirk.pdf)

### (3 October 2017) Guestrin attacks again
  * _Reading_: 
      * [T. Chen and C. Guestrin. XGBoost: A Scalable Tree Boosting System. KDD 2016.](https://arxiv.org/pdf/1603.02754.pdf)

### (5 October 2017) MLLib
 * _Reading_: prepare discussion question for this paper
      * [Meng et al. MLlib: Machine Learning in Apache Spark. JMLR 17, 2016.](http://www.jmlr.org/papers/volume17/15-237/15-237.pdf)
 * _Background Reading_: not for discussion, but for context
      * [Zaharia et al. Resilient distributed datasets: a fault-tolerant abstraction for in-memory cluster computing. NSDI 2012.](https://dl.acm.org/citation.cfm?id=2228301)


### (10 October 2017) NNs with LSH
 * _Reading_: prepare discussion question for this paper
      * [R Spring and A. Shrivastava. Scalable and Sustainable Deep Learning
via Randomized Hashing. KDD, 2016](https://arxiv.org/abs/1602.08194)
 * _Background Reading_: not for discussion, but for context
      * [Sections 3.3. and 3.4. Leskovec, Rajaraman, and Ullman, Mining of Massive Datasets, Cambridge Unviersity Press, 2014.](http://infolab.stanford.edu/~ullman/mmds/ch3a.pdf)

### (12 October 2017) Projects and Pizza

### (19 October 2017) Tree-based approaches to NN
  * _Reading_:
    * [M. Muja and D. Lowe. Scalable Nearest Neighbor Algorithms for High Dimensional Data.  IEEE Trans. PAMI. 36(11), 2014.](http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=6809191)

### (24 October 2017) Visiting SVM
  * _Reading_: Write a discussion question for one or a single question that spans both.
    * [H. P. Graf et al. Parallel Support Vector Machines: The Cascade SVM. NIPS, 2005.](http://papers.nips.cc/paper/2608-parallel-support-vector-machines-the-cascade-svm.pdf)
    * [B. Catanzaro, N. Sundaram, and K. Keutzer. Fast support vector machine training and classification on graphics processors.  ICML, 2008](https://dl.acm.org/citation.cfm?id=1390170)

      
### (26 October 2017) Spectral Clustering
Please read the background carefully. Randal will do a 20 minute review of the 2005 NIPS paper.  Then we will have a 20 minute discussion of the PAMI paper (need a volunteer).  The open discussion.
 * _Reading_: prepare discussion question for this paper
      * [W. Y. Chen et al. Parallel Spectral Clustering in Distributed Systems. IEEE Trans PAMI, 33(3), 2011.](http://ieeexplore.ieee.org/abstract/document/5444877/)
 * _Background Reading_: not for discussion, but for context
      * [L. Zelnik-Manor and P. Perona. Self-Tuning Spectral Clustering. NIPS 2005.](http://papers.nips.cc/paper/2619-self-tuning-spectral-clustering.pdf)

### (31 October 2017) Manifold Learning in _Science_
In 2000, Science published an issue that contained three consecutive articles that defined manifold learning.
 * _Reading_: prepare discussion question for any paper or one that spans two or more.
      * http://www-clmc.usc.edu/publications/T/tenenbaum-Science2000.pdf

### (2 November 2017) Pizza and Pitches
Altough I'm exhausted by a decade of eating pizza with my kids, it seems to be the food of choice at University.  Everyone should prepare a two (or three) slide presentation on what they expect their project proposal to be.  I'm recommending the following format:
  * Slide 1 (or 1 and 2): Summary of your project.  What the core idea is?  What is innovative or novel?  What you hope to discover?  What data algorithms are you usin?
  * Slide 2 (or 3): Questions and Feedback.  What are the technical risks?  What are the limitations of your approach?  Does the class have input on your methods/data.  Generate a discussion.

This is a suggestion as to how I might approach a short pitch deck.  Feel free to ignore, vary, or riff of this theme.  Write the presentation that you think will best accomplish your goals.

### (9 November 2017) CuBLAS
 * _Reading_: [Dongarra et al. Accelerating Numerical Dense Linear Algebra Calculations with GPUs.   Chapter of Numerical Computations with GPUs. Springer, Cham. 2014](https://link.springer.com/chapter/10.1007/978-3-319-06548-9_1)


### (14 November 2017) SpMV
 * _Reading_: [N. Bell and M. Garland. Implementing Sparse Matrix-Vector Multiplication on Throughput-Oriented Processors. Supercomputing, 2009](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.174.1350&rep=rep1&type=pdf)
  * _Final Project_ [[1 page summary]] due 11/21/2017.
 
### (16 November 2017) Combinatorial BLAS
  * Reading:  Sparse-matrix representations (http://journals.sagepub.com/doi/pdf/10.1177/1094342011403516)

### (27 November 2017) Distributed or Not
So this is not the easiest paper to read, but the theme is central to a lot of the work that y'all are doing.  Read it with a dose of skepticism, because the developers of these frameworks are not naive about distributed computing.  Should be fun, I will lead the discussion.  This is going to appear at NIPS next month.  The related reading is to provide a graph computing counterpoint.  Browse it for fun.
  * Reading: [X. Lian _et al._ Can Decentralized Algorithms Outperform Centralized Algorithms? A Case Study for Decentralized Parallel Stochastic Gradient Descent. NIPS 2017.](https://arxiv.org/pdf/1705.09056.pdf)
  * Related reading: McSherry's HotOS paper on single thread computing https://www.usenix.org/system/files/conference/hotos15/hotos15-paper-mcsherry.pdf.


### (27 November 2017) Learning to Search
  * Reading: [Z Li et al. Learning to Search Efficiently in High Dimensions.  NIPS, 2011.](https://papers.nips.cc/paper/4408-learning-to-search-efficiently-in-high-dimensions)