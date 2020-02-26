Etape à effectuer afin d'avoir VisualStudio Code dans le navigateur :

- lancer `Docker Desktop`
- ouvrir `PowerShell` (Windows) ou `Terminal` (macOS) et lancer la commande

  ```console
  > docker run -it -p 127.0.0.1:8080:8080 -v 'WORKDIR:/home/coder/.local/share/code-server' -v 'WORKDIR:home/coder/project' 314rch/info
  ```
- ouvir un ~vrai~ navigateur (Chrome, Opera, Firefox, Safari) et taper
  ```web
  http://127.0.0.1:8080/folder=/home/coder/project
  ```
		