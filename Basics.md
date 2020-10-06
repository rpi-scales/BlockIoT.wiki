# Basics

Let's delve into the basics of how the system works. 

## How data is stored

Data is stored in a distributed ledger system through IPFS. 

Each patient contains a folder composed of one configuration file and multiple .json files that contain device data. The configuration file contains basic patient information such as the first name, last name and DOB. It is generated when an EMR registers a patient. A device data file will be created based on each medical the patient has connected. Data will be stored as a dictionary inside of a dictionary, in which the key is a timestamp, and the value is a dictionary containing all the parameters derived from the medical device's data. 

The patient's folder is stored in IPFS, and published with a specific IPNS key that is generated from the patient's first name, last name and date of birth. 

## How EMRs and Medical Devices connect to the system

Three JSON files should be created to handle groupings of different patients. A sorted dictionary is used due to fast search and insert times.

The system employs: 
* An EMR dictionary, which contains a key representing the EMR ID, and the value representing a list of all the IPNS keys the EMR has access to(remember that each patient has one IPNS key). The EMR ID an id number that is generated when the EMR is registered. 

* A device dictionary, which contains a key representing unique identifiers in the device data, and values that point towards the specific patient's IPNS key. This will be explained in depth in another section. 

* A patient values dictionary, composed of a key containing patient's configuration data(first name, last name, and DOB) and a value that represents the IPNS value. While the dictionary does not represent a specific party's access to data, it is used to confirm that the patient's data is in the correct area and find any errors present in the data. 