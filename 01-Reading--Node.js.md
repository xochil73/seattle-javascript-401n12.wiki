'process' binding is available globally in Node as is 'require' and 'exports'

Node was initially created to make asynchronous programming easier and more convenient

Semantic Versioning encodes info about which version are compatible in the version number... when new functionality is added, **the middle number is incremented**.  Anytime compatibility is broken, **the first number needs to be incremented**.

the Node fs mosdule stands for file system and exports functions for working files and directories.

Character Encoding  - used to decode the fs module into a string. Most modern systems use UTF-8.  If you do not use a character encoder, Node will give you binary data in a Buffer object instead of a string.

the Node http module provides functionality for running HTTP servers and making HTTP requests (GET< POST, UPDATE, etx)

we can use .write and .end in our HTTP request and responses.

to have your program run faster, it is generally better to choose asynch methods 

Node enters an event after executing the input script and then exits the loop when there are no more callbacks to perform...

FOR TDD:
use 'equal' when comparing numbers, strings or booleans and use 'eql' when comparing arrays or objects.

















 
