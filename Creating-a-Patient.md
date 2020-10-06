# Creating a Patient

In this system, either an EMR or a medical device can create a new patient(medical device representing the company, or someone who works at the company). As a result, it is crucial to develop a system that is able to "connect" the EMR's registration and the medical device's registration to one physical patient. 

## As an EMR...

There are two cases involved when registering a patient- either the patient is already registered by the other party, or the patient is yet to be registered. 

We can check this by searching the patient value table to determine if a patient already exists. 

**Patient is already registered:** 
 