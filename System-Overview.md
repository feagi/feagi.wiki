
# About FEAGI
The Framework for Evolutionary Artificial General Intelligence (FEAGI) is an open-source framework designed from the 
ground up as a brain-inspired platform to help develop artificial general intelligence. FEAGI has been under development 
since 2016 and has been publicly introduced in 2020 through 
"[A Brain-Inspired Framework for Evolutionary Artificial General Intelligence](https://ieeexplore.ieee.org/document/9034490)", 
a journal paper published in IEEE Transactions on Neural Networks. Thus far, [Neuraville](https://neuraville.com) has 
been the biggest contributor to this open-source software but we hope others would join in building an amazing solution.

[FEAGI.org](https://feagi.org) is dedicated to this project and intends to capture information about FEAGI applications, 
use-cases, tutorials, and deployment examples. To learn more and get involved, join the FEAGI [Slack workspace](https://join.slack.com/t/feagi/shared_invite/zt-12ggts9vk-3waU0hembwG3q8sm8HwNpw).

Here are some key highlights of the framework differentiating it from others:
* Inspired by the evolutionary process that developed the human brain over millions of years
* Inspired by the maturity process that grows a human brain from a few cells within a human embryo and transforms it 
  into an adult brain
* Based on Spiking Neural Network concept
* Developed using Python programming language
* Event-based implementation making it suitable for low power deployments
* Designed with a highly modular architecture making it easy to adapt to new hardware environments
* Built-in tooling for powerful data visualization and functional insights 

&nbsp;
# Deployment
For deployment instructions, please refer to the [Deployment Guide](https://github.com/feagi/feagi/wiki/Deployment-(for-the-public)).

&nbsp;
# Framework Overview
There are a few key aspects to FEAGI: the evolutionary aspect, the maturity aspect, and the brain-inspired anatomical 
aspects. The process begins with what we call a "*seed genome*." The seed genome is a densely coded data structure that 
captures the anatomical properties of the artificial brain, which can be used in conjunction with a set of growth algorithms 
to develop a fully functional artificial brain in the form of a neural network. The evolutionary aspect of the framework 
has the capability of using the seed genome as a starting point and evolving it through time, leading to a more capable 
and more functional artificial brain over generations.


**The process of evolving an artificial brain**
<img width="1695" alt="evolutionary_process" src="https://user-images.githubusercontent.com/52722031/176900880-eb4de756-ce51-4700-beb1-0bc4d539bfe6.png">



FEAGI has integration with [MongoDb](https://www.mongodb.com) as the repository for maintaining 
artificial genomes. We have also built an integration with [InfluxDb](https://www.influxdata.com/products/influxdb/) as a 
repository for all the time-bound or sequential statistics that can be collected from the artificial brain. The design 
is highly modular, and other databases can be utilized as needed.


**An overview of the FEAGI ecosystem**
![ecosystem](https://user-images.githubusercontent.com/52722031/176901442-915d55a6-3807-4aa7-b468-97d3e023aa0e.png)

