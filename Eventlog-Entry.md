A single entry consists of 3 parameters and the actual data in JSON format.

![Event Class Diagram](https://raw.githubusercontent.com/archmalet/cryptocontent/master/doc/event_class.png)

## Parameters
* Event type
  * **C**reate
  * **U**pdate
  * **D**elete
* Object ID

## Syntax
* Create an object:

`C <ObjectID> <JSON-data of whole object>`
* Update an object:

`U <ObjectID> <JSON-data of changed parameters>`
* Delete an object:

`D <ObjectID>`