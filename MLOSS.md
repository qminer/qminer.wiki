Blaz Fortuna,Jan Rupnik,Janez Brank,Carolina Fortuna,Marko Grobelnik,Viktor Jovanoski,Mario Karlovcec,Blaz Kazic,Klemen Kenda,Gregor Leban,Dunja Mladenic,Andrej Muhic,Blaz Novak,Erik Novak,Jost Novljan,Miha Papler,Luis Rei,Blaz Sovdat,Luka Stopar

feature extraction,stream processing,supervised,unsupervised,social network analysis,text mining

@inproceedings{qminer,
  title={QMiner: Data Analytics Platform for Processing Streams of Structured and Unstructured Data},
  author={Fortuna, B and Rupnik, J and Brank, J and Fortuna, C and Jovanoski, V and Karlovcec, M and Kazic, B and Kenda, K and Leban, G and Mladenic, D and Muhic, A and Novak, B and Novak, E and Novljan, J and Papler, M and Rei, L and Sovdat, B and Stopar, L},
  booktitle={Software Engineering for Machine Learning Workshop, Neural Information Processing Systems},
  year={2014}
}

Analytic engine for real-time large-scale streams containing structured and unstructured data.


QMiner is an open source analytics engine for performing large scale data analysis written in C++ and exposed as a Node.js module. QMiner is distinguished by five main design elements which focus on storage, online and real-time processing as well as fast prototyping and thus give QMiner unique advantages as a data analytics platform for processing streams of structured and unstructured data.

These design elements are incorporated in a five layer architecture represented by:
1) storage and indexing optimized for stream processing and feature extraction
2) stream processing operators which can be assembled into scalable pipelines
3) feature extractor that map raw data into richer feature vectors covering many applications (e.g. text, finance, sensors)
4) linear algebra using state-of-the-art numeric libraries for optimal performance (e.g. OpenBLAS, Intel MKL)
5) analytics modules covering various areas of machine learning: supervised and unsupervised learning, visualization and active learning.

QMiner can be used as a module in Node.js, enabling fast and easy prototyping of data analytics applications. The main benefit is tight integration of complete verticals from data acquisition, storage, analytics to web services and user interaction within one Node.js application without incurring performance penalties.

Short example applications implemented in QMiner:
- https://tonicdev.com/rupnikj/qminer-sentiment-extraction
- https://tonicdev.com/blazf/qminer-recommendation