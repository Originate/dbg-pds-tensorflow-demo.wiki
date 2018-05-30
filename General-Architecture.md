# Data Ingestion And Processing

The following diagram shows the pipeline that ingests and processes the data. Everything is orchestrated via Python operating in the 3 main Jupyter notebooks in this repo. 

![Processes](https://github.com/Originate/dbg-pds-tensorflow-demo/blob/master/diagrams/architecture.png?raw=true)

Data is accessed from the project public S3 bucket and then subsequently processed to place it in a Pandas dataframe structure with cleaned and generated features.

It is then split into training, validation and test sets. The first two are used to train the neural network model, while the final is used for prediction analysis.

All results are displayed in the Jupyter notebooks.

   
