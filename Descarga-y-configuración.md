- Abrimos un terminal.
- Clonamos el repositorio en un directorio a elección: `git clone https://github.com/robrui/meli-example.git`
- Entramos a la carpeta que descargó del repositorio: `cd meli-example`
- Corremos el servidor:
  - Ingresamos al directorio del servidor: `cd server`
  - Instalamos sus dependencias: `npm install`
  - Lo corremos, pudiendo hacerlo de dos modos (ejecutar el que sea necesario):
    - Debug: `DEBUG=server:* npm start`
    - Productivo: `npm start`
    
    Ahora podés probar con las URL anteriores que devuelve un JSON de acuerdo a lo requerido. Si la URL no es válida por alguna razón, devolverá un JSON que tendrá los siguientes campos:
      - `stat`: Código de error (p. ej. 404 o 500).
      - `msg`: Mensaje describiendo el error.
      
- Corremos el cliente:
  - Abrimos otro terminal, ya que en la anterior está corriendo el servicio y no debe parar.
  - Ingresamos al directorio del cliente: `cd client`
  - Instalamos las dependencias: 
    - Node Package Manager: `npm install`
    - Bower: `bower install`
    
    Es necesario correr ambos comandos para que la aplicación funcione correctamente.
  - Lo corremos, y podemos hacerlo de dos modos como para el caso anterior (ejecutar el que sea necesario):
    - Debug: `DEBUG=client:* npm start`
    - Productivo: `npm start`
    
¡Listo! Ya se pueden enviar mensajes entre ambas aplicaciones.