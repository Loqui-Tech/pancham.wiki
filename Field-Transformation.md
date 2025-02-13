Each field in the exported data needs to be defined in the configuration file. The configuration will define the name of the field, the type and if the field is nullable.

A basic field will be defined in yaml as follows:

```yaml
- name: first_name
  source_name: FirstName
  field_type: str
  nullable: false
```

This field will read a source value in the `FirstName` column, rename it, validate it is a string and that it is not null.

Fields that require some logic to be applied with use the `func` keyword. 

```yaml
- name: user_id
  nullable: false
  func:
    to_int:
      source_name: ID
      error_value: 0
```

This field uses the `to_int` function to convert all the values in the `ID` field to integers and return any parsing errors as `0`. 