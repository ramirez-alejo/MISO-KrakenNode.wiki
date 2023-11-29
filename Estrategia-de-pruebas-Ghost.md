# Estrategia de pruebas Ghost
A continuación les presentamos la estrategia de pruebas para la aplicación Ghost en su versión 5.68.0.
## 1. Aplicación bajo pruebas
- **Nombre de la aplicación:** Ghost
- **Versión:** 5.68.0
### Descripción
Ghost es una plataforma de gestión de contenidos (CMS) que hace parte de la iniciativa [Open Subscription Platforms](https://opensubscriptionplatforms.com/) con la que se busca que los creadores de contenidos mantengan la propiedad de sus creaciones y la información de sus lectores.

Ghost es mantenido por **Ghost Foundation**, quienes son una organización sin ánimo de lucro. [Ghost es open source](https://github.com/TryGhost/Ghost/blob/main/LICENSE) bajo una licencia MIT.

El objetivo de Ghost es que los creadores de contenidos profesionales puedan crecer su negocio, a partir de uan app que les permita crear, compartir y crear una comunidad que se pueda suscribir a los contenidos de su interés.

Para el objeto de la ejecución de las pruebas, tenemos este [ambiente en Azure](https://equipo16-568.azurewebsites.net/) donde se instaló una imagen de Ghost:5.68.0.

La url del ambiente es: [https://equipo16-568.azurewebsites.net/](https://equipo16-568.azurewebsites.net/)

### Listado de funcionalidades a probar
- Login
- Publicaciones (Posts)
- Páginas (Pages)
- Etiquetas (Tags)
- Miembros
- Menú

### Diagrama de arquitectura

![diagrama de arquitectura](https://github.com/ramirez-alejo/MISO-KrakenNode/assets/142316821/6f5c17e9-debc-4b12-a39a-a49b8ac43c18)

### Diagrama de contexto
![diagrama de contexto](https://github.com/ramirez-alejo/MISO-KrakenNode/assets/142316821/aa635a08-b580-444b-9104-9240f18ead4a)

### Modelo de datos
![modelo de datos](https://github.com/ramirez-alejo/MISO-KrakenNode/assets/142316821/33b38ce1-4fd7-4f2e-9ba9-7f5e6858268c)

### Modelo de GUI
![image](https://github.com/ramirez-alejo/MISO-KrakenNode/assets/142316821/7f8ff730-c0cd-49f3-a7b6-3f3fd695e71f)

[Descargar modelo de GUI](https://drive.google.com/file/d/1AYVidLh77P6LjHg0-inSmj3sKnX7BL47/view?usp=sharing)

## 2. Contexto de la estrategia de pruebas
### 2.1 Objetivos
- Mediante pruebas manuales explorar la aplicación y verificar que el comportamiento del administrador de Ghost y del sitio de miembros funcione correctamente.
- Realizar pruebas de reconocimiento automáticas y sin sesgos para aumentar la cobertura de las pruebas.
- Cubrir con pruebas automatizadas de extremo a extremo las secciones más sensibles de la aplicación.
- Implementar pruebas de regresión visual para identificar posibles diferencias significativas entre versiones de navegadores.
- Probar la aplicación con datos aleatorios para identificar posibles errores al momento de ingresar datos inesperados en los campos.
- Consolidar el inventario de casos de pruebas de la aplicación para desarrollos futuros.

### 2.2 Duración de la iteración de pruebas:
El tiempo de la iteración será de **8 semanas**.

El esfuerzo de nuestro equipo de automatización de pruebas será repartido de la siguiente manera:
- Pruebas de exploración manual: 32 horas
- 

