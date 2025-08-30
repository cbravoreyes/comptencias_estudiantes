# Autoevaluación de competencias digitales para trabajar con la IA

**Subtítulo:** Calcula tu nivel de competencias digitales necesarias para integrar la IA en tus clases.

## Descripción
Instrumento de autoevaluación para docentes y estudiantes que desean estimar su nivel de competencias digitales ligadas al uso pedagógico de la IA. Funciona en un único archivo HTML, sin dependencias externas. Los datos se guardan en el navegador mediante localStorage.

## Características
- Tema claro por defecto y conmutador a tema oscuro.
- Siete áreas, cada una con niveles Básico, Intermedio y Avanzado, tres descriptores por nivel.
- Escala 1–4: 1 Rara vez, 2 A veces, 3 Frecuente, 4 Siempre.
- Validación: el cálculo se habilita cuando todos los descriptores están respondidos.
- Cálculo por área con índice ponderado (pesos 1, 2 y 3 para Básico, Intermedio y Avanzado) y promedio global.
- Interpretación automática de niveles y recomendaciones por área.
- Reporte copiable con fortalezas y oportunidades.
- Persistencia local; no se transmiten datos a ningún servidor.
- Enlace al blog en el pie: 366-dias.blogspot.com.

## Uso local
1. Descarga `index.html`.
2. Ábrelo en tu navegador moderno (Chrome, Edge, Firefox, Safari). No requiere servidor.
3. Responde todos los descriptores, pulsa **Calcular** y, si lo deseas, **Generar reporte** y **Copiar reporte**.
4. Cambia de tema con el interruptor **Claro/Oscuro** si lo prefieres.

## Publicación en GitHub Pages
1. Crea un repositorio nuevo en GitHub.
2. Sube `index.html` y este `README.md` a la raíz del repositorio.
3. Realiza un commit y un push.
4. En **Settings → Pages**, selecciona **Deploy from a branch**, elige la rama y la carpeta **/** (root).
5. Guarda los cambios. Cuando se complete el despliegue, abre la URL que te muestra GitHub Pages.

## Personalización
- **Áreas y descriptores:** edita el arreglo `competencias` en `index.html`.
- **Escala:** ajusta el arreglo `escala` si deseas otros rótulos o valores.
- **Tema por defecto:** la app inicia en modo claro. El estado se guarda en `localStorage` bajo la clave `auto_eval_ia_theme` (valores `light` o `dark`).
- **Mensajes y rótulos:** se pueden modificar directamente en el HTML.

## Accesibilidad y privacidad
- Navegable con teclado, contrastes adecuados y etiquetas descriptivas.
- Los datos quedan en el dispositivo del usuario mediante `localStorage` y pueden borrarse con **Restablecer** o limpiando datos del navegador.

## Estructura
```
/
├── index.html   # Aplicación web
└── README.md    # Esta guía
```

## Autoría y licencia
- Autor: Carlos Bravo Reyes
- Observatorio de Tecnología e Innovación Educativa
- Blog: https://366-dias.blogspot.com/
- Licencia: CC BY 4.0 para el contenido y la interfaz.

## Registro de cambios
- 2025-08-24 — Versión inicial pública: escala 1–4, tema claro por defecto, botón al blog en el pie.
