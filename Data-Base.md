*INTRODUCTION
Relational database
         A relational database's best use is organizing large amounts of data. Relational databases use multiple tables when defining separate types of data, unlike other databases. Relationships between specific data points in the two tables are then linked by defining that relationship. It allows for a more systematic and clears view of the data without having to repeat information.
                The main difference is that the relational database uses one instance only for every given entry. A 'flat file' system keeps repeating relational data all the time.
Example: if you have a customers database, each customer has a zip code. Right? Why not store those zip codes, unique values, in a separate table toghether with zip code area names, like 'Washington DC'. Now for each customer you only store the zip code, not the location. That way several customers that has the same zip-code will have a lookup on that number to put in the address field. That is a relational database.
          A non relational dtatabase, on the other hand, does not do this. Here the zip code and the name of where that zip code goes are stored in each and every entry.
The latter, can therfore, have same zip-codes and different addresses. Not so good in this case.
--  

          **Advantages of a relational database**
Relational databases allow the data to be clear-cut and uncluttered. Problems arise when all the data in the previous example is only contained in one table, unlike a relational database. Since each student has multiple grades, their contact information would be entered multiple times along with each grade. This is unnecessary and can create confusion when searching the database. By having they separate, as in a relational database, contact information only needs to be entered once.

Splitting data into a number of related tables brings many advantages over a flat file database. These include:
1. Data is only stored once. In the previous example, the city data was gathered into one table so now there is only one record per city. The advantages of this are
•	No multiple record changes needed
•	More efficient storage
•	Simple to delete or modify details.
•	All records in other tables having a link to that entry will show the change.

2. Complex queries can be carried out. A language called SQL has been developed to allow programmers to 'Insert', 'Update', 'Delete', 'Create', 'Drop' table records. These actions are further refined by a 'Where' clause. For example
SELECT * FROM Customer WHERE ID = 2
This SQL statement will extract record number 2 from the Customer table. Far more complicated queries can be written that can extract data from many tables at once.
3. Better security. By splitting data into tables, certain tables can be made confidential. When a person logs on with their username and password, the system can then limit access only to those tables whose records they are authorized to view. For example, a receptionist would be able to view employee location and contact details but not their salary. A salesman may see his team's sales performance but not competing teams.
4. Cater for future requirements. By having data held in separate tables, it is simple to add records that are not yet needed but may be in the future. For example, the city table could be expanded to include every city and town in the country, even though no other records are using them all as yet. A flat file database cannot do this.
5. Ease of use: The revision of any information as tables consisting of rows and columns is much easier to understand.

6. Flexibility: Different tables from which information has to be linked and extracted can be easily manipulated by operators such as project and join to give information in the form in which it is desired.

7. Precision: The usage of relational algebra and relational calculus in the manipulation of he relations between the tables ensures that there is no ambiguity, which may otherwise arise in establishing the linkages in a complicated network type database.



       *Disadvantages of the Relational Database
The main problem when using a relational database is the complexity that arises when it is first created. It is absolutely vital that the defined relationships between the tables are correct and that each set of information is linked to its pair. 
1. Performance: A major constraint and therefore disadvantage in the use of relational database system is machine performance. If the number of tables between which relationships to be established are large and the tables themselves effect the performance in responding to the SQL queries.
2. Physical Storage Consumption: With an interactive system, for example an operation like join would depend upon the physical storage also. It is, therefore common in relational databases to tune the databases and in such a case the physical data layout would be chosen so as to give good performance in the most frequently run operations. It therefore would naturally result in the fact that the lays frequently run operations would tend to become even more shared.
3. Slow extraction of meaning from data: if the data is naturally organized in a hierarchical manner and stored as such, the hierarchical approach may give quick meaning for that data.
4. Data Complexity: Data in an RDBMS resides in multiple tables, which are linked to each other through shared key values. An RDBMS does not force database designers to impose a coherent table structure; inexperienced programmers may design systems that create unnecessary complexity or limit the future development of the database through poorly chosen data types. 5. Broken Keys and Records: Relational databases require shared keys to link information spread across several tables 
6. Developer Expertise: As the complexity of a relational database increases, the skill set required by the RDBMS administrator,various users and report developers also increases. A mission-critical database may require expertise that exceeds the budget of a small business; furthermore, if the developers did not uniformly engage in best practice design, a subsequent developer may not understand hidden intricacies that could lead to broken queries or inaccurate reports. 7. Hardware Performance: Complex queries require sophisticated processing power. Although most desktop computers can manage the databases of the size and complexity often encountered in a small business setting, a database with external data sources or very complex data structures may require more powerful servers to return results within an acceptable response time.