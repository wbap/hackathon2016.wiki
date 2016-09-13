The software resources for WBAI Hackathon 2016 are as follows.  
The basic programming language at the hackathon is Python.
### [LIS version 2](https://github.com/wbap/WBAI-KB/wiki/LISv2)  
LIS (Life In Silico) is a framework that makes intelligent agents _live_ in a virtual environment.  
LIS version 2 uses [Unity Game Engine](https://unity3d.com) for the virtual environment and [OpenAI Gym](https://gym.openai.com) for the learning agent framework. (Specifically speaking, we added a Unity Game Engine _environment_ to OpenAI Gym).  
The use of Unity Game Engine makes the construction of virtual environments easy, while the use of OpenAI Gym makes the construction of learning agents easy.  
The source code is included in _BriCA-LIS Integration Sample_ below.
### [BriCA](https://wba-initiative.org/wiki/en/brica)  
BriCA is a software platform designed specifically to join and schedule multiple machine learning algorithms.  
Source Code: https://github.com/wbap/BriCA1/tree/devel  
(It includes an OpenAI Gym compatible module.)
### BriCA-LIS Integration Sample  
LISv2 and BriCA integrated.  The agent learns to go towards _bait_ (green boxes) with a DQN algorithm.  
**The task of the Hackathon 2016 is to create something 'amazing,' 'interesting,' and 'brain-like' by modifying this sample.**  
Source Code: https://github.com/ktnyt/BriCALIS
### [BiCAmon](http://wba-initiative.org/en/1189/)
BiCAmon is a tool for monitoring cognitive architecture’s activity while mapping it onto connectome.  
Embedding its API codelets corresponding to brain areas into modules of cognitive architecture enables the display of architecture activity on a 3D map of the brain.  
**The use in the hackathon is highly recommended.**    
Source Code: https://github.com/kiyomaro927/bicamon
### Noh
Noh is a platform for building cognitive architecture and scripting environments.  
You can use it in lieu of BriCA or with BriCA.  
Source Code (tentative): https://github.com/ktnyt/Noh/tree/ktnyt
### A Hippocampus Model
A hippocampus model with RBM (restricted Boltzmann Machine) (Noh compatible).   
Source Code: https://github.com/iwawomaru/hippocampal_models