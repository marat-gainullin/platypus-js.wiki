If you want turn on authentication in Platypus application you should go through several steps.
1. First of all. You should check ?authentication? option in project settings.
2. Next step is define way to persist users and roles. For example you can use simple Tomcat way and persist users in xml file. But we use more complicate way we will persist users in database.
3. We created 2 tables one for users one for roles. 
4. User's table will has two columns "name" and "pass". "name" column can contains only unique user names.
5. Role's table will has 3 columns "id", "username", "role".
6. In server.xml file you should uncomment section with name ..... Update table names and field names.
Awesome. Now you can use authentication. To get additional information read following [article](http://tomcat.apache.org/tomcat-8.0-doc/realm-howto.html#JDBCRealm)

                                                                                
