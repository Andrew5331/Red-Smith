# Lab #1 - Red - Interconexión

Proyecto en Cisco Packet Tracer para simular la navegación de la familia Smith hacia `netflix.com`.

## Integrantes
- Andrés Felipe Ramos
- Sara Velandia
- Juan Manuel Castro

## Video
https://youtu.be/iNk7im8mkP4?si=5eMF5KIadq57Ax6j

## Resumen
La solución integra una LAN/WLAN doméstica, Router 2, Router 7 como router de tránsito/proveedor, Cloud-PT con Frame Relay, Router 8 y una red remota de servidores con DNS y HTTP.

## Direccionamiento
- Casa: `192.168.10.0/24`, gateway `192.168.10.1`
- Router 2–Router 7: `10.0.0.0/30`
- Router 7–Router 8: `10.0.0.4/30`
- Servidores: `192.168.20.0/24`, gateway `192.168.20.1`
- DNS: `192.168.20.10`
- Netflix: `192.168.20.20`

## Validación
Se utilizaron `ping`, `ipconfig`, `show ip route`, `show ip interface brief`, `show frame-relay pvc`, `show frame-relay map`, DNS, HTTP y Simulation Mode.

La documentación detallada está organizada en las páginas de esta Wiki.

## Contenido del repositorio

- [Acta1_lab1.docx](./Acta1_lab1.docx) — planificación inicial y distribución de responsabilidades.
- [Acta2_lab1.docx](./Acta2_lab1.docx) — implementación y solución de problemas.
- [Acta3_lab1.docx](./Acta3_lab1.docx) — validación final y cierre.
- [Taller_Smith.pkt](./Taller_Smith.pkt) — archivo de simulación de Cisco Packet Tracer.
- [evidencias/](./evidencias) — capturas de pantalla de las pruebas de conectividad, DNS, HTTP y Simulation Mode.

## Wiki

Toda la documentación técnica ampliada (introducción, diseño, direccionamiento, protocolos, pruebas, Frame Relay, problemas y soluciones, actas, declaración de IA, referencias y conclusiones) está en la [Wiki de este repositorio](../../wiki).
