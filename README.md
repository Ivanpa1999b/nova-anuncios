# Anuncios de NOVA

Lista firmada de patrocinios que muestra la versión gratuita de NOVA en un hueco aparte (nunca en el chat ni en lo que generas).

- `anuncios.json`: la lista, firmada con Ed25519. NOVA la descarga con un GET sin parámetros, sin cookies ni datos del usuario, y la descarta si la firma no cuadra o ha caducado.
- La clave privada **no** está aquí: está solo en el PC de quien firma (`%USERPROFILE%\.nova-anuncios\`).
- Para cambiar los anuncios: editar la lista, firmarla con `tools/dev/firmar_anuncios.py` del repositorio de NOVA y subir `anuncios.json`.
