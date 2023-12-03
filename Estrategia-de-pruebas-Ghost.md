A continuación les presentamos la estrategia de pruebas para la aplicación Ghost en su versión 5.68.0.
# 1. Aplicación bajo pruebas
- **Nombre de la aplicación:** Ghost
- **Versión:** 5.68.0
## Descripción
Ghost es una plataforma de gestión de contenidos (CMS) que hace parte de la iniciativa [Open Subscription Platforms](https://opensubscriptionplatforms.com/) con la que se busca que los creadores de contenidos mantengan la propiedad de sus creaciones y la información de sus lectores.

Ghost es mantenido por **Ghost Foundation**, quienes son una organización sin ánimo de lucro. [Ghost es open source](https://github.com/TryGhost/Ghost/blob/main/LICENSE) bajo una licencia MIT.

El objetivo de Ghost es que los creadores de contenidos profesionales puedan crecer su negocio, a partir de uan app que les permita crear, compartir y crear una comunidad que se pueda suscribir a los contenidos de su interés.

Para el objeto de la ejecución de las pruebas, tenemos este [ambiente en Azure](https://equipo16-568.azurewebsites.net/) donde se instaló una imagen de Ghost:5.68.0.

La url del ambiente es: [https://equipo16-568.azurewebsites.net/](https://equipo16-568.azurewebsites.net/)

## Listado de funcionalidades a probar
- Login
- Publicaciones (Posts)
- Páginas (Pages)
- Etiquetas (Tags)
- Miembros
- Configuración
- Menú

## Diagrama de arquitectura

![diagrama de arquitectura](https://github.com/ramirez-alejo/MISO-KrakenNode/assets/142316821/6f5c17e9-debc-4b12-a39a-a49b8ac43c18)

## Diagrama de contexto
![diagrama de contexto](https://github.com/ramirez-alejo/MISO-KrakenNode/assets/142316821/aa635a08-b580-444b-9104-9240f18ead4a)

## Modelo de datos
![modelo de datos](https://github.com/ramirez-alejo/MISO-KrakenNode/assets/142316821/33b38ce1-4fd7-4f2e-9ba9-7f5e6858268c)

## Modelo de GUI
![image](https://github.com/ramirez-alejo/MISO-KrakenNode/assets/142316821/7f8ff730-c0cd-49f3-a7b6-3f3fd695e71f)

[Descargar modelo de GUI](https://drive.google.com/file/d/1AYVidLh77P6LjHg0-inSmj3sKnX7BL47/view?usp=sharing)
2. Contexto de la estrategia de pruebas
## 2.1 Objetivos
- Mediante pruebas manuales explorar la aplicación y verificar que el comportamiento del administrador de Ghost y del sitio de miembros funcione correctamente.
- Realizar pruebas de reconocimiento automáticas y sin sesgos para aumentar la cobertura de las pruebas.
- Cubrir con pruebas automatizadas de extremo a extremo las secciones más sensibles de la aplicación.
- Implementar pruebas de regresión visual para identificar posibles diferencias significativas entre versiones de navegadores.
- Probar la aplicación con datos aleatorios para identificar posibles errores al momento de ingresar datos inesperados en los campos.

## 2.2 Duración de la iteración de pruebas:
El tiempo de la iteración será de **8 semanas**.

El esfuerzo de nuestro equipo de automatización de pruebas será repartido de la siguiente manera:
- Planeación y kickoff: 8 horas
- Pruebas de exploración manual: 24 horas
- Pruebas e2e: 40 horas
- Pruebas de reconocimiento aleatorias: 32 horas
- Pruebas de regresión visual: 40 horas
- Pruebas de validación con datos aleatorios: 48 horas
- Análisis de resultados y documentación 64 horas

Esfuerzo total del equipo: 256 horas.

## 2.3 Presupuesto de pruebas:

El costo total estimado del proyecto será de: COP 11.596.102.

A continuación se detallan estos costos discriminando los recursos humanos y de cómputo destinados al proyecto.

### 2.3.1 Recursos humanos
El proyecto contará con 4 ingenieros senior de automatización de pruebas.

El salario mensual estimado para cada ingeniero será de COP 5.100.000.

Los salarios de referencia encontrados fueron:
| Portal | Cargo | Valor  Mes| Fuente |
| --- | --- | ---: | --- |
| Glassdoor | QA Tester | entre 3M a 5M | [url](https://www.glassdoor.com.ar/Sueldos/bogota-qa-tester-sueldo-SRCH_IL.0,6_IM1064_KO7,16.htm#:~:text=%C2%BFCu%C3%A1nto%20gana%20un%20Qa%20tester,555%20en%20Bogota.) |
| Talent | Tester | 2.7M |  [url](https://co.talent.com/salary?job=tester) |
| Indeed | Tester | 5.1M | [url](https://co.indeed.com/career/tester/salaries) |

Sabemos que el proyecto necesitará de personas con experiencia en varias herramientas de automatización y experiencia demostrada. Por lo tanto tomaremos la referencia más alta de las búsquedas realizadas.

#### Cálculo del costo por hora del equipo de automatizadores

| Rubro | Valor  |
| --- | ---: |
| Salario nominal mensual  | 5.100.000  |
| Salario por hora (235h/mes) | 21.700 |
| Costo prestacional 40% | 8.680 |
| **Costo por hora** | **30.380** |

#### Costo total del equipo

El equipo tendrá una dedicación de 256 horas para el proyecto.

Costo total = COP 30.380 X 256 horas = **COP 7.777.280**

### 2.3.2 Recursos computacionales

#### Servidores
En la siguiente imagen presentamos los recursos de AWS que se utilizarán para la ejecución de la estrategia de purebas.

![image](https://github.com/ramirez-alejo/MISO-KrakenNode/assets/142316821/8ca12d07-064d-404c-94c0-304c07dad74d)

El costo mensual será de USD 532.24

El costo por los dos meses que cubrirían las 8 semanas del proyecto sería de USD 1064.48

Los servidores se necesitarán a partir de la semana 2, por lo tanto, asumiendo un consumo lineal, necesitaremos lo proporcional a 7 semanas de cómputo (87.5% del total)

**El costo aproximado de los servidores será: USD 931.42**

El costo en COP asumiendo una tasa de cambio de $4.100: **COP 3.818.822**

#### Equipos de cómputo de los ingenieros.

No se cargarán al proyecto el costo de equipos ni licencias, ya que con los equipos actuales se tendrá capacidad para realizar las actividades del proyecto.

## 2.4 Técnicas, niveles y tipos (TNT)
| Técnica | Nivel | Tipo | Objetivo |
| --- | --- | --- | --- | 
| Funcionales | Sistema | Manuales | Verificar que las funcionalidades del adminstrador de Ghost y el sitio de miembros sean correctas. |
| Funcionales | Sistema | Exploración sistemática | Encontrar casos inesperados generados aleatoriamente mediante un ripper, con lo cual podamos explorar escenarios que eviten el sesgo humano en la detección de errores. |
| Funcionales | Integración | Pruebas e2e | Mediante pruebas e2e cubrir los escenarios críticos de la aplicación que sean repetibles y se puedan correr dentro de los pipelines de integración contínua. |
| Funcionales | Integración | Pruebas de regresión visual  | Probar que la aplicación tenga un comportamiento similar en Chrome, Firefox, Safari y Brave, con los viewports más comunes en dispositivos de escritorio usando las herramientas de regresión visual. |
| Funcionales | Integración | Pruebas aleatorias |  Adicionar pruebas con datos aleatorios que puedan encontrar errores en casos extremos que nos ayuden a identificar posibles errores en los llenados de los formularios. |

## 2.5 Distribución de esfuerzo

A continuación presentamos el cronograma con las actividades por semana para la ejecución de la iteración de pruebas.

| Actividad | Esfuerzo | Sem1 | Sem2 | Sem3 | Sem4 | Sem5 | Sem6 | Sem7 | Sem8 |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| Planeación               | 08h | =08h= |       |       |       |       |       |       |       | 
| Exploratorias manuales   | 24h | =16h= | =08h= |       |       |       |       |       |       |
| e2e nuevos escenarios    | 40h | =08h= | =16h= | =12h= | =04h= |       |       |       |       |
| Ripper                   | 32h |       | =08h= | =08h= | =08h= | =08h= |       |       |       |
| Regresion visual         | 40h |       |       | =08h= | =08h= | =08h= | =08h= | =08h= |       |
| Pruebas datos aleatorios | 48h |       |       |       | =08h= | =08h= | =16h= | =16h= |       |
| Preparación resultados   | 64h |       |       | =04h= | =04h= | =08h= | =08h= | =08h= | =32h= |

