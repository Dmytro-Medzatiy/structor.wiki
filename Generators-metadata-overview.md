### What is metadata in terms of the source code generation? 

Metadata is a set of keywords or variables which are entered by the user before Structor starts generation of the source code. These variables are injected into existing JSON model of generated component and give the directives to the generator how to translate the model into the source code.

Information about what keywords and variables, which can be accepted by particular generator, should be written in docs for the generator. Also, a readme file in markdown format should be located in each of generators' folder.

* ```PROJECT_DIR/.structor/generators/<some generator>/readme.md```

Before you continue reading it is highly recommended to get familiar with Structor's component model representation here: [https://github.com/ipselon/structor/wiki/Structor's-component-model-representation](https://github.com/ipselon/structor/wiki/Structor's-component-model-representation)

#### Meta

As an example of metadata for the generator, we can review the metadata for simple React component generator in [bootstrap-prepack](https://github.com/ipselon/bootstrap-prepack) boilerplate.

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

In this particular case of generator metadata consists of two parts: ***component*** and ***render***.

As we can see, a ***handlers*** section starts on `02` line. Handlers are responsible for handling events in React component, and here we can describe what handlers will have this component and what functions passed as properties to this component they will invoke.

On the `03` line we can see a description of ***handleOnClick*** handler which has to call ***onPanelButtonClick*** function which was passed as the property to this component. Additionally, the function has one parameter which value will be taken from ***this.refs.inputText*** (in terms of React). 

The ***inputText*** ref is a reference to the child component which has ***ref*** property on `12` line. If you forget to assign a ref property to the child the component generator will throw an error and it is possible to fix it immediately.

The resulting source code of the handler will be the following:

```javascript
    constructor(props, content) {
        super(props, content);
        this.handleOnClick = this.handleOnClick.bind(this);
    }
    handleOnClick(e) {
        e.preventDefault();
        e.stopPropagation();
        const {onPanelButtonClick} = this.props;
        const {inputText} = this.refs;
        if (onPanelButtonClick) {
            onPanelButtonClick(inputText.getValue());
        }
    }
``` 

Also, we can assign the handler to some of the properties of the component or its children. That was done in `21` line.
In addition, generator intelligently gathers information about specified variables, and taking in account this information, generates canonical info about properties of the component.

The final source code of the component will look like the following code:

```javascript
import React, { Component, PropTypes } from 'react';
import { Button, Panel, Input } from 'react-bootstrap';

class TestPanel extends Component {

    constructor(props, content) {
        super(props, content);
        this.handleOnClick = this.handleOnClick.bind(this);
    }
    handleOnClick(e) {
        e.preventDefault();
        e.stopPropagation();
        const {onPanelButtonClick} = this.props;
        const {inputText} = this.refs;
        if (onPanelButtonClick) {
            onPanelButtonClick(inputText.getValue());
        }
    }

    render() {
        const {hasFeedback} = this.props;
        return (<Panel {...this.props}>
                    <Input
                           ref="inputText"
                           type="text"
                           hasFeedback={ hasFeedback }
                           placeholder="Enter value"
                           label="Label for input" />
                    <Button
                            bsStyle="default"
                            onClick={ this.handleOnClick }>
                        <span>Default</span>
                    </Button>
                </Panel>
            );
    }
}
TestPanel.defaultProps = {
    hasFeedback: true
};
TestPanel.propTypes = {
    hasFeedback: PropTypes.bool,
    onPanelButtonClick: PropTypes.func
};

export default TestPanel;
```

**More examples of combinations for metadata see in [bootstrap-prepack](https://github.com/ipselon/bootstrap-prepack) generator documentation here:**
* [Generator for React component](https://github.com/ipselon/bootstrap-prepack/wiki/Generator-for-React-component)

