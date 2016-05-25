#Overview
ae-outlier-explorer is a JavaScript library, built using Webcharts ([1](https://github.com/RhoInc/Webcharts), [2](https://github.com/RhoInc/webcharts-wrapper-boilerplate)), that allows users to compare lab and vital sign data over time and to search for values that fall outside of expected ranges. The chart uses the AdAM data standards by default, but can be customized to use any data set that is one record per measurement. Full details about chart configuration are [here](Configuration).


#Typical Usage
A typical chart created with ae-outlier-explorer looks like this when it is first loaded: 

![Example](https://github.com/RhoInc/safety-outlier-explorer/wiki/Pics/Outlier_Pic.JPG)

The code to initialize the chart looks like this: 

```javascript

   var div = 'body';
    var settings = {
        time_cols: ["VISITDY","VISITNUM"],
        measure_col: "test",
        value_col: "stresn",
        unit_col: "stresu"
    };

    var dataFile = 'labs_vitals.csv';
    d3.csv(dataFile, function (data){
        safetyOutlierExplorer(div, settings).init(data);
    });
```

Click [here](http://bl.ocks.org/jwildfire/5633141e5b73e8521b719ac0a2f8d24f) to open an interactive version of the chart shown here. 

#Examples

- [Outlier Explorer chart using Sample Data](http://bl.ocks.org/jwildfire/5633141e5b73e8521b719ac0a2f8d24f)
- [Outlier Explorer example for ChartFoundry build](http://bl.ocks.org/jwildfire/63452005af4db0034cf2b0f03d64052e)