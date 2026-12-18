# ⌨️ Teclado X68HE detectado como mando: la cámara tiembla en Minecraft

**[Español](#español) · [English](#english)**

---

## Español

### El problema
Con el teclado **X68HE** (USB `3151:502d`) conectado, en algunos modpacks de Minecraft (los que traen soporte de
mando, como Controlify o Controllable) **la cámara tiembla sola**. Al desconectar el teclado, se quita.

### La causa (verificada en Linux con systemd 262)
El teclado se presenta como varios dispositivos. Uno, **«X68HE System Control»** (interfaz 01), anuncia ejes de
cruceta (`ABS_HAT0X/Y`) que no usa, y udev lo marca como mando (`ID_INPUT_JOYSTICK=1`). Por eso recibe la etiqueta
`uaccess` y es el **único** nodo del teclado que tu usuario puede abrir: el juego lo toma por un mando y lee esos ejes.

### La solución
Una **regla udev** que le quita el papel de mando **solo a los nodos de este teclado que lo tengan**. Las teclas siguen
igual: las lee el escritorio, no el juego.
- Va **vacío**, no en `0`: `70-uaccess.rules` da el permiso a cualquier valor no vacío (`=="?*"`).
- El nombre `60-maguet-…` la hace correr justo después de `60-input-id.rules`, que es la que lo marca como mando.

### Instalar
```bash
sudo install -m 644 60-maguet-x68he-sin-mando.rules /etc/udev/rules.d/
sudo udevadm control --reload
```
Después, **desconecta y vuelve a conectar** el teclado y reinicia el juego.

¿Otro teclado con el mismo problema? Mira su ID con `lsusb` y cambia `idVendor` / `idProduct` en la regla.

### Comprobar
```bash
udevadm info /dev/input/by-id/usb-_X68HE-event-if01 | grep JOYSTICK   # no debe mostrar nada
ls /dev/input/by-id/ | grep -i 'x68he.*joystick'                      # tampoco
```

### Deshacer
```bash
sudo rm /etc/udev/rules.d/60-maguet-x68he-sin-mando.rules
sudo udevadm control --reload
```
Y desconecta y vuelve a conectar el teclado.

---

## English

**Problem:** with the **X68HE** keyboard (USB `3151:502d`) plugged in, Minecraft modpacks with controller support
(Controlify, Controllable) get a **shaking camera**. Unplugging the keyboard stops it.

**Cause:** its «X68HE System Control» interface (01) exposes unused hat axes, so udev tags it as a joystick
(`ID_INPUT_JOYSTICK=1`). That also gives it the `uaccess` tag, making it the only node of the keyboard your user can
open, and the game reads it as a gamepad.

**Fix:** a udev rule that clears `ID_INPUT_JOYSTICK` (to empty, not `0`: `70-uaccess.rules` matches any non-empty
value) only on this keyboard's nodes. Typing is unaffected.

```bash
# Install
sudo install -m 644 60-maguet-x68he-sin-mando.rules /etc/udev/rules.d/
sudo udevadm control --reload        # then unplug and replug the keyboard
# Check (both must print nothing)
udevadm info /dev/input/by-id/usb-_X68HE-event-if01 | grep JOYSTICK
ls /dev/input/by-id/ | grep -i 'x68he.*joystick'
# Undo
sudo rm /etc/udev/rules.d/60-maguet-x68he-sin-mando.rules && sudo udevadm control --reload
```

---

<sub>Instalada y comprobada con udev en Soplos Linux (systemd 262), 18-dic-2026; falta confirmarlo jugando · Parte de los [**aportes de Maguet**](../../) · MIT</sub>
