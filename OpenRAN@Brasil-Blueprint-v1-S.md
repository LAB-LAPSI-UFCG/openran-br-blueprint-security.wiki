The Blueprint v1 has the following components.

![blueprint_v1](https://github.com/LAB-LAPSI-UFCG/openran-br-blueprint-security/assets/162452677/8cde908d-2a1e-4d7a-bacd-7b3bda745991)

Features

- OSC's Near-RT RIC platform running as a Kubernetes cluster
- Local Docker Registry container for pushing Docker images
- Local Helm Chart Repository (chartmuseum) container for pushing Helm charts
- OSC's DMS_CLI tool for managing xApps
- RAN simulator: a simulator for E2 nodes

Security improvements

![image](https://www.tecmobile.com.br/wp-content/uploads/2022/02/ciberseguranca.jpg)

- Remote Access by SSH
- Good practices for secure Xapps development
- Encrypting Confidential Data at Rest in Kubernetes 

Security Softwares

- Metasploit v6.3.36 
- kube-bench v0.6.2
- Nessus v10.7.2

## Requirements
The OpenRAN@Brasil Blueprint v1 S virtual machine requires:

- RAM: 6 GB (recommended)
- CPU: 2 vCPU (minimum)
- Storage: 30 GB (recommended)

## To access Blueprint v1 S
Download the desired OpenRAN@Brasil Blueprint v1 S virtual machine image:

- [Virtual Machine Manager Image](https://drive.google.com/file/d/135svyy3w-H0_iS-eON2qLfZ5HFob9gi2/view?usp=sharing)
- [VirtualBox Image](https://drive.google.com/file/d/1mULhQ2iXd8HDJLIfDVfjQjSv9rsxfy83/view?usp=sharing)