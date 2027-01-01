# Morf v25.2 · archivos para GitHub

Esta carpeta es plana (sin subcarpetas) a propósito: se sube completa desde la tablet.

## v28: revisión de seguridad (31 de diciembre de 2026)
Morf no tiene servidor, base de datos, cuentas ni /admin.
- API keys: no hay ninguna en el código.
- RLS, inyección SQL y rate limiting de servidor: no aplican. Si algún día se agrega backend, hay que hacerlos ahí.
- Control maestro y licencias: se validan en el dispositivo y alguien con conocimientos puede saltarlos. LIC_PUB está vacío. Para vender, usar los cobros y códigos de Google Play.
- Corregido: una copia de seguridad alterada podía insertar código (claves rzbl). Ahora solo se aceptan valores verdadero o falso en esos botones.
- Corregido: proteger-app.html guardaba la contraseña en sessionStorage. Ya no la guarda (se pide al recargar). PBKDF2 sube a 600000; hay que volver a cifrar para aprovecharlo.
- El puente entre apps ya no se enciende con ?bridge=1.
- Clave maestra nueva con PBKDF2 600000 (las anteriores siguen abriendo).
- Aviso de privacidad ampliado según la LFPDPPP (DOF 20-03-2025). No se agregó casilla porque la app no recaba datos personales. Faltan domicilio y correo. En la nota de los códigos no escribir nombres de clientes.
- .gitignore agregado. El historial de GitHub no se pudo revisar (los zip no traen .git). Subir archivos por la web de GitHub no respeta .gitignore.

## v27 (30 de diciembre de 2026)
Pedido: la calidad seguía fallando, el retraso se cambiaba solo, no se podían usar botones ni efectos con el video en pantalla completa; agregar cinta de Möbius y cinturones de Dirac; aguantar un show largo.

- Causa del retraso: `autoAudio()` corría cada 3 s y sobrescribía el control. Ahora es manual por defecto y se guarda (`morf.aud`). Nuevo control "Rapidez de reacción".
- Causa del video: el `<video>` dentro del panel tapaba el lienzo y los botones. En pantalla completa pasa a `body` y `#stage` se mezcla encima.
- Calidad Máxima usa el lienzo completo también sin mapeo. Opción "30 fps estables (show)". Recuperación si se pierde WebGL. Un efecto que falle ya no detiene a los demás.
- Efectos `r` (Möbius) y `z` (Dirac). Sin límite de 6 capas (18). Mapeo dibuja hasta 24 combinaciones.
- Probado en Chromium sin pantalla: sintaxis, efectos nuevos, retardo que se conserva, 18 capas sin errores, video con botones y efectos encima, salida del video.
- Sin probar: tablet, sesión larga, temperatura, batería, proyector.

## Novedades de la v26
- Oramics: las teclas tocan su propia nota (hasta 12), con fuerza, rueda de tono, modulación y pedal. Más controles asignables.
- Visuales que siguen notas y reloj MIDI, sin micrófono. Tempo manual y por toques.
- Menos retraso con micrófono. Calidad de capas y mapeo: Máxima, Equilibrada o Ligera.
- Mapeo con submenús y hasta 5 efectos añadidos por forma. Advertencias de uso.
- Instructivo y glosario actualizados (dentro de la app, en Ajustes).

## Subirla y probarla

1. En github.com crea un repositorio público (por ejemplo `morf-prueba`). El plan gratuito solo publica Pages desde repositorios públicos.
2. Add file, Upload files. Elige todos los archivos de esta carpeta, incluidos los tres `.png`, menos `proteger-app.html` y este `LEEME-GITHUB.md`, y confirma (Commit).
3. Settings, Pages: Source "Deploy from a branch", rama `main`, carpeta `/ (root)`. Guarda y espera uno o dos minutos.
4. Abre `https://TU-USUARIO.github.io/morf-prueba/` en Chrome. Menú de Chrome, "Instalar app" o "Añadir a pantalla de inicio".

## Si no te ofrece instalarla

Revisa en este orden:

1. Abre en Chrome (no en Samsung Internet ni dentro de otra app) la dirección `https://TU-USUARIO.github.io/morf-prueba/manifest.webmanifest`. Debe mostrar texto que empieza con `{`. Si dice 404, ese archivo no se subió o quedó dentro de una subcarpeta: todos los archivos deben estar en la raíz del repositorio, sin subir el `.zip` ni la carpeta.
2. Usa la dirección de Pages (`...github.io/...`), no la de `github.com`.
3. Abre el menú de Chrome (los tres puntos). Debe aparecer "Instalar app". Si solo ves "Añadir a pantalla de inicio", pulsa esa opción: se crea el acceso, y en Chrome reciente se instala igual.
4. Si cifraste el `index.html` con la herramienta de contraseña, usa la versión de este paquete (`proteger-app.html`). La anterior no incluía el enlace al manifiesto y por eso Chrome no ofrecía instalarla.
5. Si ya instalaste antes otra app de tu mismo `github.io`, desinstálala y recarga con la página abierta unos segundos.
6. Tras subir una versión nueva, cierra la app por completo y ábrela dos veces: la primera descarga la actualización.

