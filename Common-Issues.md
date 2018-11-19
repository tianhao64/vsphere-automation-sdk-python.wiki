## Installation raises error "Could not find a version that satisfies the requirement..."

* Symptoms**   
pip install cmd failed with error:   
"No matching distribution found for vapi-client-bindings==1.x.0 (from -r requirements.txt..."

* Cause   
File path was incorrect.

* Resolution
Pass absolute [file URI scheme](https://en.wikipedia.org/wiki/File_URI_scheme) to the sdk lib folder. for e.g:   
For Mac:   
`pip install --upgrade --force-reinstall -r requirements.txt --extra-index-url file:///Users/strefethen/github/vsphere-automation-sdk-python/lib`   
For Windows:   
`pip install --upgrade --force-reinstall -r requirements.txt --extra-index-url file:\\\C:\Users\strefethen\github\vsphere-automation-sdk-python\lib`



