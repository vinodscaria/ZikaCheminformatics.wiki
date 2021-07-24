Welcome
This Repository is designed to provide data and resources on the Zika Cheminformatics Project 



MATERIALS AND METHODS

We obtained data described by Abrams et al. 2020 (PMID: 33229545) through PubChem, accession numbers aid1347157 and aid1347161.The compounds downloaded were used in the qHTS confirmatory screens for identifying Zika virus inhibitor proteases, and had a definitive status of either 'Active' or 'Inactive'.

Next, we used the tool PowerMV (https://www.niss.org/research/software/powermv) to generate a table containing 2D molecular descriptors for each aid from our SDF files. We generated all the attributes/descriptors contained in the files (enlisted in table1.txt), and saved them to separate Excel documents. We further processed  the files, removing 15 columns in each that contained special characters and saving them as csv. We then removed attributes that did not vary at all or too much using the unsupervised attribute filter RemoveUseless. This left us with a total of 2081 and 2203 columns (descriptors) for aid1347157 and aid1347161 data respectively (enlisted in table2.txt). 

Finally, we split each dataset into training (80%) and test (20%) sets, and using the tool Weka (https://github.com/Waikato/weka-3.8) ran different models on them, namely, Random Forest, J48, SMO and Naive Bayes. We then validated the best-performing models using open data available from DrugBank. All the models are attached here in the form of .model files.



RESULTS

Of the four, the Random Forest model consistently performed the best for both the datasets. It correctly classified 82.6% and 82.4% instances for aid1347157 and aid1347161 respectively. The attached screenshots may be referred to for further details.

We ran the DrugBank data on these two models, and they both shortlisted 19 compounds out of 11172 at a 90% probability of predicted class cutoff. Of these 19, 7 have already been studied at either the in-vitro or in-vivo level as compounds of interest against Zika infections. A file containing details of these compounds is attached (drugbank_compounds.csv).



DATA FILES & DESCRIPTIONS

The files table1.txt and table2.txt respectively contain all generated descriptors as well as remaining descriptors after pre-processing respectively.

The .model files contain each of the 4 models created for each of the aids.

The png files contain screenshots of each of the models created for each aid.

The file drugbank_compounds.csv contains details of the compounds shortlisted by both the Random Forest models at a 90% probability of predicted class cutoff. 
