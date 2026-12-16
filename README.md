# Mi tienda: precios de la feria

App web (se instala en el celular) para consultar los precios del puesto: buscar por nombre, código de barras o foto, y ver el precio en Bs por unidad, cuarta, media y docena. Funciona sin internet una vez abierta.

- `index.html`: la app.
- `precios.json`: la lista oficial de precios. Cada celular la descarga sola cuando hay internet. Al cambiarla, sube el campo `version`.
- `sw.js`: permite usarla sin conexión.
