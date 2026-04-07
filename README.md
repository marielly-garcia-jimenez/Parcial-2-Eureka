# 📡 Eureka Server - Registro y Descubrimiento

Este microservicio es el **corazón dinámico** del ecosistema. Proporciona un directorio en tiempo real de todos los servicios activos en la red.

---

## 🛠️ Función Principal
Eureka Server permite que los microservicios se localicen entre sí mediante nombres lógicos (IDs de aplicación) en lugar de direcciones IP estáticas, facilitando el escalado horizontal.

- **Tecnología:** Spring Cloud Netflix Eureka.
- **Puerto de Operación:** `8761`
- **Registro Automático:** Configurado para recibir "heartbeats" de los clientes.

---

## 🖥️ Dashboard de Eureka
Una vez que el sistema esté levantado, puedes monitorear el estado de salud de toda la red en:

👉 [**http://localhost:8761**](http://localhost:8761)

Aquí verás:
- Instancias registradas (`UP` / `DOWN`).
- Uso de memoria por nodo.
- Metadata de red.

---

## 🔗 Ecosistema Completo
Este es un componente de un sistema mayor. Para ver el despliegue completo, visita el repositorio de [Infraestructura y Guías](https://github.com/marielly-garcia-jimenez/Infraestructura-Examen).

---
<p align="center"> Parte del Sistema de Microservicios - 2026 </p>
