# 🧠 Home Network Lab: ISP Router Reset & Limitations

## 📌 Descripción

Este proyecto documenta una experiencia práctica al intentar configurar una red hogareña desde cero tras realizar un **factory reset** en un router provisto por un ISP.

El objetivo fue entender el comportamiento real de estos dispositivos, sus limitaciones y qué tan viable es utilizarlos para aprendizaje en networking.

---

## 🎯 Objetivo

- Simular la configuración de una red desde estado inicial  
- Aplicar conceptos básicos de networking en un entorno real  
- Identificar limitaciones en equipos gestionados por ISP  
- Documentar aprendizajes y buenas prácticas  

---

## 🛠️ Entorno

- **Dispositivo:** Technicolor CGA4233TCH3  
- **Proveedor (ISP):** Personal / Fibertel  
- **Tipo de red:** Hogareña  

---

## ⚙️ Acciones realizadas

- Ejecución de **factory reset**  
- Intento de configuración completa:
  - SSID y contraseña Wi-Fi  
  - Comportamiento de red (band steering)  
  - Acceso al panel de administración  

---

## ⚠️ Problema principal

Durante la configuración se detectó que:

> El router está gestionado por el ISP, lo que limita el control del usuario.

### Observaciones:

- Acceso restringido al panel de administración  
- Cambios que no persisten  
- Presencia de **reprovisioning** automático  

---

## 🔍 Aprendizajes clave

### 🔹 ISP Router vs Personal Router

| Característica        | ISP Router        | Personal Router     |
|----------------------|------------------|---------------------|
| Configuración        | Limitada         | Control total       |
| Persistencia         | No garantizada   | Completa            |
| Aprendizaje          | Limitado         | Alto                |

👉 **Conclusión:**  
Para aprender networking de forma completa, es recomendable utilizar un router propio.

---

### 🌐 Conceptos importantes

- **Gateway:** punto de salida entre la red local e internet  
- **Band Steering:** unifica redes 2.4 GHz y 5 GHz en un solo SSID  
- **Reprovisioning:** proceso en el que el ISP aplica configuraciones automáticamente  

---

### 🔄 Impacto de un factory reset

Un **factory reset** elimina:

- Credenciales de acceso  
- Configuración Wi-Fi  
- Reglas de firewall  
- Port forwarding  
- DHCP reservations  

⚠️ Puede generar pérdida temporal de conectividad.

---

## ✅ Buenas prácticas

- Utilizar contraseñas Wi-Fi seguras  
- Configurar WPA2 o WPA3 (evitar modos legacy)  
- Desactivar WPS  
- Documentar configuraciones antes de modificarlas  

---

## 💡 Conclusiones

Este experimento permitió identificar una limitación clave:

> No todos los entornos permiten aplicar configuraciones avanzadas, especialmente cuando el dispositivo está gestionado por un ISP.

### Recomendaciones:

- Para control total:
  - Usar **bridge mode** + router propio  

- En entornos con router de ISP:
  - Optimizar configuraciones disponibles  
  - Coordinar cambios con soporte técnico  

---

## 🚀 Posibles mejoras

- Implementar **bridge mode**  
- Integrar un router propio  
- Explorar configuraciones avanzadas:
  - NAT  
  - DHCP  
  - Port forwarding  
  - Firewall rules  

---

## 🧩 Lección aprendida

> Parte del aprendizaje en IT no es solo configurar sistemas, sino entender sus limitaciones.

---

## 🔒 Nota de privacidad

Este proyecto no incluye:

- Direcciones IP  
- Direcciones MAC  
- Contraseñas  
- Información sensible  


## 👨‍💻 Autor

Proyecto realizado como práctica de aprendizaje en networking y fundamentos de infraestructura IT.  
