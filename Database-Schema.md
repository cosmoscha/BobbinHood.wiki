database schema

![actual database](https://user-images.githubusercontent.com/67036337/103298398-4089ed80-49c8-11eb-8253-ecaf7ea1d348.png)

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







