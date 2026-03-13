# Skill: Crear Página Web Simple

## Qué hace este skill
Crea una página web básica con título, descripción y botón. Se ve bien tanto en celular como en computadora. Solo usa HTML y CSS, sin frameworks complicados.

## Instrucciones para Claude

Cuando David pida crear una página simple, seguir estos pasos:

1. **Preguntar antes de crear:**
   - ¿Cuál es el título de la página?
   - ¿Qué dice el párrafo de descripción?
   - ¿Qué dice el botón y a dónde lleva?
   - ¿Algún color preferido o dejamos uno por defecto?

2. **Crear el archivo** `src/index.html` con esta estructura base:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[TÍTULO]</title>
  <style>
    /* Reset básico */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: Arial, sans-serif;
      background-color: #f5f5f5;
      color: #333;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 20px;
    }

    .contenedor {
      background-color: white;
      border-radius: 12px;
      padding: 40px 30px;
      max-width: 600px;
      width: 100%;
      text-align: center;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    }

    h1 {
      font-size: 2rem;
      margin-bottom: 16px;
      color: #111;
    }

    p {
      font-size: 1rem;
      line-height: 1.6;
      color: #555;
      margin-bottom: 28px;
    }

    .boton {
      display: inline-block;
      background-color: #4F46E5;
      color: white;
      padding: 14px 32px;
      border-radius: 8px;
      text-decoration: none;
      font-size: 1rem;
      font-weight: bold;
      transition: background-color 0.2s;
    }

    .boton:hover {
      background-color: #3730A3;
    }

    /* Ajuste para celular */
    @media (max-width: 480px) {
      h1 {
        font-size: 1.5rem;
      }

      .boton {
        width: 100%;
        text-align: center;
      }
    }
  </style>
</head>
<body>
  <div class="contenedor">
    <h1>[TÍTULO]</h1>
    <p>[DESCRIPCIÓN]</p>
    <a href="[ENLACE]" class="boton">[TEXTO DEL BOTÓN]</a>
  </div>
</body>
</html>
```

3. **Reemplazar** los valores entre corchetes `[...]` con lo que David indicó.

4. **Explicarle a David** qué hace cada parte del código en términos simples, sin jerga técnica.

5. **Confirmar** si quiere algún cambio antes de dar la página por terminada.

## Notas importantes
- Siempre usar `lang="es"` en el HTML porque el proyecto es en español
- No usar Bootstrap, Tailwind ni ningún otro framework
- El diseño debe verse bien en pantallas desde 320px (celular pequeño) hasta 1920px (pantalla grande)
- Guardar siempre el archivo en la carpeta `src/`
