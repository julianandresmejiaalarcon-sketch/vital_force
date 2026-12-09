# vital_force
landing page vital force pasarela de enlace a whatsapp para ventas
# 🦅 Vital Force — Landing Page Oficial

Landing page interactiva de alto impacto visual diseñada para **Vital Force Shilajit**, una resina mineral pura recolectada en alta montaña. El proyecto combina una estética de lujo en tonos negro y dorado metálico con animaciones reactivas al desplazamiento (*scroll*) y diseño totalmente adaptable (*responsive*).

---

# Características Principales

* **Estética Negro & Oro Metálico:** Paleta oscura con tipografía y acentos en degradado dorado (`linear-gradient` con `background-clip: text`).
* **Emblema Interactivo al Hacer Scroll:**
  * Iluminación progresiva de los ojos del águila dorada con transición suave de amarillo (`rgb(255, 215, 0)`) a rojo intenso (`rgb(255, 25, 0)`).
  * Indicador dinámico de **Intensidad de Energía (`0%` – `100%`)** sincronizado con el recorrido vertical de la pantalla.
  * Posicionamiento responsivo basado en porcentajes sobre la imagen principal (`eagle_imponente.jpeg`).
* **Navegación & Redes Sociales:** Barra superior fija con enlaces directos a **Instagram**, **Facebook** y **TikTok** con íconos SVG personalizados y efectos `hover` luminosos.
* **Diseño Responsive (Mobile-First Ready):** Adaptado desde pantallas de escritorio hasta dispositivos compactos (`340px`), reorganizando la barra superior y las tarjetas de producto automáticamente.
* **Integración Directa de Conversión:** Botones de llamada a la acción (*Comprar Ahora* / *Más Información*) listos para conectar con WhatsApp Business.

---

## 📁 Estructura del Proyecto

```text
vital-force-landing/
├── assets/
│   ├── eagle_imponente.jpeg    # Imagen principal del águila dorada (sección interactiva)
│   ├── eagle_vita_force.jpeg   # Logotipo circular de la marca
│   ├── product_v_f.jpeg        # Fotografía del producto principal
│   └── product_v.jpeg          # Fotografía complementaria del producto
├── index.html                  # Estructura HTML, estilos CSS embebidos y lógica JS
└── README.md                   # Documentación del reposito



## 🌐 Publicación en GitHub Pages

Para desplegar la página de forma gratuita desde GitHub:

1. Sube los archivos del proyecto (`index.html`, `README.md` y la carpeta `assets/`) a tu repositorio en GitHub.
2. Ve a **Settings** (Configuración) > **Pages**.
3. En la sección **Build and deployment**, selecciona **Deploy from a branch**.
4. Elige la rama `main` y la carpeta `/ (root)`, luego haz clic en **Save**.
5. En unos minutos tu landing page estará disponible en `https://tu-usuario.github.io/vital-force-landing/`.

---

## ⚙️ Personalización Rápida

* **Enlaces de Redes Sociales:** Edita las URLs dentro de `<nav class="nav-links">` en `index.html` (actualiza el enlace de TikTok `@tu_usuario` cuando tengas el perfil definitivo).
* **Número de WhatsApp:** Busca el comentario `<!-- Reemplaza 573000000000 por tu número real de WhatsApp -->` en `index.html` y coloca el número oficial con código de país.
* **Velocidad del Efecto en los Ojos:** En la función `iluminarOjosAlScroll()` dentro de `<script>`, ajusta el multiplicador de `rect.height` en `distanciaTotal` para acelerar o suavizar el recorrido del scroll.

---

## 📄 Licencia

Este proyecto es propiedad de **Vital Force**. Todos los derechos reservados.
