# Tools with support for open62541

* The Beeond OPC UA Information Modeling eXcelerator Professional Editor (UMX Pro) is a graphical information modeling editor that  helps developers create, merge, and configure UA compliant Information Models and output a XML Node Set file. Additionally, UMX Pro is integrated with the open62541 Code Generator, saving additional development time.  For more information visit www.beeond.net/umxpro.

# Products

- Universal Robots OPC UA Interface: https://www.universal-robots.com/plus/plug-ins-interfaces/opc-ua-clientserver/

- Steinhoff Automation - [OPC UA Client Function Block Library](http://www.steinhoff.de/?OPC_UA_Client) 

- [URcaps OPC UA](https://www.universal-robots.com/plus/software/opc-ua-clientserver/), Commercial  
  Adds OPC UA Client and Server functionality to Universal Robots.  

# Open Source Projects using open62541
- [open62541-compat](https://github.com/quasar-team/open62541-compat), LGPL
Adapts open62541 to Unified Automation C++ OPCUA Server API such that software written on top of the UASDK can
run using open62541-compat and open62541. Of course it does not cover the whole UA-SDK API but a lot is done already.

- [CERN Large Hadron Collider (LHC) Experiments control](https://github.com/quasar-team/quasar/wiki), LGPL  
Many OPCUA clients and servers run using open62541. The servers and clients are built using quasar (Quick OPCUA Server generation framework)
for which open62541 is one of "built-in" OPCUA providers.

- [ChimeraTK, DESY / HZDR Accelerator](https://github.com/ChimeraTK), LGPL  
  Control system and Hardware Interface with Mapped and Extensible Register-based device Abstraction Tool Kit. ChimeraTK Framework uses open62541

- [Eclipse 4diac](https://www.eclipse.org/4diac/), Eclipse Public License  
  Open source infrastructure for distributed industrial process measurement and control systems based on the IEC61499 standard.  
  open62541 is the basis for OPC UA function blocks.

- [Perl XS wrapper](https://metacpan.org/pod/OPCUA::Open62541), same License as Perl 5  
  The OPCUA::Open62541 module provides a Perl interface to the C functions and data structures of open62541.
  This is still work in progress.

- [QUaServer](https://github.com/juangburgos/QUaServer), MIT License  
  Qt based library that provides a C++ wrapper for the open62541 library, and abstraction for the OPC UA Server API.

- [Qt OPC UA](https://doc-snapshots.qt.io/qtopcua/index.html), Qt License (LGPL, GPL)  
  Qt API to interact with OPC UA on top of a 3rd party OPC UA stack.  
  open62541 is one of the supported OPC UA stacks

- [topcua](https://www.androwish.org/home/wiki?name=topcua), BSD License  
  A proof-of-concept binding to [Tcl](https://www.tcl-lang.org/) plus some tools around it,
  see the wiki page [topcua](https://wiki.tcl-lang.org/page/topcua) for example use.

- [open62541-nodeset-exporter](https://github.com/xydan83/open62541-nodeset-exporter), MPL2.0 License  
  A C++ 20 project for exporting a nodeset to xml and other formats. The nodesetexporter library uses Open62541, collects the required data from the OPC UA server and converts this data into an XML export file or out buffer.


# Academic Papers
* Sten Grüner, Julius Pfrommer, Florian Palm - **A RESTful extension of OPC UA**. In: WFCS 2015 [[link](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=7160557)][[pdf](http://ies.anthropomatik.kit.edu/ies/download/publ/ies_2015_restful_opc_ua.pdf)]
* Florian Palm, Sten Grüner, Julius Pfrommer, Markus Graube, Leon Urbas - **Open source as enabler for OPC UA in industrial automation**. In: ETFA 2015 [[link](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=7301562)]
* Florian Palm, Sten Grüner, Julius Pfrommer, Markus Graube, Leon Urbas - **open62541 – der offene OPC UA Stack**. In: KommA 2014 [[pdf](http://akme-a2.iosb.fraunhofer.de/EatThisGoogleScholar/d/2014_open62541%20-%20der%20offene%20OPC%20UA%20Stack.pdf)]
)]
* Stefan Profanter, Kirill Dorofeev, Alois Zoitl und Alois Knoll. OPC UA for Plug & Produce: Automatic Device Discovery using LDS-ME. In Proceedings of the IEEE International Conference on Emerging Technologies And Factory Automation (ETFA), Limassol, Cyprus, 2017. [[pdf](https://mediatum.ub.tum.de/doc/1375255/652611.pdf)]
* Stefan Profanter, Ayhun Tekat, Kirill Dorofeev, Markus Rickert und Alois Knoll. **OPC UA versus ROS, DDS, and MQTT: Performance Evaluation of Industry 4.0 Protocols**. In Proceedings of the IEEE International Conference on Industrial Technology (ICIT), Melbourne, Australia, 2019. [[pdf](https://mediatum.ub.tum.de/doc/1470362/096544428163.pdf)]

# Project Reports
* [OpenMOS Project Deliverable: Assessment of Current Service Bus Technologies](https://www.openmos.eu/documents/11/D3.2_-_Assessment_of_Current_Service_Bus_Technologies.pdf)



# Blog Posts

- General Blog about OPC UA and specific topics on open62541: https://opcua.rocks/

# Press
* DIN/DKE - **German Standardization Reoadmap Industry 4.0 - Version 2**, 27.01.2016 [[pdf](https://www.dke.de/de/std/Documents/RM_Industrie%2040_V2_EN.pdf)]
* DIN/DKE - **Die deutsche Normungs-Roadmap Industrie 4.0 - Version 2**, 27.01.2016 [[pdf](https://www.dke.de/de/std/documents/nr_industrie%204.0_v2_de.pdf)]
* D. Fuhr - **Fingerzeig**. In: IX 8/2015, p. 44-51 [[link](http://www.heise.de/ix/inhalt/2015/8/44/)]
* Dr. Dirk Schulz, Roland Braun, Dr. Johannes Schmitt – **OPC UA in practical applications**. In: _ATP Edition 2015-09, p26-35, Vulkan Verlag, ISSN 2190‑4111_
* Automazione Oggi 382 p. 96 - **Open source non è solo Linux** [[pdf](http://automazione-plus.it/wp-content/uploads/sites/3/2015/06/AO_382_96.pdf)]
* Dr. Dirk Schulz, Roland Braun, Dr. Johannes Schmitt – **OPC UA für die Praxis (engl. Applying OPC UA)**. In: _Proceedings of Automation 2015. VDI Automatisierungskongress (AUTOMATION-2015), Benefits of Change – the Future of Automation, June 11-12, Baden-Baden, Germany, ISBN 978-3-18-092258-4, VDI Verlag, 6/2015_
* Prof. Dr. Jürgen Jasperneite, Arne Neumann, Florian Pethig – **OPC UA versus MTConnect** [[pdf](https://www.hs-owl.de/init/uploads/tx_initdb/204_gh_Jasperneite_CA_SH_2015-02_lowres_pdf.pdf)]. In: _Computer & Automation 32/2015, Sonderheft "Sonderheft Control & Drives 2015"_