## Qué probar en la tablet

**Novedades de la v25.2:** los efectos ya no cambian solos al pasar de ventana flotante a pantalla completa. Prueba abrir la ventana flotante, salir, volver y ver que el efecto sigue igual. Si cambia, abre Ajustes, Calidad visual y rendimiento y lee el registro de avisos.

**Novedades de la v25.1:** Mapeo y Oramics ya no se mueven; pasan al fondo (ver abajo).

**Novedades de la v25:**

- Video en pantalla completa: abre menús (Efectos, Color, Ajustes…) sin que el video se cierre. "Salir del video" en la barra de abajo vuelve a los efectos.
- Mapeo y Oramics se quedan abiertos y en su lugar al abrir otros menús: pasan al fondo para que el menú nuevo se vea completo, y los traes al frente tocando su parte visible. Cambia los parámetros de los efectos mientras mapeas.
- Con el mapeo activo, las flechas de la barra del video y los botones anterior y siguiente de la ventana flotante cambian el efecto de la superficie activa.
- Oramics: escalas y notas, octavas, "A la inversa", "Ida y vuelta" y control MIDI (teclas y perillas).
- Sal de la app con la ventana flotante abierta y con música de Morf: la calidad y la fluidez no deben bajar.

**Novedades de la v24:**

- Deja la calidad al máximo y úsala un buen rato: no debe cambiar sola. Si va lenta, sale un aviso. En Ajustes, Calidad visual y rendimiento, el registro muestra los últimos avisos y cambios de efecto.
- La pantalla no debe apagarse sola mientras usas Morf.
- Con un video en pantalla completa aparece abajo una barra: Efectos y dos flechas.
- Con la ventana flotante de efectos, usa anterior y siguiente para cambiar el efecto.
- Mapeo: "Unir con", "+ punto" y "− punto".


- Al abrir sale el aviso de seguridad, cada vez.
- Reproductor: abre un video, ponlo en pantalla grande y deja activo "Efectos sobre el video". Los efectos deben reaccionar al sonido.
- Mapeo: en cada superficie prueba el selector Color y el botón "+ efecto".
- Ajustes, "Tamaño de letra, botones y opacidad": mueve "Botones Oramics" y "Botones mapeo".
- Ajustes, "Calidad visual y rendimiento": un solo menú.
- Control maestro: agrega `?maestro` al final de la dirección (o toca 7 veces seguidas la línea de versión en "Sin conexión y actualizaciones"). Registra tu contraseña y genera un código. Pruébalo en Ajustes, "Licencia y códigos".
- Sin conexión: cierra, apaga los datos y vuelve a abrir.

## Prueba de la v26
1. Sube todos los archivos encima de los anteriores, cierra la app y ábrela dos veces. En Ajustes debe decir v26.
2. Conecta el MiniLab 3, abre Oramics y toca. Debajo debe aparecer «recibí» con la nota.
3. Conecta el FM-1 por USB y revisa en el Monitor MIDI si llegan notas al tocarlo.
4. Activa el mapeo, agrega tres efectos a una forma y observa la fluidez en Máxima.
5. Con la ventana flotante abierta, toca el sintetizador y comprueba que los visuales respondan.

## Portada (para después)

Sube las imágenes a esta misma carpeta y escribe sus nombres en `portada.json`, por ejemplo `{"imagenes":["portada1.jpg","portada2.png"],"segundos":4}`. Hasta 8 imágenes; un toque pasa a la siguiente. Con la lista vacía la portada se omite.

## Si quieres protegerla con contraseña

Abre `proteger-app.html` (viene en esta carpeta; no la subas al repositorio) en tu dispositivo, elige el `index.html` de esta carpeta, escribe la contraseña y sube el `index.html` cifrado en su lugar. Los demás archivos quedan igual. Probé que la versión cifrada abre bien.

## Ojo

- En un repositorio público cualquiera puede leer el código. Para probar basta; antes de publicar de verdad conviene un alojamiento con repositorio privado.
- Los datos de todos tus proyectos en `usuario.github.io` comparten el mismo almacenamiento del navegador. Morf solo toca sus propias claves.
- No subas tu respaldo de la clave maestra ni el archivo original sin cifrar si usas la protección.
