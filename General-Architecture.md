# Data Ingestion And Processing

The following diagram shows the pipeline that ingests and processes the data. Everything is orchestrated via Python operating in the 3 main Jupyter notebooks in this repo. 

![Processes](https://github.com/Originate/dbg-pds-tensorflow-demo/blob/master/diagrams/architecture.png?raw=true)

Data is accessed from the project public S3 bucket and then subsequently processed to place it in a Pandas dataframe structure with cleaned and generated features.

It is then split into training, validation and test sets. The first two are used to train the neural network model, while the final is used for prediction analysis.

All results are displayed in the Jupyter notebooks.

# Tooling

The tools and services used here include:

* AWS S3, for hosting the source data (PDS).
* Python, for the coding and machine learning. We used a containerised Anaconda flavour of Python (see below), which gives us the full suite of packages needed, such as Pandas.
* Jupyter, as the Python environment. It allows us to operate interactively with the data, step by step.
* Docker, which enabled us to use the containerised Anaconda distribution. This neatly avoids problems with package dependencies.
* AWS Sagemaker, which ran Tensorflow in the cloud. It would be possible to use an EC2 instance but Sagemaker is a convenient and managed service that simplifies the process.
* Github, acting as the central code repository.

The following diagrams shows Sagemaker running the code from the Github repo and orchestrating all the steps of the pipeline, from ingestion to prediction:

![Tooling](https://github.com/Originate/dbg-pds-tensorflow-demo/blob/master/diagrams/tools-diagram.png?raw=true)
