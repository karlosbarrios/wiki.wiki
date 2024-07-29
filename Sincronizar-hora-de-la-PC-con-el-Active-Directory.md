1. Abra el símbolo del sistema como administrador. Presione Win + X y seleccione Símbolo del sistema (Administrador) o Windows PowerShell (Administrador).

2. Sincroniza la hora con el servidor de tiempo del dominio:

`net time \\NombreDelServidor /set /y`

Reemplace NombreDelServidor con el nombre del servidor del dominio con el cual desea sincronizar la hora.

3. Verificar la hora actual del sistema:

`time /t`