## First problem: Modelling PD Progression overtime 

* Choice of number of samples
   * Plot some graphs about difference in samples length and visit threshold (to show at the demo day)
   > Ideally, I should have a plotly(cufflinks?) interactive plot which allows to change the sample threshold in real-time. 
   * Plot also the number of padding you need to do depending on the threshold/input timestep.  
   * Take non PD and PD people. 
* EDA
   * Plot distribution of samples for MSEADLG and NHY for: PD only, HC only, PD+HC. 

* Features selection 
   * Besides the encoded TS features, add the difference between first and last visit, the general info features
   * Do first a feature importance with a RF regressor 

* Things to do specific to my dataset:
   * Select a input time-step and pad/crop accordingly 
   * add non TS features (age, race...) to the TS features
   * CAUTION; the timestamps are not homogeneous (first 5 visits every 3 months, then 9 next ones every 6 months, then every 12 months).  

* Models to train: Naive Baseline, Classic ML, DL
   * Naive model= persistence model 
   * Classic ML: Linear model with weighted loss function: penalise the function (with big weights) where there are errors for advanced PD (or early PD?)
> Think about which metric is the best: Mean (square) absolute error, 

> At the end, run the prototype on patients with no targets (MSEADLG, NHY).

## Second problem: Brain Scans analysis to classify patients diagnosis
* Try to tackle this in the last week: if not feasible, at least explain how you would do it. 

## Third problem: Treatment strategies for each patient
> Do a simple MDP explaining how the problem could be modelled. 

