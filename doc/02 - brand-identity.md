# 04 — Brand Identity

## 1. Propósito

Este documento define la identidad visual base del proyecto y establece los criterios que deben seguirse en el diseño de la interfaz del CRM.

La identidad visual debe transmitir:

- Profesionalidad.
- Estabilidad.
- Precisión técnica.
- Tecnología.
- Movimiento.
- Confianza.
- Orientación al sector de la automoción.

La identidad debe mantenerse consistente en:

- Aplicación web.
- Componentes de interfaz.
- Formularios.
- Dashboards.
- Documentos generados por el sistema.
- Comunicaciones visuales.
- Iconografía.
- Elementos de navegación.

---

# 2. Principios de identidad

La identidad visual se basa en cuatro principios:

| Principio | Descripción |
|---|---|
| **Precisión** | La interfaz y la identidad deben transmitir orden, control y exactitud. |
| **Estabilidad** | La estructura visual debe generar confianza y sensación de solidez. |
| **Movimiento** | Los elementos dinámicos deben transmitir velocidad y actividad comercial. |
| **Tecnología** | El lenguaje visual debe resultar moderno y adecuado para una aplicación empresarial. |

Estos principios deben prevalecer sobre tendencias visuales que puedan comprometer la claridad o usabilidad.

---

# 3. Logo

## 3.1 Concepto

El logotipo se basa en un **símbolo geométrico construido alrededor de una "K" estilizada**.

La construcción utiliza líneas rectas y diagonales para transmitir:

- Precisión técnica.
- Estructura.
- Movimiento.
- Velocidad.
- Tecnología.

La "K" constituye el elemento principal de reconocimiento de la marca.

Los conceptos de regla, nivel o rayo son referencias conceptuales y **no deben representarse necesariamente como objetos gráficos independientes**.

---

## 3.2 Jerarquía del concepto

La construcción del logo debe seguir esta prioridad:

1. **K geométrica** — identidad principal.
2. **Geometría** — precisión y estructura.
3. **Diagonales** — movimiento y velocidad.
4. **Color** — personalidad visual.

La interpretación visual debe ser sencilla.

El usuario debe poder reconocer primero la estructura de la "K" antes de interpretar los conceptos secundarios.

---

## 3.3 Características geométricas

El símbolo debe utilizar:

- Líneas rectas.
- Ángulos definidos.
- Diagonales dinámicas.
- Proporciones consistentes.
- Construcción modular.

La geometría debe evitar elementos innecesarios.

### Objetivo

El símbolo debe poder reconocerse:

- En tamaños grandes.
- En tamaños reducidos.
- Como favicon.
- Como icono de aplicación.
- En documentos.
- En interfaces.
- En una reproducción monocromática.

---

# 4. Paleta de colores

La paleta principal está formada por **Industrial Navy**, **Safety Amber**, **Concrete Light** y **Job Green**.

| Token | Nombre | Hex | Rol |
|---|---|---|---|
| `primary` | Industrial Navy | `#1E293B` | Color primario |
| `secondary` | Safety Amber | `#F97316` | Color secundario / CTA |
| `background` | Concrete Light | `#F8FAFC` | Fondo general |
| `success` | Job Green | `#10B981` | Estado / éxito |

## 4.1 Ejemplos de logos
![Primary Nitro CRM brand logo example showing the word Nitro CRM in a modern geometric wordmark with a dark navy background and orange accent details, placed on a clean light backdrop with a professional, trustworthy tone. The text Nitro CRM appears prominently in the logo.](img/logo_1.png)

![Secondary Nitro CRM brand logo example with the company name presented in a bold, modern sans serif style, using the navy and orange color palette on a light neutral background, conveying a clean, confident, and tech-oriented identity. The text Nitro CRM is visible.](img/logo_2.jpeg)

---

# 5. Industrial Navy

**Token:** `primary`  
**Color:** Industrial Navy  
**HEX:** `#1E293B`

## Función

