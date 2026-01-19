# Instalcion proyecto en Dockerfile
`docker build -t app-python .`

# Ejecucion proyecto en Dockerfile
`docker run -it --rm -d -p 8080:5000 --name webpython app-python`

# Acceso al proyecto
`http://localhost:8080/getMyInfo`