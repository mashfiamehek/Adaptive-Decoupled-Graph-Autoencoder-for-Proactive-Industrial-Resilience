
 Adaptive Decoupled Graph Autoencoder for Industrial Resilience

Project Overview

This project implements an unsupervised anomaly detection framework for Industrial IoT systems using an Adaptive Decoupled Graph Autoencoder with Non-Euclidean feature embeddings.

Industrial environments generate large volumes of interconnected sensor data. These systems can be modeled as graphs, where:

* Nodes represent sensors or industrial components
* Edges represent relationships such as correlations or physical connections

Traditional graph autoencoders learn structure and features together in Euclidean space. This project improves upon that by:

* Decoupling structural and feature learning
* Introducing adaptive graph updates
* Using non-Euclidean embeddings (hyperbolic/spherical space)
* Detecting anomalies using reconstruction error

The system operates in a fully unsupervised manner and aims to enable proactive industrial resilience.

 Key Concepts

* Graph Neural Networks (GNN)
* Graph Autoencoders
* Unsupervised Learning
* Non-Euclidean Embeddings
* Anomaly Detection
* Industrial IoT Monitoring

 Architecture

1. Graph Construction
   Industrial sensor data is represented as a graph.

2. Decoupled Encoder

   * Structure Encoder → Learns relationships between nodes
   * Feature Encoder → Learns sensor behavior patterns

3. Non-Euclidean Embedding
   Node features are mapped into hyperbolic or spherical space to better model hierarchical relationships.

4. Decoder & Reconstruction
   Separate decoders reconstruct graph structure and node features.

5. Anomaly Detection
   High reconstruction error indicates abnormal system behavior.

 Tech Stack

* Python
* Graph Neural Networks
* Autoencoders
* NumPy
* Pandas
* Matplotlib
* (Add PyTorch / TensorFlow if used)

 Evaluation

The model is evaluated using reconstruction-based anomaly scoring. Performance metrics include:

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC

 Applications

* Industrial IoT Monitoring
* Predictive Maintenance
* Fault Detection
* Smart Manufacturing Systems



 Future Work

* Real-time deployment in industrial environments
* Integration with live streaming sensor data
* Optimization for large-scale distributed systems


