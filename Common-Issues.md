## Installation raises error "Could not find a version that satisfies the requirement..."

**Symptoms**
pip install cmd failed with error:"No matching distribution found for vapi-client-bindings==1.x.0 (from -r requirements.txt..."

**Cause**
File path was incorrect. 

**Resolution**
Pass absolute file path to the sdk lib folder. for e.g:
for mac: 


