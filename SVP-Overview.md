SVP is a test automation platform mainly used to test solar panel inverter, but it is versatile enough to be used for many purposes.

The testing platform is divided into 3 main parts: 
* SVP: top-level part, handling the UI and software structure. (This Repos)
* Scripts: contain the code of a step by step procedure to execute a specific test protocol. (e.g.: IEEE1541.1 standard repos)
* SVP energy lab library: contain the low-level script part: all the code associated with the use of specific software or hardware that intervenes in the test bench. It consist of abstraction layers which impose a standard on commands nomenclature for specific types of devices and of drivers which interface specific devices while following the nomenclature of the associated abstraction layer. (SVPELAB repos)
![image](https://github.com/user-attachments/assets/9d72ecd5-1e6b-4c4b-bdce-4e92672ae4d3)
