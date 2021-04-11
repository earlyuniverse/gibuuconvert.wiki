Requires boost, eigen3, hepmc2 and tauola.

g++ -std=c++17 -O2 -o runtauola -I/TAUOLALOCATION/include -I/HEPMC2LOCATION/include -I/usr/include/eigen3 -L/TAUOLALOCATION/lib -lTauolaCxxInterface -lTauolaFortran -L/HEPMC2LOCATION/lib -lHepMC runtauola.cxx

./runtauola -f input.csv -o output.csv

 Pages 1
Find a Page…
Home
Clone this wiki locally
https://github.com/earlyuniverse/neutrino.wiki.git
