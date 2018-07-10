## Create file method

<p align="center">
<img src="https://github.com/lfteixeira996/A-FRONTEND-API-FOR-TEST-PROCEDURES-IN-EMBEDDED-SYSTEMS/blob/master/Architecture/geral_charts/createFile.png"/>
</p>

This function just copies the content of a given template to a new file.

***
## Write in file method

<p align="center">
<img src="https://github.com/lfteixeira996/A-FRONTEND-API-FOR-TEST-PROCEDURES-IN-EMBEDDED-SYSTEMS/blob/master/Architecture/geral_charts/writeInFile.png"/>
</p>

  The explanation of this new function, writeInFile, is simply write a message in a file.
  In case that update is True, the line is concatenated with the message.
Otherwise, the line is overwritten.

***
## Write Construtor method

<p align="center">
<img src="https://github.com/lfteixeira996/A-FRONTEND-API-FOR-TEST-PROCEDURES-IN-EMBEDDED-SYSTEMS/blob/master/Architecture/geral_charts/writeConstructor.png"/>
</p>

The writeConstructor function will write information using writeInFile function but,
before, will check if the same information was already written. 

***
## Check if Exists method

<p align="center">
<img src="https://github.com/lfteixeira996/A-FRONTEND-API-FOR-TEST-PROCEDURES-IN-EMBEDDED-SYSTEMS/blob/master/Architecture/geral_charts/checkIfExists.png"/>
</p>

The function checkIfExists will analyse a file with intention to check if a message exists or not in that file. If the message is already in the file, nothing is done otherwise, the information is written using writeInFile function. 

***



