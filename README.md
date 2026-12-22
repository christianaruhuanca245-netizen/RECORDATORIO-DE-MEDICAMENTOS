# RECORDATORIO-DE-MEDICAMENTOS
codigo de mi APP
# Recordatorio de medicamentos

Página web para recordar la hora de cada medicina, pensada para personas mayores: letra grande en tres tamaños, botones amplios y avisos con sonido y voz. No necesita instalación. La IA es opcional y sirve para **agregar una medicina escribiendo o diciendo una frase**, por ejemplo «paracetamol 500 cada 8 horas por 5 días».

## Estructura del repositorio

```
index.html              La aplicación completa (HTML, CSS y JavaScript)
sw.js                   Service worker: funciona sin conexión y permite avisos del sistema
manifest.webmanifest    Datos para instalarla como aplicación (PWA)
icon*.png / icon.svg    Íconos
worker/                 Servicio intermedio de IA (Cloudflare Worker): worker.js y wrangler.toml
tests/worker.test.mjs   Pruebas del servicio, con la API simulada
package.json            Comandos: npm start y npm test
```

## Qué hace

**Día a día**
- Pantalla **Hoy** con la próxima toma, un anillo de progreso y la lista de tomas con su estado.
- Avisos a la hora de cada toma, con sonido y lectura en voz alta opcionales.
- Botones **Ya la tomé**, **Me la salté** y **Recordármelo en 10 minutos**.
- **Toma no marcada:** si no marcas una toma pasados 7 minutos (se puede cambiar a 5, 10 o 15, o desactivar en Ajustes), se anota sola como **No tomada**. Si la tomaste tarde, el botón **La tomé tarde** la corrige. Solo ocurre con la página abierta.
- Medicinas **solo si las necesito**, sin horario, con un botón para anotar cada vez que se toman.

**Medicinas**
- Asistente paso a paso para agregar o editar: nombre y dosis, horas, días, duración del tratamiento, pastillas disponibles e indicaciones.
- **Agregar con IA (opcional):** un cuadro «Dígalo con sus palabras», con dictado por voz, rellena el asistente. La persona siempre revisa el resumen antes de guardar.
- **Fecha de fin** del tratamiento: después de ese día la medicina deja de avisar.
- **Control de pastillas:** descuenta una cantidad por toma y avisa cuando quedan pocas.
- **Varias personas:** cada una tiene su propia lista (por ejemplo, mamá y papá).
- **Familiar de confianza:** si una toma se atrasa o se acaban las pastillas, aparece un botón que abre WhatsApp con el mensaje ya escrito.

**Historial**
- Gráfico de los últimos 7 días y calendario del mes.
- **Resumen para el médico** de los últimos 30 días, que se puede copiar o guardar como archivo.

**Ajustes**
- Mantener la pantalla encendida y avisos del sistema.
- **Copia de seguridad:** guardar y recuperar los datos en un archivo.
- Instalación como aplicación (PWA) con ícono en la pantalla de inicio y funcionamiento sin conexión.

## Probar en tu computadora

```bash
npm start        # abre http://localhost:8080
npm test         # pruebas del servicio de IA (necesita Node 18 o superior)
```

## Publicar la página con GitHub Pages

1. Sube todo el contenido de esta carpeta a la raíz del repositorio.
2. En el repositorio, entra a **Settings > Pages**.
3. En **Source** elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
4. En uno o dos minutos queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/`.

Si publicas una versión nueva y no cambia en un dispositivo, cierra y vuelve a abrir la aplicación una vez.

## Activar la IA (opcional)

Mientras `var AI_URL = "";` esté vacía en `index.html`, el cuadro de IA no aparece y la app funciona igual que sin IA. Para activarla, publica el servicio de la carpeta `worker/` y pega su dirección ahí. Los pasos están en [`worker/README.md`](worker/README.md).

Cómo funciona: la página envía el texto al servicio, que guarda la clave y consulta al modelo `claude-haiku-5-5` pidiendo una respuesta estructurada. La página valida cada campo, calcula las horas (por ejemplo, «cada 8 horas» sin hora de inicio propone 00:00, 08:00 y 16:00 y lo avisa) y salta al resumen para que la persona confirme.

## Límites que conviene conocer

- **Los avisos suenan solo con la página abierta.** Los navegadores no permiten avisar con la pestaña cerrada sin un servidor de notificaciones push, que este proyecto no incluye.
- **Los datos se guardan en el navegador de cada dispositivo.** Borrar los datos del navegador borra las medicinas; por eso existe la copia de seguridad en Ajustes.
- **La IA puede equivocarse.** Por eso nada se guarda sin revisión, y no da consejos de dosis ni de interacciones.
- **Privacidad:** el texto que se escribe en el cuadro de IA viaja al servicio y al proveedor del modelo. Se avisa en pantalla que no se escriban apellidos ni datos personales. El botón «Hablar» usa el reconocimiento de voz del navegador, que puede enviar el audio a sus propios servidores.
- El aviso a un familiar abre un mensaje de WhatsApp que la persona envía; no se envía solo.

## Aviso

Esta página es un apoyo para recordar. Sigue siempre las indicaciones de tu médico o farmacéutico.
