A single entry consists of 3 parameters and the actual data in JSON format.

## Parameters
* Timestamp
* Event type
  * **C**reate
  * **U**pdate
  * **D**elete
* Object ID

## Syntax
* Create an object:

` <Timestamp> C <ObjectID> <JSON-data of whole object>`
* Update an object:

`<Timestamp> U <ObjectID> <JSON-data of changed parameters>`
* Delete an object:

`<Timestamp> D <ObjectID>`