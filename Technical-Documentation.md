# Functional Specifications

## Filter by Measure
This drop-down menu is used to filter the lab variable that is displayed in the chart. The default measure is set to the first variable in the data set, but the default value can be adjusted to any measure upon the project team's request. Users can select any pre-defined measure in this filter.  Selecting a measure will display the data points associated with that measure and will display the visits that the measure is collected at underneath the chart.
	
## Filter by pre-selected characteristics
The chart can be configured to have any number of data filters. Each specified filter has a drop-down menu that is used to filter the visit data that is displayed in the chart.

## Total Participants Shown
Displayed under the header, this statement provides the total number of participants in the data set in integers as well as the percentage of participants shown to one decimal place. In the default view, all participant data is included in the chart, or 100%, unless the project team requests otherwise. When filters are used, the data shown in the histogram is manipulated and the number of participant records shown at the top of the page may increase or decrease, depending on the variable selected. 
	
## Change the X-axis
The chart contains a toggle that controls the display of the x-axis. Users can view the x-axis data by study day, visit, or visit number. The x-axis displays the data point at which the measure data is collected and manipulating it changes the scale at which the measure data is plotted. Study day, visit, or visit number can be chosen for a given measure, but the chart default is to show the x-axis by study day.

## Set Y-axis Limits
Users are able to adjust the lower limit of the y-axis by manipulating the input within the Lower Limit box. Users are able to adjust the upper limit of the y-axis by manipulating the input within the Upper Limit box. Each limit box has up and down arrows to adjust the value of the box by 1. Users can select an arrow to change the input or delete the current value in the box and type in a new value. When typing in a value, users must click outside of the box to apply the changes. When a user manipulates a y-axis limit, the y-axis on the chart below the controls will reflect the change.

## Reset Y-axis limits
Users can change the upper and lower y-axis limits back to the default values for a measure by selecting the "Reset Limits" button. Pressing the button will erase the current values in the upper and lower limit boxes and replace them with defaults. The chart below will also reflect the changes and will show the default axes.

## Normal Range Controls
Users can opt to change the method for the normal ranges to the following options: None, LLN-ULN, Standard Deviation, and Quantiles. The default for the normal range controls is set to "LLN-ULN", which is the upper and lower normal range specified in the data. Users may select "None", which will remove the green shading around the normal ranges and will remove the inlier count to the left of the charts. Users may also select "Standard Deviation", which will prompt the user to enter the number of standard deviations they would like to set as the normal range. Altering the default value will change the upper and lower normal range bands in the chart and will change the inlier count to the left of the chart. Users may also select "Quantiles", which prompts the user to enter an upper and lower quantile to set as the normal ranges. Altering the upper quantile will change the upper normal range band in the chart and altering the lower quantile will change the lower normal range band in the chart. Changing the normal ranges may change the number of inliers and the inlier count to the left of the chart will update based on your selections.

## View Visits Without Data
Users can select the checkbox to view visits that do not contain data. Checking the box will show a timepoint for the visit. Unchecking the checkbox will hide the timepoint for visits without data; visits without data are hidden on default.

## View Unscheduled Visits
Users can select the checkbox to view data that is not associated with a scheduled visit. Checking the box will show a timepoint for the unscheduled visit and its associated data. Unselecting the checkbox will hide the unscheduled visit timepoint and its data; unscheduled visits are hidden on default.
	
## View Small Multiples
Clicking a data point will open a listing of small multiples below the chart that contains a detailed listing of all of the participant's records. This linked table contains small charts for each measure captured in the data set as well as the participant's subject ID, age, sex, and race. When the listing appears, the data points selected will appear in a continuous gray line inside of the chart. When a user clicks outside of the selected data point, the gray line disappears along with the detailed listing.
	
Clicking a data point will perform 2 actions:
* Display the raw data records, including the subject identifier, age, race, sex, and small data renderings of each measure captured in the data set 
* Create a gray line to connect the selected data points

