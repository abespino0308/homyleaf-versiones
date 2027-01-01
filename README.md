# homyleaf-versiones

Versiones compiladas del firmware de HomyLeaf. La placa las busca aquí y las
instala solo cuando se confirma en su pantalla.

- `version.txt`: última versión. La primera línea es la firma digital; el resto
  indica versión, archivo, tamaño, SHA-256 y cambios.
- `homyleaf-X.Y.bin`: programa compilado de cada versión.

No edites estos archivos a mano: la firma dejaría de ser válida y la placa los
rechazaría. Se generan con `tools/publicar.py`, desde el repositorio del firmware.
