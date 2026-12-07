
# Laboratorio instalación de Apache con Ansible
El objetivo del laboratorio es lanzar una instalación automática de Apache en un servidor.
Para ello se hará uso de Ansible.

## Rellenar IP
Rellenar la IP del servidor en el `hosts.ini`.

## Ejecutar playbook
```bash
ansible-playbook -i hosts.ini deploy_apache.yml --check --diff
```