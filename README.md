# TrayHora 3.0.0 **Poás**

Alarmas, reloj mundial, cronómetro y temporizador para Linux,
hechos en Python con CustomTkinter. Antes se llamaba **AlarmaLinux**.

## Funciones

- Alarmas con etiquetas y repetición por días
- Posponer, con un máximo de 5 repeticiones
- Reloj mundial, cronómetro y temporizadores
- Sigue en segundo plano desde la bandeja del sistema
- Atajos: `Super+A` apaga y `Super+R` pospone
- Tema Poás y tono incorporados
- Opción para despertar la PC con `rtcwake` (requiere administrador)

## Instalación (Debian y derivadas)

    sudo apt install python3-tk python3-venv
    chmod +x TrayHorainstaller.sh
    ./TrayHorainstaller.sh

## Ejecutar sin instalar

    python3 -m venv .venv
    source .venv/bin/activate
    pip install customtkinter pystray pillow
    python3 TrayHora/main.py

## Desinstalar

    chmod +x uninstaller.sh
    ./uninstaller.sh

## Tus datos

Se guardan en `~/.config/trayhora/`.

## Licencia

GPLv3. Ver el archivo `LICENSE`.
