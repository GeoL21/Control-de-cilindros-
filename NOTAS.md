# Control de cilindros de gas — Notas para Claude

## Qué es
PWA de rondas diarias de cilindros de gas en Clínica Reina Catalina
(antes se llamaba "Ronda de Cirugía"). En uso real desde octubre de 2026.
Sedes: Barranquilla y Baranoa.

## Dónde vive cada parte
- Código de la PWA: este repo, publicado en GitHub Pages.
- Datos: hoja de Google en la cuenta cilindrocrc@gmail.com.
- Servidor: implementación de Apps Script de esa hoja. Su código NO está en este repo.
- La URL del servidor está en `config.js` (`window.API_URL`).
- La PWA llama al servidor por POST con código de acceso (acciones: `config`, `historial`, `registrar`,
  y las de firmas: `huellaReto`, `retoRonda`, `identificar`, `adminActivar`, `sesion`, `firmantes`, `invitar`, `reinvitar`, `baja`, `reenviarFirma`).
- La página `firmar.html` usa acciones sin código de acceso, protegidas por enlaces de un solo uso
  (`invInfo`, `invReto`, `invRegistrar`, `firmaInfo`, `firmaReto`, `firmaFirmar`, `firmaJpg`, `firmaNoCoincide`).
- El servidor tiene tres archivos: Code.gs, Firmas.gs y Huella.gs. Los códigos (CODIGO_ACCESO, CODIGO_ADMIN)
  van en las Propiedades del script, nunca en el código.
  Esa implementación debe seguir activa.
- El link viejo de Apps Script solo muestra el aviso "Esta versión ya no se usa" con un botón a esta PWA.

## Reglas que no se cambian
- Debe funcionar sin señal (hay áreas sin WiFi ni datos) y subir los registros al volver la conexión.
- Reorganización aprobada por Jorge (16 nov 2026), estilo estándar "Pixel" (Material 3) (skill nueva-pwa, paso 5):
  encabezado con volver al portal, logo a la derecha, título grande y "fecha · lugar"; reloj pequeño (hora de Colombia);
  secciones Sede, Ronda (quien hace la ronda + lugar), Cilindros y Quien recibe con tarjetas agrupadas;
  chips verdes "Listo" / ámbar "Falta firma"; sin tarjeta "Ronda en curso": lo que falta sale en un mensaje
  emergente al tocar Registrar ("Entendido" / "Ir ahí"). Mismos campos, pasos, firmas y reporte JPG.
- Antes (4 nov 2026) tenía el marco modernizado de Tanques e Inventario; desde el 16 nov usa el estándar visual nuevo.
- Datos del teléfono con prefijo `cil:` (las apps de geol21.github.io comparten almacenamiento); las claves viejas se migran solas.
- El reporte JPG debe quedar igual.
- Todo en español, con el logo de la clínica (`logo-crc.png` en pantalla; `logo.jpg` sigue en el reporte JPG).
  Vino suave `#84303F` (ajuste 17 nov 2026), letra Google Sans Flex (texto 560, negritas 660–860). Firmantes: WhatsApp a la vista y menú de tres puntos (otro celular, dar de baja).
- Nada en Play Store; se distribuye solo por GitHub.

## Firmas con huella (nov 2026)
- Cada persona firma desde su propio celular (WebAuthn/llaves de acceso). La huella nunca sale del teléfono.
- Roles: Administrador (Jorge), Coordinador (invita en su sede; Kevin en Baranoa) y Firmante. Pestaña "Firmantes".
- Quien recibe registrado: firma después desde un enlace por WhatsApp (sirve con guantes estériles).
  No registrado u "Otra persona": firma con el dedo como siempre, y se le puede invitar.
- La huella firma un resumen SHA-256 de la ronda; si alguien cambia la ronda, deja de coincidir.
  Evidencia de cada firma en la pestaña "Firmas"; código de verificación en el JPG.
- QR en el JPG (12 nov 2026): si la ronda tiene código, `reporte.js` dibuja abajo a la derecha un QR (qrcode.js, MIT) que abre
  https://geol21.github.io/verificar.html?r=RONDA&c=CODIGO. Esa página (en el repo del portal) usa la acción `verificar` del servidor.
