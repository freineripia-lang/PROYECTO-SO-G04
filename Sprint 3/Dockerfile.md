Docker file

mkdir -p ~/sprint3
cd ~/sprint3

cat << 'EOF' > Dockerfile
# Imagen base asignada al Grupo 4: Rocky Linux
FROM rockylinux:latest

# Actualizar índices e instalar git, curl, editor nano y compilador gcc
RUN dnf install -y git curl nano gcc && dnf clean all

# Crear un usuario sin privilegios de administrador
RUN useradd -m -s /bin/bash bairon

# Ejecutar el contenedor con el usuario sin privilegios
USER bairon

# Directorio de trabajo dentro del contenedor
WORKDIR /home/bairon

# Comando por defecto al iniciar el contenedor
CMD ["bash"]
EOF
