database schema

![DATABASE SETUP](https://user-images.githubusercontent.com/67036337/103301182-c741c900-49ce-11eb-8d96-dfd2169072d5.png)

#assets

| Name      | DataType | Details      |
|-----------|----------|--------------|
| id        | int      | not null, PK |
| price     | int      | not null     |
| marketCap | int      | not null     |
| rating    | string(5)   | not null     |

#watchlists

| Name     | DataType | Details     |
|----------|----------|-------------|
| id       | int      | not null,PK |
| userId   | int      | not null,FK |
| assetId  | int      | not null,FK |
| invested | boolean  | not null    |

#users

| Name     | DataType   | Details          |
|----------|------------|------------------|
| id       | int        | not null,PK      |
| investor | string     | not null         |
| password | bytea      | not null         |
| email    | string(50) | not null, unique |

#financials

| Name       | DataType   | Details      |
|------------|------------|--------------|
| id         | int        | not null, PK |
| costBasis  | int        | not null     |
| profit     | int        | not null     |
| percentage | percentage | not null     |

#portfolio

| Name         | DataType | Details      |
|--------------|----------|--------------|
| id           | int      | not null, PK |
| assetId      | int      | not null, FK |
| userId       | int      | not null, FK |
| watchlistId  | int      | not null, FK |
| financialsId | int      | not null, FK |






