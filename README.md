
# 1. Comparison of RDBMS and NoSQL

## B. MongoDB

```javascript
use ModelLab

db.createCollection("Students")

db.Students.insertMany([
    {Student_ID:101, Name:"Asha", Course:"BCA", Semester:5, Marks:80},
    {Student_ID:102, Name:"Ravi", Course:"BBA", Semester:3, Marks:70},
    {Student_ID:103, Name:"Neha", Course:"BCA", Semester:5, Marks:90},
    {Student_ID:104, Name:"Aman", Course:"BSc", Semester:1, Marks:75},
    {Student_ID:105, Name:"Priya", Course:"BBA", Semester:3, Marks:80}
])

db.Students.find()
```

## Expected Output

| Student ID | Name | Course | Semester | Marks |
|---|---|---|---|---|
| 101 | Asha | BCA | 5 | 80 |
| 102 | Ravi | BBA | 3 | 70 |
| 103 | Neha | BCA | 5 | 90 |
| 104 | Aman | BSc | 1 | 75 |
| 105 | Priya | BBA | 3 | 80 |

## Comparison

| Feature | MySQL | MongoDB |
|---|---|---|
| Schema | Predefined schema | Flexible schema |
| Storage | Tables and rows | Collections and documents |
| Flexibility | Requires table changes for new columns | New fields can be added easily |
| Scalability | Supports server upgrades and distributed configurations | Supports built-in horizontal sharding |
| Query Language | SQL | MQL |

## Result

The same student data can be stored in both MySQL and MongoDB using different database models.

---

# 2. 
```javascript
use CollegeDB

db.createCollection("Students")
```

## Insert Documents

```javascript
db.Students.insertMany([
    {Student_ID:101, Name:"Asha", Course:"BCA", Semester:5, Marks:80},
    {Student_ID:102, Name:"Ravi", Course:"BBA", Semester:3, Marks:70},
    {Student_ID:103, Name:"Neha", Course:"BCA", Semester:5, Marks:90},
    {Student_ID:104, Name:"Aman", Course:"BSc", Semester:1, Marks:75},
    {Student_ID:105, Name:"Priya", Course:"BBA", Semester:3, Marks:80}
])
```

## 1. Display All Documents

```javascript
db.Students.find()
```

## 2. Find Students from a Particular Course

```javascript
db.Students.find({Course:"BCA"})
```

## 3. Update Marks

```javascript
db.Students.updateOne(
    {Student_ID:101},
    {$set:{Marks:95}}
)
```

## 4. Delete a Student

```javascript
db.Students.deleteOne({Student_ID:105})
```

## 5. Count Total Students

```javascript
db.Students.countDocuments({})
```

## Expected Output

```text
4
```

## Result

MongoDB supports inserting, displaying, updating, deleting and counting student documents.

---

# 3.
```javascript
use CollegeDB

db.createCollection("Orders")

db.Orders.insertMany([
    {
        Order_ID:1,
        Customer:{Name:"Asha"},
        Products:[
            {Item:"Book", Price:200, Quantity:2},
            {Item:"Pen", Price:10, Quantity:2}
        ]
    },
    {
        Order_ID:2,
        Customer:{Name:"Ravi"},
        Products:[{Item:"Bag", Price:800, Quantity:1}]
    },
    {
        Order_ID:3,
        Customer:{Name:"Neha"},
        Products:[{Item:"File", Price:50, Quantity:3}]
    },
    {
        Order_ID:4,
        Customer:{Name:"Asha"},
        Products:[{Item:"Mouse", Price:600, Quantity:1}]
    },
    {
        Order_ID:5,
        Customer:{Name:"Aman"},
        Products:[{Item:"Diary", Price:100, Quantity:2}]
    }
])
```

## 1. Display Orders of a Particular Customer

```javascript
db.Orders.find({"Customer.Name":"Asha"})
```

## 2. Update Product Quantity

```javascript
db.Orders.updateOne(
    {Order_ID:1, "Products.Item":"Book"},
    {$set:{"Products.$.Quantity":3}}
)
```

## 3. Calculate Total Order Amount

```javascript
const totals = [
    {$unwind:"$Products"},
    {$group:{
        _id:"$Order_ID",
        Total:{
            $sum:{
                $multiply:[
                    "$Products.Price",
                    "$Products.Quantity"
                ]
            }
        }
    }},
    {$sort:{_id:1}}
]

db.Orders.aggregate(totals)
```

