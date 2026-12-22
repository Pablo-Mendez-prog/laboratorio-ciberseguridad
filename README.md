# Laboratorio de ciberseguridad

## Configuración de red

Modo seleccionado: **Red interna** (`lab-interno`).

![Configuración de red interna en VirtualBox](./red-interna.png)

## Justificación técnica

Elegí la red interna porque esta primera práctica no requiere acceso a Internet. Este modo permite la comunicación únicamente entre máquinas virtuales conectadas a la misma red interna, sin acceso directo al equipo anfitrión ni a la red doméstica. No utilicé el modo puente porque conecta la máquina virtual a la red física como un dispositivo más, lo que podría exponer otros equipos si se realiza una prueba con una configuración insegura. Por eso mantuve el laboratorio aislado.

## Instantánea

Creé una instantánea de la instalación base limpia con Ubuntu configurado, las Guest Additions instaladas y la red interna seleccionada. La máquina virtual estaba apagada al tomarla. Esta instantánea permite recuperar el estado inicial antes de futuras prácticas.

![Instantánea Instalación Base Limpia](./instantanea.png)
