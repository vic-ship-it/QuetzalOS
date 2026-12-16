# QuetzalOS
Sistema Operativo creado sobre debian, Kali Linux, AntiX Linux puede arrancar aplicaciones de los siguientes Sistemas Operativos: Linux, Windows, MacOS, Android
ejecuta este comando en PowerShell para juntar las dos partes de la imagen ISO, dentro de la carpeta donde están:

cmd /c copy /b "*.iso.parte1" + "*.iso.parte2" "quetzal-os.iso"

Para comprobar que quedó completa, mira el tamaño (debe ser la suma de las partes):

(Get-Item .\quetzal-os.iso).Length
(Get-ChildItem "*.iso.parte*" | Measure-Object Length -Sum).Sum

Si ambos números coinciden, la ISO está bien armada. Si falta alguna parte, el tamaño no coincidirá y la ISO no arrancará.
