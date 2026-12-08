\## Fault 1: Wrong status code in linkwatch.py when device is down

Symptom: Returned status code 500 when a device failed instead of returning status code 503

Cause:   

Misconfiguration in linkwatch.py file

Fix:     

In linkwatch.py, under def status\_code(summary): 

change: if summary\["down"]:

&#x20;       return 500

to:   if summary\["down"]:

&#x20;       return 503

Prevent: Run the test on every push or pull

