# Proyecto de Validación de API: Creación de Usuarios 🚀

Este proyecto forma parte del set de pruebas para la plataforma Urban Grocers. Se centra en la validación del endpoint de creación de usuarios, asegurando que la lógica de negocio se cumpla tanto en el servidor como en la persistencia de los datos en la base de datos (backend).

# 🛠️ Tecnologías Utilizadas
Lenguaje: Python 3.x

Librerías: requests (para peticiones HTTP), pytest (framework de pruebas)

Entorno: PyCharm / Terminal

# 📋 Descripción del Proyecto
El objetivo es verificar que el sistema maneje correctamente la creación de cuentas de usuario, validando específicamente el campo firstName bajo diversas condiciones (clases de equivalencia y valores límite). Las pruebas aseguran que:

El servidor responda con los códigos de estado correctos (201 Created para casos positivos, 400 Bad Request para negativos).

Se genere un authToken válido.

El usuario sea registrado correctamente en la tabla de la base de datos (user_model.csv).

# 📁 Estructura del Repositorio
configuration.py: Contiene la URL base del servidor y las rutas (endpoints) de la API.

data.py: Almacena los cuerpos de solicitud (payloads) y encabezados (headers) necesarios para las pruebas.

sender_stand_request.py: Contiene las funciones que ejecutan las solicitudes POST y GET utilizando la librería requests.

create_user_test.py: Archivo principal que contiene los test cases automatizados y las funciones de aserción (positive_assert y negative_assert).

# 🧪 Escenarios de Prueba (Test Plan)

<img width="755" height="493" alt="image" src="https://github.com/user-attachments/assets/2c6223fd-0a85-4af5-ab65-d9c6d023c3c7" />

# 📈 Logros Técnicos
Verificación de Backend: No solo se valida la respuesta de la API, sino que se consulta la tabla de recursos del servidor para confirmar la persistencia real de los datos.

Modularización: Separación clara entre configuración, datos de prueba y lógica de peticiones para facilitar el mantenimiento del framework.
