# CM Ecohouse - Sitio Web Moderno 🏗️

Sitio web profesional y minimalista para CM Ecohouse construido con **Tailwind CSS**. Diseño moderno orientado a estudios de arquitectura.

## ✨ Características Principales

✅ **Diseño Moderno y Minimalista**
- Construido con Tailwind CSS (framework de utilidades)
- Paleta verde ecológica profesional
- Typography limpia y moderna
- Espaciado equilibrado

✅ **5 Páginas Separadas con Navegación**
1. **index.html** - Página de inicio con hero section y valores
2. **proyectos.html** - Galería de proyectos con filtros
3. **planos.html** - Servicios de planos y documentación
4. **steel-framing.html** - Información sobre construcción
5. **contacto.html** - Formulario + Google Maps

✅ **Features Profesionales**
- Botón WhatsApp flotante (siempre visible)
- Navbar responsiva con menú hamburguesa
- Google Maps integrado en contacto
- Formulario de contacto funcional
- Animaciones suaves y transiciones
- Design completamente responsive
- Imágenes placeholders de Unsplash

## 🎨 Paleta de Colores (Tailwind)

```
Eco Green (Primario):   #2D5F3F
Eco Light (Secundario):  #4A8F5E
Eco Accent (Terciario):  #7BC67D
Eco Gold (Highlights):   #D4AF37
Eco Dark (Fondo oscuro): #0F1419
```

## 📁 Estructura del Proyecto

```
CMEcoHouse/
├── index.html              (Página de inicio)
├── proyectos.html          (Galería de proyectos)
├── planos.html             (Servicios de planos)
├── steel-framing.html      (Steel Framing info)
├── contacto.html           (Formulario + Maps)
├── README.md               (Este archivo)
└── css/                    (Carpeta opcional para estilos personalizados)
```

## 🚀 Rápido Inicio

No requiere instalación. Abre cualquier archivo HTML en tu navegador:

```bash
# Abrir en navegador (macOS)
open index.html

# O arrastra el archivo a tu navegador
```

Todo está alojado en CDN:
- **Tailwind CSS**: cdn.tailwindcss.com
- **FontAwesome Icons**: cdnjs.cloudflare.com

## 🔧 Personalización

### 1. Cambiar Información de Contacto

Busca y reemplaza en **todos los archivos HTML**:

```html
<!-- Teléfono WhatsApp -->
https://wa.me/5491234567890

<!-- Teléfono general -->
+54 9 1234-5678

<!-- Email -->
info@cmecohouse.com

<!-- Instagram -->
@cm.ecohouse
```

### 2. Reemplazar Imágenes Placeholders

En cada archivo HTML, busca `images.unsplash.com` y reemplaza con tus URLs:

```html
<!-- Cambiar de: -->
<img src="https://images.unsplash.com/photo-1487415542519-e21cc028cb29?w=600&h=500&fit=crop">

<!-- A: -->
<img src="ruta/a/tu/imagen.jpg">
```

### 3. Actualizar Google Maps

En `contacto.html`, busca el iframe de Maps y reemplaza el URL:

```html
<iframe src="https://www.google.com/maps/embed?pb=YOUR_NEW_EMBED_CODE"></iframe>
```

### 4. Modificar Colores (Tailwind)

Los colores están definidos en la etiqueta `<script>` de cada página:

```javascript
<script>
    tailwind.config = {
        theme: {
            extend: {
                colors: {
                    'eco-dark': '#0F1419',
                    'eco-green': '#2D5F3F',
                    'eco-light': '#4A8F5E',
                    'eco-accent': '#7BC67D',
                    'eco-gold': '#D4AF37',
                }
            }
        }
    }
</script>
```

### 5. Cambiar Nombre/Logo

En el navbar de cada página (línea ~20):

```html
<span class="font-bold text-xl text-eco-green">CM Ecohouse</span>
<!-- Cambia "CM Ecohouse" por tu nombre -->
```

## 📱 Responsividad

El sitio es 100% responsive:
- **Desktop** (1024px+): Grid completo, navegación horizontal
- **Tablet** (768px-1023px): Grid 2 columnas, navegación adaptada
- **Mobile** (< 768px): Single column, menú hamburguesa

## 🎯 Estructura de cada página

### Componentes Comunes
Todas las páginas incluyen:
- Navbar fija con logo y menú
- Botón WhatsApp flotante
- Footer con enlaces rápidos y redes sociales
- Soporte mobile completo

### Páginas Específicas

