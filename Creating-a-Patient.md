# Creating a Patient

In this system, either an EMR or a medical device can create a new patient(medical device representing the company, or someone who works at the company). As a result, it is crucial to develop a system that is able to "connect" the EMR's registration and the medical device's registration to one physical patient. 

## As an EMR...

Every EMR system must register with a configuration file very similar to the one below: 

`sample_config_emr = {
    "party": "EMR",
    "emr_id": "00000",
    "config":{
        "first_name": "Sample",
        "last_name": "Patient",
        "dob": "01/23/4567"
    }
}`

Checks must be put in to make sure each of the parameters here are correct and relevant. 

There are two cases involved when registering a patient- either the patient is already registered by the other party, or the patient is yet to be registered. 

We can check this by searching the patient value table to determine if a patient already exists. 

**Patient is already registered:**
* If a patient is already registered, then he/she must already have an IPNS key with data inside. 
* Use the patient values dictionary to retrieve the patient's folder. 
* Insert a JSON file titled "config" that contains the patient's biometrics(first name, last name, DOB). 
* Because the EMR has now registered the patient, an entry must be placed in the EMR dictionary in which the EMR ID will also point to the new patient's IPNS key. 
* Republish both the EMR dictionary and the patient folder

**If the patient is not registered:**
* A new folder must be created with the title: `"first_name="+first_name+"last_name="+last_name+"DOB="+DOB`. Titles are important because they allow for quick confirmation that correct data is added to the system. 
* Because we are dealing with an EMR system, simply insert a JSON file titled "config" that contains the patient's biometrics(first name, last name, DOB). 
* Use the scheme above(same as the folder title) to generate a key in IPFS. We are assuming that each patient has a distinct first name, last name or date of birth. 
* Updating the EMR dictionary by adding the new IPNS key as the value of the EMR ID and also update the patient values dictionary with the above scheme as the key, and the IPNS key as the value. 
* Publish all dictionaries, and patient data to IPFS. 

## As a Device...

Every device must be registered with a configuration file very similar to the one below: 

`sample_config_device = {
    "party": "DEVICE",
    "config":{
        "characteristics":{
            "first_name":"Sample",
            "last_name":"Patient",
            "dob":"12/23/3456"
        },
        "template":"adherence",
        "identifiers":{
            "patient_id":"13841c",
            "medication_id":"280s4"},
        "data":{
            "Pills Taken":"compliance"
        }
    }
}`

Checks must be put in to make sure each of the parameters here are correct and relevant. Here, template and data sections refer to the method the system uses to process data, which will be discussed later. Identifiers refer to the way the device itself recognizes a patient. We are assuming that every medical device company uses their own respective method to identify their patients. Instead of using a different method, the system can rely on the already-present identifying scheme to recognize a device.

There are two cases involved when registering a patient- either the patient is already registered by the other party, or the patient is yet to be registered. 

We can check this by searching the patient value table to determine if a patient already exists. 

**Patient is already registered:**
* If a patient is already registered, then he/she must already have an IPNS key with data inside. 
* Use the patient values dictionary to retrieve the patient's folder. 
* Insert a JSON file with the scheme `"identifier1="+identifier1 + "identifier2=" +identifier2 +...` that contains a copy of the device's data. 
* Because the device has now registered the patient, an entry must be placed in the device dictionary in which the identifier scheme will point to the new patient's IPNS key.
* Republish both the device dictionary and the patient folder

**If the patient is not registered:**
* A new folder must be created with the title: `"identifier1="+identifier1 + "identifier2=" +identifier2 +...`.
* Insert a JSON file with the scheme `"identifier1="+identifier1 + "identifier2=" +identifier2 +...` that contains a copy of the device's data. 
* Because the device has now registered the patient, an entry must be placed in the device dictionary in which the identifier scheme will point to the new patient's IPNS key.
* Use the patient's biometrics in the scheme of `"first_name="+first_name+"last_name="+last_name+"DOB="+DOB` to generate a key in IPFS. We are assuming that each patient has a distinct first name, last name or date of birth. 
* Update the device dictionary by adding the new IPNS key and the device's identifiers. Also update the patient values dictionary with the above scheme as the key, and the IPNS key as the value. 
* Publish all dictionaries, and patient data to IPFS. 