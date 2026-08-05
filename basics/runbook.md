# Runbook

Manual de procedimientos para resolver un problema específico.

## Problema
`virsh console` conecta pero queda trabada

### Causa
La salida de Debian no aparece por consola serial

### Solución 
Obtener una IP de la VM con 
```bash
virsh domifaddr nombre-vm`
```

Entrar por SSH con: 
```bash
ssh userVM@IP-VM
```

Ejecutar:
```bash
sudo systemctl enable serial-getty@ttyS0.service #Inicia un servicio que muestra el prompt de login en la consola serial ttyS0
sudo systemctl start serial-getty@ttyS0.service #Inicia automáticamente este servicio cada vez que arranca la VM
```

Verificar: 
```bash
systemctl status serial-getty@ttyS0.service
```

## Problema
"Permissions for file are way too open"

### Causa
Un archivo tiene permisos demasiado permisivos y un programa lo rechaza por motivos de seguridad

### Solución
```bash
sudo chmod 600 file # Permite lectura y escritura únicamente al propietario del archivo (root)
```

## Problema
Netplan muestra: system-networkd is not running. Failed to reload network settings

### Causa
`system-networkd`no estaba activo. Por lo que Netplan no podía aplicar los cambios.
Se debe ejecutar:

### Solución
```bash
sudo systemctl enable systemd-networkd  # Configura el servicio para iniciar automaticamente al arrancar el sistema
sudo systemctl start systemd-networkd   # Inicia el servicio inmediatamente
```

## Problema
`error: The domain is not running` 

### Causa
VM esta apagada

### Solución
`virsh start vm-name`