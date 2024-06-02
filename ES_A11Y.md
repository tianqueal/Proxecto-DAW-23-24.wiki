# Accesibilidad

## Descripción del Proyecto

Este proyecto tiene como objetivo proporcionar una plataforma accesible y fácil de usar para la gestión y publicación de notas. Se ha diseñado con un enfoque en la accesibilidad y las buenas prácticas de desarrollo web. Las características clave incluyen:

- **Colores Adecuados**: Se han seleccionado paletas de colores que aseguran un buen contraste y legibilidad, cumpliendo con las normas WCAG AA para accesibilidad.
- **Diseño Responsivo y Adaptativo**: La interfaz está diseñada para adaptarse a cualquier tamaño de pantalla, desde dispositivos móviles hasta monitores de escritorio. Se han utilizado técnicas de diseño responsive para asegurar una experiencia de usuario consistente en todos los dispositivos.
- **Compatibilidad con Navegadores Modernos**: La aplicación está optimizada para funcionar en todos los navegadores web modernos, sin requerir configuraciones especiales o plugins adicionales.
- **Cumplimiento de WCAG AA**: La aplicación sigue las directrices de accesibilidad WCAG AA, asegurando que los contenidos sean accesibles para usuarios con diversas discapacidades.
- **Buenas Prácticas de Desarrollo Web**: Se han seguido las mejores prácticas en el desarrollo web, incluyendo el uso de HTML semántico, ARIA roles, y pruebas de accesibilidad y manuales.
- **Modo Oscuro**: Se ha implementado un modo oscuro para mejorar la experiencia de lectura en ambientes con poca luz, aunque algunos aspectos aún están en desarrollo.
- **Soporte i18n**: La API del proyecto incluye soporte para internacionalización (i18n), actualmente aceptando dos idiomas: inglés y español. Esto permite que la interfaz sea accesible para una audiencia más amplia, facilitando el uso de la plataforma por parte de usuarios que hablan diferentes idiomas.

La única condición para utilizar esta aplicación es contar con un dispositivo que tenga un navegador web moderno, lo que permite a una amplia gama de usuarios acceder y utilizar la plataforma sin problemas.

## Problemas Encontrados

### Editor.js: Label Faltante en el Buscador de Cambio de Bloques

<img width="1512" alt="image" src="https://github.com/tianqueal/Proxecto-DAW-Borrador/assets/132884719/ac19bb83-070e-49ea-b331-9d70d6285167">

No es posible asignar de manera convencional el elemento 'label' faltante en esta revisión de accesibilidad debido a que esta parte del código lo implementa la librería Editor.js. Esta limitación afecta la accesibilidad del buscador de cambio de bloques.

### Modo Oscuro Aún sin Completar

Debido al tiempo limitado, algunos contrastes de colores en el modo oscuro de la página no cumplen con la normativa mínima establecida en el proyecto: WCAG AA. Esto será corregido en futuras actualizaciones para asegurar una experiencia de usuario óptima en todas las condiciones de visualización.

