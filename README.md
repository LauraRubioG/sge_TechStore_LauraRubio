# Práctica Tema 8 · Odoo: Punto de Venta y Fabricación (TechStore - Rubio)

**Alumna:** Laura Rubio Gallardo  
**Compañía en Odoo:** `TechStore - Rubio`

---

## Capturas de la práctica

### 1. Productos importados en el PdV

* **Prueba de importación del CSV:**
  ![Prueba de importación de productos](Capturas/00_prueba_importancion_productsos.png)

* **Productos importados disponibles en el PdV:**
  ![Productos importados en el PdV](Capturas/01_productos_importados_pdv.png)

---

### 2. Ticket de la devolución

* **Venta registrada en efectivo (2 ratones inalámbricos y 1 teclado mecánico):**
  ![Venta registrada en efectivo](Capturas/02_venta_registrada_efectivo.png)

* **Ticket de devolución de 1 ratón inalámbrico desde el frontend del PdV:**
  ![Ticket de la devolución](Capturas/03_ticket_devolucion.png)

---

### 3. Sesión del PdV cerrada

* **Cierre y arqueo de caja:**
  ![Cierre de caja](Capturas/04_cierre_de_caja.png)

* **Sesión del PdV cerrada:**
  ![Sesión del PdV cerrada](Capturas/05_sesion_pdv_cerrada.png)

---

### 4. LdM del PC Oficina con su ruta (`Montaje PC`)

* **Lista de materiales — Componentes:**
  ![LdM del PC Oficina - Componentes](Capturas/06a_ldm_componentes.png)

* **Lista de materiales — Operaciones y centros de trabajo (`Montaje PC`):**
  ![LdM del PC Oficina - Operaciones](Capturas/06b_ldm_operaciones.png)

* **Detalle de operación 1 — Montaje hardware (`Taller Hardware`, 30 min):**
  ![Operación Montaje hardware](Capturas/06b1_operaciones_hardware.png)

* **Detalle de operación 2 — Instalación software (`Taller Software`, 15 min):**
  ![Operación Instalación software](Capturas/06b2_operaciones_software.png)

---

### 5. Orden de producción en estado Hecho

![Orden de producción en estado Hecho](Capturas/07_orden_produccion_hecho.png)

---

### 6. Informe Estructura y costo

![Informe Estructura y costo](Capturas/08_estructura_costo.png)

---

## Parte C · Preguntas de reflexión

1. **¿Por qué la devolución se hace en el frontend del PdV y no en el backend?**  
   Porque el frontend está conectado directamente con la sesión de caja que tenemos abierta en ese momento. Al hacerla desde ahí, se genera el ticket negativo, se descuenta automáticamente el dinero que le devolvemos al cliente del arqueo de caja y se actualiza el stock al instante sin descuadrar el cierre de sesión.

2. **Si faltan componentes para fabricar, ¿qué módulos intervienen hasta tener el PC a la venta en la tienda?**  
   Primero interviene **Compras** para pedir los componentes que nos faltan a los proveedores, y después **Inventario** para recepcionar la mercancía y darles entrada en el almacén. Con el stock disponible, entra **Fabricación** para montar el PC según su LdM y órdenes de trabajo, y por último **Inventario** y **Punto de venta (PdV)** para dejarlo en stock y venderlo en tienda.

3. **¿Qué aporta usar una ruta con centros de trabajo frente a fabricar sin ruta?**  
   Permite dividir la fabricación en fases ordenadas y asignar cada tarea a un taller concreto con su tiempo estimado. De esta forma podemos controlar el avance de cada operación y calcular automáticamente el coste real de mano de obra según el coste por hora de cada centro, sumándolo al coste final del producto.