Scuro classify the SQL operators by how the string will be connected with the operator.


## Querying Data

#### SELECT
```
"SELECT": ["str", 
           {json}
]
```

You can select columns by
```
"SELECT": ["column_1", "table1.column_2"]
```
You can specify the column name from another table by using `table_name.column_name` notation.
Column name without a `.` in the string will be regarded as a column from the original table without any joins.

You can also select columns from a subquery by:
```
"SELECT": ["column_1", {subquery}]
```
`{subquery}` is in json format.

See example in `ARRAY_JSON`.

#### FROM
```
"FROM": Union[['str', {json}], 'str']
```
`FROM` accepts either a string, representing a table or a list of expressions.

Example: 
`"FROM": ["user_account"]` is equivalent to `FROM user_account` in SQL


#### ORDER_BY

```
"ORDER_BY": [
    {
        'NULLS': Union['FIRST', 'LAST'] = 'FIRST'
        'ORDER': Union['ASC', 'DESC'] = 'ASC'
        'BY': List[str]
    },
    'str'
]
```
`ORDER_BY` accepts a list of expressions which either be a string or a json object.
When it's string, it represents a column. 
When it's a json object, it supports two options: `NULLS` and `ORDER`. 
If you don't provide them, the values are set to be `FIRST` and `ASC` by default.

```
"ORDER_BY": [
    {
        "NULLS": "FIRST",
        "ORDER": "ASC",
        "BY": ['created_at']
    },
    'gender'
]
```
is equivalent to in SQL
```SQL
ORDER BY created_at ASC NULLS FIRST, gender
```


## Filtering Data
#### WHERE
```
"WHERE": {
    "KEYWORD_1": {json},
    "KEYWORD_2": {json},
}
```

'KEYWORD' must be among the Scuro reserved words. Most of them are SQL keywords and operators such as `AND`, `OR`, `<>` etc.



#### JOIN




#### FROM


#### BETWEEN_AND


#### ALIAS


#### PASS


#### DOT_CONCAT


#### JSON_SELECT

#### ARRAY_JSON


Example:

```SQL
SELECT id,
       created_at,
  (SELECT array_to_json(array_agg(row_to_json(tmp)))
   FROM
     (SELECT question_id,
             created_at
      FROM answer
      WHERE (answer.user_id = user_account.id)) tmp) AS user_answers
FROM user_account
```
In ScuroQL:

```
 "SELECT":  ["id", 'created_at', {"ARRAY_JSON": {
                                                "ALIAS": 'user_answers',
                                                "SELECT": ['question_id', 'created_at'],
                                                "FROM": "answer",
                                                "WHERE": {
                                                    "=":
                                                        {'answer.user_id': 'user_account.id'}
                                                }
                                    }}]
```

