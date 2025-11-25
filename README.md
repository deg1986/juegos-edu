# 🎮 Sitio de Juegos Educativos

## Contenido del Sitio

Este sitio web incluye 5 juegos educativos para niños:

1. **🚗 Auto con Personas** - Juego de sumas con personas subiendo a un auto
2. **🔺 Pirámide Matemática** - Completa pirámides matemáticas con 4 niveles
3. **🧠 Memotest de Palabras** - Memoria y ortografía con teclado virtual
4. **🐸 Rana Matemática** - Sumas y restas en una recta numérica
5. **📚 Biblioteca Laberinto** - Laberintos con 3 dificultades

## Archivos Necesarios

Para hostear el sitio, necesitas estos archivos:

```
/
├── index.html                              (menú principal - YA CREADO)
├── juego_auto_personas.html               (copiar desde tus archivos)
├── piramide_matematicas.html              (copiar desde tus archivos)
├── memotest-1.html                        (copiar desde tus archivos)
├── juego_rana_matematicas.html            (copiar desde tus archivos)
└── biblioteca-laberinto-3-dificultades.html (copiar desde tus archivos)
```

## Instrucciones para Hostear

### Opción 1: GitHub Pages (GRATIS)

1. Crea una cuenta en GitHub (si no tienes)
2. Crea un nuevo repositorio llamado `juegos-educativos`
3. Sube todos los archivos HTML al repositorio
4. Ve a Settings > Pages
5. Selecciona la rama `main` y guarda
6. Tu sitio estará disponible en: `https://tu-usuario.github.io/juegos-educativos`

### Opción 2: Netlify (GRATIS)

1. Crea una cuenta en Netlify.com
2. Arrastra la carpeta con todos los archivos HTML
3. Tu sitio estará listo en segundos
4. URL personalizable: `https://tu-sitio.netlify.app`

### Opción 3: Vercel (GRATIS)

1. Crea una cuenta en Vercel.com
2. Importa desde GitHub o sube archivos directamente
3. Deploy automático
4. URL: `https://tu-sitio.vercel.app`

### Opción 4: Hosting Tradicional

Cualquier hosting que soporte HTML estático funcionará:
- 000webhost (gratis)
- InfinityFree (gratis)
- Hostinger
- Cualquier hosting compartido

## Pasos Específicos

### Para GitHub Pages:

```bash
# En tu computadora, en la carpeta con los archivos
git init
git add .
git commit -m "Initial commit - Juegos educativos"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/juegos-educativos.git
git push -u origin main
```

Luego activa GitHub Pages en la configuración del repositorio.

### Para Netlify (forma más simple):

1. Ve a https://app.netlify.com/drop
2. Arrastra la carpeta con todos los archivos
3. ¡Listo! Tu sitio está en línea

## Características del Sitio

✅ Responsive - funciona en móviles y tablets
✅ Sin dependencias externas (excepto algunas fuentes)
✅ Todos los juegos son autónomos
✅ Fácil navegación entre juegos
✅ Interfaz colorida y atractiva para niños
✅ Botón ESC para cerrar juegos rápidamente

## Personalización

Puedes personalizar el archivo `index.html`:
- Cambiar colores en la sección `<style>`
- Modificar textos descriptivos
- Agregar más juegos siguiendo el mismo patrón
- Cambiar el orden de los juegos

## Soporte

Todos los juegos funcionan en:
- ✅ Chrome, Firefox, Safari, Edge
- ✅ Dispositivos móviles (iOS y Android)
- ✅ Tablets
- ⚠️ Algunos juegos usan Web Speech API (no todos los navegadores lo soportan)

## Notas Importantes

1. Los archivos de audio externos en algunos juegos pueden no funcionar según el hosting
2. La función text-to-speech requiere conexión a internet
3. No se necesita base de datos ni backend
4. Todos los juegos funcionan 100% en el navegador

## Estructura Recomendada Final

```
tu-sitio/
├── index.html
├── juego_auto_personas.html
├── piramide_matematicas.html
├── memotest-1.html
├── juego_rana_matematicas.html
├── biblioteca-laberinto-3-dificultades.html
└── README.md (este archivo)
```

¡Listo para usar! 🚀
