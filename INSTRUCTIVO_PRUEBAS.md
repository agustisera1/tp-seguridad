# Instructivo de pruebas y capturas — Fase 6

Batería de pruebas end-to-end para juntar la evidencia que pide el punto 4 de `CONSIGNA.pdf`:
*"Realizar un informe en PDF con capturas que permitan comprobar el funcionamiento de las
políticas de seguridad implementadas, incluyendo ejemplos de accesos permitidos y bloqueados (por
ejemplo, HTTPS/FTP permitidos y HTTP bloqueado)."*

No configura nada nuevo: todo lo que se prueba acá ya quedó implementado y confirmado en Fases
1-4 (ver `EJECUCION.md`). Esto es solo **ejecutar + capturar pantalla** para el informe final.

Marcá cada casillero a medida que sacás la captura correspondiente.

## Antes de arrancar

- [ ] Archivo `descarga.txt` creado en **WEB-SERVER** (Desktop → Text Editor → Save), para poder
      probar la descarga por FTP.
- [ ] Archivo `subida.txt` creado en **PC-EXT** (Desktop → Text Editor → Save), para poder probar
      la subida por FTP.

## Administración (VLAN10) — HTTPS + FTP para descargar

| # | Prueba | Desde | Comando / pasos | Capturar | Resultado esperado |
|---|---|---|---|---|---|
| 1 | HTTPS permitido | PC-ADM1 | Web Browser → `https://192.168.40.10` | La página cargada | Carga OK |
| 2 | FTP permitido (descarga) | PC-ADM1 | Command Prompt → `ftp 192.168.40.10`, login, `dir`, `get descarga.txt`, `quit` *(si tarda/cuelga, `passive` para pasar a modo activo antes del `dir`)* | La sesión completa en el Command Prompt, con el `Transfer complete` | Baja el archivo OK |
| 3 | HTTP bloqueado | PC-ADM1 | Web Browser → `http://192.168.40.10` | El error / timeout del navegador | Falla |

- [ ] Prueba 1
- [ ] Prueba 2
- [ ] Prueba 3

## Usuarios (VLAN30) — solo HTTPS

| # | Prueba | Desde | Comando / pasos | Capturar | Resultado esperado |
|---|---|---|---|---|---|
| 4 | HTTPS permitido | PC-USR1 | Web Browser → `https://192.168.40.10` | La página cargada | Carga OK |
| 5 | HTTP bloqueado | PC-USR1 | Web Browser → `http://192.168.40.10` | El error / timeout | Falla |
| 6 | FTP bloqueado | PC-USR1 | Command Prompt → `ftp 192.168.40.10` | El intento de conexión sin respuesta | No conecta |

- [ ] Prueba 4
- [ ] Prueba 5
- [ ] Prueba 6

## Sistemas (VLAN20) — HTTPS, HTTP, FTP, SSH, ICMP + redes Admin/Usuarios

| # | Prueba | Desde | Comando / pasos | Capturar | Resultado esperado |
|---|---|---|---|---|---|
| 7 | HTTPS + HTTP permitidos | PC-SIS1 | Web Browser a `https://192.168.40.10` y `http://192.168.40.10` | Ambas páginas cargadas | Cargan OK |
| 8 | FTP permitido | PC-SIS1 | `ftp 192.168.40.10`, login, `dir`, `get descarga.txt`, `quit` | La sesión completa | OK |
| 9 | ICMP permitido | PC-SIS1 | `ping 192.168.40.10` | La salida del ping | Responde |
| 10 | Acceso a red Admin | PC-SIS1 | `ping 192.168.10.10` | La salida del ping | Responde |
| 11 | Acceso a red Usuarios | PC-SIS1 | `ping 192.168.30.10` | La salida del ping | Responde |
| 12 | Mínimo privilegio (vuelta bloqueada) | PC-ADM1 | `ping 192.168.20.10` | La salida del ping | Bloqueado (a propósito — Admin no puede iniciar hacia Sistemas) |

*(SSH de Sistemas queda sin prueba funcional posible por la limitación del Server-PT — se
documenta con la captura del router, punto 15 más abajo.)*

- [ ] Prueba 7
- [ ] Prueba 8
- [ ] Prueba 9
- [ ] Prueba 10
- [ ] Prueba 11
- [ ] Prueba 12

## Externos (Internet) — HTTPS + FTP para subir

| # | Prueba | Desde | Comando / pasos | Capturar | Resultado esperado |
|---|---|---|---|---|---|
| 13 | HTTPS permitido | PC-EXT | Web Browser → `https://200.10.10.2` | La página cargada | Carga OK |
| 14 | FTP permitido (subida) | PC-EXT | `ftp 200.10.10.2`, login, `put subida.txt`, `quit` | La sesión completa con `Transfer complete` | Sube el archivo OK |
| 15 | HTTP bloqueado | PC-EXT | Web Browser → `http://200.10.10.2` | El error / timeout | Falla |

- [ ] Prueba 13
- [ ] Prueba 14
- [ ] Prueba 15

## Evidencia en el Router del firewall (respaldo de las capturas de arriba)

Después de generar todo el tráfico de las tablas anteriores, en la CLI del router del firewall:

```
show access-lists
```
Capturá la salida completa: tiene que mostrarse `ACL-ADMIN-IN`, `ACL-USUARIOS-IN`,
`ACL-SISTEMAS-IN`, `ACL-OUTSIDE-IN` con sus `permit`/`deny` y los contadores `(N matches)` ya
incrementados — es la prueba de que la ACL efectivamente filtró lo que se capturó arriba, no que
"dio la casualidad".

```
show ip nat translations
```
Capturá la salida: tienen que aparecer las traducciones `200.10.10.2:443` y `:21`/`:20` hacia
`192.168.40.10` — respalda las pruebas 13/14 de Externos.

- [ ] `show access-lists`
- [ ] `show ip nat translations`

## Estado

Con estas 15 capturas de pantalla + las 2 del router queda cubierto el punto 4 completo de la
consigna (permitido/bloqueado por segmento + mínimo privilegio). El punto 5 ya está resuelto en
`ANALISIS_SEGURIDAD.md`, listo para volcar al informe PDF.
