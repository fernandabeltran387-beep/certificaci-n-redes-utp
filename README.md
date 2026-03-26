# certificaci-n-redes-utp
Repositorio académico que documenta el proceso de certificación de redes UTP mediante el uso de un certificador profesional.


1. Objetivos de la Actividad 
●  Técnico: Ejecutar pruebas de certificación en puntos de red físicos utilizando 
equipo especializado. 
●  Normativo: Verificar el cumplimiento de estándares TIA/EIA-568 en 
categorías y desempeño. 
●  Gestión: Documentar procesos técnicos y resultados utilizando un repositorio 
Git (Markdown).


1. Contenidos a documentar.
●  Mapa de Cableado (Wiremap): Continuidad y correcta posición de los pines 
(Normas T568A/B). 
●  Longitud: Distancia del cable (Límite de 90m para el enlace permanente). 
●  Pérdida de Inserción (Atenuación): Debilitamiento de la señal a lo largo del 
cable. 
●  Paradiastofonía (NEXT): Interferencia entre pares adyacentes en el extremo 
cercano. 

- Wiremap: El Wiremap verifica la continuidad y correcta conexión de los conductores del cable de red (pines 1–8). Permite detectar cables abiertos (sin conexión),
  cortocircuitos, pares cruzados y pares invertidos.
  Se basa en los estándares T568A y T568B, lo cual es un resultado correcto indica que cada pin está conectado al pin correspondiente en el otro extremo.


- Longitud: Mide la distancia total del cable utilizando señales eléctricas (TDR).
  Límite recomendado: 90 metros (enlace permanente según norma) e incluye margen para patch cords (hasta 100 m total)
  Si se excede, puede haber pérdida de señal o fallas de transmisión.


- Atenuación: Es la reducción de la intensidad de la señal a medida que viaja por el cable.
  Causas principales: Longitud excesiva, calidad del cable, interferencias
  Con valores altos de atenuación hay peor rendimiento de red.
    

- Paradiastofonía: Es la interferencia entre pares de cables dentro del mismo cable, medida en el extremo cercano.
  Ocurre cuando una señal “se mete” en otro par y también afecta la calidad de transmisión.
  Valores bajos de NEXT = mejor calidad.
  Valores altos = interferencia (posible FAIL).



2. Funciones de la Certificadora.
●  Auto-Test: Ejecución de la suite completa de pruebas según la categoría 
(Cat 5e, 6, 6a). 
●  Verificación de PoE: Capacidad de carga y voltaje disponible en el hilo. 
●  Prueba de DHCP/Ping: Verificación de conectividad lógica y asignación de 
IP tras la capa física. 
●  Localizador de Fallas (TDR): Función para identificar a cuántos metros 
exactos se encuentra un corte o cortocircuito.

- Auto-Test: Ejecuta automáticamente todas las pruebas de certificación según la categoría (Cat 5e, Cat 6, Cat 6A) e incluye Wiremap, Longitud, Atenuación, NEXT y
  entrega resultado final; Pass o Fail.



- Verificación de PoE: Detecta si el puerto entrega Power over Ethernet y permite ver el voltaje disponible, tipo de PoE (802.3af/at/bt), siendo útil para
  cámaras IP teléfonos VoIP y APs.


- Prueba de DHCP / Ping: Evalúa conectividad lógica (capa de red) y sus funciones son Solicita IP automáticamente (DHCP), verifica conexión con un destino (Ping)
  y confirma que la red funciona más allá del cable físico.

    

- Localizador de Fallas (TDR): Utiliza reflectometría para detectar fallas en el cable  y permite identificar cortes, cortocircuitos y distancia exacta de la falla.



   






  









