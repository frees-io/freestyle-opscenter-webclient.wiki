This is a small compilation of JavaScript based data visualization libraries.

After some digging around them, given that all these options have all needed features for our project, we are gonna focus on a specific feature that can get tricky depending on the selected option, **proper live data representation** (meaning a soft transition when new data comes):

- [D3.js](https://d3js.org/)
   - [X] Live data _support_ 

   Being a wide scope library, you obviously can have live data support, though you have into account [these considerations](https://bost.ocks.org/mike/path/).


- [Chart.js](http://www.chartjs.org/)
  - [X] Live data _support_

   Supported usecase by [its documentation](http://www.chartjs.org/docs/latest/developers/updates.html). Also there are lots of examples using [different](https://codepen.io/ztrayner/pen/VeJMRL) [approaches](https://codepen.io/statuswoe/pen/hyldD). There's also a [specific plugin tackling this](https://github.com/nagix/chartjs-plugin-streaming). [This page is pretty explanatory](https://nagix.github.io/chartjs-plugin-streaming/).


- [Highcharts](https://www.highcharts.com/)
   - [X] Live data _support_

   Full support for live data representation. But its non-commercial licenses states the following: `Although Highsoft's Software have open source codes, our software is not licensed as an open source software and is unfortunately not compatible with any open source software license like Apache 2 or any GPL. See also Non-Commercial Redistribution`

- [C3](http://c3js.org/)
   - [ ] Live data _support_

     Though including a `Flow` [method in its API](http://c3js.org/samples/api_flow.html), it looks more akin to sporadic addition of new data, not a data stream.

- [NVD3](http://nvd3.org/)
   - [ ] Live data _support_

   Not a pretty/specifically dedicated support for it it's included, but it can be successfully drawn by [setting the chart animation duration to 0](https://nvd3-community.github.io/nvd3/examples/documentation.html#lineChart).

- [Plotly.js](https://plot.ly/javascript/)
   - [ ] Live data _support_

   Supported through the use of `extendTraces()`, Present on the [documentation](https://plot.ly/javascript/streaming/). Not realtime data proper animations are supported though.

- [Chartist](https://gionkunz.github.io/chartist-js/)
   - [ ] Live data _support_

   Usecase not covered actually.

- [Billboard.js](https://naver.github.io/billboard.js/)
   - [ ] Live data _support_

   As based on C3.js, though including a `Flow` [method in its API](https://naver.github.io/billboard.js/demo/#API.Flow), it looks more akin to sporadic addition of new data, not a data stream.

- [ngx-charts](https://swimlane.github.io/ngx-charts)
   - [ ] Live data _support_

   Live data and updating it it's supported, the only thing that needs taking care it's the current animation or data flow, as it's not natural with the current implementation. [PRs are welcome for this](https://github.com/swimlane/ngx-charts/issues/411). Also there's a [PR open now to be able to disable animations](https://github.com/swimlane/ngx-charts/pull/565), which would help with this.

   The differentiation factor of this one is that instead of just wrapping D3, it uses Angular to render and animate the SVG elements, using D3 for the math, scaling, axis, shape, etc. functions. This leads to performance advantages associated to Angular itself (AoT, Universal), and it also avoids problems coming from different JS codebases touching the DOM independently.

- [Rickshaw](http://code.shutterstock.com/rickshaw/)

   - [X]  Live data _support_

   There are [examples showing](http://code.shutterstock.com/rickshaw/examples/extensions.html) how well this works with realtime data. There's even a [wrapping component for Angular](https://github.com/daominhsangvn/ng2-rickshaw).

- [Epoch](http://epochjs.github.io/epoch/)
   - [X]  Live data _support_

   Real-time charts are first class citizens in this library, so the [examples](http://epochjs.github.io/epoch/real-time/#line) are mainly aimed to this usecase. Sadly, the library seems kinda abandoned with no activity at all on the last two years.


***
### Addendum

A good comparison between these libraries, and different factors to consider when choosing one of them (even including use examples):

   - [Comparing JS chart libraries in 2017](https://blog.sicara.com/compare-best-javascript-chart-libraries-2017-89fbe8cb112d)

Some JS dataviz related _awesome lists_:

   - [Awesome Dataviz](https://github.com/fasouto/awesome-dataviz)
   - [Awesome D3](https://github.com/wbkd/awesome-d3)