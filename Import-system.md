- [Import root object fields](#import-root-object-fields)
- [Import fields](#import-fields)
- [Preprocessor fields](#preprocessor-fields)
- [Mapping fields](#mapping-fields)
- [Example full record](#example-full-record)
- [Predefined value resolvers](#predefined-value-resolvers)
- [Services](#services)
  * [Import Process Service](#import-process-service)

## Import root object fields

| Field name | Type | description |
| --- | --- | --- |
| name | String | Name of the import configuration. Used as a label in the import system entry point in the UI |
| extension | String | Specifies what files can be used for this import entry point. Example: ".xlsx", ".csv" |
| preprocessors | Object list | Preprocessors are used for initial data manipulation. More information in the following section |
| create_new_if_not_mapped | boolean | Property that is responsible for mapping behavior in the system. If set to" true" new records will be created in the "training" collection when records are mapped with any player. If set to "false" the record will be mapped only if it is able to map to other training records |
| fields | Object list | Describes how the values of each field in the file should be resolved. More information in the following sections. |
| mapping_fields | Object list | Describes how training records should be mapped. More information in the following sections. |




## Import fields

| Field name | Type | Description |
| --- | --- | --- |
| inner_name | String | Name of the field in the internal system |
| outer_identifier | String/List | Name of the value identifier in the file. In case defined as a list represents value combination |
| use_index | Boolean | Specifies if the index should be used when resolving files instead of column names |
| value_resolver | String | Name of the value resolver that will be used in resolving column values |
| from_body | Boolean | Specifies where value is located. If true it will search in the file body. If false it will try to resolve the value from the file name. |
| separator (optional) | String | Specifies separator value that will be used if the required value is encased in some other value |
| dataframe_query (optional) | Object | Used in specific cases wherea specific range of data represents the required value.<br/> Example:<br/> [{ "name" : "hr", "comparison" : "gt", "value" : 100 }, <br/>{ "name" : "hr", "comparison" : "lte", "value" : 120 }] <br/>Filters out all hr values between 100 and 120. |



## Preprocessor fields

| Field name | Type | description |
| --- | --- | --- |
| preprocessor | String | Name of the preprocessor class that will be used to preprocess data |
| method_value (optional) | String | Function parameter that is used in dataframe manipulation |
| outer_identifier | String | Column name in the file |
| assign_to_column | String | Internal column name |

## Mapping fields

| Field name | Type | Description |
| --- | --- | --- |
| field_name | String | A field that is used for mapping with other training records |
| tolerance_s | Integer | A value that is used to get an applicable range of preexisting records and map too. If tolerance is 0 exact value will be used. In the system used to map timestamps |

![](https://github.com/SaxionAMI/AthleteLoadMonitor/blob/main/resources/config_diagram.png)

## Example full record

    [
      {
        "name": "RPE",
        "extension": ".xlsx",
        "preprocessors": [],
        "create_new_if_not_mapped": true,
        "fields": [
          {
            "inner_name": "rpe",
            "outer_identifier": "PlayerSRPE",
            "use_index": false,
            "value_resolver": "ValueBodyResolver",
            "from_body": true
          },
          {
            "inner_name": "player_name",
            "outer_identifier": "PlayerFullName",
            "use_index": false,
            "value_resolver": "ValueBodyResolver",
            "from_body": true
          },
          {
            "inner_name": "timestamp",
            "outer_identifier": "GroupTrainingAppointmentStart",
            "use_index": false,
            "value_resolver": "TimestampBodyResolver",
            "from_body": true
          }
        ],
        "mapping_fields": [
          {
            "field_name": "player_id",
            "tolerance_s": 0
          },
          {
            "field_name": "timestamp",
            "tolerance_s": 10800000
          }
        ]
      }
    ]

## Predefined value resolvers

| **Name** | **Description** |
| --- | --- |
| ValueBodyResolver | _Requires:_<br/><ul><li>inner_name</li><li>outer_identifier</li></ul> Resolves array of values from specified "outer_identifier" column and assigns values to result in record as "inner_name" |
| TimestampBodyResolver | _Requires:_<br/><ul><li>inner_name</li><li>outer_identifier</li></ul>Resolves array of DateTime values from specified "outer_identifier" column and assigns values to result in the record as "inner_name" |
| FromFileNameValueResolver | _Requires:_<br/><ul><li>inner_name</li><li>outer_identifier</li><li>use_index</li><li>separator</li></ul> Resolves value from the filename using provided separator and index in the separated array. Assigns same value for all records of the file as "inner_name" |
| **Combined Value resolvers** ||
| ActionCountResolver | _Requires:_<br/><ul><li>inner_name</li><li>dataframe_query</li></ul>Calculates how many continuous actions are in the file based on the "dataframe_query". Assigns a value to "inner_name". |
| AverageValueResolver | _Requires:_<br/><ul><li>inner_name</li><li>outer_identifier</li></ul> Calculates the average value of the column "outer_identifier". Assigns a value to "inner_name". |
| CalculatedAverageValueResolver | _Requires:_<br/><ul><li>inner_name</li><li>outer_identifier (array of two strings. 1st string - distance column, 2nd string - duration column)</li></ul>Calculates average speed based on two "outer_identifiers" and converts it from m/s to km/h. Assigns a value to "inner_name". |
| DistanceValueResolver | _Requires:_<br/><ul><li>inner_name</li><li>outer_identifier</li><li>Dataframe_query</li></ul> Calculates distance value (from column "outer_identifier") of specific speed (specified in dataframe query). Assigns a value to "inner_name". |
| FirstTimestampBodyResolver | _Requires:_<br/><ul><li>inner_name</li><li>outer_identifier</li></ul> Returns the first timestamp that is present in the file in column "outer_identifier". Assigns a value to "inner_name". |
| HrZoneValueResolver | _Requires:_<br/><ul><li>inner_name</li><li>outer_identifier</li><li>Dataframe_query</li></ul> Calculates specific heart rate zone based on dataframe_query. Assigns a value to "inner_name". |
| LoadValueResolver |_Requires:_<br/><ul><li>inner_name</li><li>outer_identifier</li></ul>Used for calculating accumulated load. |
| MaxMinDifferenceValueResolver | _Requires:_<br/><ul><li>inner_name</li><li>outer_identifier</li></ul> Calculates delta of the largest and smallest value in the column (outer_identifier) |
| TotalDurationValueResolver | _Requires:_ _Requires:_<br/><ul><li>inner_name</li><li>outer_identifier</li><li>Dataframe_query</li></ul> Calculates how long specific action was performed during training. |

## Services

### Import Process Service

| **import_data** ||
| --- | --- |
| Parameters | configuration_id: str, files: List[FileStorage] |
| Returns | void |
| Description | Imports specified files based on the provided configuration. Creates and maps athlete's training records. |


| **update_unmapped_player** ||
| --- | --- |
| Parameters | player_name: str |
| Returns | void |
| Description | Tries to reimport player's data if the previous attempt was unsuccessful or application state changes (for instance new player that can be mapped is created) |