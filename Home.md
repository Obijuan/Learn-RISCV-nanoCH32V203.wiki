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

Leyendo la documentación que tienen en la wiki de github: https://github.com/wuxx/nanoCH32V203 voy a instalar las herramientas libres para su uso. Lo primero será el programador

### Instalación del software de programación

El programa está creado en **RUST** (Me gusta!!). Lo primero instalar las herramientas de rust. Esto lo dejé documentando en el [Log de aprendizaje de Rust](https://github.com/Obijuan/Rust-learn/wiki)  

Una vez instalado, lo podemos comprobar executando este comando:

```
obijuan@Hoth:~$ rustc -V
rustc 1.65.0 (897e37553 2022-11-02)
```
La versión instalada es la `1.65.0`  

Para instalar el programador hay que ejecutar este comando:

```
obijuan@Hoth:~$ cargo install wchisp --git https://github.com/ch32-rs/wchisp
Updating git repository `https://github.com/ch32-rs/wchisp`
  Installing wchisp v0.2.0 (https://github.com/ch32-rs/wchisp#b3143d6c)
    Updating crates.io index
[...]
Finished release [optimized] target(s) in 2m 02s
  Installing /home/obijuan/.cargo/bin/wchisp
   Installed package `wchisp v0.2.0 (https://github.com/ch32-rs/wchisp#b3143d6c)` (executable `wchisp`)
```
El programador se llama `wchisp`. Para comprobar que está instalado, ejecutamos:

```
obijuan@Hoth:~$ wchisp --version
wchisp 0.2.0
```