**index.html** (Inicio)
- Hero section con llamada a acción
- 4 cards con valores
- CTA section central
- Footer

**proyectos.html** (Proyectos)
- Header destacado
- Filtros por categoría
- Grid 3 columnas de proyectos
- CTA de "Comenzar Proyecto"

**planos.html** (Planos)
- 4 servicios principales
- Sección de proceso (4 pasos)
- CTA de presupuesto

**steel-framing.html** (Steel Framing)
- Explicación del sistema
- 8 ventajas principales
- Especificaciones técnicas
- CTA para consulta

**contacto.html** (Contacto)
- Formulario de contacto
- 4 cards de información
- Google Maps
- Horarios de atención

## 💻 Compatibilidad

✅ Chrome/Edge
✅ Firefox
✅ Safari
✅ Mobile browsers
✅ Tablets

## 🔒 Performance

- Carga rápida (Tailwind optimizado)
- Imágenes responsivas
- CSS minificado (CDN)
- JavaScript mínimo
- Excelente Core Web Vitals

## 📝 Notas Importantes

1. **WhatsApp**: Actualiza el número con código de país sin símbolos
2. **Google Maps**: Genera un embed code nuevo desde Google Maps
3. **Imágenes**: Usa imágenes de alta calidad (mín 1920x1080)
4. **Textos**: Adapta todos los textos a tu realidad
5. **SEO**: Agrega meta tags en `<head>` de cada página

## 🆘 Solución de Problemas

**Los colores no se ven**
- Verifica que Tailwind CDN esté cargando
- Abre consola (F12) y busca errores

**Las imágenes no cargan**
- Verifica que las URLs sean públicas
- Intenta con una imagen diferente de Unsplash

**El menú mobile no abre**
- Verifica que JavaScript esté habilitado
- Recarga la página

## 🎓 Aprendizaje de Tailwind

Para modificar estilos más naturalmente con Tailwind, aprende las clases:
- `bg-` para fondos
- `text-` para texto
- `p-` para padding
- `m-` para margin
- `flex`, `grid` para layouts
- `hover:` para efectos

Ejemplos:
```html
<div class="bg-eco-green text-white p-8 rounded-lg">Contenido</div>
<button class="px-6 py-2 bg-eco-light hover:bg-eco-green transition">Click</button>
```

## 📞 Soporte

Para actualizaciones o cambios en el diseño, reemplaza los archivos HTML con los nuevos.

---

**Creado**: Marzo 2026  
**Versión**: 2.0 - Tailwind CSS Edition  
**Licencia**: Todos los derechos reservados por CM Ecohouse

- **Tablet**: 768px - 1199px (ajustes automáticos)
- **Mobile**: < 768px (menú hamburguesa, single column)

## 🚀 Funcionalidades JavaScript

- ✅ Menú hamburguesa para móvil
- ✅ Smooth scroll en navegación
- ✅ Validación de formulario
- ✅ Animaciones al scroll (intersection observer)
- ✅ Efecto parallax en hero
- ✅ Shadow dinámico en navbar

## 📞 Integración de Servicios

### WhatsApp
Edita en `index.html` línea ~44:
```html
<a href="https://wa.me/5491234567890" class="whatsapp-btn">
```
Reemplaza el número (sin caracteres especiales, incluyendo código país).

### Formulario de Contacto
Actualmente muestra un alert. Para enviar emails reales, integra con:
- **EmailJS** - fácil y sin backend
- **Formspree** - servicio simple
- **Tu propio backend** - Node.js, Python, etc.

## 🎯 Next Steps - Mejoras Futuras

1. **Backend para formulario**: Guardar mensajes en base de datos
2. **Galería dinámica**: CMS para proyectos
3. **Testimonios**: Sección de clientes
4. **Blog**: Artículos de arquitectura
5. **SEO**: Meta tags, schema.org
6. **Analytics**: Google Analytics o similar
7. **CMS**: Integración con Contentful, Sanity, etc.

## 💡 Tips de Optimización

**Para SEO:**
```html
<meta name="description" content="Estudio de arquitectura...">
<meta name="keywords" content="arquitectura, diseño, eco-friendly">
<meta name="author" content="CM Ecohouse">
```

**Para Performance:**
- Optimiza imágenes (WebP, lazy loading)
- Minifica CSS/JS en producción
- Usa CDN para fuentes

## 📄 Licencia

Este sitio fue creado como template moderno para CM Ecohouse.

---

**Creado**: Marzo 2026
**Versión**: 1.0
# CMEcoHouse