## 4. Display Orders Above ₹500

```javascript
db.Orders.aggregate([
    ...totals,
    {$match:{Total:{$gt:500}}}
])
```

## Expected Output

| Order ID | Total Amount |
|---|---:|
| 1 | ₹620 |
| 2 | ₹800 |
| 3 | ₹150 |
| 4 | ₹600 |
| 5 | ₹200 |

Orders 1, 2 and 4 have amounts above ₹500.

## Result

Embedded documents allow related customer and product information to be stored together.

---

# 4. 

```redis
SET 101 Asha
SET 102 Ravi
SET 103 Neha
SET 104 Aman
SET 105 Priya
```

## 2. Retrieve a Student

```redis
GET 101
```

## 3. Update Student Name

```redis
SET 101 "Asha Sharma"

GET 101
```

## 4. Delete a Student

```redis
DEL 105
```

## 5. Display All Available Keys

```redis
KEYS *
```

## Expected Output

```text
101
102
103
104
```

The order of keys may vary.

## Result

Redis stores and retrieves student information using key-value pairs.

---

# 5.
```sql
CREATE KEYSPACE CollegeDB
WITH replication = {
    'class':'SimpleStrategy',
    'replication_factor':1
};

USE CollegeDB;
```

## Create Table

```sql
CREATE TABLE Students (
    Student_ID INT PRIMARY KEY,
    Name TEXT,
    Course TEXT,
    Semester INT,
    Marks INT
);
```

## Insert Five Records

```sql
INSERT INTO Students
(Student_ID,Name,Course,Semester,Marks)
VALUES (101,'Asha','BCA',5,80);

INSERT INTO Students
(Student_ID,Name,Course,Semester,Marks)
VALUES (102,'Ravi','BBA',3,70);

INSERT INTO Students
(Student_ID,Name,Course,Semester,Marks)
VALUES (103,'Neha','BCA',5,90);

INSERT INTO Students
(Student_ID,Name,Course,Semester,Marks)
VALUES (104,'Aman','BSc',1,75);

INSERT INTO Students
(Student_ID,Name,Course,Semester,Marks)
VALUES (105,'Priya','BBA',3,80);
```

## 1. Display All Records

```sql
SELECT * FROM Students;
```

## 2. Retrieve Students from a Particular Course

```sql
CREATE INDEX ON Students (Course);

SELECT * FROM Students
WHERE Course='BCA';
```

## 3. Update Marks

```sql
UPDATE Students
SET Marks=95
WHERE Student_ID=101;
```

## 4. Delete Student

```sql
DELETE FROM Students
WHERE Student_ID=105;

SELECT * FROM Students;
```

## Result

Cassandra stores student records in a wide-column database and supports basic database operations.

---

# 6. 
## Create Table

```ruby
create 'Students', 'personal', 'academic'
```

## Insert Five Student Records

```ruby
put 'Students','101','personal:name','Asha'
put 'Students','101','academic:course','BCA'
put 'Students','101','academic:marks','80'

put 'Students','102','personal:name','Ravi'
put 'Students','102','academic:course','BBA'
put 'Students','102','academic:marks','70'

put 'Students','103','personal:name','Neha'
put 'Students','103','academic:course','BCA'
put 'Students','103','academic:marks','90'

put 'Students','104','personal:name','Aman'
put 'Students','104','academic:course','BSc'
put 'Students','104','academic:marks','75'

put 'Students','105','personal:name','Priya'
put 'Students','105','academic:course','BBA'
put 'Students','105','academic:marks','80'
```

## 1. Retrieve Student Details

```ruby
get 'Students','101'
```

## 2. Update Student Information

```ruby
put 'Students','101','academic:marks','95'
```

## 3. Display All Records

```ruby
scan 'Students'
```

## 4. Delete Student Record

```ruby
deleteall 'Students','105'
```

## Result

HBase organises student information using row keys and column families.

---

# 7. 
```cypher
UNWIND [
    [101,'Asha','BCA',5,80],
    [102,'Ravi','BBA',3,70],
    [103,'Neha','BCA',5,90],
    [104,'Aman','BSc',1,75],
    [105,'Priya','BBA',3,80]
] AS row

MERGE (s:Student {Student_ID:row[0]})
SET s.Name=row[1],
    s.Semester=row[3],
    s.Marks=row[4]

MERGE (c:Course {Name:row[2]})
MERGE (s)-[:ENROLLED_IN]->(c);
```

