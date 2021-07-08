| **Name** | **Description** |
| --- | --- |
| predicted_value_name | Attribute that provides a name for the predicted value in the training result. For instance: if the model is trained to predict RPE then the predicted value could be saved as p_RPE |
| training_fields | Defines which fields will be used for training a model. Fields must match with inner_identifier fields from import configuration. |
| training_label_field | Defines which field will be used as labels for training. |
| display_label | Defines name that will be shown in the front end |
| avg_field | Defines value where the average value of that field will be calculated on the player statistics page. |

Example configuration:

    [
      {
        "predicted_value_name": "p_RPE",
          "training_fields": [
          "accumulated_load",
          "avg_heart_rate",
          "avg_speed",
          "calculated_score",
          "distance",
          "duration_min",
          "high_accel_distance",
          "high_accel_time",
          "high_decel_distance",
          "high_decel_time",
        ],
        "training_label_field": "rpe",
        "display_label" : "RPE",
        "avg_field" : "avg_rpe"
      }
    ]

## Services

### ML Training Service

| **train_new_model** ||
| --- | --- |
| Parameters | start_date: int, end_date: int |
| Returns | void |
| Description | Trains a new machine learning model for all configured ML fields. And updates predictions of all players. |


| **update_specific_predictions** ||
| --- | --- |
| Parameters | Name: str |
| Returns | void |
| Description | Updates predictions of all players based on the latest ML model. The name specifies which model should be used. |
