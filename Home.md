# Descripción del problema
Mediante este proyecto se pretende crear un sistema de archivos basado en registros semejantes a una base de datos NoSQL. Este sistema se llama **TEC File System (TECFS)** el cual se encuentra construido mediante una arquitectura distribuida conocida como **"Shared Disk Architecture"** . Para este se diseñará un **_file system_** aplicando el sistema RAID 5 en un sistema de 5 _"discos duros"_ que son representados por carpetas, los cuales van a ser administrados por los llamados **_Disk Nodes_**

## Aspectos técnicos del proyecto
El lenguaje que se utiliza para desarrollar el proyecto es C++ junto con las bibliotecas externas:
* Qt 
* nlohmann/json.hpp
* leethomason/tinyxml2

## Implantación de elementos del curso CE1103

Para el desarrollo del proyecto se desarrollará:

* La implementación de un sistema de archivos con RAID 5
* La implementación de algoritmos de compresión sin pérdida de datos
* La conexión de aplicaciones por medio de un sistema de server/clients por medio de sockets 
* La implementación de algoritmos de ordenamiento
* Patrones de diseño

Para la planificación y administración del proyecto se utilizó Azure Devops.