Asegurarse de:

1. Importar la base de datos llamada users.sql que se encuentra en el directorio raíz del proyecto.
2. Configurar Tomcat desde Servers->Tomcat->context.xml, agregando lo siguiente:

` <Resource name="jdbc/users" auth="Container" type="javax.sql.DataSource"`
               `maxTotal="100" maxIdle="30" maxWaitMillis="10000"`
               `username="root" password="root" driverClassName="com.mysql.jdbc.Driver"`
               `url="jdbc:mysql://localhost:3306/users"/>`