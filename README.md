# Catálogo de Lubricantes y Filtros Automotrices

Micro-aplicación web **estática** (un solo archivo `index.html`) para catálogos de lubricantes y filtros automotrices en Venezuela.

- ✅ Sin backend ni base de datos
- ✅ Sin dependencias de build (solo HTML + Tailwind CDN + JS puro)
- ✅ Mobile-first (pensada para celulares) con diseño responsive
- ✅ Los productos se leen desde una hoja de Google Sheets publicada como CSV

## Archivos del proyecto

- `index.html` — La aplicación (esto es lo que se despliega).
- `ejemplo-catalogo.csv` — Catálogo de ejemplo con las columnas soportadas.
- `config.js` — Archivo de configuración (nombre, whatsapp, pagoMovil, tasaPorDefecto, SHEET_CSV_URL y limiteProductos).
- `README.md` — Esta guía.

## 1) Columnas soportadas en el CSV

| Columna | Obligatorio | Uso |
|---|---|---|
| `nombre` | Sí | Nombre del producto. Aparece en la tarjeta y en el mensaje de WhatsApp. |
| `precio` | Sí | Precio en USD (número). |
| `categoria` | No | Filtrado visual. Se muestra como etiqueta en la tarjeta. |
| `marca` | No | Marca del producto. Se muestra en la tarjeta y en el mensaje de pedido. |
| `presentacion` | No | Medida/empaque (`500ml`, `1L`, `4 litros`, `Unidad`). |
| `imagen` | No | URL de imagen del producto. |
| `activo` | No | Usa `NO` para ocultar un producto. |
| `tasa` | No | Tasa BCV (Bs por 1 USD) para este producto. |

> **Ejemplo de filas:**
> ```
> Aceite Zenith 5W-40,4.50,Aceites,https://..,ZENITH,1L,SI,940.00
> Filtro LMV Opal,3.20,Filtros,https://..,LMV OPAL,Unidad,SI,940.00
> Filtro Adamant 4 litros,2.80,Filtros,https://..,ADAMANT,4 litros,SI,940.00
> Filtro ACDelco,3.80,Filtros,https://..,ACDELCO,Unidad,SI,940.00
> ```

## 2) Publicar el catálogo en Google Sheets

1. En Google Sheets: **Archivo → Compartir → Publicar en la web**.
2. En "Enlace", elige la **hoja** correcta y el formato **Valores separados por comas (.csv)**.
3. Pulsa **Publicar** y copia el enlace.
4. Pega el enlace en `config.js` > `SHEET_CSV_URL`.

## 3) Configuración del cliente

Edita `config.js` con tus datos:

```js
window.CONFIG = {
  nombre: 'Tu Tienda',
  whatsapp: '584121234567',           // SIN + ni espacios
  tasaPorDefecto: 36.50,              // 0 = usar tasa BCV real; >0 = tasa manual
  pagoMovil: {
    banco: 'Banesco (0134)',
    telefono: '0412-1234567',
    ci: 'V-12.345.678'
  },
  SHEET_CSV_URL: 'https://docs.google.com/spreadsheets/d/e/.../pub?output=csv',
  limiteProductos: 25                // tope de productos publicados; 0 = sin límite
};
```

### Límite de productos publicados

`limiteProductos` es el número máximo de productos que se publican desde el Google Sheet. Pon ahí el número que corresponda a tu plan; usa `0` para no limitar.

- `contarProductos(items)` cuenta los productos válidos leídos del CSV.
- `puedePublicar(cantidad, limite)` comprueba si esa cantidad supera el límite.
- `limitarProductos(items, limite)` devuelve como máximo `limite` productos, sin modificar la lista original.
- Se aplica en `loadData()`, después de `sanitizeProducts()` y antes de renderizar. Si la hoja tiene más productos, se publican solo los primeros y aparece un aviso ámbar con el total del sheet y el límite.
- ⚠️ La app es estática y solo **lee** el CSV: puede contar y recortar lo que muestra, pero **no puede impedir** que editen el Google Sheet ni que se agreguen filas allí. Para bloquear la hoja haría falta un Google Apps Script (`onEdit`/`onChange`) o un backend que controle las escrituras.

## 4) Probar en local

```bash
python3 -m http.server 8000  # Opción A (Python)
# ó
npx serve .                    # Opción B (Node)
```

Luego abre: `http://localhost:8000`

## 5) Desplegar en GitHub Pages

URL: `https://carloszapatadev95.github.io/catalogo-lubricantes/`

1. En GitHub Pages: **Settings → Pages → Source**, elige `main` / `/ (root)`.

## 6) Características clave

- **Límite de publicación**: `limiteProductos` en `config.js` controla cuántos productos del sheet se publican.
- **Buscador** por nombre, marca o presentación.
- **Categorías** filtrables.
- **Carrito** persistente: ítems, subtotales USD/Bs, botón flotante para enviar por WhatsApp.
- **Copiar Pago Móvil**: muestra Banco, Teléfono y CI/RIF.
- **Envío por WhatsApp**: mensaje limpio con producto, cantidad, subtotales, tasa usada.

---

> Hecho para ser simple, rápido y fácil de mantener.