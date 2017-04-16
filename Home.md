Welcome to the LSNM (Large-Scale Neural Modeling) command_line_version wiki!

If you are running LSNM directly on a unix/linux terminal, the following syntax should be used:

``python lsnm.py -m model.txt -w weightslist.txt -s script_DMS_198_seconds.py``

* lsnm.py is the python script that runs the simulation

* model.txt, weightslist.txt, and script_DMS_198_seconds.py are input files and I have provided demos of those in the same repository

* the file weightlist.txt contains a list of a large number of individual weight files, all contained in the same repository.

* The output is a large number of *.out files in text format that contain time-series of simulated neural and synaptic activity. They are all saved as output files. 
