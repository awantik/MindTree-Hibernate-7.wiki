#MongoDB
* Cross-platform
* Document oriented database
* High performance
* High availability
* Scale-able

##Database
* Many collection live in one database.
* Physical container for collections.
* A single MongoDB server contains multiple databases.

##Collection
* Similar to table in SQL database
* A collection exists within a single database
* In RDBMS table, schema is defined by table. Collection do not define schema

##Document
* Key-Value pair.
* Dynamic Schema.

###Advantages
* Scheman-less
* No complex joins

###Applications
* Bid Data
* CMS
  Store Blog, author, comments etc. Number of comments are ever growing. SQL databases makes the solution quite complecated.
* Social Infra
* Data Storage

##Practical

###Installation & Setup
* https://docs.mongodb.com/manual/mongo/
* cd MongoDB/Server/3.4/bin
* ./mongod.exe <- Starts mongodb
* ./mongo.exe <- Starts mongo-shell

##Hibernate Integration

###Dependencies 
    
    <dependencies>
		<dependency>
			<groupId>org.hibernate.ogm</groupId>
			<artifactId>hibernate-ogm-core</artifactId>
			<version>4.0.0.Beta2</version>
		</dependency>
		<dependency>
			<groupId>org.antlr</groupId>
			<artifactId>antlr</artifactId>
			<version>3.5</version>
		</dependency>
		<dependency>
			<groupId>org.hibernate.ogm</groupId>
			<artifactId>hibernate-ogm-mongodb</artifactId>
			<version>4.0.0.Beta1</version>
			<exclusions>
				<exclusion>
					<groupId>org.mongodb</groupId>
					<artifactId>mongo-java-driver</artifactId>
				</exclusion>
			</exclusions>
		</dependency>
		<dependency>
			<groupId>org.mongodb</groupId>
			<artifactId>mongo-java-driver</artifactId>
			<version>2.11.2</version>
		</dependency>
		<dependency>
			<groupId>org.jboss.spec.javax.transaction</groupId>
			<artifactId>jboss-transaction-api_1.1_spec</artifactId>
			<version>1.0.0.Final</version>
			<scope>provided</scope>
		</dependency>

		<!-- JBoss Transactions dependency -->
		<dependency>
			<groupId>org.jboss.jbossts</groupId>
			<artifactId>jbossjta</artifactId>
			<version>4.16.4.Final</version>
		</dependency>
	</dependencies>

###Hibernate OGM
* This is Java Persistence API for NoSQL Databases. More of a standardization. 
* This supports association, sub-classes, queries etc.
* MongoDB is just one NoSQL database, there can be many. Hibernate OGM provides one standard way to access any of the NoSQL databases.
* Hibernate OGM supports wide range of dialects such as 
  - Key/Value ( Infinispan, EhCache )
  - Document ( MongoDB )
  - Graph: ( Neo4j )
* Rich query capabilities
  - JP-QL
  - full text queries
 
