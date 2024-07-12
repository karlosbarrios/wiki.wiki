# # La cuota de área de almacenamiento provisional debe ser tan grande como los 32 archivos más grandes de la carpeta replicada.

## ¿Cómo encuentra estos archivos X más grandes?

Este cript de PowerShell permitirá obtener el número total de bytes de los 32 archivos más grandes de una carpeta y convertirá automáticamente ese valor a gigabytes. Este script está diseñado para ejecutarse en Windows Server 2016 con privilegios de administrador.

### Instrucciones
1. Guarde el script en un archivo con la extensión .ps1, por ejemplo, ObtenerTamañoArchivos.ps1.
2. Abra PowerShell con privilegios de administrador.
3. Navegue a la ubicación del archivo .ps1 que ha guardado.
4. Ejecute el script utilizando el siguiente comando:

`.\ObtenerTamañoArchivos.ps1`

5. Asegúrese de cambiar C:\Ruta\A\Tu\Carpeta por la ruta real de la carpeta en la que desea realizar la búsqueda. Este script incluye la opción -Recurse en el comando Get-ChildItem, lo que le permite buscar archivos en la carpeta especificada y en todas sus subcarpetas. El script ordenará los archivos por tamaño en orden descendente, seleccionará los 32 más grandes, sumará sus tamaños en bytes y convertirá el total a gigabytes. Finalmente, imprimirá los resultados en la consola.

Define la carpeta de la que se obtendrán los archivos
`$folderPath = "C:\Ruta\A\Su\Carpeta"`

Obtiene los 32 archivos más grandes en la carpeta especificada y sus subcarpetas
`$files = Get-ChildItem -Path $folderPath -Recurse -File | Sort-Object Length -Descending | Select-Object -First 32`

Calcula el total de bytes
`$totalBytes = ($files | Measure-Object -Property Length -Sum).Sum`

Convierte bytes a gigabytes
`$totalGB = [math]::Round($totalBytes / 1GB, 2)`

Muestra los resultados
`Write-Host "El número total de bytes de los 32 archivos más grandes es: $totalBytes bytes"`
`Write-Host "El tamaño total de los 32 archivos más grandes es: $totalGB GB"# `


***
Para más información puede consultar: [Cómo determinar el área de ensayo mínima que necesita DFSR para una carpeta replicada](https://learn.microsoft.com/es-es/windows-server/troubleshoot/how-to-determine-the-minimum-staging-area-dfsr-needs-for-a-replicated-folder)


