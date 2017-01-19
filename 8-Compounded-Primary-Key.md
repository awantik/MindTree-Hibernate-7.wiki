##There are 3 ways to achieve it
* Annotating members of primary key with @Id
* Create a separate class with Primary Key Elements & use @EmbeddedId
* Using Embeddable class

###1st Approach
* Annotating each member with @Id
* Mentioning the Id class with @IdClass
* Id Class should always be serializable 
* Constructor, setter-getter, equals & hashcode implemented.

###2nd Approach
* Annotating the primary key with @EmbeddedId
* Primary class should be serializable
* Constructor, setter-getter, equals & hashcode implemented.

###3rd Approach
* Annotate the Primary Key class with @Id
* Primary Key Class should be @Embeddable & Serializable 
* Constructor, setter-getter, equals & hashcode implemented.

Notes:
* Embedded Class should be serializable 
* Should have implemented hashcode & equals
