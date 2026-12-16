# Lab de Active Directory y Soporte IT (Nivel 1)



Armé este laboratorio en VirtualBox para practicar la instalación de un Controlador de Dominio en Windows Server, la unión de un equipo cliente Windows 11 al dominio y la resolución de tareas habituales de Mesa de Ayuda (gestión de usuarios, permisos de carpetas compartidas y políticas de grupo).



## Entorno / Topología



- **Herramienta:** VirtualBox (ambas máquinas virtuales conectadas en **Red interna (`intnet`)** para trabajar en una LAN aislada).

- **Dominio:** `empresa.local` (`EMPRESA`)



| Equipo | Sistema operativo | Rol | IP / Máscara | DNS |
| --- | --- | --- | --- | --- |
| `DC01` | Windows Server 2025 Standard (Eval) | Controlador de dominio (AD DS + DNS) | `192.168.10.10/24` | `127.0.0.1` |
| `PC-USUARIO01` | Windows 11 Enterprise LTSC (Eval) | Cliente de dominio | `192.168.10.20/24` | `192.168.10.10` |



![AD DS y DNS activos en DC01](images/01-dc01-ad-dns-activo.png)



## Configuración realizada



1. **Instalación y promoción del Controlador de Dominio (`DC01`):**

   - Cambié el nombre del servidor a `DC01` y configuré la IP estática `192.168.10.10/24`.

   - Instalé el rol **Servicios de dominio de Active Directory (AD DS)** desde el Administrador del servidor y promoví el equipo creando el nuevo bosque `empresa.local` con DNS integrado.

2. **Estructura en Active Directory:**

   - En *Usuarios y equipos de Active Directory* creé las Unidades Organizativas (OUs): `Soporte_IT`, `Administracion`, `Ventas` y `Equipos_Corporativos`.

   - Creé los grupos de seguridad globales `GRP_Soporte_IT`, `GRP_Administracion` y `GRP_Ventas`.

   - Creé los usuarios de prueba `vnieto` (Soporte IT), `jperez` (Administración) y `mlopez` (Ventas), sumando cada uno a su grupo correspondiente.

3. **Unión del equipo cliente (`PC-USUARIO01`) al dominio:**

   - Configuré la IP estática `192.168.10.20/24` y apunté el servidor DNS preferido a `192.168.10.10`.

   - Uní el equipo a `empresa.local` con credenciales de administrador del dominio y moví el objeto `PC-USUARIO01` desde `Computers` hacia la OU `Equipos_Corporativos`.

4. **Resolución de tickets de Soporte N1:**

   - **Ticket 1 (Reseteo de contraseña):** desde *Usuarios y equipos de AD* restablecí la clave de `jperez` asignando una contraseña temporal y marcando *"El usuario debe cambiar la contraseña en el siguiente inicio de sesión"*.

   - **Ticket 2 (Carpeta compartida por grupo):** creé `C:\Compartido_Administracion` en `DC01`, quité al grupo `Todos` en *Uso compartido avanzado* y otorgué permisos de lectura y escritura únicamente a `GRP_Administracion` (tanto en uso compartido como en NTFS).

   - **Ticket 3 (Política de grupo - GPO):** en *Administración de directivas de grupo* creé y vinculé `GPO_Bloquear_Panel_Control` sobre la OU `Administracion`, habilitando `Configuración de usuario > Directivas > Plantillas administrativas > Panel de control > Prohibir el acceso a Configuración de PC y al Panel de control`.



## Pruebas y resultados



- **Verificación de estructura en `DC01`:** confirmé las OUs bajo `empresa.local`, los grupos de seguridad y los usuarios creados en *Usuarios y equipos de Active Directory*.



![Estructura de OUs, grupos y usuarios en Active Directory](images/02-estructura-ou-usuarios.png)



- **Validación del cliente unido al dominio (`PC-USUARIO01`):** probé la resolución DNS con `nslookup empresa.local`, inicié sesión con `EMPRESA\jperez` y verifiqué el usuario y nombre de equipo con `whoami` (`empresa\jperez`) y `hostname` (`PC-USUARIO01`).



![Validación de usuario de dominio y equipo en PC-USUARIO01](images/03-cliente-unido-dominio.png)



- **Validación de los tickets de soporte en `PC-USUARIO01`:**

  - **Ticket 1:** al iniciar sesión con `jperez` usando la clave temporal, Windows obligó a definir una contraseña nueva antes de ingresar al escritorio.

  - **Ticket 2:** logueada como `jperez`, accedí a `\\192.168.10.10\Compartido_Administracion` y comprobé que podía abrir y editar archivos dentro de la carpeta.

  - **Ticket 3:** forcé la actualización de directivas con `gpupdate /force`, confirmé la aplicación de `GPO_Bloquear_Panel_Control` mediante `gpresult /r` y verifiqué el mensaje de restricción al intentar abrir el Panel de Control.



![Verificación de GPO aplicada con gpresult /r](images/04-gpo-gpresult.png)



![Restricción aplicada al intentar abrir el Panel de Control](images/05-gpo-restriccion-panel.png)



## Notas / Problemas resueltos



- En VirtualBox tuve que cambiar la configuración de las máquinas virtuales a modo **Experto** para que apareciera la opción de *Red interna*.

- Elegí **Windows 11 Enterprise LTSC** para el cliente porque consume menos recursos y evita el inicio de sesión obligatorio con cuenta Microsoft.

- Después de promover `DC01`, los paneles de `AD DS` y `DNS` tardaron unos minutos en mostrarse en el *Administrador del servidor* (aunque ya estaban disponibles en el menú *Herramientas*); tras esperar a que terminaran de cargar y actualizar la vista aparecieron en estado activo.

- Al probar el acceso a la carpeta compartida inicialmente recibí un error por escribir la ruta de red con una sola barra invertida (`\192.168.10.10\...`); al corregirla a formato UNC con doble barra (`\\192.168.10.10\Compartido_Administracion`) accedió normalmente.
