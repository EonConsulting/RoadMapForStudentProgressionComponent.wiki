**Add Title**

This chart can be given a title by specifying the text property of the title object, as demonstrated in the example below.

**EXAMPLE**

    $("#chart").kendoChart({
        title: {
             text: "Student progression road Map"
        }
    });

**Bind to Data**

The road map can visualize series bound to both local and remote data.

**Bind to Local Arrays**

Start by creating a series that displays inline data.

**EXAMPLE**

    $("#chart").kendoChart({
        title: {
             text: " Student progression road Map "
        },
        series: [
             {name: "Example Series", data: [200, 450, 300, 125] }
        ]
    });

**Bind to Remote data **

The Road map supports binding to remote data via RESTful services.
For remote data binding you need to specify a remote endpoint or a web service returning data in JSON/JSONP format and utilize the DataSource in-between the chart and the underlying data. To make the connection to the remote endpoint and process the data properly, the data source needs information about the web service URL(s), the request type, the response data type, and the structure (schema) of the response, in case it is more complex than a plain array of objects.
In this example the chart fetches its data from a remote endpoint assigned via the DataSource read configuration. 

function createChart() {

            $("#chart").kendoChart({

                dataSource: {

                    transport: {

                        read: {

                            url: "../content/dataviz/js/screen_resolution.json",
                            dataType: "json"

                        }

                    },

                    sort: {

                        field: "order",

                        dir: "asc"

                    },

                    group: {

                        field: "year"

                    }

                },

                legend: {

                    position: "top"

                },

                title: {

                    text: "1024x768 screen resolution trends"

                },

                seriesDefaults: {

                    type: "donut",

                    startAngle: 270

                },

                series: [{

                    field: "share",

                    categoryField: "resolution",

                    visibleInLegendField: "visibleInLegend",

                    padding: 10

                }],

                tooltip: {

                    visible: true,

                    template: "#= dataItem.resolution #: #= value #% (#= dataItem.year #)"

                }

            });

        }



