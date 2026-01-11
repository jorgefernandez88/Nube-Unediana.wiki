# 🧠 Lógica y Funcionamiento

Esta sección es para entender cómo se conecta el código JavaScript (`script.js`) con las diferentes páginas de nuestra Nube.
---

## 🗺️ Mapa de Relaciones: ¿Quién hace qué?

Para entender la jerarquía, imagina que el HTML es el cuerpo y el JS es el sistema nervioso que envía señales. Así se conectan:

**PROYECTO NUBE UNEDIANA**
<pre><code>
📦NUBE UNEDIANA
┃
┣━━ 🌐 GLOBAL (Presente en todas las páginas)
┃    ┃
┃    ┣━━ [index.html / otros] ──▶ toggleTheme(), loadTheme()
┃    ┗━━ [Barra de Ayuda] ──▶ toggleInstrucciones()
┃
┣━━ 💰 CALCULADORA ARANCELES
┃    ┃
┃    ┣━━ [calculadoraaranceles.html]
┃    ┃    ┗━━ ⚙️ Lógica:
┃    ┃         ┣── cargarAranceles()
┃    ┃         ┣── calcularTotal()
┃    ┃         ┗── formatNumber()
┃    ┗━━ 🔊 Audio: playSound()
┃
┗━━ ⏱️ POMODORO TIMER
     ┃
     ┣━━ [pomodorotimer.html]
     ┃    ┗━━ ⚙️ Lógica:
     ┃         ┣── toggleTimer()
     ┃         ┣── updateTimer()
     ┃         ┣── resetTimer()
     ┃         ┣── updateDisplay()
     ┃         ┗── switchMode()
     ┗━━ 🔊 Audio: playSound()
</code></pre>

# 🛠️ Listado de Funciones:
Ahora se desglosa cada función del archivo `script.js` para entender la lógica detrás de cada línea sin necesidad de ser un experto en JavaScript, se presenta de forma breve su flujo, manejo de errores, su función, ademas de una explicación practica.

---

## 1. `cargarAranceles()`
* **Líneas:** 2 - 25
* **El Flujo:**
    `Inicio` --> `Petición Fetch a aranceles.json` --> `¿Respuesta OK?` --> `Convertir a Objeto JS` --> `Recorrer datos con forEach` --> `Inyectar <option> en el HTML` --> `Fin`.
* **Explicación:** Es la función encargada de "llenar" el menú de la calculadora. Imagina que el programa va a una bodega (`aranceles.json`) a traer los precios actualizados para que tú no tengas que escribirlos.
* **Manejo de Errores:** * Si el archivo `aranceles.json` no existe o el servidor falla, usamos un bloque `.catch()`. 
    * **¿Qué hace?** Muestra un error en la consola y evita que la aplicación se "congele", permitiendo que al menos el resto de la página siga funcionando aunque la lista de precios esté vacía.
---

## 2. `calcularTotal()`
* **Líneas:** 28 - 56
* **El Flujo:**
    `Clic en botón` --> `Leer valor del Select` --> `Leer cantidad de materias` --> `Validar datos` --> `Multiplicar (Precio * Cantidad) + 3000` --> `Formatear moneda` --> `Mostrar en pantalla`.
* **Explicación:** Esta es la que hace la matemática. Toma lo que elegiste, le suma un "cargo fijo" (que es como el arancel de la UNED) y da da el resultado.
* **Manejo de Errores:** * Usa una validación `if (!arancelSeleccionado || isNaN(cantidad))`. 
    * **¿Qué hace?** Si intentas calcular sin elegir nada o si pones letras en vez de números, lanza un `alert` (ventanita) avisándote: "Por favor, completa todos los campos". Así evitamos que la calculadora dé resultados como `NaN` (que significa "No es un número").
---

## 3. `formatNumber(num)`
* **Líneas:** 59 - 61
* **El Flujo:**
    `Recibe número puro` --> `Aplica reglas de moneda (Costa Rica)` --> `Devuelve texto con símbolos`.
