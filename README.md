# TP1 — Seguridad (UTN)

Trabajo práctico de la materia **Seguridad en los Sistemas de Información**. Consiste en diseñar y
configurar en **Cisco Packet Tracer** una red corporativa con equipo perimetral, salida a
**Internet**, tres **VLANs** internas (Administración, Sistemas, Usuarios) y una **DMZ** con un
servidor web, aplicando **ACLs con mínimo privilegio**.

El entregable de red se construyó **desde cero** en el archivo **`RESOLUCION.pkt`**.

## Topología final

```
        INTERNET (nube) ── DSL ── PC-EXT 100.100.100.2/30 (cliente externo de prueba)
            |
        Router ISP  200.10.10.1/30 · 100.100.100.1/30
            | (outside 200.10.10.2/30, NAT estático uno a uno hacia el WEB-SERVER)
      Router 4331 ───────── dmz 192.168.40.1/24 ── SW-DMZ ── WEB-SERVER 192.168.40.10/24
     (R-PERIMETRO)
            | (subinterfaces 802.1Q, trunk a SW-LAN)
          SW-LAN
        /   |   \
   VLAN10 VLAN20 VLAN30
   ADMIN  SISTEMAS USUARIOS
```

*(El equipo perimetral es un Router Cisco 4331 y no la ASA 5505 de la imagen de la consigna: ver
la [aclaración al pie](#aclaración-por-qué-router-4331-y-no-asa-5505).)*

| Segmento | VLAN | Red / Máscara | Gateway | Host de prueba |
|---|---|---|---|---|
| Administración | 10 | 192.168.10.0 /24 | 192.168.10.1 | PC-ADM1 .10.10 |
| Sistemas | 20 | 192.168.20.0 /24 | 192.168.20.1 | PC-SIS1 .20.10 · SW-LAN (gestión) .20.2 |
| Usuarios | 30 | 192.168.30.0 /24 | 192.168.30.1 | PC-USR1 .30.10 |
| DMZ | — | 192.168.40.0 /24 | 192.168.40.1 | WEB-SERVER .40.10 · SW-DMZ (gestión) .40.2 |
| WAN | — | 200.10.10.0 /30 | ISP .1 / Router 4331 .2 | — |
| Internet (prueba) | — | 100.100.100.0 /30 | ISP .1 | PC-EXT .2 |

## Consignas del TP (resumen)
1. Armar la red en Packet Tracer como en la imagen de la consigna.
2. Configurar IP, máscara y default gateway en todos los equipos (incluidos los de red).
3. Configurar la comunicación entre VLANs.
4. Crear ACLs con mínimo privilegio: Administración (HTTPS+FTP), Usuarios (solo HTTPS),
   Sistemas (HTTPS+HTTP+FTP+SSH+ICMP + acceso a redes de Usuarios y Admin), Externos (HTTPS+FTP).
5. Analizar la topología y proponer dispositivos de seguridad adicionales (justificado).

**Entrega:** informe PDF (con capturas de accesos permitidos/bloqueados) + `RESOLUCION.pkt`,
comprimidos en `TP1_SSI_TiseraAgustin.zip`.

## Cómo está organizado el desarrollo
El trabajo se hizo en **6 fases**. El plan está en **[`PLAN_FASES.md`](PLAN_FASES.md)** y el paso
a paso (GUI + CLI) de todas las fases en **[`INSTRUCTIVO.md`](INSTRUCTIVO.md)**.

1. ✅ **Fase 1** — Topología física + direccionamiento (consignas 1 y 2).
2. ✅ **Fase 2** — Migración a Router 4331 + inter-VLAN (consigna 3).
3. ✅ **Fase 3** — Salida a Internet + publicación de la DMZ por NAT.
4. ✅ **Fase 4** — ACLs con mínimo privilegio (consigna 4).
5. ✅ **Fase 5** — Análisis de dispositivos de seguridad adicionales (consigna 5): IDS/IPS y
   firewall stateful, en `ANALISIS_SEGURIDAD.md`.
6. ✅ **Fase 6** — Pruebas con capturas, informe PDF y entrega.

## Archivos del repositorio
| Archivo | Qué es |
|---|---|
| `CONSIGNA.pdf` | Consigna original de la cátedra. |
| `PLAN_FASES.md` | Plan maestro: fases, inventario, direccionamiento, matriz de ACLs, riesgos. |
| `INSTRUCTIVO.md` | Instructivo único, fase por fase (Fase 1 a 6): configuración, pruebas, informe y entrega. |
| `ANALISIS_SEGURIDAD.md` | Análisis de la consigna 5 (dispositivos de seguridad adicionales). |
| `GUIA_ESTUDIO_COMANDOS.pdf` | Guía de estudio de todos los comandos Cisco usados en el TP. |
| `capturas/` | Capturas de las pruebas y del router usadas en el informe. |
| `RESOLUCION.pkt` | La red de Packet Tracer, completa y configurada. |

## Nota sobre los archivos `.pkt`
Los archivos de Packet Tracer están **cifrados** (no son texto plano), por lo que se abren
únicamente con Packet Tracer.

---

## Aclaración: por qué Router 4331 y no ASA 5505

La imagen de la consigna muestra una **ASA 5505** como firewall. Se empezó con ese equipo, pero en
la Fase 1 apareció un límite que no tenía solución con configuración:

- **El problema:** la ASA 5505 de Packet Tracer viene con licencia **Base**, que permite como
  máximo **3 interfaces con nombre** (`nameif`) en todo el equipo. Esta red necesita **5**:
  `outside`, `dmz` y una por cada VLAN (10, 20 y 30). Al configurar `dmz` el equipo tiró
  `This license does not allow configuring more than 2 interfaces with nameif`. Es un límite de
  fábrica, no un error de configuración, y no se resuelve aunque las 3 VLANs lleguen por un solo
  cable trunk: cada VLAN igual necesita su propia interfaz.
- **La solución:** la consigna lista el equipo como **"1 Router Cisco 4331 / Firewall ASA"**, así
  que se usó la otra opción permitida. El Router 4331 no tiene ese límite: cada VLAN es una
  subinterfaz 802.1Q sobre un mismo puerto trunk (*router-on-a-stick*).
- **Lo que se resigna:** un router con ACLs no es un firewall dedicado. No bloquea por defecto
  entre interfaces (todo el control queda en las ACLs), **no tiene estado** (hubo que permitir a
  mano las respuestas con `established` y `echo-reply`) y no entiende protocolos como FTP (el modo
  pasivo queda bloqueado). Justamente por eso el análisis de la consigna 5 propone sumar un
  firewall stateful dedicado.