## 2. Display All Students

```cypher
MATCH (s:Student)
RETURN s;
```

## 3. Find Students Enrolled in BCA

```cypher
MATCH (s:Student)-[:ENROLLED_IN]->(c:Course)
WHERE c.Name='BCA'
RETURN s.Name;
```

## 4. Display Courses Taken by a Student

```cypher
MATCH (s:Student)-[:ENROLLED_IN]->(c:Course)
WHERE s.Name='Asha'
RETURN c.Name;
```

## 5. Add a Relationship

```cypher
MATCH (s:Student {Name:'Asha'}),
      (c:Course {Name:'BSc'})
MERGE (s)-[:ENROLLED_IN]->(c);
```

## 6. Remove a Relationship

```cypher
MATCH (s:Student {Name:'Asha'})
-[r:ENROLLED_IN]->
(c:Course {Name:'BSc'})
DELETE r;
```

## Display Complete Graph

```cypher
MATCH (s:Student)-[r:ENROLLED_IN]->(c:Course)
RETURN s,r,c;
```

## Graph Representation

```mermaid
flowchart LR
    A[Asha] -->|ENROLLED_IN| B[BCA]
    C[Neha] -->|ENROLLED_IN| B
    D[Ravi] -->|ENROLLED_IN| E[BBA]
    F[Priya] -->|ENROLLED_IN| E
    G[Aman] -->|ENROLLED_IN| H[BSc]
```

## Result

Neo4j represents students and courses as nodes connected through relationships.

---

# 8. 
## A. MongoDB

```javascript
use ModelLab

db.Students.find()
```

## B. Cassandra

Restore the original records changed in Practical 5.

```sql
USE CollegeDB;

UPDATE Students
SET Marks=80
WHERE Student_ID=101;

INSERT INTO Students
(Student_ID,Name,Course,Semester,Marks)
VALUES (105,'Priya','BBA',3,80);

SELECT * FROM Students;
```

## C. Neo4j

```cypher
MATCH (s:Student)-[:ENROLLED_IN]->(c:Course)
RETURN s.Student_ID, s.Name,
       c.Name AS Course,
       s.Semester, s.Marks;
```

## Comparison Table

| Feature | MongoDB | Cassandra | Neo4j |
|---|---|---|---|
| Data Model | Document | Wide-column | Graph |
| Storage | Collections | Partitioned tables | Nodes and relationships |
| Query Language | MQL | CQL | Cypher |
| Scalability | Sharding | Distributed nodes | Clustering and read replicas |
| Flexibility | High | Schema-based | Flexible relationships |
| Applications | Student profiles | Attendance logs | Recommendation systems |

## Result

MongoDB is suitable for flexible documents, Cassandra for distributed data storage and Neo4j for connected data.

---

# 9.
```powershell
mongosh "mongodb://127.0.0.1:27017"
```

## Create Database and Collection

```javascript
use SingleServerLab

db.createCollection("Students")
```

## Insert Records

```javascript
db.Students.insertMany([
    {ID:101, Name:"Asha", Marks:80},
    {ID:102, Name:"Ravi", Marks:70},
    {ID:103, Name:"Neha", Marks:90}
])
```

## Read Records

```javascript
db.Students.find()
```

## Update Record

```javascript
db.Students.updateOne(
    {ID:101},
    {$set:{Marks:95}}
)
```

## Delete Record

```javascript
db.Students.deleteOne({ID:102})
```

## Verify Operations

```javascript
db.runCommand({ping:1})

db.Students.find()

db.Students.countDocuments({})
```

## Expected Output

| ID | Name | Marks |
|---|---|---|
| 101 | Asha | 95 |
| 103 | Neha | 90 |

## Result

MongoDB can perform basic database operations on a single local server.

---

