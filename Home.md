# Welcome to the Federated Learning wiki!

<img src="https://blogs.nvidia.com/wp-content/uploads/2019/10/federated_learning_animation_still_white-672x376.png" width=640>

## What is Federated Learning?

Federated learning (FL) is a decentralized method of training machine learning models using raw data from multiple, independent entities, or clients, on edge devices. The goal is to train the model locally while keeping the data decentralized, and then aggregate the local updates to form the final model. FL is also known as collaborative learning.

## How Federated Learning works.

Federated learning involves multiple people sharing their data to train a single deep learning model collaboratively, updating it iteratively.

The process includes horizontal federated learning for similar datasets, vertical federated learning for complementary data, and federated transfer learning for repurposing pre-trained models for different tasks.

## Benefits of breaking down data silos

Deep learning models need lots of data for accurate predictions, but regulated industries are cautious about sharing sensitive data for uncertain benefits.

Federated learning allows collaborative training without sharing private data, benefiting healthcare by improving disease detection and treatment.

In various industries, federated learning can enhance processes like customer credit scoring, fraud detection, road safety, and product quality control by aggregating and analyzing data from different sources.

## Balancing the privacy-accuracy trade off

Attackers try to steal user data or manipulate AI models in federated learning by exploiting vulnerabilities when data hosts exchange information with the central server.

Balancing privacy and accuracy is crucial in distributed model training; techniques like secure multi-party computation and differential privacy are used to minimize privacy threats.

Different applications require different levels of accuracy and privacy protection in federated learning, with a focus on reducing the risk of data leaks and inference attacks.

## Other challenges: efficiency, transparency, and incentives for good behavior

Training AI models collaboratively in multiple places is hard due to high computational needs and communication requirements.

It is possible to make federated learning more efficient by compressing models and ensuring transparency with the use of encryption.

Challenges in federated learning include controlling data input, ensuring trust, and handling deleted data without retraining from scratch.

Incentives are being explored to prevent malicious contributions to the model in federated learning.

## List of readings

* [A Cluster-Driven Adaptive Training Approach for Federated Learning](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9502390/)
* [Comparative analysis of open-source federated learning frameworks - a literature-based survey and review](https://link.springer.com/article/10.1007/s13042-024-02234-z)
* [DecentNeRFs: Decentralized Neural Radiance Fields from Crowdsourced Images](https://arxiv.org/abs/2403.13199)  
* [DecentNeRFsGithub](https://zaidtas.github.io/decentnerfs/index.html).
* [Flower](https://flower.ai/). A Friendly Federated Learning Framework. 
* [Flower Github](https://github.com/adap/flower/tree/main) 
* [PySyft](https://github.com/OpenMined/PySyft?tab=readme-ov-file). Perform data science on data that remains in someone else's server.
* [WAFFLE: Watermarking in Federated Learning](https://arxiv.org/abs/2008.07298)
* [ZAMA](https://www.zama.ai/privacy-preserving-machine-learning-using-fully-homomorphic-encryption). Use Zama Concrete ML to leverage the power of Machine Learning while ensuring your users' privacy and data security with Fully Homomorphic Encryption (FHE). 

## References

* [What is federated learning?](https://research.ibm.com/blog/what-is-federated-learning). IBM Research.
* [Federated Learning](https://en.wikipedia.org/wiki/Federated_learning). Wikipedia article. 
* [What is Federated Learning?](https://blogs.nvidia.com/blog/what-is-federated-learning/). NVIDIA.

***

Updated 07-03-2024 (C. Lizárraga)

[DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute, University of Arizona.

<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)


<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">
