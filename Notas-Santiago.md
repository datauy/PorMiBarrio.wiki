# Desarrollo PMB

### Bibliotecas agregadas

`Net::Facebook::Oauth2 (perllib/Net/Facebook)`

`Net::OAuth::Simple (perllib/Net/OAuth)`

`Net::Twitter::Lite (perllib/Net/Twitter)`

`JSON::Any (perllib/JSON)`

`Digest::HMAC (perllib/Digest)`


### Configuración

Se agregó a general.yaml-example:

# Social networking
FACEBOOK_APP_ID: ''          
FACEBOOK_APP_SECRET: ''

TWITTER_KEY: ''
TWITTER_SECRET: ''

### Base de datos

Script para regenerar el modelo de BD: `db/regen.db.sh`

Esquema de datos de PMB:

* `db/schema_0031-add_social_sign_in_and_id_to_users.sql`: Modificación a la tabla `users` con información adicional del usuario (Facebook ID, Twitter ID, Identity Document, etc.).

* se agregaron los token scope: `email_sign_in/social` (usado para confirmar el e-mail del usuario cuando se crea una cuenta usando Facebook/Twitter) y `problem/social` (usado para guardar los datos del usuario cuando se crea un problema y el usuario es nuevo) y `comment/social` (usado cuando se agrega un comentatio a un problema y el usuario es nuevo).

### Templates

* `/templates/web/pormibarrio/auth/social_signup.html`: Pagina usada para que el usuario confirme sus datos luego de iniciar sesion con Facebook/Twitter por primera vez.
