This requires an installation of HepMC2 and an installation of Eigen3 and boost:

g++ -std=c++17 -O2 -DNDEBUG -o toHepMC -I/HEPMC2LOCATION/include -I/usr/include/eigen3 -L/HEPMC2LOCATION/lib -lHepMC toHepMC.cxx

If you have signal then:

 /toHepMC -c decayedparticles.csv -d output.csv -t taus.csv -o decayed.hepmc

where decayedparticles.csv is the decayed csv files, output.csv is the DECAYED taus (using tauola) and taus.csv is the undecayed taus. All three files are required for the signal

If you have BG: 

/toHepMC -c decayedparticles.csv  -o decayed.hepmc

as the tau file is empty.