# Trabajo-micro

Microservicio en Node.js + Express conectado a PostgreSQL (Railway).

## 1. Crear la base de datos en Railway

1. Entra a tu proyecto de Railway.
2. Selecciona `New` -> `Database` -> `PostgreSQL`.
3. Railway crea la base de datos y expone `DATABASE_URL`.

## 2. Instalar dependencias

Si no las tienes aún:

```bash
npm install
```

## 3. Variables de entorno

Este servicio usa:

- `DATABASE_URL`: URL de conexión PostgreSQL que entrega Railway.
- `PORT`: opcional, Railway la inyecta automáticamente en producción.

## 4. Ejecutar local

```bash
npm start
```

Servidor en `http://localhost:3000`.

## 5. Rutas disponibles

- `GET /` -> estado general del microservicio.
- `GET /salud` -> health check.
- `POST /productos` -> inserta producto.
- `GET /productos` -> lista productos.

Ejemplo de inserción:

```bash
curl -X POST http://localhost:3000/productos \
	-H "Content-Type: application/json" \
	-d '{"nombre":"Producto 1","precio":9500}'
```

Consulta productos:

```bash
curl http://localhost:3000/productos
```

## 6. Subir cambios a GitHub

Tu rama actual es `main`, así que usa:

```bash
git add .
git commit -m "conecto postgresql y agrego rutas productos"
git push origin main
```

## 7. Probar en Railway

Con Thunder Client o Postman:

- `POST https://tu-dominio.up.railway.app/productos`
- Body JSON:

```json
{
	"nombre": "Producto 1",
	"precio": 9500
}
```

Luego consulta:

- `GET https://tu-dominio.up.railway.app/productos`