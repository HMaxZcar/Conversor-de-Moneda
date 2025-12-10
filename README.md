# Conversor de Monedas 💵💱💶

Proyecto desarrollado como parte del Challenge Conversor de Monedas de Alura Latam en colaboración con Oracle, dentro del programa ONE (Oracle Next Education) en la ruta de especialización Back-End.

## Descripción 📝

Este proyecto es un conversor de monedas en Java que permite transformar valores entre distintas divisas utilizando una API de tasas de cambio en tiempo real.

El programa realiza solicitudes a la API, interpreta la respuesta en formato JSON, filtra las monedas de interés y muestra resultados claros al usuario.

Además, cuenta con un historial de conversiones que incluye la fecha y hora de cada consulta, permitiendo revisar registros anteriores fácilmente.

## Características principales ✨ 

✔ Conversión entre múltiples monedas.

✔ Consumo de API en tiempo real.

✔ Procesamiento de datos JSON mediante Gson.

✔ Historial de consultas almacenado localmente.

✔ Menú interactivo por consola.

✔ Código organizado en clases para fácil mantenimiento.

## Tecnologías Utilizadas 💻

- **Lenguaje de Programación:** Java
- **API de Tasas de Cambio:** Se utilizó una API de tasas de cambio en tiempo real para obtener las tasas de conversión entre diferentes divisas.
- **Biblioteca Gson:** Gson se empleó para analizar la respuesta JSON de la API y convertirla en objetos Java para su manipulación.
- **Control de Versiones:** Git/GitHub se usaron para el control de versiones.
- **Entorno de Desarrollo Integrado (IDE):** IntelliJ IDEA fue el entorno de desarrollo utilizado para escribir, depurar y ejecutar el código Java.

## Clases y Funcionalidades 🧩

### Calculos.java

Contiene la lógica de negocio para realizar conversiones. Maneja el almacenamiento de valores, la operación matemática y la generación de mensajes de respuesta.

### ConsultaConversion.java

Se encarga de realizar las solicitudes HTTP a la API externa y obtener las tasas de cambio necesarias.

### GeneradorDeArchivos.java

Gestiona la creación y escritura de archivos para almacenar el historial de conversiones.

### Principal.java

Punto de entrada del programa. Presenta el menú, gestiona la interacción con el usuario y coordina las operaciones de conversión.

## 👨‍💻 Desarrollado por
- Hubert Maxwell Zavaleta Carrillo

## Instrucciones de Uso 🚀

1. Clona este repositorio en tu máquina local(git clone <url-del-repo>).
2. Abre el proyecto en IntelliJ IDEA o en cualquier IDE compatible con Java.
3. Ejecuta la clase Principal.java.
4. Sigue las instrucciones en consola para realizar tus conversiones.
