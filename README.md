# Configuración Waybar para Surface + Hyprland

Este repositorio contiene mi configuración **minimalista** de Waybar, diseñada para usarse en un **Surface** con **Hyprland**.  
Incluye los archivos `config` y `style.css`, además de scripts opcionales.

---

## 📂 Contenido
- `config` → archivo principal de configuración de Waybar.
- `style.css` → estilos personalizados con JetBrainsMono Nerd Font.
- `scripts/mediaplayer.py` → script opcional para controlar Spotify y otros reproductores.

---

## ⚙️ Dependencias
Instala los siguientes paquetes para que todos los módulos funcionen correctamente:

- **Hyprland** (compositor principal)
- **Waybar**
- **wofi** → lanzador de aplicaciones
- **wlogout** → menú de apagado
- **playerctl** → control de reproductores
- **pulseaudio** o **pipewire-pulse**
- **light** → control de brillo
- **paru** + `pacman-contrib` (para `checkupdates`)
- **alacritty** → terminal
- **libnotify** → notificaciones (`notify-send`)
- **JetBrainsMono Nerd Font** → fuente para iconos y texto

---

## 🚀 Instalación
1. Clona este repositorio:
   ```bash
   git clone https://github.com/usuario/waybar-surface.git ~/.config/waybar

