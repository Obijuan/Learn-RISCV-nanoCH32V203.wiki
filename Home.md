# Log

## Domingo, Nov-13-2022

Hoy he recibido la placa [nanoCH32V203](https://github.com/wuxx/nanoCH32V203) que compré en Aliexpress en [este enlace](https://es.aliexpress.com/item/1005004908206775.html?spm=a2g0o.order_list.0.0.ca27194dAGffIn&gatewayAdapt=glo2esp)  

Voy a ponerla en marcha y documentar lo que voy haciendo

La placa al enchufarse hace parpadear un LED azul. Parece que lleva un programa de Blink cargado

Al conectarlo al PC, NO aparece ningún dispositivo. Simplemente se recibe alimentación y se ejecuta el programa blink.

Leyendo la documentación veo que dejando apretado el botón `Boot`, pulsando `rst` (pulsar y soltar) y soltando `Boot` se entra en el modo bootloader. En este modo Ya sí que vemos el dispositivo:

```
$ lsusb
[...]
Bus 001 Device 011: ID 4348:55e0 WinChipHead 
```

Al apretar Rst se sale de este modo y el dispositivo desaparece


