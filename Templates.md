# Templates

## What are Templates?

Templates are methods that allows the system to recognize and analyze incoming data. Each template is composed of a json file that looks similar to the following:

`Adherence = {
    "parameters":{
        "compliance":{
            "min":0,
            "max":1
        }
    },
    "presentation":{
        "line"
    }
}`

While this is an extremely simple version of an actual template, one can see that the Adherence template(which checks for whether the patient took his/her medication) is composed of parameters which contains normal limit numbers to determine whether a data point is considered "normal" or outside of the expected values. These normal limit numbers can also be replaced by algorithms that can use other variables(such as age, etc.) to characterize whether the patient's data is normal, or if a healthcare provider needs to be alerted. 

In this case, "compliance" is a label the system is looking for when it comes to measuring adherence. As a result, if a device sends data to the system with values such as the following:
`sample_data = {
    "patient_id":"12d345",
    "medication_id":"678f9",
    "Pills Taken":"0"
}`, it is clear that this specific device does not use the keyword "compliance", but instead it uses "Pills Taken". Therefore, the system would need to use the device's identifiers to recognize that type of data that is coming into the system. 