* **Explicación:** Es una función de estética. Convierte un simple `20000` en un elegante `₡20,000.00`.
* **Manejo de Errores:** * Está diseñada para recibir números. Si por error le pasamos algo que no es un número, el sistema de localización de JS simplemente no hará nada o devolverá "0", evitando que la interfaz se rompa visualmente.
---

## 4. `toggleTimer()`
* **Líneas:** 66 - 77
* **El Flujo:**
    `Clic en Start/Pause` --> `¿Reloj corriendo?` --> `SI: Detener (clearInterval)` --> `NO: Iniciar (setInterval)`.
* **Explicación:** Es como el interruptor de la luz. Si la luz está encendida, la apaga; si está apagada, la enciende. Controla si el tiempo debe seguir bajando o quedarse quieto.
* **Manejo de Errores:** * Utiliza una variable de control llamada `timerInterval`. 
    * **¿Qué hace?** Antes de iniciar un nuevo cronómetro, se asegura de limpiar el anterior. Si no hiciera esto, cada vez que hagas clic crearías un nuevo reloj y el tiempo bajaría 2, 3 o 4 veces más rápido de lo normal.

---

## 5. `updateTimer()`
* **Líneas:** 80 - 95
* **El Flujo:**
    `Cada 1 segundo` --> `Restar 1 al tiempo total` --> `¿Tiempo es 0?` --> `SI: Ejecutar alarma y cambiar modo` --> `NO: Actualizar números en pantalla`.
* **Explicación:** Es el corazón del Pomodoro. Es el "tic-tac" que ocurre cada segundo.
* **Manejo de Errores:** * Tiene un seguro: `if (timeLeft <= 0)`. 
    * **¿Qué hace?** Evita que el reloj siga restando y pase a números negativos (como -1, -2 segundos). Cuando llega a cero, frena todo en seco y dispara la función de sonido.
---

## 6. `resetTimer()`
* **Líneas:** 98 - 105
* **El Flujo:**
    `Clic en Reset` --> `Detener intervalo` --> `Volver a 25 minutos (o 1500 seg)` --> `Actualizar pantalla`.
* **Explicación:** Es el botón de pánico. No importa en qué segundo vayas, te devuelve al inicio de la sesión de estudio.
* **Manejo de Errores:** * Limpia el estado de "corriendo" (`isRunning = false`). 
    * **¿Qué hace?** Asegura que el cronómetro no solo vuelva a 25:00, sino que se quede quieto ahí hasta que tú decidas darle a "Start" otra vez.
---

## 7. `playSound()`
* **Líneas:** 108 - 115
* **El Flujo:**
    `Llamada de función` --> `Cargar archivo audio.mp3` --> `Reproducir`.
* **Explicación:** Es la que te avisa que ya puedes descansar o que debes volver a estudiar.
* **Manejo de Errores:** * Usa una promesa de audio. 
    * **¿Qué hace?** Los navegadores modernos a veces bloquean sonidos que no han sido activados por un clic. La función intenta reproducir el sonido y, si el navegador lo bloquea, lo registra en la consola en lugar de detener toda la aplicación.
---

## 8. `switchTab(tabId)`
* **Líneas:** 118 - 130
* **El Flujo:**
    `Clic en pestaña` --> `Ocultar todas las secciones (.tab-content)` --> `Quitar clase 'active' de botones` --> `Mostrar solo la sección pedida` --> `Poner clase 'active' al botón clicado`.
* **Explicación:** Es el sistema de navegación. Permite que la web parezca una aplicación con varias pantallas sin tener que recargar la página.
* **Manejo de Errores:** * Usa un selector de clases (`querySelectorAll`). 
    * **¿Qué hace?** Si por alguna razón intentas navegar a una sección que no existe (un ID mal escrito), la función simplemente no encontrará nada que mostrar, pero no borrará lo que ya está en pantalla, manteniendo la estabilidad.
---

> **Nota:** Todas estas funciones están conectadas mediante **Event Listeners** al final del código. Eso significa que el JavaScript está "escuchando" silenciosamente cada clic o tecla que presionas para saber cuándo debe reaccionar.