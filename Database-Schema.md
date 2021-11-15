# Database Schema
## ```users```

| column name   | data type     | details  |
| ------------- |:-------------:| --------:|
| id      | varchar | not null, primary key|
| firstName      | varchar     |   not null    |
| lastName | varchar    |  not null   |
| email | varchar | not null, unique |
| level | int | not null |
| experience | int | not null |
| hashedPassword | varchar | not null | 

## ```tasks```
| column name   | data type     | details  |
| ------------- |:-------------:| --------:|
| id | int | not null, primary key | 
| description | varchar | not null |
| userId | int | not null, references Users |
| listId | int | not null, references Lists |
| dueDate | date |  |
| estimatedTime | int | |
| importance | int |  |
| completed | boolean | not null |
| deleted | boolean | not null |

## ```lists```
| column name   | data type     | details  |
| ------------- |:-------------:| --------:|
| id | int | not null, primary key | 
| name | varchar | not null |
| userId | int | not null, references Users |

## ```subtasks```
| column name   | data type     | details  |
| ------------- |:-------------:| --------:|
| id | int | not null, primary key | 
| description | varchar | not null | 
| taskId | int | not null, references Task | 
| dueDate | date | |
| estimatedTime | int | |
| importance | int | |
| completed| boolean | |