# 10. 
```powershell
docker network create nosqllab

docker run -d --name cfg --network nosqllab mongo:7.0 mongod --configsvr --replSet cfgRS --port 27017 --bind_ip_all --wiredTigerCacheSizeGB 0.25

docker run -d --name a1 --network nosqllab mongo:7.0 mongod --shardsvr --replSet a --port 27017 --bind_ip_all --wiredTigerCacheSizeGB 0.25

docker run -d --name b1 --network nosqllab mongo:7.0 mongod --shardsvr --replSet b --port 27017 --bind_ip_all --wiredTigerCacheSizeGB 0.25
```

## 2. Initialise Replica Sets

```powershell
docker exec cfg mongosh --eval "rs.initiate({_id:'cfgRS',configsvr:true,members:[{_id:0,host:'cfg:27017'}]})"

docker exec a1 mongosh --eval "rs.initiate({_id:'a',members:[{_id:0,host:'a1:27017'}]})"

docker exec b1 mongosh --eval "rs.initiate({_id:'b',members:[{_id:0,host:'b1:27017'}]})"
```

Wait for the replica sets to elect their primaries.

## 3. Start MongoDB Router

```powershell
docker run -d --name router --network nosqllab mongo:7.0 mongos --configdb cfgRS/cfg:27017 --bind_ip_all

docker exec -it router mongosh
```

## 4. Enable Sharding

Run in MongoDB Shell.

```javascript
sh.addShard("a/a1:27017")

sh.addShard("b/b1:27017")

db.adminCommand({
    enableSharding:"ShardLab",
    primaryShard:"a"
})

sh.shardCollection(
    "ShardLab.Students",
    {Student_ID:1}
)
```

Student_ID is selected as the shard key.

## 5. Distribute Data Across Shards

```javascript
sh.splitAt(
    "ShardLab.Students",
    {Student_ID:11}
)

sh.moveChunk(
    "ShardLab.Students",
    {Student_ID:11},
    "b"
)
```

## 6. Insert 20 Records

```javascript
use ShardLab

for (let i=1; i<=20; i++) {
    db.Students.insertOne({
        Student_ID:i,
        Name:"Student"+i,
        Course:"BCA"
    })
}
```

## 7. Verify Data Distribution

```javascript
db.Students.countDocuments({})

sh.status()

sh.getShardedDataDistribution()
```

## Expected Distribution

| Shard | Student IDs | Records |
|---|---|---|
| Shard A | 1–10 | 10 |
| Shard B | 11–20 | 10 |

## Advantages

- Distributes database workload.
- Supports horizontal scalability.
- Handles large datasets.
- Increases total storage capacity.

## Result

Twenty student records are distributed across two MongoDB shards.

Keep this setup for Practical 13.

---

# 11. 

```powershell
docker run -d --name rprimary --network nosqllab redis:7
```

## 2. Configure Secondary Server

```powershell
docker run -d --name rcopy --network nosqllab redis:7 redis-server --replicaof rprimary 6379
```

## 3. Check Replication Status

```powershell
docker exec rcopy redis-cli INFO replication
```

Wait until the replication link status is up.

## 4. Insert Data into Primary

```powershell
docker exec rprimary redis-cli SET student:101 Asha
```

## 5. Verify Data on Secondary

```powershell
docker exec rcopy redis-cli GET student:101
```

## Expected Output

```text
Asha
```

## What Happens if the Primary Fails?

- The secondary can continue serving existing data.
- New writes require a working primary.
- The secondary can be promoted to primary.
- Redis Sentinel can automate this process.

## Result

Replication maintains copies of database information and improves data availability.

---

# 12. 

```powershell
docker run -d --name c1 --network nosqllab -e CASSANDRA_CLUSTER_NAME=Lab -e CASSANDRA_DC=dc1 -e CASSANDRA_ENDPOINT_SNITCH=GossipingPropertyFileSnitch -e MAX_HEAP_SIZE=512M -e HEAP_NEWSIZE=100M cassandra:4.1
```

Wait until the first node is running.

```powershell
docker exec c1 nodetool status
```

Start the second node.

```powershell
docker run -d --name c2 --network nosqllab -e CASSANDRA_CLUSTER_NAME=Lab -e CASSANDRA_DC=dc1 -e CASSANDRA_ENDPOINT_SNITCH=GossipingPropertyFileSnitch -e CASSANDRA_SEEDS=c1 -e MAX_HEAP_SIZE=512M -e HEAP_NEWSIZE=100M cassandra:4.1

docker exec c1 nodetool status
```

Wait until both nodes show UN, meaning Up and Normal.

