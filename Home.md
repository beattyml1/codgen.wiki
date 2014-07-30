Usage:
> ruby codgen.rb json_data_file_path template_file_path output_file_path [json_map_file_path]

codgen takes the data pointed to by json_data_file_path adds any style automation and does any value mapping if a json map file is provided and injects that data into the template and outputs it to output_file_path.

# Json Data File
The json data file should be a valid json file. The data in the json root node will correspond to the root template of the template file.

Valid json key characters are: digits, letters, and underscores. In addition space, '#', and '@' are special characters that you can use in your identifier to give specific meanings. 

To have a key translated to a variety of casings/naming standards and having pluralized forms add simply uses spaces instead of camel casing or underscoring. To have this done to the value start the key with an '@' and leave spaces as mentioned previously in the actual value. To indicate that the value is plural and should be converted to singular instead add '#plural' onto the end.

Data should be structured such that each template should correspond to a named array of objects except template root which corresponds to the root json object. Each object in the array should contain the properties it will inject into the template. Each template inherits data properties from it's parent unless they get overridden at a deeper level

# Json Map File 
The optional file map should be structured as follows:
> {
>
>   "name_of_property_in_json_data_file": {
>
>     "name_of_property_in_template": {
>
>        "value_in_json_data_file": "value_to_be_printed_into_template"
>
>     }
>
>   }
>
> }

# Template File

## Inserting a Value

To insert a string value from the json simply surround the json key identifier or it's translation with double angle brackets

> {{JsonPropertyName}} 

Currently you may not add spaces.

## Switching a Line On and Off

To switch  a line on and off based of a boolean from json use the following syntax

> Some Text I want to switch on or off ##:JsonPropertyName?

You can also negate the value using '!'

> Some Text I want to switch on or off ##:!JsonPropertyName?

## Sub Templates

To start a template

> <<< start NameOfJsonArray >>>

To End a template

> <<< end NameOfJsonArray >>>

Each template tag must be alone (other than whitespace) on a line.

