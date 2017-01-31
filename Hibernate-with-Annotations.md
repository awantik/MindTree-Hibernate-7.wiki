###Hibernate related configuration in application.properties
* database driver
* database url
* database username
* database password
* hibernate dilect
* other hibernate configuration that earlier went to xml.

###Steps
* Create LocalSessionFactoryBean object, this will be like sessionFactory.
* Create a dataSource object of type DriverManagerDataSource()
* Add dataSource to SessionFactory after configuring it with all hibernate related configuration.
* Mention the package from which models can be obtained.