This requires an installation of HepMC2 and an installation of Eigen3 and boost. To 
execute: 

g++ -std=c++17 -O2 -DNDEBUG -o toHepMC -I/HEPMC2LOCATION/include -I/usr/include/eigen3 -L/HEPMC2LOCATION/lib -lHepMC toHepMC.cxx

./toHepMC -c inputfile.csv -o outputfile.hepmc2g