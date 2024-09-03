The OSC Near-RT RIC Kubernetes cluster has a Database as a Service (DBaaS) pod running a Redis key-value database. This is where the Shared Data Layer (SDL) comes into play, abstracting access to the distributed database by providing a lightweight API that is used by the SDLWrapper class, instantiated during xApp startup.

![image](https://github.com/LAB-LAPSI-UFCG/openran-br-blueprint-seguranca/assets/162452677/f36d5dba-2a8c-442a-bc4b-a022de201663)

With security in mind for SDL and the Database-as-a-Service (DBaaS) pod, which runs a Redis key-value database, we created an xApp called monitor-SDL. This xApp aims to monitor data stored in the Redis database via SDL and generate an alert when it detects malicious information. In essence, monitor-SDL performs a function similar to that of an intrusion detection system (IDS). The construction of this application was made possible after participating in an xApps workshop held by the LABORA-INF-UFG team.

In the simulation performed with this security application, we have a scenario in which three xApps are implemented: xApp-SDL, xApp-malicious and xApp-monitor-SDL. xApp-SDL sends data considered normal to the database, while xApp-malicious sends a combination of normal and malicious data.

The figure below illustrates how this simulation works

![Imagem1](https://github.com/user-attachments/assets/d9211491-d620-4153-9b7f-de21b0a3cf2e)

With these messages sent to all xApps, the administrator can be aware of the attack situation through the xApp logs. This way, he can take countermeasures, such as removing the malicious xApp.

## To access the files

- [Simulation files](https://github.com/LAB-LAPSI-UFCG/openran-br-blueprint-security/tree/main/Simula%C3%A7%C3%A3o-monitor)
