# [GIT](https://git-scm.com/)

## Comandos

### Establecer nombre y correo de git
```
git config --global user.name "ivan herrera"
```
```
git config --global user.email "ivan@mail.com"
```
```
git config list
```
### Inicializar un repositorio vacio
```
git init
```

### Incluir un archivo al control de código fuente
```
git add nameOfFile
```

### Confirmar cambios
```
git commit -m "comment about commit"-u
```

### Obtener control remoto de un servidor
```
git remote add origin http://server.remote/sourcecontrol
```

### Subir los archivos al servidor
```
git push -u origin --all
```

## Agregar origen y enviar cambios
```
git remote add origin https://domain@dev.azure.com/company
```

```
git push -u origin --all
```