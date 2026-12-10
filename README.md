# LarrainVial Crea Tu Propuesta

Herramienta web para armar propuestas de inversión a partir de las fichas técnicas (PDF) de los fondos.

**Usar la aplicación:** https://vicentecantergiani1.github.io/Crea-Tu-Propuesta-LV/

- Cada gestor entra con su propia cuenta (solo correos @larrainvial.com).
- Los prospectos, con su cuestionario, fichas y propuestas, se guardan en la cuenta de cada gestor (Supabase). Se pueden abrir desde cualquier computador.
- En **Prospectos guardados → Compartir** puedes dar acceso a otro gestor, con permiso **Ver** o **Editar**. Los prospectos que te compartieron aparecen en tu lista con la etiqueta *Solo ver* o *Puede editar*.
- Para instalarla como aplicación: en Chrome o Edge, abre el menú ⋮ → *Transmitir, guardar y compartir* → *Instalar página como aplicación*.

## Configuración técnica

- Base de datos y acceso: Supabase, proyecto `ysscoodzytgivqpajhqy`. Las tablas y las reglas de acceso están en `supabase_configuracion.sql`.
- El archivo `index.html` contiene solo la clave pública (*publishable*) de Supabase, que está hecha para ir en la página. **Nunca subas a este repositorio la clave secreta (*secret* / *service_role*) ni la contraseña de la base de datos.**
- Cada gestor ve solo sus prospectos y los que le compartieron. Esto lo aplican las reglas de seguridad de la base de datos (Row Level Security), no la página.
