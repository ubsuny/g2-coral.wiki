<!--
This page is about Google Coral and Edge TPU.
-->

_This project will be run on a Coral Dev Board, a single-chip computer developed by Google that contains an edge TPU which is designed for high performance on Machine Learning (ML)._


## What is an edge TPU?
A Tensor Processing Unit (TPU) is an AI accelerator application-specific integrated circuit (ASIC), designed by Google specifically for accelerating machine learning.[1] The first edge TPU was made in 2018, compared to Cloud TPUs, it's smaller and more power efficient and makes on-device ML inferencing available. Although it only supports the Tensorflow Lite framework, it's still possible to build Tensorflow v2.x from source for direct use. Otherwise you're recommended to use Tensorflow Lite API or to convet your model from Tensorflow v1.15 to Tensorflow Lite.[2] Below is a picture of the Coral device I've been using for this project.


<p align="center">
<img width="500" alt="portfolio_view" src="https://github.com/ubsuny/g2-coral/blob/figures/figures/Coraldev.jpg">  
<p align="center">Figure 1. A Google Coral Dev Board.


***
## References
[1] Google, https://coral.ai/  
  
[2] Edge TPU faq, Google, https://coral.ai/docs/edgetpu/faq/