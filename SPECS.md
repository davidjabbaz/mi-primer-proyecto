# Especificaciones — Página Personal David Jabbaz

## Descripción general
Página web de presentación personal y profesional. Simple, elegante y funcional.
Sin frameworks ni librerías externas. Solo HTML y CSS básico.

---

## Secciones

### 1. Header
- Foto de perfil de David (circular, con borde rosa)
- Nombre completo: **David Jabbaz**
- Cargo: **Gerente General · Lili Pink Argentina**
- Frase corta de presentación
- Botón que lleva al formulario de contacto

### 2. Sobre mí
- Un párrafo contando quién es David
- Mencionar: 24 años, estudios en EEUU, VETA CAP, llegada de Lili Pink a Argentina

### 3. Intereses y habilidades
- Lista visual de tarjetas (cards) con íconos
- Contenido sugerido:
  - Negocios y emprendimiento
  - Moda femenina
  - Expansión de marcas internacionales
  - Liderazgo de equipos
  - Visión global

### 4. Formulario de contacto
- Campos: Nombre, Email, Mensaje
- Botón de envío en rosa fuerte
- Mensaje de confirmación al enviar
- Los datos se guardan en **Supabase** (a conectar en siguiente paso)

### 5. Footer
- Texto de copyright: © 2026 David Jabbaz
- Diseño simple, fondo oscuro

---

## Diseño

| Elemento        | Valor              |
|-----------------|--------------------|
| Color principal | `#FF007F` (rosa fuerte) |
| Fondo           | `#ffffff` (blanco) |
| Tipografía      | Georgia (serif)    |
| Bordes          | Redondeados        |
| Responsive      | Sí — celular y computadora |

---

## Reglas técnicas
- Solo HTML y CSS (sin Bootstrap, Tailwind, React ni ningún framework)
- JavaScript mínimo: solo para el formulario de contacto
- El archivo principal es `src/index.html`
- La foto está en `src/david.jpeg`
- Deploy en **Vercel**
- Base de datos en **Supabase**
