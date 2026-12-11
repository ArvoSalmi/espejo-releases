# Espejo

Usá la cámara de tu celular Android desde una PC Windows conectada a la misma red local. Mirá la imagen, tomá fotografías y grabá videos; los archivos se guardan en la PC.

## Descargar

- [Descargar para Windows x64 — ZIP portátil](https://github.com/ArvoSalmi/espejo-releases/releases/latest/download/Espejo-Windows-x64.zip)
- [Notas y versiones anteriores](https://github.com/ArvoSalmi/espejo-releases/releases)
- **Android:** no necesita APK. La interfaz se abre en Chrome al escanear el QR de la aplicación Windows y se actualiza junto con ella.

Versión preparada: **0.5.0**. Requisitos: Windows 10/11 de 64 bits, Android con Chrome compatible y acceso entre ambos dispositivos en la red local. No se requiere instalar Python para usar el paquete portátil.

## Instalar y conectar

1. Extraé el ZIP completo en una carpeta con permiso de escritura, por ejemplo Documentos\Espejo. Abrí **Espejo.exe**.
2. Permití la conexión en el firewall de redes privadas si Windows lo solicita.
3. Conectá PC y celular a la misma red local y escaneá el QR. Abrí el enlace en Chrome.
4. El enlace utiliza el certificado HTTPS local de Espejo. Revisá que la IP coincida con la indicada en la PC y seguí el acceso local desde las opciones avanzadas del navegador.
5. Activá la cámara y concedé su permiso. Para sonido, seleccioná esa opción antes de activar y concedé el permiso de micrófono.
6. Usá los botones de foto o video desde cualquiera de los dos equipos. Elegí la carpeta de guardado desde Windows.

Mantené el celular desbloqueado y la página visible. Las redes de invitados, VPN o el aislamiento del router pueden impedir la conexión. Se admite un celular activo por sesión. No compartas el enlace o QR mientras esté en uso.

## Actualizar

En **Actualizaciones**, pulsá **Buscar actualizaciones**, luego **Descargar actualización** y, cuando termines de capturar, **Instalar y reiniciar**. No hay instalación automática sin esa acción. El proceso verifica la firma Ed25519 y el tamaño y SHA-256 del ejecutable. Rechaza versiones anteriores y paquetes alterados.

La carpeta elegida, las preferencias y las fotos/videos permanecen fuera del ejecutable. Se conserva el ejecutable anterior y se restaura si la comprobación de arranque de la nueva versión falla. La copia de recuperación y los resultados quedan en `.runtime/updates`. Si falta permiso de escritura, usá una carpeta propia del usuario.

**Desde la versión 0.4:** la primera instalación de 0.5.0 es manual. Copiá el nuevo Espejo.exe junto a tus archivos anteriores y seleccioná de nuevo cualquier preferencia que aquella versión no guardaba en disco. No hace falta borrar los ejecutables ni las fotos anteriores. A partir de 0.5.0 se conservan la carpeta elegida y los ajustes al reiniciar y actualizar.

Alternativa manual: cerrá Espejo cuando no haya una captura activa, descargá el ZIP estable y reemplazá únicamente Espejo.exe en tu carpeta actual. Conservá `Fotos` y `.runtime`.

## Funciones y compatibilidad

Foto independiente con la mayor resolución disponible cuando el navegador la admite; alternativa desde el video. Grabación con sonido opcional y perfiles 480p, 720p y 1080p, sujetos a las capacidades reales. Controles manuales, flash y zoom aparecen solo cuando el celular los expone. La cuadrícula y el histograma son ayudas visuales, sin dibujarse sobre los archivos guardados.

La captura se intercambia por la red local. La consulta y descarga de actualizaciones usan GitHub por HTTPS. No se suben fotos ni videos para actualizar. No se garantiza igual resultado que la cámara nativa ni compatibilidad idéntica entre modelos. La firma de actualización Ed25519 no es un certificado Authenticode de Windows.

## Novedades de 0.5.0

- Actualizador de Windows con comprobación, descarga verificada e instalación solicitada por el usuario.
- Bloqueo de nuevas capturas durante la instalación y espera del cierre de la aplicación antes de reemplazarla.
- Conservación de carpeta, ayudas visuales, perfil de video, preferencia de micrófono y controles admitidos por la misma cámara.
- Copia de recuperación y restauración automática si falla el arranque comprobado.
- Distribución portátil con nombres estables. La interfaz Android se incluye en el ejecutable Windows.

Este repositorio de distribución aloja documentación, Releases y metadatos firmados. No publica el código fuente privado ni claves de firma. No se otorga una licencia nueva mediante este documento.
