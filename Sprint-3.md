# Sprint 3

## Semana 7

**Fecha y hora**: Mayo 12 de 2025 08:00PM - 10:00PM  
**Resumen de la reunión**: 

- Realizamos ceremonia de retrospectiva y obtenemos el siguiente resultado.  
[Resultado retrospectiva sprint 2](https://uniandes-my.sharepoint.com/:b:/g/personal/ha_ramirezg1_uniandes_edu_co/EQ5DrUOYqihPudFrWj7Ny0oBPKErOmQMtajsX9DSsPIKTw?e=nrEgtN)

- Adicionalmente generamos el siguiente sprint backlog por medio de la planeación del sprint 3.  
[Sprint 3 backlog](https://github.com/users/CarlosRicoS/projects/4/views/3?filterQuery=iteration%3A%22Sprint+3%22)  

## Semana 8

Registro reunión grupal:  
**Fecha y hora**: Mayo 19 de 2025 08:00PM - 10:00PM  
**Resumen de la reunión**: 
- Revisamos estado del board del proyecto.
- Realizamos definición de las tareas pendientes para el entregable del sprint 3.
- Distribuimos tareas faltantes entre los integrantes del equipo.
- Establecimos fecha dentro de la semana para consolidar la entrega.

## Gráfica velocidad sprint 2

![Velocidad sprint 2](https://github.com/user-attachments/assets/1ee37a1c-1521-4b2d-8a1e-c78f663a8270)

**Reflexión**: 
- El equipo tuvo una buena velocidad iniciando el sprint y hacia el 8 de mayo ya se podía ver espacio para abordar la carga de las tareas de micro-optimizaciones, por eso se agregaron las nuevas tareas y se ve el aumento de capacidad.

- Podemos observar un mejor manejo de los tiempos, de manera que la ejecución de las tareas se distribuyó más adecuadamente en el tiempo. Así se puede evidenciar mejoría con respecto al primer sprint.

## Optimizaciones

| Nombre | Solucionado por | Pull Request |
| --- | --- | --- |
| Micro-optimización: Eliminar imports redundantes | Angel Henao | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/79)  |
| Micro-optimización: Unnecesary parent layout | Hernan Jimenez | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/82)  |
| Micro-optimización: KSP instead of Kapt | Hector Ramirez | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/84)  |
| Micro-optimización: Implementar cache para imagenes con Glidle | Hector Ramirez | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/85)  |
| Micro-optimización: Weak references on adapters data | Hernan Jimenez | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/89)  |
| Micro-optimización: Unused resources | Carlos Rico | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/83)  |
| Micro-optimización: Overdrawing  | Hector Ramirez | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/81)  |
| Micro-optimización: Invalidating All Recycler view data | Hernan Jimenez | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/80)  |
| Micro-optimización: Eliminar imports innecesarios | Angel Henao | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/80)  |
| Micro-optimización: Implementar cache with Sqlite y Room | Carlos Rico | [Link](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/issues/78)  |

## Arquitectura aplicación

