## 1. Glossary
1.	**User:** Person who is the end-user of the system.
2.	**Transaction:** A record of money that has moved in and out of accounts.
3.	**Graph:** A mathematical representation of a network and it describes the relationship between lines and points.
4.	**Sub-Graph:** A sub-set of a graph.
5.	**Visualization:** Graphical representation of information and data.
6.	**Sender:** A person or account that money moves from.
7.	**Receiver:** A person or account that money moves to.
8.	**Amount: **The money moved from one account to another account.
9.	**Node:** Representation of a point of a network.
10.	**Edge:** Representation of a line of a network.
11.	**Open API:** API description format for REST APIs. (formerly “Swagger Specification”)
12.	**REST API:** An application program interface (API) that uses HTTP requests to GET, PUT, POST and DELETE data. (Representational state transfer)


## 2. Functional Requirements
1.	User shall be able to list available transaction sub-graph list,
2.	User shall be able to choose a sub-graph to be visualized,
3.	User shall see visualization of a transaction sub-graph,
4.	User shall be able to see the name, the description and the date of the chosen transaction sub-graph,
5.	User shall be able to filter and visualize a transaction sub-graph by sender information,
6.	User shall be able to filter and visualize a transaction sub-graph by receiver information,
7.	User shall be able to filter and visualize a transaction sub-graph by the amount of the transaction,
8.	User shall be able to select a node or edge of a sub-graph and drag the schema,
9.	User shall be able to zoom-in or zoom-out the visualization of the sub-graph.

## 3. Non-Functional Requirements
1.	Graph data should be provided via OPEN API.
2.	Web services should be provided in REST architecture in order to be consumed by other apps.
3.	System shall be maintainable.
4.	The visualization shall have loading duration less than 20 seconds.
5.	The system should have a multi-tier architecture.
