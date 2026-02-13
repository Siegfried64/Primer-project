\## Architecture



This document gives an overview of each primer module and what they do.



\# Summary



Primer is a tool that reads a csv file designated as input and ensures the data, format and structure meet predetermined constraints. The file is transformed and an output file is created alongside a brief summary of the process. The primary purpose is to prepare data for use in a separate project or simply present it in a more preferrable way. The user can modify constraints to personal needs but this specific tool instance will standardize nutritional data for use in a future project. 



\# Modules



* cli - main entry point for the app
* io - handles the reading and writing of files
* validate - ensures the input file meets all requirements
* transform - contains transformation logic 
