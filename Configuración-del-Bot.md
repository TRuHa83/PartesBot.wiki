El archivo config.json define los parámetros de operación de PartesBot. Este archivo se encuentra en el directorio configurado (/Config). Si el archivo no existe al iniciar el bot, se generará automáticamente un config.json con todos los valores configurados a null.

### Estructura del config.json por Defecto
```json
{
  "BOT": false,
  "NAME": null,
  "ENTRY": null,
  "EXIT": null,
  "REGISTRATION": null,
  "RESET": null
}
```
### Descripción de los Parámetros
* `BOT` (boolean): Indica si el bot iniciará automáticamente (true) o permanecerá inactivo (false).
* `NAME` (string): Define el nombre del usuario, por defecto null.
* `ENTRY` (string): Hora de entrada registrada, por defecto null.
* `EXIT` (string): Hora de salida registrada, por defecto null.
* `REGISTRATION` (string): Hora de inicio automático del registro, por defecto null.
* `RESET` (string): Hora a la que el bot finalizará el día, bloqueando modificaciones posteriores, por defecto null.

### Requisitos
Éste debe ser configurado para iniciar el bot.
Se puede configurar editando el archivo o desde el mismo Bot