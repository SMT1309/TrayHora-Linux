<div align="center">

<img src="TrayHora/assets/icono.png" width="120" alt="Logo de TrayHora">

# TrayHora 3.0.0 “Poás”

**Alarmas, reloj mundial, cronómetro y temporizadores para Linux**

![Versión](https://img.shields.io/badge/versión-3.0.0-751022)
![Python](https://img.shields.io/badge/Python-CustomTkinter-751022)
![Licencia](https://img.shields.io/badge/licencia-GPLv3-751022)

*Antes conocida como AlarmaLinux*

</div>

---

## ✨ Funciones

| | |
|---|---|
| ⏰ **Alarmas** | Días de repetición, nombre, sonido y reposición de 5 a 30 min (hasta 5 veces) |
| 🌎 **Reloj mundial** | Hora, día y diferencia horaria por país |
| ⏱️ **Cronómetro** | Con vueltas y pausa |
| ⏳ **Temporizadores** | Varios a la vez, con nombre |
| 🎨 **Temas** | Poás (rojo vino), otros incluidos y los tuyos; modo sistema, claro u oscuro |
| 🔔 **Segundo plano** | Bandeja del sistema y ventanita que puedes mover |

**Atajos:** `Super + A` apaga la alarma y `Super + R` la pospone.

## 📦 Instalación

Debian y derivadas:

```bash
sudo apt install python3-tk python3-pip
chmod +x TrayHorainstaller.sh
./TrayHorainstaller.sh
```

> El instalador usa `pip --user --break-system-packages`.

### Ejecutar sin instalar

```bash
python3 -m pip install --user --break-system-packages customtkinter pystray pillow pynput
python3 TrayHora/main.py
```

### Desinstalar

```bash
./uninstaller.sh
```

## ⚙️ Notas

- Tus datos se guardan en `~/.config/trayhora/`.
- Con el equipo suspendido la alarma no suena, salvo que actives **rtcwake** (requiere permiso de administrador).

## 🛠️ DevLog

### 3.0.0 “Poás”
- Nuevo nombre, logo y diseño redondeado con CustomTkinter
- Temas, modo claro u oscuro y aviso de la próxima alarma
- Repetición por días, sonido y reposición por alarma
- Vueltas en el cronómetro, ventanita movible y rtcwake

### 2.0.0
- Rediseño con barra lateral

### 1.0.0
- Primera versión, con instalador y acceso en el menú

## 👨‍💻 Desarrollador

Hecho por **Santiago** ([smt1309](https://github.com/smt1309))

## 📄 Licencia

© 2026 Santiago (smt1309). [GPLv3](LICENSE) o una versión posterior.
