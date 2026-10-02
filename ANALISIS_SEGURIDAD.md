# Análisis de seguridad adicional — Consigna 5

> Consigna: *"Analice la topología de red. Si usted fuese el responsable de seguridad de la
> empresa, ¿qué dispositivo o dispositivos de seguridad adicionales incorporaría a la
> infraestructura? Indique dónde los ubicaría, qué función cumplirían y justifique técnicamente su
> elección."*

Este es un análisis **escrito**: nada de esto se implementa en `RESOLUCION.pkt`. Es el mismo
contenido de la sección 5 del informe, y las dos propuestas salen del material de la cátedra
(IDS/IPS y tipos de firewall, módulo 3 del resumen de la materia).

**Propuesta:** un **IDS/IPS** frente a la DMZ y un **firewall dedicado con inspección de estado
(stateful)** en el perímetro. Cada uno cubre un límite concreto del diseño actual.

## Punto de partida: qué protege (y qué no) lo que ya tenemos

El router del firewall filtra con **ACLs**: decide según IP de origen, IP de destino y puerto
(capas 3 y 4). Nunca inspecciona el **contenido** del paquete. Un ataque que viaje por un puerto
permitido (por ejemplo, un intento de explotar el servidor web por HTTPS, puerto 443) pasa igual,
porque para la ACL es tráfico válido.

Además, las ACLs **no tienen estado**: evalúan cada paquete por separado y no recuerdan las
conexiones. En este TP eso se notó dos veces:
- Hubo que agregar a mano reglas de vuelta (`established` y `echo-reply`) para que las respuestas
  de Administración y Usuarios llegaran a Sistemas.
- El FTP en modo pasivo quedaba bloqueado, porque usa puertos que la ACL no conoce.

---

## 1. IDS/IPS — inspección de contenido en la DMZ

- **Qué es:** un IDS (*Intrusion Detection System*) analiza el contenido del tráfico y lo compara
  con patrones de ataques conocidos; si detecta algo, alerta. Un IPS (*Intrusion Prevention
  System*) además corta ese tráfico en el momento. La ACL mira el "sobre" (origen, destino,
  puerto); el IDS/IPS mira el "contenido de la carta".
- **Dónde:** en línea entre la interfaz DMZ del router del firewall (`GigabitEthernet0/0/1`) y
  SW-DMZ, justo antes del WEB-SERVER. Por ahí pasa todo el tráfico hacia el servidor, incluido el
  que llega desde Internet por NAT: es el segmento más expuesto de la red.
- **Función:** analiza el tráfico HTTPS, HTTP y FTP que las ACLs ya dejaron pasar y detecta o
  bloquea ataques a nivel aplicación.
- **Justificación:** las ACLs son necesarias pero no suficientes. Cualquier tráfico por un puerto
  permitido (443, 80, 21) entra, sea legítimo o malicioso. El IDS/IPS agrega la inspección de
  contenido justo en el único segmento alcanzable desde Internet.

## 2. Firewall con inspección de estado (stateful)

- **Qué es:** un firewall que monitorea el estado de las conexiones y el contexto de los paquetes.
  Recuerda qué conexiones se iniciaron, deja volver solo sus respuestas y bloquea los paquetes
  inesperados.
- **Dónde:** como equipo dedicado entre el Router ISP y la red, con una interfaz por zona
  (outside, DMZ y LAN), es decir, un firewall *multi-homed*. El Router 4331 queda solo para
  enrutar entre las VLANs.
- **Función:** aplica una política restrictiva (todo denegado salvo lo permitido) por zona y deja
  pasar las respuestas a conexiones ya establecidas sin reglas de vuelta escritas a mano. También
  sigue la negociación de puertos de protocolos como FTP.
- **Justificación:** el router actual funciona como firewall de **filtrado de paquetes**, que
  evalúa IP, puerto y protocolo de cada paquete por separado. Sus limitaciones aparecieron en este
  mismo TP: las reglas de vuelta manuales y el FTP pasivo bloqueado. Un firewall stateful elimina
  esas reglas, reduce errores de configuración y descarta paquetes que no pertenecen a ninguna
  conexión iniciada. Es el rol que habría cumplido la ASA 5505 de la consigna con una licencia que
  admitiera las 5 interfaces (ver la aclaración al pie del `README.md`).

---

## Resumen

| Dispositivo | Ubicación | Límite que cubre |
|---|---|---|
| IDS/IPS | En línea entre el router del firewall (DMZ) y SW-DMZ | Las ACLs no inspeccionan contenido: un ataque por un puerto permitido pasa igual |
| Firewall stateful | Equipo dedicado entre el Router ISP y la red (outside, DMZ y LAN) | Las ACLs no tienen estado: reglas de vuelta manuales y FTP pasivo bloqueado |
