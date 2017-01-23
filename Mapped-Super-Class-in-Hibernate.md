**Hierarchy of Classes - SuperBook (Base Class) -> BookSuperClass (Base Class) -> ComputerBook (Entity Class) **

###Notes
* @MappedSuperclass, Annotate each base class with this.
* Only the @Entity class needs to be mentioned in hibernate.cfg.xml.
* The contents of the base class is available in derived this & is automatically mapped into database. 

###@Transient
* Any class member that is annotated with this will not be hibernated/persisted into database.