[Arquitectura Sprint 3](Arquitectura-de-la-aplicación#sprint-3)

## Estrategia de pruebas - Sprint 3

### Objetivo
Validar que la aplicación implementa correctamente las historias de usuario definidas para el sprint 3, garantizando estabilidad y mejor desempeño en dispositivos Android (desde versión Lollipop ) mediante pruebas E2E manuales y automatizadas, con reporte de resultados y seguimiento de errores.

Las HU que se probaron son:

- [HU06 - Consultar la información detallada de coleccionista](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU06)
- [HU07 - Crear un álbum](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU07)
- [HU09 - Comentar un álbum](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU09)

[Estrategia de pruebas](https://uniandes-my.sharepoint.com/:w:/r/personal/c_ricos_uniandes_edu_co/Documents/Aplicaiones%20m%C3%B3viles/Estrategia%20Pruebas%20Sprint%203.docx?d=w7d03ea43be48483787c9f0cf88ef31e0&csf=1&web=1&e=WX5k4g)

### Perfilamiento de Desempeño

Para llevar a cabo el perfilamiento de desempeño, utilizamos los siguientes dispositivos físicos:

- Xiaomi POCO F2 Pro  
- Samsung S20 FE  
- Vivo Y16


**Memoria RAM**

Para comparar el uso de memoria RAM entre la versión 1.0 y la versión 2.0 de la aplicación, ejecutamos una serie de pasos idénticos en ambas versiones. Las acciones realizadas fueron las siguientes:

1. Iniciar la aplicación y esperar la carga completa del listado de álbumes.  
2. Realizar scroll hasta el final de la lista y volver a la parte superior.  
3. Abrir los detalles del primer álbum y navegar por sus tres pestañas.  
4. Regresar al listado de álbumes.  
5. Repetir los pasos 3 y 4 para dos álbumes adicionales.

Los resultados obtenidos fueron:

- Reducción en el consumo de memoria RAM en la versión optimizada.  
- Menor cantidad de objetos asignados en memoria en la versión 2.0.  
- Mayor fluidez en la interfaz gráfica y tiempos de carga reducidos gracias al uso de caché.

A continuación, se presentan capturas de pantalla que muestran el uso de memoria durante los pasos descritos anteriormente, para cada uno de los dispositivos utilizados:

- Xiaomi POCO F2 Pro - Versión 1.0  
  ![Memory V1 0 - Poco F2](https://github.com/user-attachments/assets/d1f5ab42-168f-4fe3-8301-78937debc227)

- Xiaomi POCO F2 Pro - Versión 2.0  
  ![Memory V2 0 - Poco F2](https://github.com/user-attachments/assets/16c3e2ae-59c8-4f38-8db7-2dd0ce97c8a1)

- Samsung S20 - Versión 1.0  
  ![s20_v1](https://github.com/user-attachments/assets/a5b00c79-aa32-45c4-9020-32b73b8f11a7)

- Samsung S20 - Versión 2.0  
  ![s20_v2](https://github.com/user-attachments/assets/9670d81e-518b-4dc3-b95c-7bd46f8e3f91)

- Vivo Y16 - Versión 1.0  
  ![vivo_v1](https://github.com/user-attachments/assets/4313d4ff-0633-4894-83b2-8936892c5cf8)

- Vivo Y16 - Versión 2.0  
  ![vivo_v2](https://github.com/user-attachments/assets/d1e19551-6d17-4b06-a166-5a0b411cfde6)


**Peticiones de Red**

Para el perfilamiento del uso de red, utilizamos un Xiaomi POCO F2 Pro. Las pruebas realizadas pueden verse [aquí](https://www.youtube.com/watch?v=A1p20xmgz-c).


### Evidencias Pruebas automatizadas E2E
- ListAlbumTest [HU01](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU01) <img width="1242" alt="image" src="https://github.com/user-attachments/assets/a84c7a9b-4b2b-4ae2-9931-8a3d22b11c08" />
- DetailedAlbumTest [HU02](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU02) <img width="1236" alt="image" src="https://github.com/user-attachments/assets/df154d3d-e875-4246-b82f-77e452d00891" />
- ListPerformerTest [HU03](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU03) <img width="1237" alt="image" src="https://github.com/user-attachments/assets/b60c9e7d-cbef-4cb3-aba1-ac0d6423b4cf" />
- DetailedPerformerTest [HU04](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU04) <img width="1234" alt="image" src="https://github.com/user-attachments/assets/e7ad972f-3a50-4d6d-89dc-101ff6eab6a5" />
- ListCollectorTest [HU05](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU05) <img width="1242" alt="image" src="https://github.com/user-attachments/assets/8d8d28fd-64de-4f11-a55f-cfbfaf9ba531" />
- CollectorDetailTest [HU06](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU06) <img width="1231" alt="image" src="https://github.com/user-attachments/assets/f39d2518-6bae-4e09-b454-5a7043acbd58" />
- NewAlbumTest [HU07](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU07) <img width="1238" alt="image" src="https://github.com/user-attachments/assets/8d38d5e9-318d-4e1a-a1fa-f2bcc0fe54e7" />
- DetailedAlbumTest::addCommentTest [HU09](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU09) <img width="1238" alt="image" src="https://github.com/user-attachments/assets/3327954a-1ed7-45cb-afad-370f838e9ed2" />


### Evidencias Pruebas manuales
- [HU01](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU01)

![HU01](https://github.com/user-attachments/assets/e5c4db53-f682-4a5e-b2ab-bf67154cc551)

- [HU02](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU02)

![HU02](https://github.com/user-attachments/assets/e85b0557-7cc3-42d6-8d9c-7c689ef82113)

- [HU03](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU03)

![list artists](https://github.com/user-attachments/assets/a89b7f51-f1f3-4d07-a46c-297ababd6e87)

- [HU04](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU04)

![artist details](https://github.com/user-attachments/assets/8cd01d59-b525-4a6c-a204-3a66d07457af)

- [HU05](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU05)

![HU05](https://github.com/user-attachments/assets/9caff52c-3a9f-4928-947f-4bef30e218a4)

- [HU06](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU06)

![HU06](https://github.com/user-attachments/assets/957e8711-3005-4d76-916b-88ddf81f37bf)

- [HU07](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU07)

![HU07](https://github.com/user-attachments/assets/1161b0c5-c453-42a4-9bae-294022e8fb6f)

- [HU09](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU09)

![HU09](https://github.com/user-attachments/assets/95607c5e-f54f-46d5-a454-74c8bf9a80a1)


### Pruebas de accesibilidad

- [HU01 - Tema Claro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU01)

![HU01 - Claro](https://github.com/user-attachments/assets/408fc5cc-18f4-491d-9829-ddafea813147)

- [HU01 - Tema Oscuro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU01)

![HU01 - Oscuro](https://github.com/user-attachments/assets/54c65987-4b9c-4a40-8799-f1b3a8326827)

- [HU02 - Tema Claro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU02)

![HU02 - Claro](https://github.com/user-attachments/assets/2c009573-a4e0-4f18-b22d-6382655792ea)

- [HU02 - Tema Oscuro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU02)

![HU02 - Oscuro](https://github.com/user-attachments/assets/3f0454d9-b5b8-4f1f-bfe2-ef7a57aa1ecb)

- [HU03 - Tema Claro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU03)

![HU03 - Claro](https://github.com/user-attachments/assets/8b873bcc-25a6-4c7d-9214-3c9767e56609)

- [HU03 - Tema Oscuro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU03)

![HU03 - Oscuro](https://github.com/user-attachments/assets/129fad14-63aa-4f3d-aa67-8090a723e9ab)

- [HU04 - Tema Claro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU04)

![HU04 - Claro](https://github.com/user-attachments/assets/fbb17db2-8d11-4029-ba85-bff4ae514698)

- [HU04 - Tema Oscuro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU04)

![HU04 - Oscuro](https://github.com/user-attachments/assets/b2b3c51b-2642-4359-982d-1141e3bc6c73)

- [HU05 - Tema Claro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU05)

![HU05 - Claro](https://github.com/user-attachments/assets/6e80c7ed-1bf6-4460-a25f-859d35a81c13)

- [HU05 - Tema Oscuro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU05)

![HU05 - Oscuro](https://github.com/user-attachments/assets/6ad17606-9bb9-488b-b7b0-6df940913b6b)

- [HU06 - Tema Claro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU06)

![HU06 - Claro](https://github.com/user-attachments/assets/1ae33b8a-7355-4e02-a90d-a0e603f4be4b)

- [HU06 - Tema Oscuro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU06)

![HU06 - Oscuro](https://github.com/user-attachments/assets/1f97e717-bc58-4561-8e47-dfbf4f4faae9)

- [HU07 - Tema Claro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU07)
- [HU07 - Tema Oscuro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU07)
- [HU09 - Tema Claro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU09)
- [HU09 - Tema Oscuro](https://github.com/CarlosRicoS/MISW4203-aplicaciones-moviles/wiki/HU09)


### Pruebas aleatorias tipo Monkey.

Se realiza ejecución de las pruebas aleatorias de reconocimiento utilizando la herramienta Monkey con el **SEED  123456789** por medio del siguiente comando:

```shell
# Start screen recording and store its PID
adb shell screenrecord /sdcard/monkey_test.mp4 &

# Run Monkey
adb shell monkey -p co.edu.uniandes.miso.vinilos --pct-syskeys 0 --pct-motion 0 --pct-anyevent 0 --pct-flip 0 --pct-pinchzoom 0 --pct-rotation 1 --throttle 200 -s 123456789 -v 100000 > monkey_stdout.log 2> monkey_stderr.log;

# Stop screen recording gracefully by sending SIGINT (signal 2) to all screenrecord processes
adb shell pkill -2 screenrecord

# Wait a short while to allow screenrecord to finalize the MP4 file
sleep 2

# Pull the recorded video from the device
adb pull /sdcard/monkey_test.mp4
```

Se obtienen como resultados los siguientes logs:
  - [Monkey logs]()
  - [Monkey error logs]()

### Pruebas de exploración sistemática con TestLab Robo - Firebase.


