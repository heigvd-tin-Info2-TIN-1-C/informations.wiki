L'outil [docker](https://www.docker.com/products/docker-desktop) est utilisé pour le développement et le debug des labos et travaux dirigés.

## Image docker pour INFO2

L'image docker pour info2 est : [314rch/info:latest](https://hub.docker.com/repository/docker/314rch/info).

Cette image inclut : 
* vscode,
* gcc,
* gdb,
* make,
* zsh.

## Etapes pour ouvrir l'IDE 
- lancer `Docker Desktop`
- ouvrir `PowerShell` (Windows) ou `Terminal` (macOS) et lancer la commande

  ```console
  > docker run -it -p 127.0.0.1:8080:8080 -v 'WORKDIR:/home/coder/.local/share/code-server' -v 'WORKDIR:home/coder/project' 314rch/info
  ```
- ouvir un ~vrai~ navigateur (Chrome, Opera, Firefox, Safari) et taper
  ```web
  http://127.0.0.1:8080/folder=/home/coder/project
  ```
		