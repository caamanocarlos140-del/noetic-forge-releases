<h1 align="center">Noetic Forge</h1>

<p align="center">Utilidades para desarrolladores en Windows: capturas con OCR, portapapeles, bóveda de contraseñas,
Gestor de IA para Claude Code y guardia SQL.</p>

<p align="center">
  <a href="https://github.com/caamanocarlos140-del/noetic-forge-releases/releases/latest/download/NoeticForge.exe"><b>Descargar Noetic Forge para Windows</b></a>
  ·
  <a href="https://noetic-forge.vercel.app/">Página web</a>
</p>

## Instalar

1. Descarga `NoeticForge.exe` del [último Release](https://github.com/caamanocarlos140-del/noetic-forge-releases/releases/latest).
2. Ábrelo: no necesita instalación ni .NET aparte (Windows 10 u 11 de 64 bits).
3. La primera vez te pide activar la licencia: copia la huella de tu PC, envíala y pega la licencia que te devuelvan.

Si Windows SmartScreen avisa de que la app no es conocida, pulsa **Más información › Ejecutar de todas formas**.

## Comprobar la descarga

Cada Release trae `NoeticForge.exe.sha256`, la huella del archivo. En PowerShell:

```powershell
(Get-FileHash .\NoeticForge.exe -Algorithm SHA256).Hash
```

Tiene que coincidir con el contenido de `NoeticForge.exe.sha256`.

## Legal

- [Términos de uso](https://noetic-forge.vercel.app/terminos.html)
- [Licencia de uso (EULA)](https://noetic-forge.vercel.app/licencia.html)
- [Privacidad y telemetría](https://noetic-forge.vercel.app/privacidad.html)

© 2026 Noetic. Noetic Forge es un producto de Noetic. Este repositorio solo publica los ejecutables; el código fuente es privado.
