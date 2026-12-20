# QuetzalOS
Sistema Operativo creado sobre debian, Kali Linux, AntiX Linux puede arrancar aplicaciones de los siguientes Sistemas Operativos: Linux, Windows, MacOS, Android
ejecuta este comando en PowerShell para juntar las dos partes de la imagen ISO, dentro de la carpeta donde están:

'$partes = Get-ChildItem -Filter "*.iso.parte*" | Sort-Object { [int]($_.Name -replace '.*parte','') }
$partes | Select-Object Name, Length

$salida = [IO.File]::Create("$PWD\quetzal-os.iso")
foreach ($p in $partes) {
    $b = [IO.File]::OpenRead($p.FullName)
    $b.CopyTo($salida)
    $b.Close()
}
$salida.Close()

Get-Item .\quetzal-os.iso | Select-Object Name, Length'

Para comprobar que quedó completa, mira el tamaño (debe ser la suma de las partes):

(Get-Item .\quetzal-os.iso).Length
(Get-ChildItem "*.iso.parte*" | Measure-Object Length -Sum).Sum

Si ambos números coinciden, la ISO está bien armada. Si falta alguna parte, el tamaño no coincidirá y la ISO no arrancará.
