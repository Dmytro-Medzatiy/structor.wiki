### What is metadata in terms of the source code generation? 

Metadata is a set of keywords or variables which are entered by the user before Structor starts generation of the source code. These variables are injected into existing JSON model of generated component and give the directives to the generator how to translate the model into the source code.

Information about what keywords and variables are acceptable by particular generator should be written in docs for the generator. Also, a readme file in markdown format should be located in each of generators' folder.

* ```PROJECT_DIR/.structor/generators/<some generator>/readme.md```

Before we continue it is highly recommended to get familiar with Structor's component model representation here: [https://github.com/ipselon/structor/wiki/Structor's-component-model-representation](https://github.com/ipselon/structor/wiki/Structor's-component-model-representation)

#### Meta

As an example of metadata for generator we can review the metadata for simple React component generator in [bootstrap-prepack](https://github.com/ipselon/bootstrap-prepack) boilerplate.

```json5
01 "component": {
02      "handlers": {
03          "handleOnClick": "(e) => { $onPanelButtonClick($inputText.getValue()) }"
04      }
05  },
06  "render": {
07      "type": "Panel",
08      "children": [
09          {
10              "type": "Input",
11              "props": {
12                  "ref": "inputText",
13                   ...
14              }
15          },
16          {
17              "type": "Button",
18              ...
19              "props": {
20                  "bsStyle": "default",
21                  "onClick": "$handleOnClick" 
22              }
23          }
24      ]
25  }
```
