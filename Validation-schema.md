Validating an exchange file is too complex to handle within `YAML`, and must be handled within python. At the same time, we need to have machine-readable list of items that (potentially) go into an exchange file so that it will be easier for LLMs to translate a paper into an exchange format later.

Hence we will create `json` (not `YAML`) files that detail each attribute and how to verify it.

The following is a full template for an attribute:
```
{
  "name": null,
  "required": null,
  "attributes": null,
  "inherits-from": null,
  "value-default": null,
  "value-type": null,
  "value-multiplicity": null,
  "value-check": null
}
```

This has the following meaning:

* `"name"`: name of the attribute, e.g. `"ibsi-id"`. Should be a unique string. This name is used to link this attribute to other attributes.
* `"required"`: string which is one of the following: 
  * `"required"`: this is a required attribute, and is always checked and written into a new template (if the attribute is used).
  * `"recommended"`: this is an optional attribute that is checked if present, but is always written into a new template (if the attribute is used).
  * `"optional"`: this is an optional attribute that is checked if present, but not written into a new template (if the attribute is used).
  * `null`: used for concept templates, for example `cm-features`, which collects and defines shared attributes related to co-occurrence matrix features.
  `"required"` can also be absent, having the same meaning as `null`.
* `"attributes"`: name of an underlying attribute, or an array of underlying attributes. Can be absent or `null`.
* `"inherits-from"`: name of a concept or attribute from which further attributes are inherited. Can be absent or `null`.
* `"value-default"`: default for an attribute value if it is absent (allowed when `"required" != "required`). Can also be used for validation if only one value is allowed (such as an IBSI identifier). 
* `"value-type"`: the type of the attribute value. This is used for converting (and validating) values extracted from YAML (which are **always** strings for safety reasons) to the actual type. This can be `"str"` for character strings, `"int"` for integers, `"bool"` for booleans, `"float"` for floating point values.
* `"value-multiplicity"`: integer indicating the number of values that are allowed. If the number of values may vary, set an array, e.g. `[1, 3]` for between 1 and 3 values, or `[1, null]` for at least one value.
* `"value-check"`: string, object or list of objects defining the value tests, e.g. `"match-default"`, `"match-any": ["value_one", "value_two", "value_three"]`, `"greater-than": 0.0`. These checks need to be defined further.

Value-related keys can be omitted or `null` if the concept or attribute only has underlying attributes.
