🛍️ StyleShop — E-commerce Full Stack
StyleShop es una aplicación web de comercio electrónico desarrollada como proyecto académico, que integra un frontend moderno con Angular y un backend robusto en Django REST Framework.

El objetivo principal del proyecto es simular una tienda online completa, permitiendo a los usuarios registrarse, iniciar sesión (incluyendo autenticación con Google), gestionar su carrito de compras y realizar procesos de checkout, aplicando buenas prácticas de desarrollo Full Stack.

La aplicación implementa un sistema de autenticación basado en JWT (JSON Web Tokens), utilizando access y refresh tokens para mantener sesiones seguras y persistentes. Además, se incorporan mecanismos avanzados como verificación por OTP, recuperación de contraseña y blacklist de tokens para garantizar mayor seguridad.

Entre sus principales funcionalidades se incluyen:

🔐 Registro y autenticación de usuarios (JWT + Google OAuth)

🛒 Gestión de carrito de compras

📦 Listado de productos

💳 Flujo de checkout con integración de pagos (simulada/ARCA)

🔁 Manejo de sesiones con refresh token

🚫 Logout seguro mediante blacklist de tokens

Este proyecto busca no solo cubrir funcionalidades típicas de un e-commerce, sino también profundizar en la arquitectura, seguridad y comunicación entre frontend y backend en aplicaciones modernas.