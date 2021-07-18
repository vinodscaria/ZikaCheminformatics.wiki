Welcome
This Repository is designed to provide data and resources on the Zika Cheminformatics Project 


MATERIALS AND METHODS
We obtained data described by Abrams et al. 2020 (PMID: 33229545) through PubChem, accession numbers aid1347157 and aid1347161.The compounds downloaded were used in the qHTS confirmatory screens for identifying Zika virus inhibitor proteases, and had a definitive status of either 'Active' or 'Inactive'.

Next, we used the tool Weka (https://github.com/Waikato/weka-3.8) to generate a table containing 2D molecular descriptors for each aid from our SDF files. We generated all the attributes/descriptors contained in the file (enlisted in table1.txt), and saved it to Excel. We processed  the file, removing 15 columns that contained special characters and saving it as csv. We then removed attributes that did not vary at all or too much using the unsupervised attribute filter RemoveUseless. This left us with a total of 2081 and 2203 columns (descriptors) for aid1347157 and aid1347161 data respectively (enlisted in table2.txt). 

We split each dataset into training (80%) and test (20%) sets, and ran different models on it, namely, Random Forest, J48, SMO and Naive Bayes. Each of these models are available here in the form of .model files.


DATA FILES & DESCRIPTIONS
