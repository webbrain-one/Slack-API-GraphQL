

## Info

Este es un ejemplo básico que muestra la implementación más básica de una API de GraphQL.

## Prerrequisitos

Necesitarás tener lo siguiente instalado correctamente en tu computadora:
* [Yarn](https://yarnpkg.com/en/docs/install)

## Instalación

1. Clona el repositorio
```bash
git clone git@github.com:AdamZaczek/Slack-API-GraphQL.git
cd Slack-API-GraphQL
```

2. Instala las dependencias
```bash
yarn
```

3. Necesitarás tu propio token de Slack. Puedes generar y probarlo en la página oficial de la API de Slack. Enlace a uno de los métodos: https://api.slack.com/methods/im.list/test

Una vez que tengas un token, cópialo en './config/environment'.

4. Ejecuta el servidor
```bash
yarn start
```
