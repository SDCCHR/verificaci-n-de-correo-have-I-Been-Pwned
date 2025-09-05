# verificaci-n-de-correo-have-I-Been-Pwned
Este script en Python permite verificar si una dirección de correo electrónico ha estado involucrada en alguna brecha de seguridad conocida, utilizando la API pública de Have I Been Pwned.
toma una direccion de correo electronico como argumento
Usa la API de Have I Been Pwned para comprobar si esa cuenta ha sido comprometida.
Muestra un informe con los detalles de las brechas encontradas (nombre del sitio, fecha, tipo de datos expuestos, descripción, etc.).
Maneja errores comunes como claves API inválidas o falta del archivo de configuración.
requisitos:
Python 3.x
Una API Key de Have I Been Pwned
Paquete `requests`
