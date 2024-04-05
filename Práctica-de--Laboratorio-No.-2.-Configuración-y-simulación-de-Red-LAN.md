# Presentado por: Santiago Bonilla, Luisa Carpintero, Juan Pablo Vargas

***
# Introducción
Las redes de computadores juegan un papel fundamental en el mundo de las tecnologías de la información, permitiendo la comunicación e intercambio de datos entre dispositivos. Dentro de este amplio espectro se encuentran las Redes de Área Local (LAN), destacando en su continuo uso en entornos locales, como hogares, oficinas, empresas y escuelas. El correcto diseño de una red puede marcar la diferencia en su desempeño, seguridad, eficiencia y escalabilidad. Para esto se usa una tecnología fundamental que trae numerosos beneficios a una red LAN como seguridad, administración y rendimiento de la red, esta tecnología son las VLAN. [4]

Las VLAN permiten segmentar una red LAN física en múltiples redes lógicas independientes, creando así subredes. Por ejemplo, en una empresa se tienen múltiples departamentos que manejan diferentes datos (marketing, finanzas, etc.) el asignar cada departamento a una subred diferente mejora la seguridad, restringiendo el tráfico de red entre grupos específicos de dispositivos; también hace mejor uso del ancho de banda y reduce la congestión: simplifica la administración de una red al permitir una configuración más granular y específica para cada grupo de dispositivos; flexibilidad y escalabilidad, permitiendo cambios en la organización, como la incorporación de nuevos departamentos o la reubicación de equipos. [2]

Después de entender toda la complejidad y la importancia de las redes LAN y el uso de VALN en estas, llevamos a cabo el laboratorio donde se tenía que hacer el montaje de una red LAN para una universidad que necesitaría tres subreds para los departamentos de Tecnología, Marketing y Tesorería, la simulación se realizó en Cisco Packet Tracer. Se llevó a cabo los pasos necesarios para la configuración de los switches y el router, al igual que la creación de las VLAN. Y, por último, se verifico la comunicación dentro de cada VLAN y entre VLAN.

# Procedimiento
Para este laboratorio se usó una sala de redes a la que previamente se la había realizado el cableado estructurado entre racks y de los Copper Wall Mounts al Main Wiring Closet. Después se montaron los dispositivos requeridos con el tipo de topología solicitada para el laboratorio, se consideraron los puertos de conexión de cada uno de los dispositivos.

