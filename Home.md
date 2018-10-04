## Shawn

### First Steps 

* [Shawn Introduction](Shawn-Introduction) 
* [Installation Guide](https://github.com/itm/shawn/wiki/Installation-Guide)
* [Getting Started](Getting-Started)
* [Extending Shawn](Extending-Shawn)
* [Using Shawn as a library](Using-Shawn-as-a-library)

* [Using JShawn](JShawn) 

### Tutorials 
* [Shawn in 3 days](Shawn-in-3-days)

* [Common Tasks](Common-Tasks)

* [Introducing Randomness](Random-Variable)

### Modules/Applications 
* [External Application](External-Application) (write an own Shawn module, and create it by linking a pre-compiled Shawn library)

* [Testbedservice](Testbedservice) (connect Shawn to the [Wisebed](http://www.wisebed.eu) infrastructure)

* [TraCI](TraCI)

* [VANET](VANET) (simulate the information flow in a vehicular network)

* [Visualization](Visualization) (visualize your simulations by creating images, live views of the network, etc.)

* [WiseML](WiseML) (read and write [http://www.wisebed.eu/index.php/documents/36-documents/106-wiseml-documents WiseML files])

### Debugging 

* [GDB](GDB) (To look where and maybe why your program crashes)
* [Valgrind](Valgrind) (To hunt down memory leaks and other hard-to-find bugs)
* [Git](Git) (Support for [http://git.or.cz git] users)

### Support 

* Subscribe to the mailing list by writing an *'empty*' mail to *shawn-subscribe@itm.uni-luebeck.de*
* Use [Sourceforge Forums](http://sourceforge.net/projects/shawn/forums) of Shawn

## iSense 

* [iSense hardware](iSense-hardware)
* [iSense software](iSense-software)
* [iSense application development](iSense-application-development)
* [Simulating Pacemate and iSense applications using Shawn](iSense-Shawn)
* [How to install iSense Shawn](How-to-install-iSense-Shawn)
* [How to install iSense with web compile](How-to-install-iSense-with-web-compile)
* [How to use iSense with MPS430](How-to-use-iSense-with-MPS430)

## Scientific References / Reference Projects 
Please visit [References](../wiki/References) for scientific references and reference projects.

## Run in docker image
* [lsfiege/shawn-core](https://hub.docker.com/r/lsfiege/shawn-core/)
Image with all dependencies installed for run shawn. Only needs to map shawn directory into volume. 
Example: 
`docker run -ti --name shawn-core -p 8080:80 -v /local/path/to/shawn:/container/path/to/shawn lsfiege/shawn-core bash`