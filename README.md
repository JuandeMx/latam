
### Anatomía de un Script de Instalación Automatizado (`installer.sh`)

Los scripts de instalación automatizados descargan los componentes necesarios del repositorio en el sistema del usuario. A nivel de diseño, suelen estructurarse así:

1. **Validación de privilegios:** Asegura que el usuario ejecute el instalador como `root` o con `sudo`.
   ```bash
   if [ "$EUID" -ne 0 ]; then
     echo "Por favor, ejecute como root."
     exit 1
   fi
