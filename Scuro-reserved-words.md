| Scuro customized operation |                                         |                                                              |
|:--------------------------:|-----------------------------------------|--------------------------------------------------------------|
|       Scuro Operator       |          PostgreSQL Equivalent          |                          Description                         |
|            ALIAS           |                    AS                   |                                                              |
|            PASS            |                                         |                                                              |
|         DOT_CONCAT         |                                         |              Concatenates two string with a dot              |
|         JSON_SELECT        |         array_agg(row_to_json())        |                                                              |
|         ARRAY_JSON         | array_to_json(array_agg(row_to_json())) |                                                              |
|          ORDER_BY          |                 ORDER BY                |                                                              |
|                            |                                         |                                                              |
|    Arithmetic Operators    |                                         |                                                              |
|       Scuro Operator       |           PostgreSQL Operator           |                          Description                         |
|                            |                    +                    |                              Add                             |
|                            | -                                       | Subtract                                                     |
|                            |                    *                    |                           Multiply                           |
|                            | /                                       | Divide                                                       |
|                            |                    %                    |                            Modulo                            |
|      Bitwise Operators     |                                         |                                                              |
|       Scuro Operator       |           PostgreSQL Operator           |                          Description                         |
|                            |                    &                    |                          Bitwise AND                         |
|                            | \|                                      | Bitwise OR                                                   |
|                            |                    ^                    |                     Bitwise exclusive OR                     |
|    Comparison Operators    |                                         |                                                              |
|       Scuro Operator       |           PostgreSQL Operator           |                          Description                         |
|              =             |                    =                    |                           Equal to                           |
| >                          | >                                       | Greater than                                                 |
|              <             |                    <                    |                           Less than                          |
| >=                         | >=                                      | Greater than or equal to                                     |
|             <=             |                    <=                   |                     Less than or equal to                    |
| <>                         | <>                                      | Not equal to                                                 |
|     Compound Operators     |                                         |                                                              |
|       Scuro Operator       |           PostgreSQL Operator           |                          Description                         |
|                            | #ERROR!                                 |                          Add equals                          |
|                            | -=                                      | Subtract equals                                              |
|                            |                    *=                   |                        Multiply equals                       |
|                            | /=                                      | Divide equals                                                |
|                            |                    %=                   |                         Modulo equals                        |
|                            | &=                                      | Bitwise AND equals                                           |
|                            |                   ^-=                   |                   Bitwise exclusive equals                   |
|                            | \|*=                                    | Bitwise OR equals                                            |
|      Logical Operators     |                                         |                                                              |
|       Scuro Operator       |           PostgreSQL Operator           |                          Description                         |
|             ALL            |                   ALL                   |     TRUE if all of the subquery values meet the condition    |
|             AND            | AND                                     | TRUE if all the conditions separated by AND is TRUE          |
|             ANY            |                   ANY                   |     TRUE if any of the subquery values meet the condition    |
|                            | BETWEEN                                 | TRUE if the operand is within the range of comparisons       |
|           EXISTS           |                  EXISTS                 |       TRUE if the subquery returns one or more records       |
| IN                         | IN                                      | TRUE if the operand is equal to one of a list of expressions |
|                            |                   LIKE                  |             TRUE if the operand matches a pattern            |
|                            | NOT                                     | Displays a record if the condition(s) is NOT TRUE            |
| OR                         |                    OR                   |     TRUE if any of the conditions separated by OR is TRUE    |
|                            | SOME                                    | TRUE if any of the subquery values meet the condition        |
|                            |                                         |                                                              |
|       String Opertors      |                                         |                                                              |
|       Scuro Operator       |           PostgreSQL Operator           |                          Description                         |
|           LENGTH           |                  LENGTH                 |                                                              |
|                            |                                         |                                                              |
|       String Opertors      |                                         |                                                              |
|       Scuro Operator       |           PostgreSQL Operator           |                          Description                         |
|           LENGTH           |                  LENGTH                 |                                                              |