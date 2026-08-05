# Levantar un cluster básico

### Arquitectura objetivo:

                  Internet
                      |
               +--------------+
               | login-node   |
               +------+-------+
                      |
            Red privada del cluster
      --------------------------------
      |                              |
+-------------+              +-------------+
| compute-01  |              | compute-02  |
+-------------+              +-------------+
      |                              |
      -------- Storage compartido ----
                 (/home)

## Pasos: 
1. Instalar herramientas de virtualización   
2. Crear una red virtual
3. Crear login-node
4. Crear compute-01
5. Configurar red
6. Configurar SSH
7. Montar NFS
8. Clonar compute-01 en compute-02
9. Agregar compute-02 a la red

## 1. Instalar herramientas de virtualización

Primero debemos verificar que nuestro CPU permite virtualización acelerada por HW.
```bash
egrep -c '(vmx|svm)' /proc/cpuinfo  # Debe ser distinto de 0
sudo kvm-ok                         # Debe devolver "KVM acceleration can be used"
```

Instalamos las herramientas necesarias:
```bash
sudo apt update

sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients virtinst bridge-utils -y
```
`KVM` es el motor interno que permite al ordenador funcionar como una máquina de virtualización, mientras que `libvirt` es una herramienta para gestionar las máquinas virtuales creadas por KVM.

Autorizamos a los usuarios para que puedan administrar las VMs del sistema agregandolos al grupo `libvirt`:
```bash
sudo adduser $USER libvirt
```

Reiniciamos y chequeamos que el servicio este activo:
```bash
sudo systemctl status libvirtd 
```

En caso que no, debemos activarlo con:
```bash
sudo systemctl enable --now libvirtd 
```

## 2. Crear una red virtual

Necesitamos crear una Red Virtual para que las VMs puedan interactuar entre sí. Una Red Virtual es un **switch** de red inventado por software. En realidad lo que se tiene es un **bridge** virtual que actúa como el switch, permitiendo que las VMs conectadas a él se comuniquen como si estuviera en el mismo cable. Cada VM conecta su interfaz de red a ese switch. 

                     virbr10
                (switch virtual)
                 /     |      \
                /      |       \
               /       |        \
      login-node   compute1 ... computeN

Las características de la red deseada se escriben un archivo XML. 

Creamos el archivo:
```bash
nano hpc-network.xml
```

Que debe seguir el formato:
```xml
<network>
    <name>nombre_red</name>
    <bridge name='...'/>   <!-- Crea el switch virtual -->
    <ip address='...'      
        netmask='...'>     
    </ip>
</network>
```

`ip address` es la dirección del switch virtual. Podemos elegir una IP que pertenezca a un rango privado, como 192.168.x.x

`netmask` o máscara define qué máquinas pertenecen a la misma red

Para esta red interna no vamos a usar `DHCP` (asigna IPs automáticamente) sino que vamos a configurar **IPs estáticas** en cada VM para que componentes como `SSH`, `MPI` y `Slurm` no fallen.  

Registramos la configuración:
```bash
virsh net-define hpc-network.xml
```

Encendemos la red:
```bash
virsh net-start hpc-net
```

Y podemos arrancarla automáticamente al bootear con:
```bash
virsh net-autostart hpc-net
```

Podemos verificar que la red fue registrada correctamente con:
```bash
virsh net-list
```
Y deberiamos ver:

Name          State
----------------------
hpc-net       active

### 3. Crear el login-node

Hasta ahora construimos una red virtual pero todavía no hay computadoras conectadas. La primera que vamos a crear es el `login-node`, que cumple con ser:
- punto de entrada de usuarios
- nodo de administración
- acceso a storage
- nodo desde donde se lanzan jobs
- único nodo con internet

Necesitamos una ISO Linux. En mi caso elegí Debian NetInstall, que es un SO liviano ideal para este caso. 

Creamos la VM:
```bash
virt-install \
--name login-node \  
--memory 4096 \  #4 GB de RAM 
--vcpus 2 \      #2 CPUs virtuales
--disk size=20 \
--location /ruta/completa/debian.iso \
--network network=default \  # NAT para Internet
--network network=hpc-net \  # red privada del cluster
--os-variant debian13 \
--graphics none \
--console pty,target_type=serial \
--extra-args "console=ttyS0,115200n8 serial" # Conectar el instalador a esta terminal
```

Cómo el login-node tiene acceso a Internet y a la red interna del cluster, necesitamos **DOS interfaces de red**. Una para Internet (NAT) y otra para el cluster, conectada a hpc-net. 

Al ejecutar el comando se crea el disco (`login-node.qcow2`), se simula el hardware (CPU virtual, RAM virtual y NICs), se conecta a redes y arranca el instalador Debian. 

Durante la instalación, se configura:
- hostname: login-node
- domain: hpc.local  
- root password: (vacio)
- full name: User
- username: user
- password: user

