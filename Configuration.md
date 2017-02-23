# Overview

The most straightforward way to customize the Safety Outlier Explorer is by using a configuration object whose properties describe the behavior and appearance of the chart.
Since the Safety Outlier Explorer is a Webcharts `chart` object, many default Webcharts settings are set in the [defaultSettings.js file](https://github.com/RhoInc/safety-outlier-explorer/blob/master/src/defaultSettings.js) as [described below](#Webcharts-Settings).
Refer to the [Webcharts documentation](https://github.com/RhoInc/Webcharts/wiki/Chart-Configuration) for more details on these settings. 

In addition to the standard Webcharts settings several custom settings not available in the base Webcharts library have been added to the Safety Outlier Explorer to facilitate data mapping and other custom functionality.
These custom settings are described in detail below.
All defaults can be overwritten by users.







# config
`object`

an object whose properties describe the chart in its entirety, including axes, labels, marks to be drawn, etc.





## config.id_col
`string`

field in the `data` object containing the unique ID for the participant

**default:** `"USUBJID"`





## config.time_cols
`array`

array of objects defining the x-axis configuration



### time_cols[].value_col
`string`

field in the `data` object containing the timing of the measure

**default:** `'DY'`, `'VISITN'`, `'VISIT'`



### time_cols[].type
`string`

the type of the timing field, `linear` or `ordinal`

**default:** `'linear'`, `'ordinal'`, `'ordinal'`



### time_cols[].label
`string`

x-axis label

**default:** `'Study Day'`, `'Visit Number'`, `'Visit'`



### time_cols[].rotate_tick_labels
`boolean`

rotate x-axis tick labels 45°?

**default:** `false`, `false`, `true`



### time_cols[].vertical_space
`number`

vertical offset to from bottom of chart to create space for rotated tick labels

**default:** `0`, `0`, `100`





## config.measure_col
`string`

field in the `data` object containing the name of the outcome (example values: 'Temperature', 'Red blood cell count', 'Sodium')

**default:** `"TEST"`





## config.value_col
`character`

field in the `data` object containing numeric results; non-numeric values found in the data are removed with a notification thrown to the log

**default:** `"STRESN"`





## config.unit_col
`string`

field in the `data` object containing the units for the values specified in `config.measure_col` (example values: '°C', 'x10¹²/L', 'mmol/L')

**default:** `"STRESU"`





## config.normal_col_low
`string`

field in the `data` object containing the lower limit of the normal range

**default:** `"STNRLO"`





## config.normal_col_high
`string`

field in the `data` object containing the upper limit of the normal range

**default:** `"STNRHI"`





## config.start_value
`string`

value of `config.measure_col` to be rendered in the histogram and shown in the measures control when the page loads

**default:** `null` (first value in data)





## config.filters
`array`

array of objects defining categorical data filters to be included with the histogram

**default:** `null`



### filters[].value_col
`character`

field in the `data` object to be used for the filter; all values treated as categorical



### filters[].label
`character`

filter label





## config.custom_marks
`array`

array of [Webcharts mark objects](https://github.com/RhoInc/Webcharts/wiki/Chart-Configuration#configmarks) to be plotted along with the default Safety Outlier Explorer marks

**default:** `null`





## config.details
`array`

array of objects specifying participant-level characteristics which appear above the small multiples



### details[].value_col
`string`

field in the `data` object to be shown in the details table

**default:** `'AGE', 'SEX', 'RACE'`



### details[].label
`string`

details table row descriptor

**default:** `'Age', 'Sex', 'Race'`





## config.multiples_sizing
`object`

absolute sizing of the small multiples



### multiples_sizing.width
`number`

width of each small multiple

**default:** `300`



### multiples_sizing.height
`number`

height of each small multiple

**default:** `100`







# Webcharts Settings

Many Webcharts appearance settings are set by default in the [defaultSettings.js file](https://github.com/RhoInc/safety-outlier-explorer/blob/master/src/defaultSettings.js). Defaults are as follows, and can be overwritten by the user: 

```javascript

  //Standard webCharts settings
    x: {
        column: null, // set to settings.time_cols[0].value_col
        type: null, // set to settings.time_cols[0].type
        behavior: 'flex'
    },
    y: {
        column: null, // set to settings.start_value or the first measure that appears in the data
        stat: 'mean',
        type: 'linear',
        label: 'Value',
        behavior: 'flex',
        format: '0.2f'
    },
    marks: [
        {
            per: null, // set to [settings.id_col, settings.measure_col]
            type: 'line',
            attributes: {
                'stroke-width': .5, 
                'stroke-opacity': .5,
                'stroke': '#999'
            },
            tooltip: null // set to settings.id_col
        },
        {
            per: null, // set to [settings.id_col, settings.measure_col, settings.time_cols[0].value_col, settings.value_col]
            type: 'circle',
            radius: 2,
            attributes: {
                'stroke-width': .5, 
                'stroke-opacity': .5,
                'fill-opacity': 1
            },
            tooltip: null // set with settings.id_col, settings.value_col, settings.unit_col, and settings.x.column
        }
    ],
    resizable: true,
    margin: {right: 20}, // create space for box plot
    aspect: 3

```
