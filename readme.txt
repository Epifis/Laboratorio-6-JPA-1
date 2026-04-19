Efecto de @OneToMany en la tabla Producto:

Al agregar la anotación @OneToMany(cascade=ALL, mappedBy="competitor") en la entidad Competitor y @ManyToOne(cascade=ALL) en la entidad Producto, se establece una relación uno-a-muchos entre competidores y productos. El efecto principal sobre la tabla PRODUCTOS es la creación automática de una columna de llave foránea llamada COMPETITOR_ID. Esta columna almacena el ID del competidor al que pertenece cada producto. La anotacion mappedBy="competitor" en Competitor le indica a JPA que el dueño de la relacion es la entidad Producto, por lo que NO se crea una tabla intermedia. La estructura de la tabla COMPETITORS permanece inalterada.

Servicio de Login implementado:
- Endpoint: POST /competitors/login
- Body: {"email": "usuario@email.com", "password": "contraseña"}
- Respuesta exitosa (200): Retorna el objeto Competitor completo
- Error (401): Lanza NotAuthorizedException cuando las credenciales son invalidas