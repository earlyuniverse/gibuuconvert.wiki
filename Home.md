These codes convert GiBUU output (FinalEvents.dat) to HepMC format. The folder exampledata contains an example GiBUU output file.  In the first stage we convert the FinalEvents.dat to 
csv files. These csv files are then converted to HepMC format. 

``` python3 gibuu2csv.py FinalEvents.dat ```

converts FinalEvents.dat to 3 files: taus.csv, particles.csv, decayedparticles.csv 

The csv files have 6 columns. 

* "run_event" in the form "n_m" where **n** denotes the "number of runs" and **m** denotes the number of events per run. The total cross section
is found by summing  perweight  of a single particle per event and dividing by the number of runs. Increasing the number
of run allows the user to gain statistics. 

* "pdgid" PDG ID of the particle

* "E" energy of particle

* "px", "py", "pz"  momenta in the x, y and z direction

* "Enu" energy of incoming neutrino

* "xsec" cross section in units of 10^-38 cm^2


* "weight" is the perweight value outputted by GiBUU

If the FinalEvents.dat contains a tau neutrino/anti-neutrino CC interaction (i.e. a tau lepton in the final state) the taus.csv will be 
filled with tau events (in the format described above). If the FinalEvents.dat file did not contain a tau event, taus.csv will be an empty file.

particles.csv  contains the remaining particle events **without** the neutral pions decayed to two photons. The file decayedparticles.csv contains the same particles but with the neutral pions decayed. 

This is the first of two parts of GiBUU --> HepMC conversion. 

These csv files can then be handled by ....