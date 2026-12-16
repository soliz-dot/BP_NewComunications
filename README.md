# BP_NewComunications

Proyecto de Unreal Engine (`BlueprintCommunication.uproject`).

Descripción del proyecto.
BP_NewComunications es un proyecto desarrollado en Unreal Engine enfocado en la comunicación entre Blueprints y la progresión de mecánicas 
de movimiento a lo largo de tres niveles. El jugador comienza con el control básico de caminar y, conforme avanza, desbloquea nuevas habilidades 
como agacharse, saltar y correr rápido (sprint), interactuando con un sistema de checkpoints y plataformas dinámicas que suben, rotan y desaparecen.

Integrantes del equipo.
-Genesis Sierra 
-Sofia Rivera
-Isabella Zeledon

Instrucciones para ejecutar el juego.
1)Requisitos previos
-Git instalado en tu equipo.
-Unreal Engine (indica aquí la versión exacta con la que trabajas).
-Acceso al repositorio en GitHub.

2)Descargar (clonar) el repositorio
-Abre una terminal o consola de Git en la carpeta donde quieras guardar el proyecto y ejecuta:
-git clone https://github.com/soliz-dot/BP_NewComunications.git
-Luego entra a la carpeta del proyecto:
cd BP_NewComunications

3)Abrir el proyecto en Unreal Engine
-Dentro de la carpeta del repositorio, localiza el archivo BlueprintCommunication.uproject.
-Haz doble clic sobre BlueprintCommunication.uproject para abrirlo en Unreal Engine (o ábrelo desde Unreal Project Browser buscando el archivo .uproject).
-Si Unreal te pregunta si deseas recompilar módulos o indica que falta algún complemento o versión del motor, revisa el aviso antes de continuar.

4)inámica de trabajo en equipo: pull y push
-Cuando varias personas trabajan en el mismo repositorio, el ciclo básico es: traer cambios (pull) -> trabajar -> guardar (commit) -> subir cambios (push).
-Traer cambios de otras personas (git pull)
-Úsalo antes de empezar a trabajar (y antes de subir tus cambios) para descargar lo que otras personas hayan subido a la rama main:
git pull origin main

5)Guardar y subir tus cambios (commit y push)
-Revisa qué archivos modificaste o creaste:
git status
-Prepara los cambios:
git add .
-Guarda un punto de control con un mensaje claro de lo que hiciste:
git commit -m "Describe aqui tu cambio"
-Sube tus cambios al repositorio remoto en GitHub:
git push origin main


Descripción de las mecánicas implementadas
-Nivel 1: Base modificado
El personaje únicamente tiene habilitada la mecánica de caminar.
Sirve como punto de partida para familiarizarse con el control básico del personaje y el recorrido inicial.

-Nivel 2: Agacharse y sistema de checkpoints
Desbloqueo de agacharse: el personaje adquiere la habilidad de agacharse para poder superar obstáculos bajos y completar el recorrido.
Sistema de checkpoints: se implementaron puntos de control a lo largo del nivel para que, en caso de que el jugador caiga, reaparezca 
en el último checkpoint alcanzado sin tener que reiniciar todo el nivel.

-Nivel 3: Salto, sprint y plataformas dinámicas
Desbloqueo de salto: el personaje obtiene la capacidad de saltar para cruzar vacíos y alcanzar zonas elevadas.
Sprint: se implementó la mecánica de correr rápido para que el jugador tenga mayor movilidad y control en los tramos del nivel.
Plataformas dinámicas: el recorrido incorpora plataformas con distintos comportamientos (plataformas que suben y bajan, que rotan y que desaparecen),
obligando al jugador a combinar el salto, el sprint y el cálculo del tiempo para llegar al final.
