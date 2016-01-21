# What’s New?
This release of ipywidgets focuses heavily on the Javascript portion of the widget framework, decoupling the widgets from the notebook frontend.  It is now possible to embed widgets in a non-notebook context.  Not only that, but said widgets can be made “live” (connected to a kernel) by integrating them with jupyter-js-services.  The goal of these features is to enable complex widgets to be made into standalone applications.  

Changes have been made to the backend to reduce the surface area of the API.  More specifically, most of the widget styling API as it existed in 4.x has be deprecated in favor of a new API, the `Layout` API, where every widget has a mutable instance of a Layout object that allows box and flex box model attributes to be set on the widget.  The reason for minimizing the API is to prepare for the “Small Split” (ipywidgets 6.0), in which the Javascript will be separated from the Python and then refactored and released as “jupyter-js-widgets” on NPM.  

Additionally, widget alignment and styling has been improved.  
# Migration to ipywidgets 5.0
Most of the widget code from the ipywidgets 4.x series should still work in ipywidgets 5.0.  However, much of the API has been deprecated and using it will invoke noisey warning messages.  

- For IPython 3.x widgets to ipywidgets 4.x (the first standalone release of the widgets), see [this wiki page](ipywidgets4-release)  
- For IPython 2.x widgets to IPython 3.x widget, see [this wiki page](https://github.com/ipython/ipython/wiki/IPython-3.0-comm-and-widget-migration-document)  


## User Focused
TODO
## Widget Author Focused
TODO
## Kernel Author Focused
TODO
# Release Statistics
TODO
# Index of Pull Requests
[#288 Interact API support for selection widgets](https://github.com/ipython/ipywidgets/pull/288)  
[#286 Fix issues with shorthand css properties](https://github.com/ipython/ipywidgets/pull/286)  
[#285 Hyphen-separated css attribute names and flexbox](https://github.com/ipython/ipywidgets/pull/285)  
[#284 Call base ctor](https://github.com/ipython/ipywidgets/pull/284)  
[#283 Updated docs on running tests in README](https://github.com/ipython/ipywidgets/pull/283)  
[#282 Fix checkbox design](https://github.com/ipython/ipywidgets/pull/282)  
[#278 Alleviate silent install failure problems](https://github.com/ipython/ipywidgets/pull/278)  
[#276  some docstrings docs](https://github.com/ipython/ipywidgets/pull/276)  
[#273 Create Sphinx documentation for project](https://github.com/ipython/ipywidgets/pull/273)  
[#272 Style changes](https://github.com/ipython/ipywidgets/pull/272)  
[#271 Bring back `on_some_change`](https://github.com/ipython/ipywidgets/pull/271)  
[#270 Notify front-end first](https://github.com/ipython/ipywidgets/pull/270)  
[#268 Remaining `require("ipywidget")`](https://github.com/ipython/ipywidgets/pull/268)  
[#266 WidgetModel.__super__.constructor should be called last](https://github.com/ipython/ipywidgets/pull/266)  
[#265 Remove skipStateRequest attribute and switch to comm-less models](https://github.com/ipython/ipywidgets/pull/265)  
[#264 Create basic comm API shim for jupyter-js-services](https://github.com/ipython/ipywidgets/pull/264)  
[#262 Yet another awesome test suite](https://github.com/ipython/ipywidgets/pull/262)  
[#261 Move package.json into ipywidgets](https://github.com/ipython/ipywidgets/pull/261)  
[#260 Fix SVG className access](https://github.com/ipython/ipywidgets/pull/260)  
[#258 Remove jqueryui shim](https://github.com/ipython/ipywidgets/pull/258)  
[#256 DOM widget controller](https://github.com/ipython/ipywidgets/pull/256)  
[#254 Remove path changes](https://github.com/ipython/ipywidgets/pull/254)  
[#250 Deserialize Style widget for containers too](https://github.com/ipython/ipywidgets/pull/250)  
[#248 Make _css stateful!](https://github.com/ipython/ipywidgets/pull/248)  
[#247 Use require-css for widget styling](https://github.com/ipython/ipywidgets/pull/247)  
[#246 Use backbone 1.2.0 to avoid backward-incompatible change between 1.2.0 and 1.2.3](https://github.com/ipython/ipywidgets/pull/246)  
[#245 Use AMD instead of commonjs](https://github.com/ipython/ipywidgets/pull/245)  
[#243 Apply Python .style to `el` only](https://github.com/ipython/ipywidgets/pull/243)  
[#240 Create loadClass method in widget manager to allow overloading](https://github.com/ipython/ipywidgets/pull/240)  
[#239 Download widget manager state](https://github.com/ipython/ipywidgets/pull/239)  
[#236 Use numbers abstract base class](https://github.com/ipython/ipywidgets/pull/236)  
[#234 Start testing on 3.5](https://github.com/ipython/ipywidgets/pull/234)  
[#232 Always serialize Bytes with binary messages](https://github.com/ipython/ipywidgets/pull/232)  
[#231 fixes for binary state](https://github.com/ipython/ipywidgets/pull/231)  
[#225 Adding widget alignment notebook](https://github.com/ipython/ipywidgets/pull/225)  
[#224 Fix styling of slider and progress bars (alignment with other widgets, baselines)](https://github.com/ipython/ipywidgets/pull/224)  
[#222 Adding MD style button shading](https://github.com/ipython/ipywidgets/pull/222)  
[#221 Resize Dropdown and Colopicker to their full width](https://github.com/ipython/ipywidgets/pull/221)  
[#219 Add a Style widget](https://github.com/ipython/ipywidgets/pull/219)  
[#217 Remove functions that were deprecated in 4.0.0](https://github.com/ipython/ipywidgets/pull/217)  
[#216 Add 2px margin to all widgets but containers](https://github.com/ipython/ipywidgets/pull/216)  
[#212 Defining border-radius-base](https://github.com/ipython/ipywidgets/pull/212)  
[#211 Cleaning up the padding/margin on the widget-subarea](https://github.com/ipython/ipywidgets/pull/211)  
[#210 Remove useless overloaded method](https://github.com/ipython/ipywidgets/pull/210)  
[#208 Fix button width issue](https://github.com/ipython/ipywidgets/pull/208)  
[#207 Fix issue with Text ant Textarea not resizing](https://github.com/ipython/ipywidgets/pull/207)  
[#205 Assume most sizes are in pixels if not specified otherwise.](https://github.com/ipython/ipywidgets/pull/205)  
[#203 Update the README docs](https://github.com/ipython/ipywidgets/pull/203)  
[#201 Fix the margin and padding of the DropDown,](https://github.com/ipython/ipywidgets/pull/201)  
[#193 Decouple](https://github.com/ipython/ipywidgets/pull/193)  
[#190 Comm info dummy widget](https://github.com/ipython/ipywidgets/pull/190)  
[#175 Remove workaround for comm_info message](https://github.com/ipython/ipywidgets/pull/175)  