```powershell
docker exec -it c1 cqlsh
```

## 2. Create Keyspace

```sql
CREATE KEYSPACE PeerLab
WITH replication = {
    'class':'NetworkTopologyStrategy',
    'dc1':2
};

USE PeerLab;
```

The replication factor is 2.

## 3. Create Table and Insert Data

```sql
CREATE TABLE Students (
    ID INT PRIMARY KEY,
    Name TEXT
);

CONSISTENCY ALL;

INSERT INTO Students (ID,Name)
VALUES (101,'Asha');

INSERT INTO Students (ID,Name)
VALUES (102,'Ravi');

SELECT * FROM Students;
```

## 4. Verify Replication

Exit cqlsh and run the following commands in PowerShell.

```powershell
docker exec c1 nodetool getendpoints peerlab students 101

docker exec c2 cqlsh -e "SELECT * FROM peerlab.students;"
```

## Expected Output

| ID | Name |
|---|---|
| 101 | Asha |
| 102 | Ravi |

## Comparison

| Primary-Secondary | Peer-to-Peer |
|---|---|
| One primary handles writes | Multiple nodes can coordinate writes |
| Secondary copies data | Peers share replicated data |
| Primary failure requires recovery or promotion | Other nodes can handle requests if consistency requirements are met |
| Example – Redis | Example – Cassandra |

## Result

Peer-to-peer replication improves availability by distributing data across multiple nodes.

---

# 13. 
```powershell
foreach ($s in 'a','b') {
    foreach ($i in 2,3) {
        $node = "$s$i"
        docker run -d --name $node --network nosqllab mongo:7.0 mongod --shardsvr --replSet $s --port 27017 --bind_ip_all --wiredTigerCacheSizeGB 0.25
    }
}
```

Wait for the containers to start.

```powershell
docker exec a1 mongosh --eval "rs.add('a2:27017')"

docker exec b1 mongosh --eval "rs.add('b2:27017')"
```

Wait for both new members to become secondary before adding the remaining members.

```powershell
docker exec a1 mongosh --eval "rs.add('a3:27017')"

docker exec b1 mongosh --eval "rs.add('b3:27017')"
```

## 3. Verify Replica Availability

```powershell
docker exec a1 mongosh --eval "rs.status()"

docker exec b1 mongosh --eval "rs.status()"
```

Each shard should have one primary and two secondary members.

## 4. Insert Sample Data

Connect to the MongoDB router.

```powershell
docker exec -it router mongosh
```

```javascript
use ShardLab

db.Students.insertMany([
    {Student_ID:0, Name:"Asha"},
    {Student_ID:21, Name:"Ravi"}
])
```

## 5. Verify Data Distribution

```javascript
db.Students.countDocuments({})

sh.getShardedDataDistribution()
```

## Expected Output

| Shard | Unique Records | Replica Set Members |
|---|---:|---:|
| Shard A | 11 | 3 |
| Shard B | 11 | 3 |

## Architecture

```mermaid
flowchart TD
    A[Application] --> B[MongoDB Router]
    B --> C[Shard A Primary]
    B --> D[Shard B Primary]
    C --> E[Secondary A1]
    C --> F[Secondary A2]
    D --> G[Secondary B1]
    D --> H[Secondary B2]
```

## Advantages

- Horizontal scalability.
- Better data availability.
- Workload distribution.
- Recovery from individual member failures.

A replica set can elect a new primary when a voting majority remains available.

This demonstration runs on one computer. Production systems require separate machines to protect against complete machine failure.

## Result

Combining sharding and replication provides scalability and improved fault tolerance.

---

# 14. 
```javascript
use ModelLab

var mapFunction = function() {
    emit(this.Course, {
        count:1,
        total:this.Marks
    })
}
```

## Map Output

```text
BCA → {count:1, total:80}
BBA → {count:1, total:70}
BCA → {count:1, total:90}
BSc → {count:1, total:75}
BBA → {count:1, total:80}
```

## 2. Reduce Function

The Reduce function calculates the total number of students and total marks.

```javascript
var reduceFunction = function(key, values) {
    var result = {
        count:0,
        total:0
    }

    values.forEach(function(v) {
        result.count += v.count
        result.total += v.total
    })

    return result
}
```

## 3. Execute MapReduce

