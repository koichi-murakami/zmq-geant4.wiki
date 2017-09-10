## Dependencies
* `Geant4` : >= 10.3
* `ZMQ` : >= 4.1, C++, Python binding
* `CMake` : >= 3.8
* `GCC` : >= 4.8.5, C++11 support

## Patching Geant4 code
Replace the original `G4VBasicShell.cc` (interfaces/common/src/) with [patches/G4VBasicShell.cc](https://github.com/koichi-murakami/zmq-geant4/blob/master/patches/G4VBasicShell.cc), and rebuild Geant4 library to fix the problem with run-time
error of UI session when typing `ls`. 

## Building library
There is a `configure` script wrapping `CMakeLists.txt`. It can take several options to set building parameters.
~~~~
$ ./configure --help

`configure' cmake configure script for G4Bench apps.

Usage: configure [OPTION]... [VAR=VALUE]...

Options:
  -h, --help                display this help and exit

Installation directories:
  --prefix=PREFIX           installation prefix [config.cmake]

Fine tuning of the library build:
  --with-geant4-dir=DIR     Geant4 installed dir [config.cmake]

Enable/disable options: prefix with either --enable- or --disable-
  vis      OpenGL support [disable]
  opt      optimization (O3) [enable]
  debug    debug mode [disable]
  dev      development mode [config.cmake/disable]

After configuration is done,
cd build
make
make install
~~~~

1. Run `configure` script with proper options, that creates a `build` directory to compile applications.
2. Move to `build` directory, then do `make` and `make install`.
~~~~
$ ./configure
...
$ cd build
$ make
...
$ make install
...
~~~~

## Change in main()
Use `G4ZMQServer` as an alternative UI session in your `main()`, like

~~~~
G4ZMQServer* zmq_session = new G4ZMQServer();

// endpoint is like tcp://<network interface>:<port>
// default is tcp://127.0.0.1:5555
zmq_session-> SetEndpoint(endpoint);

zmq_session -> SessionStart();
~~~~

## Change in CMakeLists.txt

Add libraries (`_G4zeromq_` and `_zmq_`) to `target_link_libraries()` in the cmake file for your app, like

~~~~
target_link_libraries(${APP_NAME} ${GEANT4_LIBRARIES} G4zeromq zmq)
~~~~

## Running
You need to set Geant4 environment variables to specify the paths for data tables, to run applications. 

~~~~
$ env | grep G4
G4NEUTRONHPDATA=/opt/geant4/data/10.3.2/G4NDL4.5
G4LEDATA=/opt/geant4/data/10.3.2/G4EMLOW6.50
G4LEVELGAMMADATA=/opt/geant4/data/10.3.2/PhotonEvaporation4.3.2
G4RADIOACTIVEDATA=/opt/geant4/data/10.3.2/RadioactiveDecay5.1.1
G4NEUTRONXSDATA=/opt/geant4/data/10.3.2/G4NEUTRONXS1.4
G4PIIDATA=/opt/geant4/data/10.3.2/G4PII1.3
G4REALSURFACEDATA=/opt/geant4/data/10.3.2/RealSurface1.0
G4SAIDXSDATA=/opt/geant4/data/10.3.2/G4SAIDDATA1.1
G4ABLADATA=/opt/geant4/data/10.3.2/G4ABLA3.0
G4ENSDFSTATEDATA=/opt/geant4/data/10.3.2/G4ENSDFSTATE2.1
~~~~
