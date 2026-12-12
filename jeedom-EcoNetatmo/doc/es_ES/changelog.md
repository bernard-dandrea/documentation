# Registro de cambios del complemento EcoNetatmo

# 12/12/2026

- Se ha corregido un error que impedía las actualizaciones (gracias a kvb14)

# 22/11/2026

- traducción del complemento y de la documentación a en_US, es_ES, de_DE, it_IT, pt_PT
- mejora de los mensajes en los registros
- cifrado de los códigos de acceso en la base de datos
- cambio a Vanilla JS
- limpieza del código y optimizaciones
- simplificación de la gestión de la documentación en GitHub

# 26/07/2026

- Posibilidad de configurar un cron independiente en el motor de tareas

# 07/11/2025

- Corrección de un problema en PHP 8 al renovar los tokens
- Corrección para eliminar el aviso de PHP durante la sincronización
- Traslado de la documentación a un repositorio de GitHub independiente para poder actualizarla sin que ello implique una actualización del complemento
- Comprobación del funcionamiento del complemento en Debian 12 Jeedom 4.5
  
# 09/09/2025

- Corrección de las direcciones de Internet de Netamo (sustituir .net por .com): seguramente habrá que volver a generar los tokens para restablecer la comunicación

# 20/05/2025

- Modificación de la biblioteca de acceso a Netatmo tras un problema que impedía la recuperación de datos

# 07/11/2024

- Conversión de los métodos cron a estáticos para evitar errores en PHP 8

# 25/02/2024

- Actualización de la documentación

# 21/07/2023

- Eliminación del parámetro «scope» al actualizar el token

# 20/07/2023

- Modificación para gestionar la autenticación mediante authorization_code (véase la documentación)

# 26/05/2023

- Eliminar el enlace de PayPal
- Modificación de los enlaces a la documentación de GitHub
- Se han añadido enlaces a la documentación beta

# 25/05/2023

- Carga inicial