Además, durante la instalación solamente es necesario instalar SSH server y standard system utilities. 

Para conectarse a una VM:
```bash
virsh console login-node
```
siempre y cuando la VM esta ejecutándose. Para eso se utiliza el comando
```bash
virsh start login-node
```

### 4. Crear compute-01

Para los compute nodes, vamos a utilizar una imagen Debian DVD completa: `debian-13.5.0-amd64-DVD-1.iso` porque la imagen `Net Install` descarga paquetes desde Internet durante la instalación y estos nodos no tienen acceso a Internet por lo que se complica descargar ciertos paquetes. 

```bash
virt-install \
--name compute-01 \
--memory 2048 \
--vcpus 2 \
--disk size=15 \
--location /ruta/completa/debian.iso \
--network network=hpc-net \
--os-variant debian13 \
--graphics none \
--console pty,target_type=serial \
--extra-args "console=ttyS0,115200n8 serial"
```

Como la red interna del cluster no usa DHCP, el instalador nos va a pedir configurar la red manualmente:
- IP address: 192.168.100.11
- Netmask: 255.255.255.0
- Gateway: 192.168.100.1 (IP del bridge virtual de la red)
- Name server: 192.168.100.1

Además, configuramos:
- Hostname: compute-01
- Domain: hpc.local (Todos los nodos del cluster deben utilizar el mismo)
- Full name: User
- Username: user
- Password: user

> Conviene mantener el mismo usuario en todos los nodos para simplificar SSH y herramientas distribuidas como MPI

Al igual que en login node, vamos a instalar solamente SSH server y standard system utilities. 

### 5. Configurar la red

Ahora podemos terminar de configurar la red interna fija. Para esto vamos a usar `Netplan` que es una herramienta que permite describir cómo configurar la red del sistema y luego genera la configuración real automáticamente. La descripción se realiza en un archivo `.yaml`

La instalación de Debian elegida no usa `Netplan` por defecto, por lo que debemos instalarlo en el `login-node` con: 
```bash
sudo apt install netplan.io -y
```

Editamos Netplan: 
```bash
sudo nano /etc/netplan/01-cluster.yaml
```
con el contenido de `login-node.yml`

Luego ejecutamos:
```bash
sudo netplan apply
```
para leer el `.yaml` y convertirlo en configuración real de la máquina.

Podemos verificar que los cambios se aplicaron con:
```bash
ip a  # Debe mostrar dos interfaces (enp1s0 y enp2s0)
``` 

Ademas podemos verificar que la red IP funciona con:
```bash
ping 192.168.100.11  # desde login-node
ping 192.168.100.10  # desde compute-01
```
El comando `ping` sirve para testear la conexión a una red, enviando un paquete a la IP para ver si responde y medir el tiempo que tarda en hacerlo. 

Ahora agregamos resolución local de nombres.

Ejecutamos: 
```bash
sudo nano /etc/hosts # Agenda local que traduce nombres a direcciones IP sin usar DNS
```
Y agregamos: 
192.168.100.10 login-node
192.168.100.11 compute-01

Esto también lo debemos agregar en los compute nodes. 

> Aunque copiar `etc/hosts` manualmente no escala bien, para un cluster pequeño como el esperado en la competencia puede ser suficiente. Herramientas como `cloud-init` son más apropiadas para despliegues grandes o repetitivos. 

### 6. Configurar SSH

**SSH** o Secure Shell es un protocolo de red que permite establecer conexiones cifradas entre computadoras para acceder y ejecutar comandos de forma remota. Opera bajo un modelo cliente-servidor, donde:
- Cliente: quien inicia la conexión
- Servidor: quien espera la conexión.

Los pasos básicos para conectarse mediante contraseña son:
1. El cliente inicia una conexión con el servidor
2. El servidor SSH solicita autenticación
3. El cliente envía sus credenciales
4. El servidor verifica la identidad y permite el acceso

En nuestra configuración actual, `login-node` hace de cliente mientras que los `compute nodes` de servidor (ya que queremos acceder desde `login node` hacia los `compute nodes`). 

Pero tener que escribir la contraseña cada vez que se quiere iniciar una conexión puede ser engorroso, más si lo vamos a realizar muchas veces como es en el caso de nuestro cluster. Por lo que vamos a usar **autenticación por claves** en lugar de contraseña. 

Para ello se genera un par de claves:
- **Clave privada**: permanece únicamente en la máquina del cliente. Nunca debe compartirse
- **Clave pública**: puede copiarse a otras máquinas

El servidor almacena una lista de claves públicas autorizadas en `~/.ssh/authorized_keys`. Cuando el cliente intenta conectarse, el servidor verifica criptográficamente que el cliente posee la clave privada asociada a una de esas claves públicas.

Primero, generamos un par de claves en `login-node`:
```bash
ssh-keygen -t ed25519
```

