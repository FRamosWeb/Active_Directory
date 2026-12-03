# Laboratorio 01: Administración de Active Directory

Implementación de un entorno corporativo aislado con **Windows Server 2025** y **Windows 11 Enterprise** para simular operaciones diarias de Help Desk Nivel 1: gestión de identidades, resolución de incidencias de autenticación, políticas de seguridad (GPO) y diagnóstico de red.

---

## 1. Arquitectura y Topología de Red

El laboratorio opera sobre una **Red Interna** aislada en VirtualBox para evitar conflictos DHCP con la red anfitriona y simular una intranet corporativa:

| Rol | Hostname | Sistema Operativo | Dirección IP | Máscara | DNS Preferido |

| **Controlador de Dominio / DNS** | `SRV-DC01` | Windows Server 2025 Eval | `192.168.50.10` | `255.255.255.0` | `192.168.50.10` |

| **Estación de Trabajo Cliente** | `DESKTOP-A0RQMAT` | Windows 11 Enterprise Eval| `192.168.50.20` | `255.255.255.0` | `192.168.50.10` |

* **Dominio:** `srv.local` (NetBIOS: `SRV`)
* **Validación de conectividad:** Pruebas exitosas mediante `ping 192.168.50.10` y resolución de nombres con `ping srv.local` antes de integrar el equipo al dominio.
<details>
  <summary>▶️ Ver demostración</summary>
  <br>
  
![Evidencia de red](assets/01-IP-cmd.png)
  </details>
---

## 2. Estructura Organizativa y Gobernanza (OUs)

En lugar de alojar cuentas en el contenedor predeterminado `Users`, se crearon **Unidades Organizativas (OUs)** independientes para segmentar privilegios y permitir la aplicación granular de Políticas de Grupo (GPO):

* **`Support_TI`:** Contiene la cuenta administrativa del analista (`f.ramos`), asignada al grupo `Domain Admins` manteniendo `Domain Users` como grupo principal (*Primary Group*) para garantizar compatibilidad de permisos base.
* **`Ventas`:** Contiene las cuentas de usuarios estándar sin privilegios administrativos (ej. `jperez`).
<details>
  <summary>▶️ Ver demostración</summary>
  <br>
  
![Consola ADUC con OUs configuradas](assets/02-estructura-ou.gif)
</details>
---

## 3. Casos Prácticos de Soporte Nivel 1

### Caso A: Integración de equipo al dominio y resolución de incidencia de cuenta
* **Objetivo:** Unir la estación Windows 11 al dominio `srv.local` utilizando credenciales delegadas de soporte.
* **Incidencia detectada:** Durante el primer intento de inicio de sesión, el sistema devolvió el error *"The user's password must be changed before logging on the first time"* (la restricción de cambio obligatorio de contraseña en el primer inicio de sesión).
* **Resolución:** Diagnóstico en `dsa.msc` donde se desmarcó el cambio obligatorio de clave para permitir la autenticación no interactiva y se completó la unión.
<details>
  <summary>▶️ Ver demostración (Inicio de sesion)</summary>
  <br>
  
![Error al Intentar iniciar sesion](assets/04-firsttry.gif)
  </details>
  
  <details>
  <summary>▶️ Ver demostración (Solución)</summary>
  <br>
    
![Flujo de resolución e unión al dominio](assets/05-aftersolution.gif)
</details>
---

### Caso B: Restablecimiento seguro de credenciales
* **Objetivo:** Atender un ticket de olvido de contraseña para el usuario estándar `jperez` cumpliendo políticas de confidencialidad (el analista no conoce la clave final).
* **Acción ejecutada:** Asignación de contraseña temporal desde `dsa.msc` habilitando la opción **User must change password at next logon**.
* **Verificación:** Al iniciar sesión en Windows 11 con la clave temporal, el sistema intercepta el acceso y exige al usuario definir una contraseña personal antes de cargar el escritorio.
<details>
  <summary>▶️ Ver demostración</summary>
  <br>

![Cambio obligatorio de contraseña en cliente](assets/tempsw-actv.gif)
</details>

<details>
  <summary>▶️ Ver demostración (Inicio de sesion y cambio de contraseña temporal)</summary>
  <br>

![Cambio obligatorio de contraseña en cliente](assets/08-chtempps.gif)tempsw-actv.gif
</details>
---

### Caso C: Despliegue de Política de Grupo (GPO) por Unidad Organizativa
* **Objetivo:** Restringir el acceso al **Panel de Control** y a la **Configuración de Windows** para usuarios estándar (`Ventas`), manteniendo el acceso completo para el equipo de `Support_TI`.
* **Configuración aplicada:** Creación y vinculación de `GPO_Bloquear_PanelControl` exclusivamente sobre la OU `Ventas` (`User Configuration > Policies > Administrative Templates > Control Panel > Prohibit access to Control Panel and PC settings` → **Enabled**).
* **Verificación:** Sincronización inmediata en el cliente mediante `gpupdate /force` y confirmación del bloqueo al intentar abrir el Panel de Control.
<details>
  <summary>▶️ Ver demostración </summary>
  <br>
  
![Configuración de GPO](assets/09-confou.gif)
</details>

<details>
  <summary>▶️ Ver demostración de configuracion del OU</summary>
  <br>
  
![Mensaje de restricción activa en el cliente](assets/upd-test.gif)
</details>
---

## 4. Habilidades Técnicas Aplicadas
* Despliegue y promoción de Controlador de Dominio (AD DS) y DNS integrado.
* Gestión de identidades, grupos de seguridad y Unidades Organizativas (`dsa.msc`).
* Diagnóstico de errores de autenticación y resolución de nombres en red (`ping`, `ipconfig`, `whoami`).
* Creación, vinculación y actualización forzada de Políticas de Grupo (`gpmc.msc`, `gpupdate /force`).
