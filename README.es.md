[English](README.md) &nbsp; / &nbsp; **Español**

<h1 align="center">DMVPN fase 3 con IKEv2</h1>

<p align="center"><a href="https://youtu.be/p5YHZzax3G0">Ver el laboratorio</a> &nbsp; · &nbsp; <a href="docs/Documentacion%20Tecnica%20Profesional.pdf">Informe técnico</a> &nbsp; · &nbsp; <a href="./configs/">Archivos de configuración</a></p>

Sigue el trayecto entre dos sucursales. Compara la vista del concentrador, la caché NHRP y el estado de la sucursal para identificar una ruta directa.

![Topología original · DMVPN fase 3 con IKEv2](images/01_topologia.png)

## Cómo leer las evidencias

| Orden | Captura | Origen |
|---|---|---|
| 1 | [IKEv2 en R3](images/04_r3_show_crypto_ikev2_sa.png) | Imagen 04 |
| 2 | [Pares de la sede](images/05_r1_show_dmvpn.png) | Imagen 05 |
| 3 | [Caché de R2](images/06_r2_show_ip_nhrp.png) | Imagen 06 |
| 4 | [Traza entre sucursales](images/07_r2_traceroute_spoke_to_spoke.png) | Imagen 07 |
| 5 | [Pares de R2](images/08_r2_show_dmvpn.png) | Imagen 08 |

Registra la traza antes y después de poblar la caché. La ruta anunciada y el camino real de reenvío pueden diferir.

[Todas las capturas](./images/) · [Hoja de comprobación](docs/check.es.md) · [Cisco DMVPN](https://www.cisco.com/c/en/us/support/docs/security/dynamic-multipoint-vpn-dmvpn/111976-dmvpn-troubleshoot-00.html)

Las capturas proceden del laboratorio original. Repite las pruebas únicamente en una red aislada con tus propias direcciones y credenciales.

---

[MIT](LICENSE) · [Traducción](docs/LICENSE.es.md) para las aportaciones originales de Michael Robles. Las dependencias, marcas y obras de terceros conservan sus propias condiciones.

[Consultar el documento original](README.md#original)
