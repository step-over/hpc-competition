# Competencia de HPC

Armar y configurar un cluster HPC desde cero lo más rápido y correctamente posible.

## Práctica
En una primera etapa, vamos a practicar armando un mini cluster virtualizado.

Un **cluster** es un conjunto de computadoras (nodos) conectadas por red que trabajan juntas. Se tiene un nodo principal o **login node** al cual ingresan los usuarios (normalmente vía SSH) y desde donde se lanzan los trabajos. Es el único conectado a Internet. Además se tienen nodos de computo o **compute nodes** que son los que ejecutan los cálculos. Estos se comunican entre sí mediante MPI (pasaje de mensajes). 

Los archivos se guardan en un **storage** compartido y centralizado. Los compute nodes pueden acceder a él, y lo administra el login node. 

Además todos los nodos deben poder verse entre sí, tener IPs correctas y comunicarse rápidamente, para lo que es necesaria una **red**. 

También se puede tener un **sistema de colas** para coordinar quién usa los recursos. 

Cada usuario tiene necesidades específicas, por lo que se deben manejar diversas librerías y versiones. Además los usuarios no pueden tener sudo, por lo que debemos proveer formas controladas de ejecutar software sin darle permisos. 

Vamos a simular un cluster dentro de una sola computadora. Tenemos una máquina host (nuestra PC) y máquinas invitadas (VMs). Cada VM actúa como una computadora real (con CPU, RAM, disco y placa de red virtuales) y va a servir como un nodo del cluster. 

### 1. Levantar un cluster básico  

### 2. Computar de forma distribuida
1. Instalar OpenMPI en todos los nodos
2. Correr "Hola Mundo"
3. Instalar Slurm
4. Instalar HPL

### Automatizar y escalar
- Tener al menos 4 nodos andando
- Escribir scripts de automatización
- Practicar agregar un quinto nodo
- Dejar todo con configuración estática