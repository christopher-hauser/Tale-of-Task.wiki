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