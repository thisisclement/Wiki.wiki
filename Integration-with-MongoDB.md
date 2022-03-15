## Setup toy data in MongoDB

1. Launch shell
``` mongo
```
1. Create db
```
use test
```
1. Load sample data
```
db.people.save({ firstname: "Nic", lastname: "Raboy" })
db.people.save({ firstname: "Maria", lastname: "Raboy" })
```
1. Do a sample query:
```
db.people.find({ firstname: "Nic" })
```
You should get one record. 

## Export data from MongoDB

1. On the same server where the MongoDB instance has your data, run the `mongoexport` command:
```
mongoexport --db=test --collection=people --type=csv --fields=_id,firstname,lastname --query='{"firstname":"Nic"}' --out=data/nic_name.csv
```
