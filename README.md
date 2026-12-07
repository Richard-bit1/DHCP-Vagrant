# Práctica Servidor DHCP con Vagrant (`isc-dhcp-server`) - RBC

Este repositorio contiene el despliegue automatizado y la documentación técnica de una infraestructura de red virtualizada con **Vagrant** y **VirtualBox** sobre Debian (`debian/bullseye64`), implementando un servidor DHCP (`isc-dhcp-server`) con enrutamiento NAT, asignación dinámica de direcciones IP y reservas estáticas por dirección MAC.

---

## Tabla de Contenidos
1. [Arquitectura de Red](#1-arquitectura-de-red)
2. [Chuleta Rápida para Examen](#2-chuleta-rápida-para-examen)
3. [Estructura del Repositorio](#3-estructura-del-repositorio)
4. [Configuración de Vagrant (`Vagrantfile`)](#4-configuración-de-vagrant-vagrantfile)
5. [Configuración del Servidor DHCP (`dhcpd.conf`)](#5-configuración-del-servidor-dhcp-dhcpdconf)
6. [Comandos de Verificación y Diagnóstico](#6-comandos-de-verificación-y-diagnóstico)
7. [Teoría Clave de DHCP para Examen](#7-teoría-clave-de-dhcp-para-examen)

---

## 1. Arquitectura de Red

El escenario despliega tres máquinas virtuales conectadas a una red interna aislada de VirtualBox llamada **`intnet`** (`192.168.57.0/24`), además de la interfaz NAT por defecto de Vagrant (`eth0`) para gestión SSH y salida a Internet:

| Máquina | Rol | Interfaz Interna (`eth1`) | Configuración IP | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| **`srv`** | Servidor DHCP + Router NAT | `192.168.57.10` | Estática | Ejecuta `isc-dhcp-server` escuchando en `eth1` y enruta el tráfico de la subred hacia Internet (`eth0`). |
| **`c1`** | Cliente DHCP Dinámico | `192.168.57.20` – `.50` | Dinámica (`dhcp`) | Obtiene su IP, máscara, puerta de enlace y DNS automáticamente del rango dinámico. |
| **`printer`** | Cliente con IP Reservada | `192.168.57.111` *(o `.100`)* | Dinámica con reserva MAC | Identificada por su MAC fija `08:00:27:11:22:33`, recibe siempre la misma IP reservada. |

---

## 2. Chuleta Rápida para Examen

### Tabla de Sustitución (Qué cambiar si el examen pide otros datos)
| Parámetro | Valor actual en el repo | Dónde cambiarlo |
| :--- | :--- | :--- |
| **Red y máscara** | `192.168.57.0` / `255.255.255.0` | `Vagrantfile` (IP de `srv`) y bloque `subnet` de `dhcpd.conf`. |
| **Rango dinámico** | `192.168.57.20` a `192.168.57.50` | Directiva `range` dentro de `subnet` en `dhcpd.conf`. |
| **Puerta de enlace** | `192.168.57.10` | Directiva `option routers` en `dhcpd.conf`. |
| **Dominio y DNS** | `rbc.test` / `10.0.0.2, 4.4.4.4` | `option domain-name` y `option domain-name-servers` en `dhcpd.conf`. |
| **Interfaz de escucha** | `eth1` | `INTERFACESv4="eth1"` en `/etc/default/isc-dhcp-server`. |
| **MAC e IP reservada** | `08:00:27:11:22:33` -> `.111` | `Vagrantfile` (`mac: "080027112233"`, sin dos puntos) y bloque `host` de `dhcpd.conf` (con dos puntos). |
| **Tiempos de concesión** | `86400`s (1 día) / `7200`s (2 horas) | `default-lease-time` y `max-lease-time` (en segundos). |

### Comandos Imprescindibles en el Examen
```bash
# 1. Validar sintaxis de dhcpd.conf antes de reiniciar (en srv)
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf

# 2. Reiniciar y comprobar estado del servicio DHCP (en srv)
sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server

# 3. Comprobar que escucha en el puerto UDP 67
sudo ss -lunp | grep 67

# 4. Ver concesiones activas entregadas por el servidor (en srv)
cat /var/lib/dhcp/dhcpd.leases

# 5. Forzar renovación de IP en un cliente (en c1 o printer)
sudo dhclient -r eth1 && sudo dhclient -v eth1
ip -4 addr show eth1
cat /etc/resolv.conf
ip route
```

---

## 3. Estructura del Repositorio

```text
.
├── .gitignore      # Ignora el directorio local .vagrant/
├── Vagrantfile     # Definición de VMs (srv, c1, printer) y aprovisionamiento automático
├── dhcpd.conf      # Plantilla de configuración del servidor ISC DHCP
└── README.md       # Documentación técnica y guía de referencia
```

---

## 4. Configuración de Vagrant (`Vagrantfile`)

El `Vagrantfile` automatiza todo el laboratorio en un único `vagrant up`:
* Desactiva la actualización automática del plugin `vagrant-vbguest` para evitar errores de compilación del kernel durante el arranque.
* Configura la tarjeta de red secundaria (`eth1`) en modo red interna (`virtualbox__intnet: "intnet"`).
* En **`srv`**, instala `isc-dhcp-server`, configura `INTERFACESv4="eth1"` en `/etc/default/isc-dhcp-server`, escribe `/etc/dhcp/dhcpd.conf`, activa el reenvío de paquetes IPv4 (`net.ipv4.ip_forward=1`) y habilita NAT (`MASQUERADE`) sobre `eth0` para dar salida a Internet a los clientes de la red interna.
* En **`printer`**, asigna la dirección MAC fija `080027112233` (en formato sin separadores `:`, tal como exige Vagrant) para que coincida con la reserva definida en el servidor.

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "debian/bullseye64"
  
  if Vagrant.has_plugin?("vagrant-vbguest")
    config.vbguest.auto_update = false
  end

  # Servidor DHCP
  config.vm.define "srv" do |srv|
    srv.vm.network "private_network", ip: "192.168.57.10", virtualbox__intnet: "intnet"
    
    srv.vm.provision "shell", inline: <<-SHELL
      export DEBIAN_FRONTEND=noninteractive
      
      apt-get update
      apt-get install -y isc-dhcp-server

      sed -i 's/INTERFACESv4=""/INTERFACESv4="eth1"/g' /etc/default/isc-dhcp-server

      cat << 'EOF' > /etc/dhcp/dhcpd.conf
default-lease-time 86400;
max-lease-time 691200;
option domain-name "rbc.test";
option domain-name-servers 10.0.0.2, 4.4.4.4;

subnet 192.168.57.0 netmask 255.255.255.0 {
    range 192.168.57.20 192.168.57.50;
    option routers 192.168.57.10;
}

host printer {
    hardware ethernet 08:00:27:11:22:33;
    fixed-address 192.168.57.111;
    default-lease-time 7200;
    max-lease-time 7200;
}
EOF

      sysctl -w net.ipv4.ip_forward=1
      iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE

      systemctl restart isc-dhcp-server
    SHELL
  end

  # Cliente 1
  config.vm.define "c1" do |c1|
    c1.vm.network "private_network", type: "dhcp", virtualbox__intnet: "intnet"
  end

  # Impresora con MAC fija
  config.vm.define "printer" do |printer|
    printer.vm.network "private_network", mac: "080027112233", type: "dhcp", virtualbox__intnet: "intnet"
  end
end
```

---

## 5. Configuración del Servidor DHCP (`dhcpd.conf`)

El archivo `/etc/dhcp/dhcpd.conf` se divide en tres bloques:
1. **Parámetros globales:** Establecen tiempos de concesión por defecto de 24 horas (`86400` s) y máximo de 8 días (`691200` s), el nombre de dominio de búsqueda (`rbc.test`) y los servidores DNS que recibirán los clientes (`10.0.0.2` y `4.4.4.4`).
2. **Declaración de subred (`subnet 192.168.57.0`):** Define el *pool* dinámico entre `.20` y `.50` (31 direcciones disponibles) y establece `192.168.57.10` (`srv`) como puerta de enlace predeterminada (`option routers`).
3. **Reserva estática (`host printer`):** Asocia la MAC `08:00:27:11:22:33` a una dirección fija fuera del rango dinámico (`192.168.57.111` en el aprovisionamiento de `Vagrantfile`, o `192.168.57.100` en la plantilla `dhcpd.conf` del repositorio) con un tiempo de concesión específico de 2 horas (`7200` s).

```dhcpd
# --- Parámetros Globales ---
default-lease-time 86400;                     # Concesión por defecto: 1 día (86400 seg)
max-lease-time 691200;                        # Concesión máxima: 8 días (691200 seg)
option domain-name "rbc.test";                # Dominio entregado a los clientes
option domain-name-servers 10.0.0.2, 4.4.4.4; # Servidores DNS globales

# --- Declaración de la Subred (Rango Dinámico) ---
subnet 192.168.57.0 netmask 255.255.255.0 {
  range 192.168.57.20 192.168.57.50;          # Rango de asignación dinámica para clientes (c1)
  option routers 192.168.57.10;               # Puerta de enlace por defecto (srv)
}

# --- Reserva Fija por MAC (Printer) ---
host printer {
  hardware ethernet 08:00:27:11:22:33;         # Dirección MAC del dispositivo
  fixed-address 192.168.57.111;               # IP fija reservada (.100 en plantilla standalone)
  default-lease-time 7200;                    # Tiempo de concesión específico: 2 horas
  max-lease-time 7200;
}
```

---

## 6. Comandos de Verificación y Diagnóstico

### En el Servidor (`vagrant ssh srv`)
```bash
# 1. Validar la sintaxis del fichero de configuración
sudo dhcpd -t

# 2. Comprobar que el servicio está activo (active/running)
sudo systemctl status isc-dhcp-server

# 3. Verificar que el demonio escucha en el puerto 67/UDP
sudo ss -lun

# 4. Consultar el registro de concesiones entregadas
cat /var/lib/dhcp/dhcpd.leases

# 5. Ver logs del servidor DHCP en tiempo real
sudo journalctl -u isc-dhcp-server -f
```

### En los Clientes (`vagrant ssh c1` y `vagrant ssh printer`)
```bash
# 1. Comprobar la IP asignada en eth1
# - En c1 debe estar entre 192.168.57.20 y 192.168.57.50
# - En printer debe ser exactamente 192.168.57.111 (o .100) con MAC 08:00:27:11:22:33
ip a show eth1

# 2. Verificar que la puerta de enlace por defecto apunta a srv (192.168.57.10)
ip route

# 3. Verificar dominio y servidores DNS recibidos por DHCP
cat /etc/resolv.conf
```

---

## 7. Teoría Clave de DHCP para Examen

1. **¿Cómo funciona el proceso DORA en DHCP?**
   * **D**iscover: El cliente envía un broadcast (`0.0.0.0` -> `255.255.255.255`, puerto origen UDP `68`, destino UDP `67`) buscando servidores DHCP.
   * **O**ffer: El servidor responde ofreciendo una IP disponible, máscara, puerta de enlace, DNS y tiempo de concesión.
   * **R**equest: El cliente solicita formalmente la configuración ofrecida.
   * **A**cknowledge: El servidor confirma la asignación y registra la concesión en `/var/lib/dhcp/dhcpd.leases`.
2. **¿Por qué la `fixed-address` de `printer` (`192.168.57.111`) debe estar fuera del `range` (`20`–`50`)?**
   Porque `isc-dhcp-server` no excluye automáticamente las direcciones `fixed-address` del *pool* dinámico; si la IP reservada estuviera dentro del `range`, el servidor podría entregársela dinámicamente a otro cliente cuando `printer` estuviera apagada, provocando un conflicto de IP.
3. **¿Por qué se configura `INTERFACESv4="eth1"` en `/etc/default/isc-dhcp-server`?**
   En Vagrant, `eth0` es la interfaz NAT de gestión interna de VirtualBox. Si el servidor DHCP escuchara en `eth0`, interferiría con el servidor DHCP integrado de VirtualBox o fallaría al no tener una declaración `subnet` para la red `10.0.2.0/24`.
4. **¿Qué ocurre cuando un cliente alcanza el 50 % (`T1`) y el 87,5 % (`T2`) de su `default-lease-time`?**
   Al 50 % (`T1`) envía un `DHCPREQUEST` unicast al servidor original para renovar su concesión; si no recibe respuesta, al 87,5 % (`T2`) envía un `DHCPREQUEST` broadcast para intentar renovar con cualquier servidor DHCP disponible.
