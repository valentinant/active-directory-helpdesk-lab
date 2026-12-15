# Lab de Active Directory y Soporte IT (Nivel 1)



Armé este laboratorio en VirtualBox para practicar la instalación de un Controlador de Dominio en Windows Server y resolver tareas habituales de Mesa de Ayuda (gestión de usuarios, permisos de carpetas en red y políticas de grupo) en una PC cliente con Windows 11.



## Entorno y red



Ambas máquinas virtuales están conectadas en **Red interna (`intnet`)** para trabajar en una LAN aislada.



| Equipo | Sistema operativo | Rol | IP / Máscara | DNS |

| --- | --- | --- | --- | --- |

| `DC01` | Windows Server 2025 Standard (Eval) | Controlador de dominio (AD DS + DNS) | `192.168.10.10/24` | `127.0.0.1` |

| `PC-USUARIO01` | Windows 11 Enterprise LTSC (Eval) | Cliente de dominio | `192.168.10.20/24` | `192.168.10.10` |



- **Dominio:** `empresa.local` (`EMPRESA`)



## 1. Instalación del controlador de dominio (DC01)



- Cambié el nombre del servidor a `DC01` y configuré la IP estática `192.168.10.10`.

- Instalé el rol **Servicios de dominio de Active Directory (AD DS)** desde el Administrador del servidor.

- Promoví el servidor creando el nuevo bosque `empresa.local` con DNS integrado.



![AD DS y DNS en DC01](images/01-dc01-ad-dns-activo.png)



## 2. Estructura en Active Directory



En *Usuarios y equipos de Active Directory* armé una estructura básica separada por áreas:



- **OUs:** `Soporte_IT`, `Administracion`, `Ventas` y `Equipos_Corporativos`.

- **Grupos de seguridad (globales):** `GRP_Soporte_IT`, `GRP_Administracion` y `GRP_Ventas`.

- **Usuarios de prueba:** `vnieto` (Soporte IT), `jperez` (Administración) y `mlopez` (Ventas), cada uno sumado a su grupo correspondiente.



![Estructura de OUs, grupos y usuarios](images/02-estructura-ou-usuarios.png)



## 3. Unión del cliente al dominio



- En `PC-USUARIO01` configuré la IP `192.168.10.20` y apunté el DNS primario al servidor (`192.168.10.10`).

- Verifiqué que resolviera el dominio con `nslookup empresa.local`.

- Uní el equipo a `empresa.local` usando credenciales de administrador del dominio y luego moví `PC-USUARIO01` desde `Computers` hacia la OU `Equipos_Corporativos`.

- Inicié sesión con `EMPRESA\jperez` y validé usuario y nombre de equipo desde consola (`whoami` y `hostname`).



![Validación de usuario y equipo en el dominio](images/03-cliente-unido-dominio.png)



## 4. Casos de soporte probados



### Ticket 1: Reseteo de contraseña (`jperez`)



- **Caso:** El usuario olvidó su clave y no puede iniciar sesión.

- **Qué hice:** Desde *Usuarios y equipos de AD* restablecí la contraseña asignando una clave temporal y marqué *"El usuario debe cambiar la contraseña en el siguiente inicio de sesión"*.

- **Prueba:** Al loguearme con `jperez` en `PC-USUARIO01`, Windows forzó la creación de una contraseña nueva antes de cargar el escritorio.



### Ticket 2: Carpeta compartida solo para Administración



- **Caso:** Se solicita una carpeta en red accesible únicamente para el sector de Administración.

- **Qué hice:** Creé `C:\Compartido_Administracion` en `DC01`. En *Uso compartido avanzado* quité al grupo `Todos` y agregué `GRP_Administracion` con permisos de lectura y escritura; verifiqué lo mismo en la pestaña *Seguridad* (NTFS).

- **Prueba:** Desde `PC-USUARIO01` (logueada como `jperez`) accedí vía `\\192.168.10.10\Compartido_Administracion` y comprobé que podía abrir y editar archivos.



### Ticket 3: Bloqueo del Panel de Control por GPO



- **Caso:** Restringir el acceso al Panel de Control y Configuración del sistema a los usuarios de Administración.

- **Qué hice:** En *Administración de directivas de grupo* creé y vinculé `GPO_Bloquear_Panel_Control` sobre la OU `Administracion`, habilitando `Configuración de usuario > Directivas > Plantillas administrativas > Panel de control > Prohibir el acceso a Configuración de PC y al Panel de control`.

- **Prueba:** Forcé la política en el cliente con `gpupdate /force`, verifiqué que se aplicara con `gpresult /r` y confirmé el bloqueo al intentar abrir el Panel de Control.



![Verificación de GPO con gpresult](images/04-gpo-gpresult.png)



![Restricción aplicada en Panel de Control](images/05-gpo-restriccion-panel.png)



## Notas del lab



- En VirtualBox tuve que pasar la configuración de las VMs a modo **Experto** para que apareciera la opción de *Red interna*.

- Usé **Windows 11 Enterprise LTSC** en el cliente porque consume menos recursos y evita el inicio de sesión obligatorio con cuenta Microsoft.

- Después de promover `DC01`, los paneles de AD DS y DNS tardaron unos minutos en mostrarse en el *Administrador del servidor*, aunque ya estaban activos desde el menú *Herramientas*.
