# ☁️ Redes y Cloud (Pre Security)

Apuntes cribados del path Pre Security sobre virtualización, cloud, reconocimiento de sistemas y redes locales.

## 1. Virtualización y Contenedores

| Concepto | Qué es | Clave para SOC |
| :--- | :--- | :--- |
| **Virtualización** | Un equipo físico ejecuta varios ordenadores independientes. | Aísla entornos de pruebas/malware. |
| **Hipervisor** | Software que crea y gestiona máquinas virtuales (VM). | Base de labs y servidores virtualizados. |
| **Máquina Virtual (VM)** | Ordenador virtual con su propio SO y recursos. | Más pesada, aislamiento fuerte. |
| **Contenedor** | Entorno aislado y ligero que comparte el núcleo del SO anfitrión. | Despliegue rápido; ojo con escapes. |
| **Imagen de contenedor** | Plantilla para crear y ejecutar contenedores. | Revisar imágenes por vulnerabilidades. |
| **Puertos de red** | Puntos de comunicación numerados para apps. | Base del filtrado y correlación en logs. |

**Ventajas:** reducción de costes, optimización de recursos, entornos de prueba seguros, despliegue rápido, flexibilidad, portabilidad, escalabilidad y gestión centralizada.

## 2. Cloud Computing (Fundamentos)

| Tipo de nube | Descripción |
| :--- | :--- |
| **Pública** | Servicios por Internet compartidos entre usuarios/organizaciones. |
| **Privada** | Infraestructura exclusiva para una organización. |
| **Híbrida** | Combina pública y privada, intercambiando información. |

| Modelo | Qué ofrece | Ejemplo / Rol SOC |
| :--- | :--- | :--- |
| **IaaS** | Alquiler de servidores, almacenamiento y cómputo. | AWS EC2; auditar grupos de seguridad. |
| **PaaS** | Entorno para desarrollar/ejecutar apps sin gestionar servidores. | Revisar variables de entorno y secretos. |
| **SaaS** | Aplicaciones listas por Internet. | Gmail, Zoom; controlar identidades, MFA y OAuth. |

**Ventajas:** escalabilidad, autoservicio bajo demanda, pago por uso, seguridad, alta disponibilidad y acceso global.

> 🛡️ **Ojo SOC:** En la nube el perímetro ya no es solo el firewall; la identidad y los permisos (IAM, roles, claves API) son el nuevo campo de batalla.

## 3. Reconocimiento de Sistemas

### Linux
~~~bash
pwd                              # Directorio actual
ls -la                           # Listado detallado incluyendo ocultos
find ~ -name mission_brief.txt   # Buscar archivo en el home
cat archivo.txt                  # Leer contenido
whoami                           # Usuario actual
hostname                         # Nombre del equipo
uname -a                         # Información del núcleo/sistema
cat /etc/os-release              # Distribución Linux instalada
~~~

**`uname -a` (orden de campos):**
1. Nombre del núcleo (`Linux`)
2. Hostname
3. Versión/release del núcleo
4. Versión de compilación
5. Arquitectura (`x86_64` = 64 bits)
6. Tipo de procesador
7. Plataforma de hardware
8. Sistema operativo (`GNU/Linux`)

### Windows
~~~cmd
whoami
hostname
systeminfo
ipconfig
~~~

| Comando | Campos clave | Para qué sirve |
| :--- | :--- | :--- |
| `systeminfo` | `OS Name`, `OS Version`, `System Type` | Identificar edición, build y arquitectura (x64/x86). |
| `ipconfig` | `IPv4 Address`, `Subnet Mask`, `Default Gateway` | Conocer IP local, máscara y router de salida. |

> 🛡️ **Ojo SOC:** La versión exacta del SO y build es vital para priorizar vulnerabilidades (parches) en una auditoría.

## 4. Topologías de Red

| Topología | Cómo funciona | Debilidad principal |
| :--- | :--- | :--- |
| **Anillo (Ring)** | Cada dispositivo conectado a otros dos formando un circuito. | Un corte o fallo en un nodo puede tumbar el recorrido (anillo simple). |
| **Bus** | Todos comparten un único cable troncal (backbone). | Colisiones/congestión al aumentar tráfico; un corte en el troncal afecta a todos. |
| **Estrella (Star)** | Cada equipo conectado a un dispositivo central (switch/hub). | El nodo central es un **Punto Único de Fracaso (SPOF)**. |

## 5. ARP y DHCP

* **ARP (Address Resolution Protocol):** Traduce IPv4 a dirección MAC dentro de la red local.
  * `ARP Request`: broadcast preguntando "¿quién tiene esta IP?".
  * `ARP Reply`: respuesta con la MAC correspondiente.
  * `ARP Cache`: tabla local de asociaciones IP-MAC.
  * En IPv6 se usa NDP, no ARP.

* **DHCP (Dynamic Host Configuration Protocol):** Asigna automáticamente IP, máscara, gateway y DNS.

### Proceso DHCP (DORA)
1. **Discover (cliente):** busca servidores DHCP por broadcast.
2. **Offer (servidor):** ofrece IP, máscara, gateway y DNS.
3. **Request (cliente):** solicita aceptar la oferta elegida.
4. **ACK (servidor):** confirma la asignación (con *lease time*).

> 🛡️ **Ojo SOC:**
> * **ARP Spoofing:** falsificar respuestas ARP para interceptar tráfico local.
> * **DHCP Rogue:** servidor DHCP malicioso que reparte configuración falsa.
> * En topología estrella, la caída del switch central es un incidente de disponibilidad crítico.
