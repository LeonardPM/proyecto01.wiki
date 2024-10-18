1.    Clonar (git clone) el repositorio en sus máquinas personales; usar git-bash
![Captura de pantalla 2024-10-17 195951](https://github.com/user-attachments/assets/56ef05a1-b819-4f05-a8d8-8de463b097ce)

2.    Crear un proyecto con el IDE de programación Netbeans, llamado proyecto01, el proyecto debe ser ubicado en la carpeta creada mediante el proceso de clonación.
![Captura de pantalla 2024-10-17 200446](https://github.com/user-attachments/assets/58824f13-dbb8-4eab-92ab-88e282f739dc)

3.    En la clase Java (.java) creada mediante el proyecto de Netbeans, agregar el siguiente texto, para que se presente dicha información al ejecutar el programa:

Ejemplo básico de Java
Versionado a través de Git
Manejado desde GitHub
Recuerde usar la sentencia

System.out.println("Ejemplo básico de Java Versionado a través de Git Manejado desde GitHub");
![Captura de pantalla 2024-10-17 201140](https://github.com/user-attachments/assets/5f644bcc-4699-4713-9747-7714c9b64091)

4.    Regresar al git-bash (verificar que estemos dentro de la carpeta clonada, pwd)
![Captura de pantalla 2024-10-17 201531](https://github.com/user-attachments/assets/44274f24-dbe0-4156-b4b5-ec0b45a75c4d)

5.    Ejecutar el comando

git status
![Captura de pantalla 2024-10-17 201637](https://github.com/user-attachments/assets/88707e2a-3447-49a2-94db-8e83541a3dbb)

Analizar la salida en consola

6.    Ejecutar el comando
![Captura de pantalla 2024-10-17 201751](https://github.com/user-attachments/assets/7b75073d-0d12-4318-a88e-7712b105c207)

git add .

7.    Ejecutar el comando
![Captura de pantalla 2024-10-17 201900](https://github.com/user-attachments/assets/4f2c14ad-abb7-4832-b930-9f0c016fb369)

git commit -a -m "primer commit"

8.    Ejecutar el comando
![Captura de pantalla 2024-10-17 201931](https://github.com/user-attachments/assets/44fc2977-f3cb-49de-a55a-d41efdda5778)

git push

Es posible que deba usar el proceso de autenticación con el token (creado previamente)

9.    Verificar que el repositorio en su cuenta de GitHub esté actualizado; en caso de no estar actualizado, debe revisar los casos previos.
![image](https://github.com/user-attachments/assets/aab9bbd8-e425-4548-bbb3-12dd2edac1c2)

10.   Modificar la clase de Java creada en el proyecto de Netbeans, con el siguiente texto, para que se muestre cuando se ejecute el programa:
![image](https://github.com/user-attachments/assets/e1a07d99-d762-4143-95d4-594ffab04d5d)
Ejemplo de Java
Manejado desde GitHub
Versionado a través de Git
Creado por <ubicar su usuario de github>

11.Ejecutar el comando
![Captura de pantalla 2024-10-17 202715](https://github.com/user-attachments/assets/3bec548c-de21-4ffa-a62d-44e5f6cf3c13)

git add .

En esta circunstacia el comando git add sería opcional; pues, no hay archivos nuevos que gestionar, solo archivos modificados.

12.Ejecutar el comando
![Captura de pantalla 2024-10-17 202844](https://github.com/user-attachments/assets/b0320f69-3597-49d7-9296-2359ab16defd)

git commit -a -m "segundo commit"

13.  Ejecutar el comando
![Captura de pantalla 2024-10-17 202913](https://github.com/user-attachments/assets/f4c41c3e-cbef-479e-9944-7484ff8bcd05)

git push

14.  Verificar que el repositorio en su cuenta de github esté actualizado.
![Captura de pantalla 2024-10-17 203008](https://github.com/user-attachments/assets/ed160d94-b656-4562-a855-483d29123cc3)

15.  Crear un proyecto con el IDE de programación Netbeans, llamado proyecto02, el proyecto debe ser ubicado en la carpeta creada mediante el proceso de clonación.
![Captura de pantalla 2024-10-17 203540](https://github.com/user-attachments/assets/a9fd57fa-9fcb-4fa5-b6e7-a7b122633dfe)

16.  En la clase de Java creada mediante el proyecto de Netbeans, agregar el siguiente texto, para que se presente al ejecutar el programa:
![Captura de pantalla 2024-10-17 203721](https://github.com/user-attachments/assets/88c448c7-8131-4533-89a0-00778228d425)

Ejemplo dos básico de Java
Versionado a través de Git
Manejado desde GitHub
Además se usar GitHubClassroom

17.  Regresar al git-bash (verificar que estemos dentro de la carpeta clonada)
![Captura de pantalla 2024-10-17 203836](https://github.com/user-attachments/assets/1e47e21b-79c7-4352-af12-80e250668b3c)

18.  Ejecutar el comando
![Captura de pantalla 2024-10-17 203910](https://github.com/user-attachments/assets/887f77ba-3a61-4884-ac40-a09a20081c21)

git status

Analizar la salida en consola

19.  Ejecutar el comando
![Captura de pantalla 2024-10-17 203944](https://github.com/user-attachments/assets/26229aac-55ef-4d04-8af4-025abf6e4e4a)

git add .

20.  Ejecutar el comando
![Captura de pantalla 2024-10-17 204049](https://github.com/user-attachments/assets/a95dbbba-3a57-449f-8599-e737e1b7d3b0)

git commit -a -m "tercer commit, trabajando con Git y GitHubClassroom"

21.  Ejecutar el comando
![Captura de pantalla 2024-10-17 204115](https://github.com/user-attachments/assets/5c14ea30-fe69-4104-a60a-1b669b94f666)

git push

22.  Verificar que el repositorio en su cuenta de github esté actualizado.
![Captura de pantalla 2024-10-17 204234](https://github.com/user-attachments/assets/0f99b21c-4722-40f9-ab67-29644ec8b354)

A continuación, se resume/ lista los comandos más usados en Git. Si alguno de ellos, le resulta nuevo, se sugiere ejecutarlo y analizar la salida.

CONFIGURACIÓN BÁSICA

Configurar nombre que salen en los commits
git config --global user.name "Nombre Usuario"

Configurar Email
git config --global user.email userName@gmail.com

INICIANDO REPOSITORIO

Iniciamos GIT en la carpeta donde esta el proyecto
git init

Clonamos el repositorio de github o bitbucket
git clone <url>

Añadimos todos los archivos para el commit
git add .

Aplicamos  el primer commit
git commit -m "Texto que identifique por que se hizo el commit"

Subimos al repositorio
git push origin master

GIT LOG

Muestra los logs de los commits
git log

Muestras los cambios en los commits
git log --oneline --stat

Muestra graficos de los commits
git log --oneline --graph

Referencia: [https://gist.github.com/dasdo/9ff71c5c0efa037441b6Enlaces a un sitio externo.](https://gist.github.com/dasdo/9ff71c5c0efa037441b6)