![](https://github.com/santiagoSaMi/proyectoFinalRedes/blob/main/images/logo_sabana.png)
## Proyecto Final
### Integrantes:
* Santiago Sabogal Millan (0000288117)
* Nicolas Almonacid Muñoz (0000293190)
* Tomás Londoño Gutierrez (0000291511)

## Índice
1. Introducción
2. Metodología
3. Aspectos teóricos
4. Resultados y análisis
5. Conclusiones
6. Retos y recomendaciones
7. Referencias

## 1. Introducción
Para el proyecto, se busca que el grupo ponga en práctica todos los conceptos adquiridos durante la asignatura de Redes y Comunicación de Datos y fortalezca sus habilidades de resolución de problemas e investigación, configuración e implementación de redes de área hogar, oficina y empresarial utilizando el simulador de redes Cisco Packet Tracer.

## 2. Metodología
Para llevar a cabo el proyecto, se realizaron los siguientes pasos:
1. Desarrollar un esquema direccionamiento IPv4 para una topología de red propuesta a través del diseño estructurado de red. 
2. Simular una red basada en tecnologías LAN y WLAN, interconexión WAN e IPv4 en Cisco Packet Tracer para una solución de seguimiento remoto de pacientes.
3. Configurar servicios de direccionamiento IPv4 (DHCP y DNS).
4. Configurar servicios de enrutamiento como EIGRP para redes IPv4.
5. Configurar el servicio de resolución de direcciones de red (NAT).
6. Desarrollar y configurar un servicio de navegación basado en HTTP para contenidos Web.
7. Desarrollar e implementarlas aplicaciones de seguimiento remoto de pacientes intercomunicadas por sockets.
8. Evaluar los resultados de la experimentación y plantear conclusiones usando el juicio de ingeniería, involucrando conceptos y herramientas de redes y comunicación de datos.

## 3. Aspectos teóricos
Los siguientes conceptos vistos a lo largo de la asignatura son claves para la realización de este proyecto:

**Local Area Network (LAN):** Una red de área local (LAN) es una red de computadoras que abarca un área pequeña, como una casa, un edificio de oficinas o un campus universitario. Las LAN permiten la comunicación entre dispositivos cercanos, como computadoras, impresoras y dispositivos de almacenamiento, utilizando tecnologías de red cableadas e inalámbricas.[11]

**Switch Cisco:** Un switch Cisco es un dispositivo de red utilizado para interconectar dispositivos en una LAN. Los switches operan en la capa de enlace de datos del modelo OSI y facilitan la comunicación entre dispositivos al aprender y enviar tráfico a través de puertos específicos.[10]

**Router Cisco:** Un router Cisco es un dispositivo de red utilizado para interconectar redes diferentes, como LANs y WANs. Los routers operan en la capa de red del modelo OSI y utilizan tablas de enrutamiento para determinar la mejor ruta para enviar datos entre redes.[9]

**Dirección IP:** Una dirección IP es un identificador único asignado a cada dispositivo en una red IP. Las direcciones IP se utilizan para direccionar y enrutar el tráfico de red en Internet y en redes privadas. Las direcciones IP pueden ser estáticas o dinámicas y se dividen en dos tipos principales: direcciones IPv4 (por ejemplo, 192.168.1.1) y direcciones IPv6 (por ejemplo, 2001:0db8:85a3:0000:0000:8a2e:0370:7334).[8]

**VLAN (Virtual LAN):** Una VLAN es una red lógica que agrupa dispositivos en una LAN, incluso si no están físicamente conectados al mismo switch. Las VLANs permiten segmentar una red física en múltiples redes lógicas, lo que mejora la seguridad, la gestión de tráfico y la escalabilidad de la red.[7]

**Spanning Tree Protocol (STP, 802.1D):** El protocolo Spanning Tree (STP) es un protocolo de red utilizado para evitar bucles en topologías de red redundantes. STP opera a nivel de capa 2 del modelo OSI y selecciona automáticamente los caminos óptimos a través de la red, desactivando los puertos redundantes para evitar bucles de datos.[6]

**Telnet:** Telnet es un protocolo de red utilizado para acceder y gestionar dispositivos de forma remota a través de la red. Telnet permite a los usuarios iniciar sesiones de terminal en dispositivos remotos y ejecutar comandos como si estuvieran físicamente conectados al dispositivo.[5]

**Internet Protocol (IP):** El protocolo de Internet es una serie de reglas y limitaciones para la comunicación a través de Internet o en una red local. Gracias al protocolo, podemos tener enrutamiento de red interconectado con reenvío de paquetes. Existen distintos protocolos de Internet; no obstante, el más común y popular por el momento es IPv4. [13]

**Internet Protocol version 4 (IPv4):** Es un protocolo de Internet muy popular para la comunicación a través de Internet basado en direcciones. Una dirección IPv4 es una cadena de 32 bits que identifica un dispositivo en una red, siendo formado por 4 octetos en total. El IPv4 identificará la red y el host individual en la red, convirtiéndolo, a diferencia del protocolo TCP, en un protocolo sin conexión. [13]

**Dynamic Host Configuration Protocol (DHCP):** El protocolo de configuración dinámica es un protocolo de administración de red usado en redes TCP/IP. Un servidor designado llamado servidor DHCP asigna de manera automática las direcciones IP y otras configuraciones de red como la máscara de subred, la puerta de enlace predeterminada y servidor DNS a los dispositivos conectados para su correcto funcionamiento. DHCP brinda a los hosts los datos para una configuración TCP/IP adecuada. [12]

**Domain Name System (DNS):** El sistema de nombres de dominio es un sistema jerárquico de dominios/hostnames y direcciones IP. Tiene la función de encontrar la IP de un dominio, el cual consultamos a través de su nombre. En otras palabras, el DNS traduce el nombre de un dominio web a su equivalente en IP. Además, puede ser usado para identificar diferentes dispositivos conectados a una red. [14]

## 4. Resultados y análisis
**Desarrollo del Esquema de Direccionamiento IPv4:**

Empezamos el proceso de desarrollo del esquema de direccionamiento IPv4 siguiendo el enfoque estructurado propuesto en clase. Esto incluyó la comprensión de los requisitos de red presentados en la topología propuesta y la aplicación de principios de subneteo para diseñar un esquema de direcciones eficiente y escalable.

Documentamos cuidadosamente cada paso del proceso, desde la identificación de las subredes hasta la asignación de direcciones IP a dispositivos específicos en la red empresarial. Utilizamos las tablas de subneteo y direccionamiento para organizar y visualizar la distribución de direcciones IP en la red.

Nuestro esquema de direccionamiento IPv4 se basó en una cuidadosa planificación para garantizar la optimización del espacio de direcciones y la eficiencia en el enrutamiento de paquetes dentro de la red. Consideramos factores como la cantidad de dispositivos, el tráfico esperado y los requisitos de seguridad al diseñar nuestro esquema de direcciones.

**Montaje, Configuración y Validación de Protocolos y Servicios de Red:**

Una vez completado el diseño del esquema de direccionamiento, procedimos a montar la topología de red en Cisco Packet Tracer utilizando los dispositivos especificados en el proyecto. Esto incluyó la selección y colocación adecuada de routers, switches y dispositivos inalámbricos según la topología propuesta.

Llevamos a cabo la configuración de los dispositivos de red, siguiendo las instrucciones proporcionadas en el proyecto. Esto implicó la configuración básica de routers y switches, así como la implementación de servicios de red como DHCP, DNS y NAT según los requisitos establecidos en el proyecto.

Validamos nuestra configuración mediante pruebas exhaustivas de conectividad y funcionalidad. Realizamos verificaciones de ping, trazas de ruta y pruebas de acceso a servicios para garantizar que todos los dispositivos y servicios de red estuvieran funcionando correctamente.

**Evaluación del Flujo de Datos de la Solución de Seguimiento Remoto de Pacientes:**

Para evaluar el flujo de datos de la solución de seguimiento remoto de pacientes, realizamos un análisis detallado del proceso desde la captura de datos en la aplicación "Tracker App" hasta su visualización en la aplicación "Tracker Dashboard".

Utilizamos capturas de paquetes con el simulador y aplicamos filtros para identificar y analizar el flujo de datos a lo largo de la red. Esto nos permitió verificar la correcta transmisión de datos desde el dispositivo del paciente hasta el servidor "Tracker Server" y su posterior entrega a la aplicación "Tracker Dashboard" en el computador portátil del doctor.

Justificamos nuestro análisis demostrando cómo los datos de temperatura son capturados por la aplicación en el dispositivo del paciente, enviados al servidor para su procesamiento y finalmente presentados al médico para su revisión. También destacamos cualquier problema o inconveniente encontrado durante el proceso y proporcionamos soluciones o recomendaciones para abordarlos.

Estos resultados y análisis demuestran el éxito en el diseño, implementación y evaluación de la topología de red para el seguimiento remoto de pacientes. Hemos cumplido con todos los objetivos y requisitos establecidos en el proyecto final, asegurando la funcionalidad y eficacia de la solución propuesta.

## 5. Conclusiones
Durante el desarrollo del proyecto, se puso en práctica los conceptos claves vistos a lo largo de la materia de Redes y Comunicación de datos y, con ello, se pudo demostrar nuestro dominio en de ello a través de Cisco Packet Tracer, la cual es una herramienta muy importante y recurrente en la implementación y administración de redes en el mundo profesional. En resumen, este laboratorio proporcionó una valiosa experiencia y práctica acerca de los temas aprendidos a lo largo del semestre y dando un primer paso para la gestión de redes en el mundo laboral.

## 6. Retos y recomendaciones
Durante el último tramo, tuvimos problemas con la implementación de la página web, debido a que requería una configuración previa y una implementación de código. Sin embargo, en la última clase del semestre aprendimos cómo se llevaba esta tarea a cabo. En resumen, los demás conocimientos de topología, enrutamiento, configuración, etc. ya los teníamos dominados.

## 7. Referencias
[1]     Cisco Packet Tracer, versión 8.2.1, Cisco Systems, San Jose, CA, 2019.

[2]     "Redes y comunicación de datos", class notes for 4635, Departamento de ingeniería, Universidad de la Sabana, 2024.

​​[3]	“Encapsulación en Cisco Packet tracer”, DWORLD. Consultado: el 3 de abril de 2024. [En línea]. Disponible en: https://devworlds.blogspot.com/2018/01/encapsulacion-en-cisco-packet-tracer.html 

​[4]	Viktor17gt, “Configure VLAN in Cisco Packet Tracer”, Autodesk Instructables. Consultado: el 3 de abril de 2024. [En línea]. Disponible en: https://www.instructables.com/Configure-VLAN-in-Cisco-Packet-Tracer/ 

​[5]	J. A. Castillo, “Telnet qué es y para qué sirve”, Profesional Review, Málaga, el 20 de enero de 2019. Consultado: el 3 de abril de 2024. [En línea]. Disponible en: https://www.profesionalreview.com/2019/01/20/telnet-que-es/ 

​[6]	M. Escalante, “Qué es el Spanning Tree Protocol (STP)”, Abcxperts. Consultado: el 3 de abril de 2024. [En línea]. Disponible en: https://abcxperts.com/que-es-el-spanning-tree-protocol-stp/ 

​[7]	eClassVirtual, “¿Qué es una VLAN y para qué se utiliza?”, eClassVirtual. Consultado: el 3 de abril de 2024. [En línea]. Disponible en: https://eclassvirtual.com/que-es-una-vlan-y-para-que-se-utiliza/ 

​[8]	C. Burdova, “¿Qué es una dirección IP y cómo funciona?”, AVG. Consultado: el 3 de abril de 2024. [En línea]. Disponible en: https://www.avg.com/es/signal/what-is-an-ip-address 

​[9]	C. Burdova, “¿Qué es un router y cuál es su función?”, AVG. Consultado: el 3 de abril de 2024. [En línea]. Disponible en: https://www.avg.com/es/signal/what-is-a-router 

​[10]	Cisco Systems Inc, “Lo que usted necesita saber sobre routers y switches.”, San José, 2012. [En línea]. Disponible en: https://www.cisco.com/c/dam/global/es_mx/assets/ofertas/desconectadosanonimos/routing/pdfs/brochure_redes.pdf

​[11]	Cloudfare, “¿Qué es una LAN (red de área local)?”, Cloudfare. Consultado: el 3 de abril de 2024. [En línea]. Disponible en: https://www.cloudflare.com/es-es/learning/network-layer/what-is-a-lan/

​​[12]	M. Pramatarov, “What is DHCP? How does the DHCP server work?”, CloudDNS. Consultado: el 2 de mayo de 2024. [En línea]. Disponible en: https://www.cloudns.net/blog/dhcp-server/ 

​[13]	M. Pramatarov, “What is IPv4? Everything you need to know ”, CloudDNS. Consultado: el 2 de mayo de 2024. [En línea]. Disponible en: https://www.cloudns.net/blog/what-is-ipv4-everything-you-need-to-know/#IPv4_meaning 

​[14]	M. Pramatarov, “What is DNS? How does Domain Name System work?”, CloudDNS. Consultado: el 2 de mayo de 2024. [En línea]. Disponible en: https://www.cloudns.net/blog/what-is-dns/