![image](https://github.com/jpvj2005/ProyectoRedes2/assets/128490642/33975b66-c7ad-458d-b878-da4782323988)

Figura 1. Diagrama de topología de red LAN 

Tras realizar el montaje de la topología, se realizó la configuración básica de los switches, para esto se conecta un cable de consola del puerto RS 232 de cualquiera de los computadores al puerto de consola del switch que se va a configurar. Esta configuración consta de poner el nombre a cada switch como aparece en la topología, brindarle una contraseña al modo privilegiado, darle una dirección IP y una Subnet Mask, para esto se tuvo en cuenta la Tabla 1 del laboratorio, donde indica la dirección de IP, las máscaras de subred y el default Gateway de los dispositivos implementados en el montaje. Como se ve a continuación.

### Tabla 1. Tabla de direccionamiento de red LAN
![image](https://github.com/jpvj2005/ProyectoRedes2/assets/128490642/ad241a88-0dee-4238-aaf4-071ebed7c5a2)

Tras configurar los ordenadores y los switches con la información presentada, se configuran las VLAN en los switches, igual que para la configuración básica se conecta con un cable de consola desde un PC al Switch [3], [5]. Para la creación de las VLAN se tiene en cuenta la Tabla 2 del laboratorio, donde indica la asignación de puertos a cada VLAN. Como se muestra a continuación. 

### Tabla 2. Asignaciones de VLANs
![image](https://github.com/jpvj2005/ProyectoRedes2/assets/128490642/06b18e48-9feb-472e-85c9-0d2085c326fc)

Después de configurar en cada router cada una de las VLAN se hizo una prueba de comunicación entre dispositivos pertenecientes a la misma VLAN con el comando ping, y funcionó. Después de esto, se intentó hacer comunicación entre dispositivos pertenecientes a VLAN diferentes y falló, así que se procedió a revisar que era lo que estaba mal, después de múltiples intentos se logró solucionar el problema, esta solución se explica en el siguiente inciso.

# Desafíos
Uno de los desafíos más grandes que enfrentamos al llevar el laboratorio a cabo, fue establecer y garantizar la conectividad entre las diversas VLAN creadas. El configurar adecuadamente los routers y switches para el enrutamiento inter-VLAN representó un desafío técnico significativo. Intentamos con varios métodos que se nos ocurrían al discutirlos en grupo, pero ninguno resulto ser efectivo. Para poder solucionar este problema, después de una investigación sobre el tema encontramos que debíamos configurar subinterfaces en el router para cada una de las VLAN [1]. Permitiendo al router reconocer y enrutar el tráfico entre las VLAN de manera adecuada. Con estas configuraciones, logramos que los dispositivos pertenecientes a diferentes VLAN pudieran comunicarse, esto se verificó usando el comando ping y probando que cada uno de los dispositivos se comunicara con los demás y esta comunicación fuera exitosa.

Tambien encontramos problemas al momento de hacer Telnet de un PC, porque no se le había asignado una dirección IP a las VLAN en los switches ni en el router, y no se estaba teniendo en cuenta que cada PC solo puede acceder al switch por medio de la VLAN con el que esta conectado. Esto se solucionó haciendo una investigación para poder enteder el problema y entender cuales eran los pasos para poder hacer Telnet. 



# Documentacion de reuniones de grupo 

 

** Primera Reunión (virtual): **

Fecha: [28/03/24] 

Duración: [Aproximadamente 3 - 4 horas] 

En nuestra primera reunión de grupo, revisamos la actividad previa que habíamos completado y la complementamos realizando las conexiones necesarias, incluidas aquellas entre racks. Además de crear la topología de red requerida, procedimos con la configuración de los PCs, asignando direcciones IP, máscaras de subred y VLANs correspondientes. También configuramos los switches y verificamos la conectividad entre los PCs dentro de la misma VLAN. Sin embargo, lo mas tardado fue establecer conexiones inter-VLAN para permitir la comunicación entre los PCs de diferentes VLANs. 

Tras discutir en grupo y llevar a cabo una investigación, descubrimos que la solución era configurar el router y crear subinterfaces para cada VLAN, garantizando así la interconexión deseada. Finalmente, logramos implementar esta solución con éxito y nos aseguramos de probarlo con el comando “ping” seguida de la direccion  a la que queremos ver su conexion, con este resultado dimos por concluida la reunión de ese día. 

 

** Segunda Reunión (virtual): **

Fecha: [02/04/24] 

Duración: [Aproximadamente 2 – 3 horas] 

Para el segundo día de reunión, teníamos planeado grabar el video correspondiente a la actividad. Sin embargo antes de proceder, nos aseguramos de revisar detenidamente la guía para verificar si había algún paso adicional que debíamos realizar. Durante esta revisión, identificamos que faltaba configurar la conexión Telnet. Esta configuración era crucial para establecer una comunicación bidireccional entre dispositivos a través de la red y acceder a la interfaz de línea de comandos (CLI) de otros dispositivos de red, como el router y los switches en este caso, para configurar, administrar y monitorear su funcionamiento. 

Una vez completada esta configuración, procedimos a verificar su funcionamiento utilizando el comando "telnet" y también otra cosa importante que nos hacia falta era identificar cuál era el puente raíz en nuestra topología de red. Después de confirmar que todos los elementos estaban correctamente configurados y funcionando según lo esperado, procedimos a grabar el video explicando este laboratorio. 

# Conclusión
En conclusión, la implementación y configuración de redes de área local (LAN) con el uso de Virtual LANs (VLANs) son elementos esenciales para mejorar la eficiencia, seguridad y administración de una infraestructura de red. Durante el laboratorio realizado en Cisco Packet Tracer, basado en nuestra actividad previa de refuerzo #2.3, se evidenció la importancia de comprender y aplicar adecuadamente los conceptos de VLAN para garantizar una conectividad óptima entre dispositivos en diferentes segmentos de red.

# Referencias
[1] DigitalWorld, “Configurar enrutamiento Inter-VLAN (router-on-a-stick) en Cisco Packet Tracer 2022”, YouTube, 2022. [Online]- Disponible en: https://www.youtube.com/watch?v=woNlA96ohH8 [Accessed: Mar. 27, 2024]

[2] IBM, “Redes de área local virtuales (VLAN)”, 2021. [Online]. Disponible en: https://www.ibm.com/docs/es/aix/7.1?topic=cards-virtual-local-area-networks [Accessed: Mar. 30, 2024]

[3] Mastering IT, "Como crear VLANs en Switches Cisco y conectar computadoras VLANs", YouTube, 2021. [En línea]. Disponible en: https://www.youtube.com/watch?v=QpZcjk01vUY [Accessed: Mar. 26, 2024]

[4] L. Oliveira, “¿Qué es una LAN? Una aproximación a las redes locales”, 2023. [Online]. Disponible en: https://nordvpn.com/es/blog/que-es-una-red-lan/ [Accessed: Mar. 30, 2024]

[5] R. Gomez, "CCNA: uso y configuracion de la vlan nativa y sin uso", YouTube, 2020. [En línea]. Disponible en: https://www.youtube.com/watch?v=cBX_PZLLvMk [Accessed: Mar. 26, 2024]

[6] NetTel Academyhttps, "Cómo configurar TELNET en Packet Tracer", YouTube, 2020. Disponible en https://youtu.be/zeUAApMvXog?list=TLPQMDMwNDIwMjSHPO8EpIZTMA [Accessed: Abr. 2, 2024]





