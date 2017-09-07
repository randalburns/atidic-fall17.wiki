Groups of two to three researchers will run deep learning on GPUs with the goal of:
  * becoming familiar with deep learning frameworks and technologies
  * comparing and contrasting different frameworks based on:
    * usability
    * efficiency
  * exploring the ease of parameterizing and training different frameworks

Each group will select a GPU-accelerated deep learning framework and do at least two tasks:
  * Classify the [MNIST](http://yann.lecun.com/exdb/mnist/) data on a trained network to characterize performance.  Most frameworks will have the data available and a pre-trained network as an example.
  * Train a network on the dataset of your choice to learn about how to parameterize and builds deep-learning networks.

It is expected that teams will spend 6-8 hours of time in programming and preparing presentations.  This is a quick and dirty project and we expect to come up with informal results.  Do the best that you can.  You should plan on having 2 hours in class today, you should meet once independently, then you will have two hours on Thus. 9/14 (from 4:30 to 6:30) to finalize and prepare slides.  Presentations will be on Thurs. 9/14 from 6:30-8:00 pm. 

### Deliverables
The outcome of the project will be a 10-15 minute presentation that answers some of the following questions.
  * What is the performance of the framework when classifying the [MNIST](http://yann.lecun.com/exdb/mnist/) data relative to the potential of the architecture?
    * what is memory throughput compared to the maximum memory bandwidth of the device?
    * what is the computational efficiency (CPI or IPC) of the computation?
  *  What is the ease of training the network on a new data set?
    * Is the network topology self-configuring?
    * Are parameters automatically selected?
    * If not, are there intuitive and meaningful way to select the above?
  * Other nice to learn (not need to learn) concepts were discussed in class:
    * How do the specificity of kernels vary with the connectivity of the networks?  When partitioning into different memory regions (e.g. for separate GPUS) do the low-level kernels look the same?
    * Are there convergence versus 

### Resources
  * [Deep Learning Software](http://deeplearning.net/software_links/)
  
