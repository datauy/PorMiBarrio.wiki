# Desarrollo PMB

### Bibliotecas agregadas

`Net::Facebook::Oauth2 (perllib/Net/Facebook)`

`Net::OAuth::Simple (perllib/Net/OAuth)`

`Net::Twitter::Lite (perllib/Net/Twitter)`

`JSON::Any (perllib/JSON)`

`Digest::HMAC (perllib/Digest)`


### Configuracion

### BD

Script para regenerar el modelo de BD: `db/regen.db.sh`

Esquema de datos de PMB:

* `db/schema_pmb_0001-social_authentication.sql`: Contiene la tabla users_pbm con informacion adicional del usuario.

* se agregaron los token scope: `email_sign_in/social` (usado para confirmar el e-mail del usuario cuando se crea una cuenta usando Facebook/Twitter) y `problem/social` (usado para guardar los datos del usuario cuando se crea un problema y el usuario es nuevo)

### Templates

* `/templates/web/pormibarrio/auth/social_signup.html`: Pagina usada para que el usuario confirme sus datos luego de iniciar sesion con Facebook/Twitter por primera vez.