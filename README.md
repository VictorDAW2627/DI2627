# PádelComunidad 2.0 · Plantilla de partida

Proyecto integrador de **Diseño de Interfaces Web (0615) · 2.º DAW**.
Todo el alumnado parte de esta plantilla, use o no Figma.

## Puesta en marcha (2 minutos)

Requisitos: **Node.js 12.22 o superior** y **VS Code**. Compruébalo con `node -v` y `npm -v`.

Las dependencias (Sass y Stylelint) ya vienen dentro de la carpeta `node_modules`: **no hace falta ejecutar `npm install`** ni tener conexión a internet.

```bash
npm run dev        # compila scss/ → css/estilos.css y vigila cambios
```

Abre `guia.html` con **Live Preview** (clic derecho → _Show Preview_) o con tu navegador.
Al abrir la carpeta, VS Code te propondrá las extensiones recomendadas: acéptalas.

| Script          | Qué hace                                                             |
| --------------- | -------------------------------------------------------------------- |
| `npm run dev`   | Compila en modo vigilancia mientras trabajas                         |
| `npm run build` | Compila una vez                                                      |
| `npm run lint`  | Revisa el SCSS con las reglas del proyecto                           |
| `npm run check` | `build` + `lint`. **Debe terminar sin errores antes de cada commit** |

## Estructura

```text
scss/
├── main.scss          Hoja maestra: solo @use, en orden
├── _capas.scss        Orden de la cascada con @layer
├── abstracts/         No genera CSS: tokens, funciones, mixins, verificador de contraste
│   └── _tokens.scss   ← ÚNICA fuente de verdad del diseño. Empiezas aquí.
├── tokens/            Convierte los tokens Sass en Custom Properties (:root) y gestiona el tema
├── base/              Reset y estilos de etiquetas HTML (sin clases)
├── layout/            Estructura de página (contenedor, rejillas)
├── components/        Bloques BEM: botón (resuelto), turno (por hacer), guía
└── utilities/         Clases de utilidad; única capa donde se permite !important
css/estilos.css        Hoja compilada: la única que enlazan los HTML. No la edites a mano.
guia.html              Guía de estilo viva
docs/                  Ficha de caso, decisiones de diseño, registro de licencias
```

## Reglas que comprueba la plantilla

- **Contraste**: Sass detiene la compilación si un par de `$pares-contraste` no llega al mínimo, en tema claro u oscuro.
- **Stylelint**: hexadecimales solo en `_tokens.scss`, especificidad máxima (0,2,0), nada de IDs ni `!important`, BEM, anidado ≤ 3, prohibido `@import`.

## Ruta A · Vengo de Figma

1. En Figma, abre el panel de **Variables** (_Local variables_).
2. Copia cada color a `$primitivos` y cada alias a `$tema` en `scss/abstracts/_tokens.scss`.
3. Copia tamaños de texto, espaciados y radios **en px**: la plantilla los convierte a rem.
4. No copies código de plugins de Figma: genera posiciones absolutas y medidas fijas.

## Commits

Un commit al final de cada sesión: `S01: tokens de color del caso 07`.

## Mediciones de `<main>`

El porcentaje se calcula con el viewport indicado, sin hacer scroll, usando el script de medición del enunciado.

| Página            | Viewport   | Porcentaje de `<main>` | Captura                                     |
| ----------------- | ---------- | ---------------------: | ------------------------------------------- |
| Turnos            | 390 × 844  |                  84.4% | ![index390x844.png](docs/index390x844.png)   |
| Turnos            | 768 × 1024 |                  87.9% | ![index768x1024](docs/index768x1024.png)     |
| Turnos            | 1440 × 900 |                  75.5% | ![index1440x900](docs/index1440x900.png)     |
| Confirmar reserva | 390 × 844  |                  84.4% | ![reserva390x844](docs/reserva390x844.png)   |
| Confirmar reserva | 768 × 1024 |                  87.9% | ![reserva768x1024](docs/reserva768x1024.png) |
| Confirmar reserva | 1440 × 900 |                  75.5% | ![reserva1440x900](docs/reserva1440x900.png) |

### Nota sobre la barra inferior

En móvil, la barra fija inferior ocupa parte de la ventana y el script anterior la cuenta como superficie visible. Por tanto, el porcentaje geométrico de `<main>` puede ser mayor que el espacio realmente utilizable. Para estimar el área útil, resta del alto visible el alto de la barra inferior y vuelve a calcular el porcentaje con ese alto reducido. Indica aquí el resultado y el criterio utilizado.

## Fase 4

### Paso 4.1

Selector A: .reserva__formulario:has([name="invitados"][value="0"]:checked) .aviso

`.reserva__formulario`: (0,1,0)

`:has([name="invitados"][value="0"]:checked)`: :has() toma el peso de su argumento → [name] (0,1,0) + [value] (0,1,0) + :checked (0,1,0) = (0,3,0)

`.aviso`: (0,1,0)

Total: (0,5,0) → Stylelint lo rechaza porque supera el límite máximo (0,2,0).

Selector B: .reserva__formulario:has(:where([name="invitados"][value="0"]:checked)) .aviso

`.reserva__formulario`: (0,1,0)

`:has(:where(...))`: :where() siempre suma (0,0,0)

`.aviso`: (0,1,0)

Total: (0,2,0) → Stylelint lo acepta.


### Paso 4.2
Experimento de capa: Al mover la regla que oculta .aviso a scss/layout/_reserva.scss dentro de @layer layout y marcar 0 invitados el aviso no se oculta, porque la capa components va después de layout en _capas.scss y gana aunque tenga menor especificidad.

Experimento de orden: En _aviso.scss, al poner el bucle @for antes de .reserva__formulario .aviso__total y marcae 2 invitados no se ve ningún importe. Ambas reglas están en la misma capa (components) y tienen la misma especificidad ((0,2,0)), así que gana la que aparece más tarde en el archivo.


### Paso 5
Para pensar (heurística de Nielsen): al cambiar de página sin JS ni servidor, el tema vuelve a Sistema. Se resiente la heurística de Consistencia y estándares (o Control y libertad del usuario, ya que pierde su elección). Sistema es el valor por defecto correcto porque respeta la preferencia configurada por la persona en su dispositivo desde el primer momento.


### Paso 8
Impresión frente a tema oscuro: Con Oscuro marcado, :where(:root:has([name="tema"][value="oscuro"]:checked)) está en la capa tokens, mientras que :root { color-scheme: light; ... } en _impresion.scss está en la capa impresion. Como impresion se declara después de tokens en _capas.scss, el papel siempre sale en claro.

Estilos en línea: Como pasa un dato dinámico por fila, no un estilo fijo se permite la etiqueta style. Escribir style="width: 75%; background: ..." mezclaría presentación en el HTML, dificultaría el mantenimiento y rompería el sistema de tokens y temas.