Luego, la clave pública del login-node se copia a `compute-01`:
```bash
ssh-copy-id user@compute-01  # copia clave pública en ~/.ssh/authorized_keys
```

Ahora verificamos que funciona ejecutando desde `login-node`:
```bash
ssh user@compute-01
```
y no debe pedir contraseña.

También verificamos que se pueden enviar comandos de forma remota con:
```bash
ssh compute-01 hostname
```
Como los usuarios de ambos nodos se llaman igual, no es necesario especificar usuario. Es decir, en vez de ejecutar `ssh user@compute-01 hostname` podemos usar `ssh compute-01 hostname` ya que SSH usa automáticamente como usuario al local. 

### 7. Montar NFS 

En un cluster HPC normalmente existe un **almacenamiento compartido centralizado** para que todos los nodos puedan acceder a los mismos archivos, evitando tener que copiar manualmente datos entre máquinas. 

**NFS** o **Network File System** permite compartir directorios entre distintos nodos de una red como si fueran parte del sistema de archivos local. En nuestro caso, el `login-node` actuará como servidor NFS y exportará el directorio `/home`, mientras que los `compute nodes` actuarán como clientes y montarán ese directorio.

Primero configuramos el servidor NFS (`login-node`):

Instalamos el servidor:
```bash
sudo apt update
sudo apt install nfs-kernel-server -y
```

Ahora exportamos el directorio. Editamos:
```bash
sudo nano /etc/exports
```
y agregamos:
```text
/home 192.168.100.0/24(rw,sync,no_subtree_check)
```

Aplicamos la configuración:
```bash
sudo exportfs -ra   # Activar exportación 
sudo systemctl restart nfs-kernel-server    # Reiniciar servicio
```

Ahora configuramos el cliente (`compute-01`).

> Un pequeños paréntesis. En nuestra arquitectura, los `compute nodes` no tienen acceso directo a Internet, por lo que para poder instalar los paquetes necesarios el `login-node` va a actuar como **proxy** y caché de paquetes usando **apt-cacher**.

**Apt-cacher** permite configurar un equipo de la red local como intermediario para que las peticiones de instalación o actualización del resto de equipos puedan aprovechar una copia local. 

Cuando un equipo cliente solicite un paquete, delegará la descarga al servidor de **apt-cacher**. Si existe una copia en el servidor se devolverá al cliente. En caso contrario, el servidor descargará el paquetes, hará una copia para otras peticiones posteriores y la enviará al cliente. 

Instalar en `login-node`:
```bash
sudo apt update
sudo apt install apt-cacher-ng -y
```

Configurar `compute-01` para usar `login-node` como proxy:
```bash
sudo nano /etc/apt/apt.conf.d/01proxy

# Agregar: Acquire::http::Proxy "http://192.168.100.10:3142"; 
```

> Ahora sí podemos configurar NFS en `compute-01`

Instalar:
```bash
sudo apt update
sudo apt install nfs-common -y
```

Montar el recurso NFS:
```bash
sudo mount -t nfs login-node:/home /home
```
Con esto, el directorio `/home` del `compute-01` pasará a utilizar el directorio compartido del `login-node`.

Probar lectura y escritura:
En `compute-01`:
```bash
echo "NFS OK" > /home/user/prueba.txt
```
En `login-node`:
```bash
cat /home/user/prueba.txt
```
Si aparece: NFS OK, entonces ambos nodos están utilizando el mismo almacenamiento compartido.

Finalmente, configurar el montaje automático al iniciar el sistema:
```bash
sudo nano /etc/fstab

# Agregar:
# login-node:/home /mnt/shared_home nfs defaults,_netdev 0 0
```

Verificar que quedo montado correctamente:
```bash
sudo mount -a
```

Aunque el directorio remoto se monte sobre `/home`, los permisos continúan siendo administrados por el servidor NFS. Los usuarios sólo podrán escribir en directorios donde tengan permisos suficientes.

### 8. Clonar compute-01 en compute-02

Ahora que ya configuramos SSH, NFS y la red en `compute-01`, la podemos usar como plantilla para crear nuevos nodos de cómputo. 

Primero, debemos asegurarnos que `compute-01` este apagada y sino hacerlo desde el host con: 
```bash
virsh shutdown compute-01
```

Ahora sí, clonamos:
```bash
virt-clone \
--original compute-01 \
--name compute-02 \
--auto-clone
```
Esto crea una nueva VM conservando la configuración interna de `compute-01`. 

### 9. Agregar compute-02 a la red

`compute-02` es una copia exacta de `compute-01`, por lo tanto inicialmente tendrá el mismo hostname e IP. Esto rompería la red porque habría dos máquinas con la misma IP. 

Entonces debemos **cambiar el hostname**:
```bash
sudo hostnamectl set-hostname compute-02
```