- El JPG lo dibuja `reporte.js` (lo usan la app y `firmar.html`); al firmar con huella se vuelve a generar.
- Firma al iniciar (12 nov 2026): quien tiene huella registrada toca "Iniciar ronda con huella"; su nombre
  se llena solo y al final confirma con "Estoy de acuerdo y registro" (resumen). La ronda llega firmada, sin
  pendiente. Si pasan más de 90 min, al confirmar pide la huella otra vez. Sin señal usa retos de reserva
  (acción `retoRonda`, 3 por celular, sirven 72 h). Si el servidor no acepta esa huella, la firma queda
  "Pendiente (huella)" como antes y el JPG se corrige solo. Quien no tiene huella (o no la usa al inicio)
  sigue exactamente igual que antes. Evidencia en la pestaña Firmas ("Firmada con huella al iniciar").
- Botón "Descartar ronda" (debajo de Registrar) cuando hay algo llenado: confirma y borra la ronda en curso.
  No anota nada en la hoja (decisión de Jorge, 12 nov 2026).
- Lugar de la ronda en píldoras (12 nov 2026): por sede, la de siempre (Barranquilla "Cirugía piso 2",
  Baranoa "Cirugía", en `LUGARES_BASE`) ya elegida + "Otro". Lo escrito en "Otro" queda como píldora en ese
  celular (hasta 5 por sede); si coincide con una existente (tildes, mayúsculas, espacios) usa la existente.
- Bloqueo (16 nov 2026): con huella registrada en el celular, todo lo que está debajo de "Quien hace la ronda" (lugar, cilindros,
  quien recibe, registrar, descartar) queda bloqueado hasta iniciar con la huella; la sede sí se elige sin huella.
  Si no se puede mostrar el botón de iniciar (sin señal y sin retos de reserva), no se bloquea y pide la huella al confirmar.
- Si el celular tiene huella registrada, "Quien hace la ronda" es una sola línea (sin elegir nombre ni firmar
  con el dedo). Si no inició con huella, la pide al tocar "Estoy de acuerdo". Sin huella (Kevin hoy): igual que antes.
- Quien recibe se recuerda por sede en cada celular (la jefe aparece elegida en la siguiente ronda).
- Validez: firma electrónica (Ley 527 de 1999, Decreto 2364 de 2012). Recomendado: formato aprobado por calidad
  y acuerdo firmado una vez por cada firmante.

## Cómo trabajar aquí
- Preguntar antes de cambiar algo y mostrar un bosquejo para aprobar.
- No romper la hoja ni los registros existentes.
- Al cambiar archivos, subir el número de `VERSION` en `sw.js` para que los celulares bajen la versión nueva.
- Este repo es público: no escribir aquí códigos de acceso, claves ni URLs del servidor.

## Revisión Pixel (18 nov 2026, agente revisor-pixel)
- Íconos Material Symbols Rounded como SVG en línea (función `ms()` y `MSP`); en la barra, el ícono activo va relleno.
- Mensaje de lo que falta: se mantiene "Te falta para registrar" con la lista completa y "Entendido" / "Ir ahí"
  (decisión de Jorge); al tocar "Ir ahí" el campo parpadea en rojo (`.resalta`).
- Sin chip "Listo" en Lugar (ya viene elegido). Registrar siempre en vino.
- Quien recibe sin firmantes registrados (Baranoa): píldoras con los nombres ya usados en ese celular
  (`cil:recibidores`, hasta 8 por sede) + "Otra persona"; el nombre escrito se une al existente si coincide.
- Historial: horas "a. m." / "p. m." solo al mostrar (lo guardado y el JPG no cambian); rechazada o "No coincide" en rojo que late.
- Aviso "Hay una versión nueva de la app · Actualizar"; el service worker instala con `cache: 'reload'`.
- `firmar.html` con el estándar Pixel.
- El título de sección se llama `.titsec` (antes `.sec`, que chocaba con los botones secundarios).

## Paleta Marfil y letras +20 (19 dic 2026, pedido por Jorge)
Menos rosado, tirando a blanco: fondo `#FCFAF9`, tarjetas/filas `#F6F2F1`, `#EEE8E7`, barra `#F5F1F0`, resaltado de lo activo `#F1E1E3` (antes `#FFCCD4`), texto sobre él `#4A1F28`, líneas `#D4C9CA`. El vino `#84303F` y los colores de alerta no cambian. Todos los grosores de letra subieron 20 (580/680/780/880). Los íconos de las apps siguen con su círculo rosa (son imágenes).
