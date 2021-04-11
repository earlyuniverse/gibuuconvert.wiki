The signal (non-empty taus.csv) have stable taus which need to be decayed. This is completed using
tauola and this conversion requires boost, eigen3, hepmc2 and tauola:

g++ -std=c++17 -O2 -o runtauola -I/TAUOLALOCATION/include -I/HEPMC2LOCATION/include -I/usr/include/eigen3 -L/TAUOLALOCATION/lib -lTauolaCxxInterface -lTauolaFortran -L/HEPMC2LOCATION/lib -lHepMC runtauola.cxx


./runtauola -f input.csv -o output.csv
