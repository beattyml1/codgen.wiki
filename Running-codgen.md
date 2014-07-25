Usage:
> ruby codgen.rb json_data_file_path template_file_path output_file_path [json_map_file_path]

codgen takes the data pointed to by json_data_file_path adds any style automation and does any value mapping if a json map file is provided and injects that data into the template and outputs it to output_file_path.

# Json Data File
The json data file should be a valid json file. The data in the json root node will correspond to the root template of the template file.

Valid json key characters are: digits, letters, and underscores. In addition space, '%', '#', and '$' are special characters that you can use in your identifier to give specific meanings. 

You can have a value and it's code key be translated to all included naming standards by instead of writing out the identifier using spaces instead of underscores or camel casing. If there is only one word then simply add a percent to the beginning or end of the key.

'$' and '#' are reserved for future similar uses. 

Data should be structured such that each template should correspond to a named array of objects accept template root which corresponds to the root json object. Each object in the array should contain the properties it will inject into the template. Each template inherits data properties from it's parent unless they get overridden at a deeper level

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

## Sub Templates

To start a template

> <<< start NameOfJsonArray >>>

To End a template

> <<< end NameOfJsonArray >>>