Es el color estructural principal de la identidad.

Debe utilizarse principalmente para:

- Navegación.
- Headers.
- Elementos estructurales.
- Texto de alta importancia cuando corresponda.
- Elementos principales de la marca.
- Componentes que requieran transmitir estabilidad.

## Concepto

Representa:

- Estabilidad.
- Confianza.
- Tecnología.
- Profesionalidad.
- Precisión.

---

# 6. Safety Amber

**Token:** `secondary`  
**Color:** Safety Amber  
**HEX:** `#F97316`

## Función

Es el color de acción y contraste.

Debe utilizarse principalmente para:

- CTA.
- Acciones importantes.
- Elementos destacados.
- Acciones relacionadas con WhatsApp.
- Indicadores visuales que requieran atención.

## Concepto

Representa:

- Energía.
- Acción.
- Velocidad.
- Dinamismo.
- Atención.

El ámbar debe utilizarse como **color de acento**, evitando que domine visualmente toda la interfaz.

---

# 7. Concrete Light

**Token:** `background`  
**Color:** Concrete Light  
**HEX:** `#F8FAFC`

## Función

Es el fondo general de la aplicación.

Debe proporcionar una superficie clara y neutra que permita destacar:

- Formularios.
- Tarjetas.
- Tablas.
- Dashboards.
- Elementos de navegación.
- Acciones principales.

## Concepto

Representa:

- Limpieza.
- Legibilidad.
- Neutralidad.
- Espacio visual.

El fondo debe permitir que los colores primario y secundario tengan suficiente protagonismo.

---

# 8. Job Green

**Token:** `success`  
**Color:** Job Green  
**HEX:** `#10B981`

## Función

Se utiliza para comunicar estados positivos o resultados satisfactorios.

Ejemplos:

- Operación completada.
- Venta cerrada.
- Ingreso.
- Estado satisfactorio.
- Acción completada.
- Agenda confirmada.

## Concepto

Representa:

- Éxito.
- Resultado positivo.
- Ingreso.
- Confirmación.
- Progreso.

No debe utilizarse como color primario de la identidad.

---

# 9. Relación entre marca y producto

La identidad visual debe diferenciar entre:

### Brand colors

Colores que representan la identidad de la marca:

- `primary`
- `secondary`

### UI semantic colors

Colores utilizados para comunicar estados dentro de la aplicación:

- `success`

### Surface colors

Colores utilizados para construir la interfaz:

- `background`

Esta separación evita que los colores utilizados para comunicar estados sean confundidos con elementos de identidad de marca.

---

# 10. Uso del color en la interfaz

La distribución visual recomendada es:

```text
Industrial Navy
        ↓
Estructura / navegación / identidad

Safety Amber
        ↓
Acción / CTA / atención

Concrete Light
        ↓
Fondo / superficie general

Job Green
        ↓
Éxito / resultados / estados positivos
```

La interfaz debe mantener una apariencia predominantemente neutra y profesional.

Los colores intensos deben utilizarse para crear **jerarquía visual**, no como decoración.

---

# 11. CTA

Los elementos de llamada a la acción deben utilizar preferentemente `secondary`.

Ejemplos:

- Crear contacto.
- Crear oferta.
- Agendar visita.
- Agendar prueba de conducción.
- Contactar mediante WhatsApp.
- Continuar proceso.
- Confirmar una acción importante.

Los CTA deben ser visualmente diferenciables de acciones secundarias.

---

# 12. Estados

Los estados positivos deben utilizar `success`.

Ejemplos:

| Estado | Tratamiento |
|---|---|
| Completado | `success` |
| Confirmado | `success` |
| Venta cerrada | `success` |
| Ingreso registrado | `success` |
| Acción realizada | `success` |

La semántica de otros estados como warning, error o info deberá definirse en una futura especificación de **Design Tokens** si son necesarios.

---

# 13. Logo y color

El logo debe existir como mínimo en las siguientes variantes:

