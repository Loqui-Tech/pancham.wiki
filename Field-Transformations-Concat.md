When multiple fields in the source data should be merged into a single text field the contact function will handle the join.

## Arguments

| Field | Required | Description |
|-------|----------|----------------------|
| fields | Required | List of fields that will be concatenated |
| join | Optional | Character to join the strings e.g. `, ` to create comma separated list. Defaults to ` ` |
| trim_ends | Optional | If true, the ends of the resulting string will have any spaces or blank characters removed |
| trim_all | Optional | If true every string will have spaces removed from the ends before joining. Spaces in the string will not be impacted |

## Example

```yaml
- name: client_name
  nullable: false
  func: 
    concat:
      fields:
        - first_name
        - last_name
```