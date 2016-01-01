# How to use Measbox
This page will walk trough the whole process of adding a new instrument and doing a calibration using it as standard.
The instrument is a calibrator from Meatest, model M143, on the range of 10 V DC.

[See instrument full Datasheet](http://www.meatest.cz/files/download/dat/m143d.pdf)

1. <a href="#inst">Instrumentation</a>
  1. <a href="#type">Types</a>  
  1. <a href="#manufacturers">Manufacturers</a>  
  1. <a href="#model">Models</a>  
  1. <a href="#assets">Assets</a>  
1. <a href="#templates">Templates</a>
  1. <a href="#proc_template">Procedure template</a>
  1. <a href="#inst_template">Instrument template</a>
1. <a href="#service">Service</a>
  1. <a href="#workbench">Workbench</a>
  1. <a href="#spreadsheets">Spreadsheets</a>
    1. <a href="#spreadsheets_resources">Resources</a>
    1. <a href="#spreadsheets_data">Data Input</a>
  1. <a href="#reports">Reports</a>

<a name="inst" />
## Instrumentation

<a name="type" />
#### Type

Create a record for a type of instrument. On this example, its a `Multifunction Calibrator`.

[[https://github.com/arturaugusto/measbox/blob/45c65a2cde8e6ccf981163c9fa8cb725330630e6/public/docs/type.png|alt=Type]]



<a name="manufacturers" />
#### Manufacturers

Create a record for `Meatest` manufacturer.

[[https://github.com/arturaugusto/measbox/blob/master/public/docs/manufacturer.png|alt=Manufacturer]]

<a name="model" />
#### Models

Create a record for the `M143` model associating it with the previously created `Meatest` manufacturer and `Multifunction Calibrator` instrument type.

Also, a tag for this model should be defined. On this example it will be `M143`, but could be something different from the model name.

[[https://github.com/arturaugusto/measbox/blob/master/public/docs/model.png|alt=Model]]
TODO: Documentation for `Model Automation`.

<a name="assets" />
#### Assets

Create a record new assets. Associate it with the previously created model and set additional information.

[[https://github.com/arturaugusto/measbox/blob/master/public/docs/asset.png|alt=Asset]]

After creating it, a `Reclassification` form will became visible. By setting a reclassification, you can overwrite the some information that will be defined next on the `Instrument` template. 

<a name="templates" />
## Templates

<a name="proc_template" />
#### Procedure Templates

Defines `mathematical models`,  `data manipulation` function,  `results visualization` previews, and other settings. Its the central hub for all data that was defined on `assets` and that will be defined on `Instrument Template`.

A tag for `Procedure groups` should be set. On this example it will be `Direct`, as the default `mathematical model` that gives the direct comparison of variables `UUT` and `Ref` will be keep.

[[https://github.com/arturaugusto/measbox/blob/master/public/docs/proc_template.png|alt=Proc. Template]]

<a name="inst_template" />
#### Instrument Templates

Defines properties, like unit, ranges, limits, resolution, uncertainties with its probability distribution and all other specification for a certain instrument functionality.

For this example, to associate this template with the previously created model, we should add the `M143` tag on the `Associate with models` field. It will auto-suggest as you start to type.
To associate with previously created `Procedure Template`, you should add the `Direct` tag on `Procedure groups` field as well.

For this voltage `Source` example, the form became:

[[https://github.com/arturaugusto/measbox/blob/master/public/docs/inst_template_1.png|alt=Inst template 1]]

[[https://github.com/arturaugusto/measbox/blob/master/public/docs/inst_template_2.png|alt=Inst template 2]]

[[https://github.com/arturaugusto/measbox/blob/master/public/docs/inst_template_3.png|alt=Inst template 3]]

TODO: Documentation for `Automation`.

<a name="service" />
## Services

To create a service, an `order number` should be defined. 
The `Calibration Information` form fields can be customized through a JSON schema. It can be edited on the `Enviroment` form that is shown when you click on the laboratory name, but changing this is only recommended on advanced usage, and this will not be covered on this page.

Its also recommended to set the `User` and `Calibration date` of the service. 

[[https://github.com/arturaugusto/measbox/blob/master/public/docs/service_1.png|alt=Service 1]]

[[https://github.com/arturaugusto/measbox/blob/master/public/docs/service_2.png|alt=Service 2]]

[[https://github.com/arturaugusto/measbox/blob/master/public/docs/service_3.png|alt=Service 3]]


<a name="workbench" />
#### Workbench

A `workbench` is defined by selecting all instruments that will be used on the calibration, whether they are reference standards or item under test.

On this example, the previously created assets `M143` and a digital multimeter `87V` were selected.
All records for the `87V` multimeter were created the same way of `M143`, but with its own specifications, and setting `Meter` on the `Instrument template` step.

[[https://github.com/arturaugusto/measbox/blob/master/public/docs/workbench.png|alt=Workbench]]

<a name="spreadsheets" />
#### Spreadsheets

When creating a new `spreadsheet` for a `service`, the user is prompted to choose a template from a list of all existing `Procedure Templates`. For this example, choose the one with `Direct` tag that was previously created. A spreadsheet with a schema that follows variables from the procedure is created.

[[https://github.com/arturaugusto/measbox/blob/master/public/docs/spreadsheet_choose_template.png|alt=Spredsheet choose template]]

<a name="spreadsheets_resources" />
###### Resources

Now its time to add instruments to be used on our `spreadsheet`. Click on `Resources` and all `assets` that were added to the `workbench` will be shown. 

When you click on the `magnifying glass` on the right side of the asset, all `instrument templates` that have the same `Procedure group` associated for the current `spreadsheet` will be shown. For this example, choose the one with `Direct` and `M143` or `87V` tag.

[[https://github.com/arturaugusto/measbox/blob/master/public/docs/spreadsheet_choose_inst_template.png|alt=Spredsheet choose inst template]]

Now, on the `Instrumentation` section on the form, you can see a clone of the `Instrument template` data for each choosen asset.

<a name="spreadsheets_data" />
###### Input Data

Its time to go back to the `Spreadsheet`.
First, on the dropdown list for `UUT` column, select `87V (V)` and `M147 (V)` for the `Ref` column.

You can start annotating readouts to your spreadsheets. For each variable, you can set the by default 4 readouts and the `prefix`. For this example, we are going to keep our readouts bellow `10 V`, as its the range we created for our calibrator. 

[[https://github.com/arturaugusto/measbox/blob/master/public/docs/spreadsheet_readouts.png|alt=Input data]]

Each row is a calibration point, and by default the instruments range are auto selected by software, based on the average value.

After you finish annotating readouts, `Measbox` calculate uncertainties. By default, the `Results` column shows a bar chart, comparing measurement uncertainty with the maximum admissible error.

[[https://github.com/arturaugusto/measbox/blob/master/public/docs/spreadsheet_result_over.png|alt=Results]]

You can check the `uncertainty budget` by right clicking the desired row, and then `Details`. If current instrument already have past calibrations, a `trend chart` for current point will be ploted.

[[https://github.com/arturaugusto/measbox/blob/master/public/docs/spreadsheet_result_details.png|alt=Results details]]

By right clicking and choosing `Chart`, a line plot with error bars, upper limit and bottom limit will be shown.

[[https://github.com/arturaugusto/measbox/blob/master/public/docs/spreadsheet_result_chart.png|alt=Results chart]]

<a name="reports" />
#### Report

At the end of process, you probably want to generate a report.
By creating one, you should choose a `Report template`. `Measbox` ships with a default template that uses most of previously input data and tries to group data on a organized manner. It also renders formulas with `MathTeX` to better readability.

[[https://github.com/arturaugusto/measbox/blob/master/public/docs/report.png|alt=Report]]

When all is done, you can generate a PDF or get a page that only show the `Report` html.
