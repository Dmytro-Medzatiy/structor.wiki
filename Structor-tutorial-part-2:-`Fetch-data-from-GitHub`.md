### Intro

This is the second part of the tutorial for Structor. In this tutorial we are creating a simple Web application with React components which fetches a data from GitHub. In the first part we already composed the visualization for components. 

![](https://raw.githubusercontent.com/ipselon/structor/master/images/structor-final-composition.png)

In this part we have to create a real React components connected to AJAX methods utilizing Redux.

We will use GitHub for data fetching because its API supports Cross Origin Resource Sharing (CORS) for AJAX requests from any origin. And we don’t need to implement own back-end server API in order to omit CORS restriction.

We will use the following request in order to fetch data about all repositories of some owner.

    https://api.github.com/users/ipselon/repos

Here is the resulting JSON of this request. We need only three attributes: name of repo, stargathers_count, and open_issues_count. 

```json5
[
  {
    ...
    "name": "bootstrap-prepack",
    ...
    "stargazers_count": 4,
    ...
    "open_issues_count": 0,
    ...
  },
  {
    ...
    "name": "material-ui-prepack",
    ...
    "stargazers_count": 8,
    ...
    "open_issues_count": 0,
    ...
  },
  ...
]
```

In the blueprint we see two containers the form and the table view, and two simple components: the table header and the table row.

So, the data flow is following: user enters the name of owner into the input element and click on the button. An action fetches the data from GitHub and returns the list of records with 3 columns. Resulting list rendered in the table view.

![](https://raw.githubusercontent.com/ipselon/structor/master/images/blueprint.png)

Let’s start from creating simple React components, which are not connected to Redux. 

#### GitHubRepoListHeader

The first will be the table header. Structor allows to generate component from any part of composition on the page. So, select table header and choose from a dropdown menu on the toolbar “Generate source code”.

![](https://raw.githubusercontent.com/ipselon/structor/master/images/structor-part2-generate-header-1.png)

Here is a wizard which will guide us through the generation process of the source code. First of all, we need to type a name of the group of components where my new component will be. Let’s take that all our components will be in GitHubRepo group.

Then we need to type a name of the table header component. The name of component has to be unique through all components in this project. So, it will be GitHubRepoListHeader.

![](https://raw.githubusercontent.com/ipselon/structor/master/images/structor-part2-generate-header-2.png)

In the next step of the wizard we have to choose a generator for our component. There are only two generators in the current project. It’s worth to say that generators are completely configurable and pluggable, and they are included into the source code of a boilerplate in metadata folder. So, if you need some specific source code generator, you can create your own and include it in a project boilerplate.

As far as we generate the simple React component, choose the second generator: React component with all children.

![](https://raw.githubusercontent.com/ipselon/structor/master/images/structor-part2-generate-header-3.png)

The next step is very important. Here we have to enter metadata variables which will tell generator what scaffold of the source code we want to have. Each generator has help right on the next tab and if you forget what metadata could be accepted by the current generator you always can read the hints here.

I would not explain in details about metadata and how it is used by generator, but you can find explanation of metadata in Wiki pages of Structor repo on GitHub. All we have to know, that metadata has JSON format and consists of two sections: component and render. 

![](https://raw.githubusercontent.com/ipselon/structor/master/images/structor-part2-generate-header-4.png)

Component section contains a description of handlers. Handler is a function which will be invoked by some event in scope of the component, for example onClick. Handlers will not be used in this component, so, delete them. There is nothing to add to metadata and we can move to the next step.


```diff
{
    "component": {
        "handlers": {
-            "handleOnClick": "(e) => {}",
-            "handleOnChange": "() => {}"
        }
    },
    "render": {
        "type": "thead",
        "children": [
            {
                "type": "tr",
                "children": [
                    {
                        "type": "th",
                        "children": [
                            {
                                "type": "span",
                                "text": "Repo name",
                                "props": {}
                            }
                        ],
                        "props": {}
                    },
                    {
                        "type": "th",
                        "children": [
                            {
                                "type": "span",
                                "text": "Stars",
                                "props": {}
                            }
                        ],
                        "props": {}
                    },
                    {
                        "type": "th",
                        "children": [
                            {
                                "type": "span",
                                "text": "Open issues",
                                "props": {}
                            }
                        ],
                        "props": {}
                    }
                ],
                "props": {}
            }
        ],
        "props": {}
    }
}
```

This is the last step in which we can check out the generated source code of the component. We see component class which does not have any properties at all, just render function. 

```javascript
import React, { Component, PropTypes } from 'react';

class GitHubRepoListHeader extends Component {

    constructor(props, content) {
        super(props, content);
    }

    render() {
        return (<thead {...this.props}>
                    <tr>
                        <th>
                            <span>Repo name</span>
                        </th>
                        <th>
                            <span>Stars</span>
                        </th>
                        <th>
                            <span>Open issues</span>
                        </th>
                    </tr>
                </thead>
            );
    }
}

export default GitHubRepoListHeader;
```

Now we can save the source code. After a while component will be compiled by webpack and Structor will include it into the list of available components along with its group. And we can see that combination of our components on the page became GitHubRepoListHeader component. 

![](https://raw.githubusercontent.com/ipselon/structor/master/images/structor-part2-generate-header-5.png)

#### GitHubRepoListRow

One more simple component is left. We have to repeat the procedure: select table row and choose “Generate source code” in the dropdown menu. 

![](https://raw.githubusercontent.com/ipselon/structor/master/images/structor-part2-table-row-generate-1.png)

Select the group which we already created, and component name will be “GitHubRepoListRow”.

But in this case, we need to enter some metadata variables in order to have a component with properties. 

This component will have a shaped property item: it means that owner component will pass an object, but Row component will parse it and pick named fields from passed object.

Let’s find a component in the model which is responsible for the text presentation in the first column and set the text field value to `$item.name`, the next text value set to `$item.stargathers`, and the last to `$item.open`.

```diff
{
    "component": {
        "handlers": {
-            "handleOnClick": "(e) => {}",
-            "handleOnChange": "() => {}"
        }
    },
    "render": {
        "type": "tr",
        "children": [
            {
                "type": "td",
                "children": [
                    {
                        "type": "span",
-                        "text": "name",
+                        "text": "$item.name",
                        "props": {}
                    }
                ],
                "props": {}
            },
            {
                "type": "td",
                "children": [
                    {
                        "type": "span",
-                        "text": "star_gathers",
+                        "text": "$item.stargathers",
                        "props": {}
                    }
                ],
                "props": {}
            },
            {
                "type": "td",
                "children": [
                    {
                        "type": "span",
-                        "text": "open_issues",
+                        "text": "$item.open",
                        "props": {}
                    }
                ],
                "props": {}
            }
        ],
        "props": {}
    }
}
```

In the next step we see that the generator added to the component shaped property `item`

```javascript
import React, { Component, PropTypes } from 'react';

class GitHubRepoListRow extends Component {

    constructor(props, content) {
        super(props, content);
    }

    render() {
        const {item} = this.props;
        return (<tr {...this.props}>
                    <td>
                        <span>{ item.name }</span>
                    </td>
                    <td>
                        <span>{ item.stargathers }</span>
                    </td>
                    <td>
                        <span>{ item.open }</span>
                    </td>
                </tr>
            );
    }
}
GitHubRepoListRow.defaultProps = {
    item: {
        name: 'name',
        stargathers: 'star_gathers',
        open: 'open_issues'
    }
};
GitHubRepoListRow.propTypes = {
    item: PropTypes.shape({
        name: PropTypes.string,
        stargathers: PropTypes.string,
        open: PropTypes.string
    })
};

export default GitHubRepoListRow;
```

Click save, and Structor will add new component to the list.

#### GitHubRepoList

Now it´s time to create components connected to Redux. The first will be a list of GitHub data records. 

Select Table component on the page and start generate component. Put this component in the same group. And the name of this component will be “GitHubRepoList”. Unlike previous two, this component will be created by the generator for Redux smart components.

In the metadata for this generator we see the same sections and the same structure of component model. All of the types of meta variables are working here too. Despite of this, this generator is a lot more power than previous. 

First of all, this component will be connected to a part of the Redux state. Consequently, we need to define fields of the state to which the component will be connected. In order to do this enter into section “stateToProps” all fields of the state utilising the form of the restructuring assignment syntax.

The restructuring has to start from the root and we will have the following structure: githubData: { list }. Such a structure is missing from the Redux initial state, but, the generator will add it in the  corresponding file.

Due to that the component will not receive any events, I will remove all handlers and reducerRoot field. Later I will explain their purpose.

Because of the list is an array of records and to reduce the amount of code I need to write manually, I want to scaffold the loop in which rows will be added to the table. This can be done by adding "var" field to the meta model of the GitHubRepoListRow component. “var” field will have a name of the local variable and an extension which tells the generator to traverse through the list.

```diff
{
    "component": {
-        "stateToProps": "",
+        "stateToProps": "{ githubData: { list } }",
        "handlers": {
-            "componentWillReceiveProps": "(nextProps) => {}",
-            "componentWillUpdate": "(nextProps, nextState) => {}",
-            "componentDidMount": "() => {}"
        },
-        "reducerRoot": "gitHubRepoList"
    },
    "render": {
        "type": "Table",
        "children": [
            {
                "type": "GitHubRepoListHeader",
                "props": {}
            },
            {
                "type": "tbody",
+               "var": "listItems_map$list",
                "children": [
                    {
                        "type": "GitHubRepoListRow",
                        "props": {}
                    }
                ],
                "props": {}
            }
        ],
        "props": {
            "striped": true,
            "bordered": false,
            "condensed": false,
            "hover": true
        }
    }
}
```

The output of the generator is 5 different files. The first is the component’s file, the second is the initial state definition, the third action creators and action handlers file, the forth action creators index file, and the fifth root reducer file.

In this case the generator will create only the source code of component and will modify the initial state by adding to it missing fields structure.



* Component's source code

```javascript
import React, { Component, PropTypes } from 'react';
import { connect } from 'react-redux';
import { Table } from 'react-bootstrap';
import GitHubRepoListHeader from '../../components/GitHubRepo/GitHubRepoListHeader.jsx';
import GitHubRepoListRow from '../../components/GitHubRepo/GitHubRepoListRow.jsx';

class GitHubRepoList extends Component {

    constructor(props, content) {
        super(props, content);
    }

    render() {
        const {list} = this.props;
        let listItems;
        if (list && list.length > 0) {
            listItems = list.map((item, index) => {
                return (<tbody key={ index }>
                            <GitHubRepoListRow />
                        </tbody>
                    );
            })
        } else {
            listItems = (<tbody>
                             <GitHubRepoListRow />
                         </tbody>
            );
        }
        return (<Table
                       {...this.props}
                       striped={ true }
                       bordered={ false }
                       condensed={ false }
                       hover={ true }>
                    <GitHubRepoListHeader />
                    { listItems }
                </Table>
            );
    }
}
function mapStateToProps(state) {
    const {githubData: {list}} = state;
    return {
        list
    };

}

export default connect(mapStateToProps)(GitHubRepoList);
```

* Initial state source

```javascript
export default {
    githubData: {
        list: null
    }
};
```

If we take a look on the source code of the component we will see that this is scaffold of vanilla Redux container. Of cause, it needs some fixing, but we can provide it after the source code will be saved.

We have to add property assignment to the list item in the loop, and change rendered component when the list is empty. After compiling we can see that component is changed.

```javascript
import React, { Component, PropTypes } from 'react';
import { connect } from 'react-redux';
import { Table } from 'react-bootstrap';
import GitHubRepoListHeader from '../../components/GitHubRepo/GitHubRepoListHeader.jsx';
import GitHubRepoListRow from '../../components/GitHubRepo/GitHubRepoListRow.jsx';

class GitHubRepoList extends Component {

    constructor(props, content) {
        super(props, content);
    }

    render() {
        const {list} = this.props;
        let listItems;
        if (list && list.length > 0) {
            listItems = list.map((item, index) => {
                return (<tbody key={ index }>
                            <GitHubRepoListRow item={ item } />
                        </tbody>
                    );
            })
        } else {
            listItems = (<tbody>
                             <tr><td>Empty</td></tr>
                         </tbody>
            );
        }
        return (<Table
                       {...this.props}
                       striped={ true }
                       bordered={ false }
                       condensed={ false }
                       hover={ true }>
                    <GitHubRepoListHeader />
                    { listItems }
                </Table>
            );
    }
}
function mapStateToProps(state) {
    const {githubData: {list}} = state;
    return {
        list
    };

}

export default connect(mapStateToProps)(GitHubRepoList);
```

Let’s switch to the text editor and check if the component is connected to the initial state. We can add some records into the initial list. Add two different records with different values.

```diff
export default {
    githubData: {
-       list: null
+       list: [
+           {name: 'undef 1', stargathers: -1, open: -1},
+           {name: 'undef 99', stargathers: -99, open: -99}
+       ]
+   }
};
```

To see changes you have to reload the current page. In case when the initial state is changed, hot reloading doesn’t work.

![](https://raw.githubusercontent.com/ipselon/structor/master/images/structor-part2-table-generate-finish.png)

#### GitHubRepoForm

The last component is left to create - a form for requesting the data from GitHub. 

Let’s select "form" component, then choose "Generate source code". The group will be the same again, and the name will be "GitHubRepoForm".

Choose the generator for Redux container.

As we already know, section "component" contains a description of handlers. Handler’s metadata gives the instructions to the generator in the form of arrow function about action creators which will be dispatched when handler is invoked. 

Form component will have only one handler with name "handleFetch" and action creator for fetching data will have name "fetchGitHubData" with not parameters so far.

As you see action creators can be written in the form of a function call: name of the functions corresponds to the name of action creator, if there are arguments they will be used as parameters in action creator signature.

Speaking abut parameters, we need one argument in action creator function. This should be the value of the input element on the form.

We can obtain the value of input only through the reference, and metadata has such a variable type for children components. If I define a "ref" property in the model of Input component I can refer to its name in the signature of action creator using "$" sign.

In terms of Redux, all reducers have to return the part of the state for which they are responsible. In our case reducer, which will be generated along with the action creator, has to return a node which belongs to the root of the state. Name of this node should be defined in "reducerRoot" field in metadata. "githubData" root node was already added to the state during List component generation. So, put this name in "reducerRoot".

Finally, we need to link this handler to the "onClick" property of Button component. This property will have a reference to "handleFetch" handler. 

```diff
{
    "component": {
        "stateToProps": "",
        "handlers": {
-            "componentWillReceiveProps": "(nextProps) => {}",
-            "componentWillUpdate": "(nextProps, nextState) => {}",
-            "componentDidMount": "() => {}"
+            "handleFetch": "(e) => { fetchGitHubData($inputText.getValue()) }"
        },
-        "reducerRoot": "gitHubRepoForm"
+        "reducerRoot": "githubData"
    },
    "render": {
        "type": "form",
        "children": [
            {
                "type": "Grid",
                "children": [
                    {
                        "type": "Row",
                        "children": [
                            {
                                "type": "Col",
                                "children": [
                                    {
                                        "type": "Input",
                                        "props": {
                                            "type": "text",
+                                           "ref": "inputText",
                                            "hasFeedback": true,
                                            "placeholder": "Owner name"
                                        }
                                    }
                                ],
                                "props": {
                                    "xs": 8,
                                    "md": 8,
                                    "sm": 8,
                                    "lg": 8
                                }
                            },
                            {
                                "type": "Col",
                                "children": [
                                    {
                                        "type": "Button",
                                        "children": [
                                            {
                                                "type": "span",
                                                "text": "Fetch data",
                                                "props": {}
                                            }
                                        ],
                                        "props": {
-                                            "bsStyle": "primary"
+                                            "bsStyle": "primary",
+                                            "onClick": "$handleFetch"
                                        }
                                    }
                                ],
                                "props": {
                                    "xs": 4,
                                    "md": 4,
                                    "sm": 4,
                                    "lg": 4
                                }
                            }
                        ],
                        "props": {}
                    }
                ],
                "props": {
                    "fluid": true
                }
            }
        ],
        "props": {}
    }
}
```

Now if we click the next button will see the result. In the result we see 5 files:

* Component source code

```javascript
import React, { Component, PropTypes } from 'react';
import { connect } from 'react-redux';
import { Grid, Row, Col, Button, Input } from 'react-bootstrap';
import { fetchGitHubData } from '../../actions/index.js';

class GitHubRepoForm extends Component {

    constructor(props, content) {
        super(props, content);
        this.handleFetch = this.handleFetch.bind(this);
    }
    handleFetch(e) {
        e.preventDefault();
        e.stopPropagation();
        const {dispatch} = this.props;
        const {inputText} = this.refs;
        dispatch(fetchGitHubData(inputText.getValue()));
    }

    render() {
        return (<form {...this.props}>
                    <Grid fluid={ true }>
                        <Row>
                            <Col
                                 xs={ 8 }
                                 md={ 8 }
                                 sm={ 8 }
                                 lg={ 8 }>
                                <Input
                                       type="text"
                                       ref="inputText"
                                       hasFeedback={ true }
                                       placeholder="Owner name" />
                            </Col>
                            <Col
                                 xs={ 4 }
                                 md={ 4 }
                                 sm={ 4 }
                                 lg={ 4 }>
                                <Button
                                        bsStyle="primary"
                                        onClick={ this.handleFetch }>
                                    <span>Fetch data</span>
                                </Button>
                            </Col>
                        </Row>
                    </Grid>
                </form>
            );
    }
}
export default connect()(GitHubRepoForm);
```

* Initial state source

```javascript
export default {
    githubData: {
        list: [
            {name: 'undef 1', stargathers: -1, open: -1},
            {name: 'undef 99', stargathers: -99, open: -99}
        ]
    }
};
```

* Action creators and actions handler

```javascript
import { createAction, handleActions } from '../reduxActionsSequence';

const FETCH_GIT_HUB_DATA = 'FETCH_GIT_HUB_DATA';

export const fetchGitHubData = createAction(FETCH_GIT_HUB_DATA, inputText => {
    return {};
});

export default handleActions({

    [FETCH_GIT_HUB_DATA]: (state, action) => {
        state = Object.assign({}, state, {
            result: action.payload
        });
        return state;
    }

}, {});
```

* Action creators index

```javascript
export { fetchGitHubData } from './GitHubRepo/GitHubRepoFormActions.js';
```

* Reducers index

```javascript
import gitHubRepoFormReducer from '../actions/GitHubRepo/GitHubRepoFormActions.js';
import { combineReducers } from 'redux';
const rootReducer = combineReducers({
    githubData: gitHubRepoFormReducer
});
export default rootReducer;
```

If we review the code of action creator, we will see that action creator and its reducer is coupled in one file. The generator uses [redux-actions](https://github.com/acdlite/redux-actions) lib for action creators and reducers.

But, we need async actions. The generator has extensions for such reducers. We have to go back and change metadata.

The generator will use [redux-promise](https://github.com/acdlite/redux-promise) library for async behaviour of reducer. So, to tell the generator about asynchronous processing of actions add the extension to the name of action creator in the handler definition.

If we have async behaviour, we need to get information about different stages of action from the state. That’s why, add to this component a mapping to a new structure from the state: "fetching: { status, statusText }", which will indicate the status of the HTTP request.

According to the status property our Button will have the corresponding label: "Fetch data" or "Loading…", or "Error". So, define for Button component a scaffold of the local variable inside a conditional expression.

```diff
{
    "component": {
-        "stateToProps": "",
+        "stateToProps": "{ githubData: { fetching: { status, statusText } }}",
        "handlers": {
-            "componentWillReceiveProps": "(nextProps) => {}",
-            "componentWillUpdate": "(nextProps, nextState) => {}",
-            "componentDidMount": "() => {}"
-            "handleFetch": "(e) => { fetchGitHubData($inputText.getValue()) }"
+            "handleFetch": "(e) => { fetchGitHubData_async($inputText.getValue()) }"
        },
-        "reducerRoot": "gitHubRepoForm"
+        "reducerRoot": "githubData"
    },
    "render": {
        "type": "form",
        "children": [
            {
                "type": "Grid",
                "children": [
                    {
                        "type": "Row",
                        "children": [
                            {
                                "type": "Col",
                                "children": [
                                    {
                                        "type": "Input",
                                        "props": {
                                            "type": "text",
+                                           "ref": "inputText",
                                            "hasFeedback": true,
                                            "placeholder": "Owner name"
                                        }
                                    }
                                ],
                                "props": {
                                    "xs": 8,
                                    "md": 8,
                                    "sm": 8,
                                    "lg": 8
                                }
                            },
                            {
                                "type": "Col",
                                "children": [
                                    {
                                        "type": "Button",
+                                       "var": "buttonElement_if$status",
                                        "children": [
                                            {
                                                "type": "span",
                                                "text": "Fetch data",
                                                "props": {}
                                            }
                                        ],
                                        "props": {
-                                            "bsStyle": "primary"
+                                            "bsStyle": "primary",
+                                            "onClick": "$handleFetch"
                                        }
                                    }
                                ],
                                "props": {
                                    "xs": 4,
                                    "md": 4,
                                    "sm": 4,
                                    "lg": 4
                                }
                            }
                        ],
                        "props": {}
                    }
                ],
                "props": {
                    "fluid": true
                }
            }
        ],
        "props": {}
    }
}
```

Generate source code again. And we see that sources of the component, actions, and the initial state are changed.

* Component source

```javascript
import React, { Component, PropTypes } from 'react';
import { connect } from 'react-redux';
import { Grid, Row, Col, Button, Input } from 'react-bootstrap';
import { fetchGitHubData } from '../../actions/index.js';

class GitHubRepoForm extends Component {

    constructor(props, content) {
        super(props, content);
        this.handleFetch = this.handleFetch.bind(this);
    }
    handleFetch(e) {
        e.preventDefault();
        e.stopPropagation();
        const {dispatch} = this.props;
        const {inputText} = this.refs;
        dispatch(fetchGitHubData(inputText.getValue()));
    }

    render() {
        const {status, statusText} = this.props;
        let buttonElement = null;
        if (status === true) {
            buttonElement = (<Button
                                     bsStyle="primary"
                                     onClick={ this.handleFetch }>
                                 <span>Fetch data</span>
                             </Button>
            );
        } else {
            buttonElement = (<Button
                                     bsStyle="primary"
                                     onClick={ this.handleFetch }>
                                 <span>Fetch data</span>
                             </Button>
            );
        }
        return (<form {...this.props}>
                    <Grid fluid={ true }>
                        <Row>
                            <Col
                                 xs={ 8 }
                                 md={ 8 }
                                 sm={ 8 }
                                 lg={ 8 }>
                                <Input
                                       type="text"
                                       ref="inputText"
                                       hasFeedback={ true }
                                       placeholder="Owner name" />
                            </Col>
                            <Col
                                 xs={ 4 }
                                 md={ 4 }
                                 sm={ 4 }
                                 lg={ 4 }>
                                { buttonElement }
                            </Col>
                        </Row>
                    </Grid>
                </form>
            );
    }
}
function mapStateToProps(state) {
    const {githubData: {fetching: {status, statusText}}} = state;
    return {
        status,
        statusText
    };

}

export default connect(mapStateToProps)(GitHubRepoForm);
```

* Initial state

```javascript
export default {
    githubData: {
        list: [
            {
                name: 'undef 1',
                stargathers: -1,
                open: -1
            },
            {
                name: 'undef 99',
                stargathers: -99,
                open: -99
            }
        ],
        fetching: {
            status: null,
            statusText: null
        }
    }
};
```

* Action creator and action handler source

```javascript
import { createAction, handleActions } from '../reduxActionsSequence';

const FETCH_GIT_HUB_DATA = 'FETCH_GIT_HUB_DATA';

export const fetchGitHubData = createAction(FETCH_GIT_HUB_DATA, inputText => {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve({});
        }, 3000);
    });
});

export default handleActions({

    [FETCH_GIT_HUB_DATA]: {
        start(state, action) {
            state = Object.assign({}, state, {
                status: {
                    code: 'start',
                    text: 'Started'
                },
                result: null
            });
            return state;
        },
        next(state, action) {
            state = Object.assign({}, state, {
                status: {
                    code: 'done',
                    text: 'Completed successfully'
                },
                result: action.payload
            });
            return state;
        },
        throw(state, action) {
            state = Object.assign({}, state, {
                status: {
                    code: 'error',
                    text: 'Completed with error: ' + action.payload
                },
                result: null
            });
            return state;
        }
    }

}, {});
```


