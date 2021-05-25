Assume we have the following table, how would the index page DSL look like.

Model - User


```Field name    -    Datatype    -    Ruby type                                        Filter

first_name         String                                                            One input box to search first_name,last_name + more field
last_name          String
age                Integer                                                           Integer range, eg age 20 - 30
gender             Intger          Enum [male, femail]                               Select - Single. Either male or femail
weight             Float                                                             Not sure if filter is required
date_of_birth      Datetime                                                          DateRange, Search by date given.
profile_status     Integer         Enum [in_progress, complete]                      Select - Multiple
user_interests     Array                                                             Not sure if filter is required.
city_id            Integer         Association(belongs_to)                           Can be single or multi. collection value can be passed.
user_meta          Jsonb           Store accessor (approved_at, approved_by)
about_me           Text
work_start_time    Time                                                              DateRange, custom filter name, filter scope
work_end_time      Time
working_from       Date`
```

Charith DSL:

```
Sample dsl code
```

Explanation (Optional):
* Points if any to be explained

Tiwari DSL:
```
Sample dsl code
```

Explanation (Optional):
* Points if any to be explained