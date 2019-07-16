
# Comprovació de la instal·lació dels moduls
## Comprovació per saber si el Backend està ben configurat
Farem un `curl` a la API del Backend per tal que ens retorni un token per a un usuari del ERP.

`curl --user <usuari_erp>:<password_usuari> <url_backend>:<port_backend>/token`<br>
`curl --user <usuari_erp>:<password_usuari> <url_backend>/api/token`

Exemple de comanda:<br>
`curl --user usuari1:passwordusuari1 http://localhost:5000/token`
`{"token":"eyJhbGciOiJIUzUxMiJ9.eyJsb2dpbiI6InJvb3QiLCJwYXNzd29yZCI6ImF0cmFsbHVtLmd1aSJ9.z2FpjbtZej_OJJXjGoRUsxLtGA7mzCT6g8pQb1CeVBAEPLw0TiEVo0rV8hMik_McKVIMytuq_mWFehS75IiJ0A"}`<br>
`curl --user usuari1:passwordusuari1 http://localhost/api/token`
`{"token":"eyJhbGciOiJIUzUxMiJ9.eyJsb2dpbiI6InJvb3QiLCJwYXNzd29yZCI6ImF0cmFsbHVtLmd1aSJ9.z2FpjbtZej_OJJXjGoRUsxLtGA7mzCT6g8pQb1CeVBAEPLw0TiEVo0rV8hMik_McKVIMytuq_mWFehS75IiJ0A"}`

## Comprovació per saber si el Webgis està ben configurat
S'ha de satisfer el requeriment de tenir creat el fitxer `/home/gis/etc/tms/mapserver.conf`
amb una configuració mínima:<br>
`{`
            `'cache': {},`
            `"layers": {}`
        `}`

