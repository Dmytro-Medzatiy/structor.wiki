### Component model

To understand how Structor composes components on a page we need to get familiar with Structor's component model representation. The page in Structor is a tree of components described in JSON format with a very simple structure.

```json5
01  "type": "Panel",
02  "children": [
03      {
04        "type": "Input",
05        "props": {
06          "type": "text",
07          "hasFeedback": true,
08          "placeholder": "Enter value",
09          "label": "Label for input"
10        }
11      },
12      {
13        "type": "Button",
14        "props": {
15          "bsStyle": "default"
16        },
17        "children": [
18          {
19            "type": "span",
20            "text": "Default"
21          }
22        ]
23      }
24  ]
```

The ***type*** field tells which React component should be rendered. In line `01` of the model we can see that type has a value of ***Panel***. ***Panel*** is a one of the components from React Bootstrap library, and Structor has to have a reference of this component in its index file. Each of the project's boilerplates has its own set of components listed in the index file in meta folder of the project `.structor/src/index.js`. To have an ability to use some third-party component, which was not generated in Structor, you have to include a component's reference into this index file.

In line `02` a ***children*** array includes all nested components of the ***Panel***. So, we can see the following tree of components which is held by ***Panel*** :

    Panel
    |--Input
    |--Button
        |--span

The ***props*** object field on line `05` represents properties passed to the React component. Due to using JSON format for model representation we can pass only text, number, boolean, array, or object values. But, this limitation concerns with props in Structor model, not properties of React components at all.

One more field ***text*** is devoted for setting inner HTML text of component. Only a few components can have this field in their models: ***span***, ***strong***, ***small*** and others.

The understanding of the component model structure will allow you to generate the source code of composed components efficiently. Consequently, the generation of the scaffold for component and its dependent modules will dramatically decrease the time you spend on the development process. As an example of how to generate source code of a component see generators description [here](https://github.com/ipselon/structor/wiki/Generators-metadata-overview).