1. **Versión principal a color**
2. **Versión monocromática**
3. **Versión positiva**
4. **Versión negativa**
5. **Símbolo independiente**

El símbolo debe seguir siendo reconocible independientemente del color utilizado.

---

# 14. Restricciones del logo

No se debe:

- Deformar el símbolo.
- Modificar arbitrariamente sus proporciones.
- Cambiar los ángulos.
- Añadir elementos decorativos.
- Utilizar sombras innecesarias.
- Utilizar efectos que reduzcan su legibilidad.
- Hacer depender la identificación del símbolo exclusivamente del color.
- Combinarlo con elementos que oculten la estructura de la "K".

---

# 15. Escalabilidad

El logo debe diseñarse considerando diferentes contextos de utilización.

| Contexto | Requisito |
|---|---|
| Favicon | Debe reconocerse únicamente mediante el símbolo |
| App / Web | Debe funcionar como símbolo + wordmark cuando corresponda |
| Dashboard | Debe mantener una presencia discreta |
| Documento | Debe poder reproducirse correctamente |
| Impresión | Debe disponer de versión monocromática |
| Tamaño grande | Debe conservar proporciones y geometría |
| Tamaño pequeño | Debe conservar legibilidad |

---

# 16. Accesibilidad

Los colores de la identidad no deben utilizarse únicamente como mecanismo para comunicar información.

Por ejemplo:

```text
❌ Verde = confirmado

✅ Icono + texto + verde = confirmado
```

La información relevante debe poder entenderse aunque el usuario no distinga los colores.

Los contrastes de texto y controles deberán validarse posteriormente contra los requisitos de accesibilidad definidos para la aplicación.

---

# 17. Design Tokens

Los colores deberán estar centralizados mediante tokens para evitar valores HEX dispersos por el código.

Conceptualmente:

```text
--color-primary: #1E293B
--color-secondary: #F97316
--color-background: #F8FAFC
--color-success: #10B981
```

La implementación concreta de estos tokens dependerá de la arquitectura frontend definida para el proyecto.

---

# 18. Criterios de aceptación

La identidad visual se considera correctamente implementada cuando:

- La "K" es reconocible como elemento principal del logo.
- El lenguaje geométrico transmite precisión.
- Las diagonales transmiten movimiento.
- Industrial Navy funciona como color estructural.
- Safety Amber funciona como color de acción.
- Concrete Light proporciona el fondo general.
- Job Green comunica estados positivos.
- Los colores tienen roles claramente diferenciados.
- El logo funciona en versiones monocromáticas.
- La identidad mantiene consistencia en desktop y dispositivos móviles.
- Los colores no se utilizan únicamente para transmitir información funcional.
- La interfaz mantiene una apariencia profesional y orientada a un entorno empresarial.

---

# 19. Decisiones fuera de alcance

Este documento **no define todavía**:

- Tipografía.
- Familia de iconos.
- Espaciado.
- Border radius.
- Sombras.
- Componentes UI.
- Grid.
- Breakpoints.
- Sistema completo de Design Tokens.
- Guidelines completas de fotografía.
- Guidelines de ilustración.
- Voz y tono de marca.

Estos elementos deberán definirse en documentos específicos cuando exista una decisión aprobada.

---

# 20. Estado

**Estado:** Definido — primera versión.

### Decisiones aprobadas

- Logo basado en una "K" geométrica.
- Lenguaje visual técnico y dinámico.
- Industrial Navy como color primario.
- Safety Amber como color secundario y CTA.
- Concrete Light como fondo general.
- Job Green como color de éxito.
- La geometría debe priorizar simplicidad y reconocimiento.
- Los conceptos de precisión y velocidad se representan de forma implícita.

### Pendiente de definición

- Wordmark / tipografía del logo.
- Tipografía de producto.
- Sistema completo de Design Tokens.
- Estados `warning`, `error` e `info`.
- Iconografía.
- Espaciado y dimensiones.
- Componentes visuales.