```javascript
db.runCommand({
    mapReduce:"Students",
    map:mapFunction,
    reduce:reduceFunction,
    finalize:function(key, value) {
        value.average = value.total / value.count
        return value
    },
    out:{inline:1}
})
```

## Expected Output

| Course | Total Students | Total Marks | Average Marks |
|---|---:|---:|---:|
| BCA | 2 | 170 | 85 |
| BBA | 2 | 150 | 75 |
| BSc | 1 | 75 | 75 |

## Calculation

**BCA**

Average = (80 + 90) / 2 = 85

**BBA**

Average = (70 + 80) / 2 = 75

**BSc**

Average = 75 / 1 = 75

## Modern MongoDB Aggregation Method

MongoDB deprecated MapReduce in version 5.0. The following aggregation pipeline provides the same calculation.

```javascript
db.Students.aggregate([
    {
        $group:{
            _id:"$Course",
            TotalStudents:{$sum:1},
            TotalMarks:{$sum:"$Marks"},
            AverageMarks:{$avg:"$Marks"}
        }
    }
])
```

## Result

MapReduce calculates the total number of students and average marks for each course.

---

# 15. 


```mermaid
flowchart TD
    A[User 1] --> D[Database Server]
    B[User 2] --> D
    C[User 3] --> D
    D --> E[All Data]
```

- **Data Distribution** – All data is stored on one server.
- **Failure Handling** – Service stops until the server recovers.
- **Advantage** – Easy to install and manage.
- **Limitation** – Limited resources and a single point of failure.
- **Application** – Small college management system.

## 2. Sharding

Sharding divides a large database into smaller parts and stores them on different servers.

### Architecture

```mermaid
flowchart TD
    A[Application] --> B[Router]
    B --> C[Shard 1]
    B --> D[Shard 2]
    B --> E[Shard 3]
    C --> F[Records 1-100]
    D --> G[Records 101-200]
    E --> H[Records 201-300]
```

- **Data Distribution** – Data is divided among multiple shards.
- **Failure Handling** – Without replicas, data on a failed shard becomes unavailable.
- **Advantage** – Supports large datasets.
- **Limitation** – Requires careful shard key selection.
- **Application** – E-commerce websites.

## 3. Master-Slave Replication

Also known as primary-secondary replication.

The primary server accepts writes and sends changes to secondary servers.

### Architecture

```mermaid
flowchart TD
    A[Application] --> B[Primary Server]
    B -->|Replication| C[Secondary Server 1]
    B -->|Replication| D[Secondary Server 2]
```

- **Data Distribution** – Copies of data are stored on secondary servers.
- **Failure Handling** – A secondary can become the new primary.
- **Advantage** – Improves data availability.
- **Limitation** – Replication delays may occur.
- **Application** – News websites and reporting systems.

## 4. Peer-to-Peer Replication

Multiple database nodes can handle requests and share replicated information.

### Architecture

```mermaid
flowchart TD
    A[Node 1] <--> B[Node 2]
    B <--> C[Node 3]
    C <--> A
```

- **Data Distribution** – Data is distributed and replicated among nodes.
- **Failure Handling** – Remaining nodes can continue working when enough replicas are available.
- **Advantage** – High availability.
- **Limitation** – Data consistency can be complex.
- **Application** – Distributed messaging and sensor data systems.

## 5. Sharding with Replication

This model combines data distribution with multiple copies of each shard.

### Architecture

```mermaid
flowchart TD
    A[Application] --> B[Router]
    B --> C[Shard 1]
    B --> D[Shard 2]
    C --> E[Replica 1A]
    C --> F[Replica 1B]
    D --> G[Replica 2A]
    D --> H[Replica 2B]
```

- **Data Distribution** – Data is divided into shards and each shard has replicas.
- **Failure Handling** – Available replicas can support recovery and failover.
- **Advantage** – Provides scalability and fault tolerance.
- **Limitation** – Higher cost and complexity.
- **Application** – Large online shopping platforms.

## Comparison of Distribution Models

| Model | Scalability | Availability | Complexity |
|---|---|---|---|
| Single Server | Limited | Low | Low |
| Sharding | High | Depends on replication | Medium |
| Primary-Secondary | Good for reads | Improved | Medium |
| Peer-to-Peer | High | High with sufficient replicas | High |
| Sharding and Replication | High | High with proper configuration | High |

