# Data Guidelines
Safety Outlier Explorers are initialized using JSON data files that match the format created by [d3.csv()](https://github.com/mbostock/d3/wiki/CSV).
The chart is configured to use the AdAM data standards by default, but can be customized to work with any data set contains one row per measure or interest, and includes the required columns shown [here](https://github.com/RhoInc/safety-outlier-explorer/wiki/Configuration#custom-data-mappings). 


#Custom Data Mappings
Several custom settings that are not available in the base Webcharts library have been added to the safety histogram chart to facilitate data mapping. Default values are provided to map data from the AdAM data standard to the w
Webcharts configuration object. The defaults can be overwritten to use other data standards by the user, when initializing a chart.

| Settings Variable | Variable            | Description                                   | Default           | Required? |
|-------------------|---------------------|-----------------------------------------------|-------------------|-----------|
| id_col            | Participant ID      | Unique participant identifier                 | USUBJID           | Y         |
| time_col          | Measure Timing      | Timing of collection                          | VISITN, VISIT, DY | Y         |
| measure_col       | Measure             | Name of measure                               | TEST              | Y         |
| value_col         | Value               | Value of measure                              | STRESN            | Y         |
| unit_col          | Unit                | Unit of measure                               | STRESU            | Y         |
| normal_col_low    | Normal Range - Low  | Lower limit of expected measure normal values | STRNLO            |           |
| normal_col_high   | Normal Range - High | Upper limit of expected measure normal values | STRNHI            |           |

#Custom appearance Settings
Two additional custom settings, not used for data mapping, are included in this library.

| Parameter     | Default   | Details                                                                                       |
|---------------|-----------|-----------------------------------------------------------------------------------------------|
| start_value   | null      | Specifies a value of `settings.measure_col` to be displayed when the chart is loaded          |
| missingValues | ["NA",""] | An array of values (found in `settings.value_col`) to be ignored when rendering the histogram |                                    |

# Webcharts Settings 
The following Webcharts settings are provided by default, but can be overwritten by the user when initializing the chart. Additional documentation for each setting is available in the [Webcharts wiki](https://github.com/RhoInc/Webcharts/wiki/Chart-Configuration) 

| Parameter           | Default                                                       | Details                                                                                                                 |
|---------------------|---------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| x.column            | _See details_                                                 | Synced to current value of `settings.time_cols[0]`                                                                      |
| x.type              | 'linear'                                                      |                                                                                                                         |
| x.behavior          | 'flex'                                                        |                                                                                                                         |
| x.tickAttr          | null                                                          |                                                                                                                         |
| y.column            | _See details_                                                 | Synced to current value of `settings.value_col`                                                                         |
| y.stat              | 'mean'                                                        |                                                                                                                         |
| y.type              | 'linear'                                                      |                                                                                                                         |
| y.label             | 'value'                                                       |                                                                                                                         |
| y.behavior          | 'flex'                                                        |                                                                                                                         |
| y.format            | '0.2f'                                                        |                                                                                                                         |
| marks[0].per        | _See details_                                                 | Synced to the current value of 'settings.id_col', 'settings.measure_col'                                                |
| marks[0].type       | 'line'                                                        |                                                                                                                         |
| marks[0].attributes | {'sroke-width': .5, 'stroke-opacity': .5, 'stroke': #999}     |                                                                                                                         |
| marks[0].tooltip    | _See details_                                                 | Synced to the current value of `[${settings.id_col}]`                                                                   |
| marks[1].per        | _See details_                                                 | Synced to the current value of 'settings.id_col', 'settings.measure_col', 'settings.time_cols[0]', 'settings.value_col' |
| marks[1].type       | 'circle'                                                      |                                                                                                                         |
| marks[1].radius     | 2                                                             |                                                                                                                         |
| marks[1].attributes | {'stroke-width': .5, 'stroke-opacity': .5, 'fill-opacity' :1} |                                                                                                                         |
| marks[1].tooltip    | _See details_                                                 | Synced to the current value of `[${settings.id_col}]'                                                                   |
| resizable           | true                                                          |                                                                                                                         |
| max_width           | 600                                                           |                                                                                                                         |
| margin              | {right: 20}                                                   |                                                                                                                         |
| aspect              | 1.33                                                          |                                                                                                                         |

#Controls
Default controls are based on columns established in the [custom data mappings](Configuration#custom-data-mappings). 


| Control Type | Column/Setting         | Control Object                                                         |
|--------------|------------------------|------------------------------------------------------------------------|
| Filter       | `settings.measure_col` | {label: "Lab Test", type: "subsetter", start: null}                    |
| Setting      | `settings.time_cols`   | {label: "X axis", option: "x.column", type: "dropdown", require: true} |