# Regression Tests
- Confirm that the number and percentage of participants is captured above the chart
- Confirm that selecting the Measure filter changes the distribution of observations
- Confirm that the x-axis filter changes the x-axis to the selected variable
- Confirm that entering a value into the Y-axis Lower Limit box and clicking outside of the box updates the lower limit of the y-axis
- Confirm that entering a value into the Upper Limit box and clicking outside of the box updates the upper limit of the y-axis
- Confirm that selecting the y-axis reset button returns the chart to the default values for that measure
- Confirm that checking the "Visits without data" checkbox shows a timepoint for visits with no associated data points
- Confirm that unchecking the "Visits without data" checkbox hides the timepoint for visits with no associated data points
- Confirm that checking the "Unscheduled visits" checkbox shows a timepont for unscheduled visits and their associated data
- Confirm that unchecking the "Unscheduled visits" checkbox hides the timepoint for unscheduled visits and their associated data
- Confirm that hovering on a data point displays tooltips for the data point with Subject, value, and visit
- Confirm that date can be added to the standard tooltip with these settings: {tooltip_cols: [{label:"Date", value_col:"DT"}]}
- Confirm that clicking on a data point applies a dark highlight to all of the participant's data points
- Confirm that clicking on a data point opens a detailed listing of a participant's data beneath the chart
- Confirm that when clicking a point that overlaps with another point. 
- Confirm that all marks (points, lines) associated with that participant should highlight.
- Confirm that a note should appear beneath the chart detailing which participants have results overlapping with the click mark.
- Confirm that hovering over any ID in the note should highlight that participant in the chart above.
- Confirm that clicking any ID in the note should highlight that participant in the chart above and display that participant's measures below.
- Confirm that with an overlapping point highlighted, changing any control should remove the note but maintain the highlighting of the selected participant.
- Confirm that the selected participant is displayed in a dropdown with the current participant selected
- Confirm that the listing contains subject-level demographic data (Age, Sex, and Race appear by default, can add other Participant Details if wanted)
- Confirm that the listing contains subject-level information about measures and and visits
- Confirm that you can change the selected participant via the dropdown and the new subject should be highlighted in the main chart and the small multiples should update to reflect that participant's data.
- Confirm that a dropdown labeled Normal range method appears in the controls section with four options: None, LLN-ULN, Standard Deviation, and Quantiles.
- Confirm that selecting Standard Deviation displays a text input labeled Number of standard deviations and defaults to 1.96.
- Confirm that selecting Quantiles displays two text inputs, one for the lower quantile and one for the upper quantile, labeled Lower quantile and Upper quantile respectively, that default to .05 and .95.
- Confirm that the x-axis tick labels change rotation angles depending on the x-axis control variable.
- Confirm that a unit variable is appended to each measure in the Measure dropdown.
- Confirm that there is a specified unit variable in the form on the left panel of CAT.
- Confirm that there are values displayed next to each measure under the specified unit variable in the data set.
- Confirm that the chart lines, when the scrolled on, darken significantly. When the user removes his/her cursor from the chart line, it should return to its default state.
- Confirm that when clicking the arrows in the y-axis limit inputs, the limits should increment by a reasonable factor of the y-axis range, or roughly 1/15 of the range.  For example, if the range is 150 the increment should be 10 and if the range is 1.5 the increment should be .1.
- Confirm that the minimum and maximum points are not clipped by the edge of the chart canvas and can be clicked.
- Confirm that hovering over a point that overlaps with one or more other points yields an additional line in the tooltip: Number of overlapping point(s) = n.
- Confirm that hovering over a point that does not overlap with any other points does not yield an additional line in the tooltip.


**Warnings and Notes**
- Confirm that the right side of the webpage between the controls and the chart a note should appear that details how many records with missing and/or non-numeric results were removed.
- Confirm that the test dataset already contains missing records. To test non-numeric records edit ADBDS.csv by adding non-numeric values to the STRESN column.
- Confirm that a warning appears in the console when an invalid initially displayed measure is entered, i.e. one that doesn't appear in the data. (Fill in some dummy text in the "Initially Displayed Measure" field in Settings)
- Verify that after entering the dummy text in the "Initially Displayed Measure" field and reloading the chart, that the Measure dropdown defaults to an existent measure
- Confirm that when entering a valid initially displayed measure but without units, (e.g. Temperature) that a warning appears in the console noting that the specified measure does not include units
- After entering the measure and reloading the chart, verify the Measure dropdown defaults to the specified measure with units

**Highlighting**
- Confirm that adding the following block to the Settings input will add custom marks to the chart:
{
    "custom_marks": [
        {
            "per": [
                "USUBJID",
                "VISIT",
                "TEST",
                "STRESN"
            ],
            "type": "circle",
            "attributes": {
                "fill": "red",
                "fill-opacity": 1,
                "stroke": "black",
                "stroke-opacity": 1
            },
            "radius": 4,
            "values": {
                "DY": [
                    "56",
                    "112",
                    "168",
                    "224",
                    "280",
                    "336"
                ]
            }
        }
    ]
}
- Verify that custom marks as well as default marks highlight as expected
- Verify that custom marks as well as default marks can be clicked
- Verify that custom marks maintain their visual characteristics, e.g. fill, stroke, etc.

**Grouping**
- Add the following snippet: groups: [{value_col: 'ARM',label: 'Treatment Group'},{value_col: 'SEX',label: 'Sex'}] and verify that the chart now has a "Group By" control.
- Confirm that the points and lines are colored by the categories of that group, and that a legend appears at the bottom corresponding to the current grouping and colors.
- Confirm that when the 'Group by' Control is changed, the chart and legend reflects the new grouping.
- Add the following snippet: "filters": [{"value_col": "ARM","label": "Treatment Group","start": "Placebo"}] and verify a filter appears with the name 'Treatment Group' that subsets the data appropriately when used.
- Verify that the dropdown for the the filter does not have an "All" option
- Verify that on renderering, the chart is already filtered by 'Placebo' and that this is reflected by the drop down