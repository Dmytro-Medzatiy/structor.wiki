### Intro

This is the second part of teh tutorial for Structor. In this tutorial we are creating a simple Web application with React components which fetches a data from GitHub. In the first part we already compose the look of components. 

![](https://raw.githubusercontent.com/ipselon/structor/master/images/structor-final-composition.png)

In this part we have to create a real React components connected to AJAX methods utilising Redux.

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

The first will be the table header. Structor allows to generate component from any part of composition on the page. So, select table header and choose from dropdown menu on the toolbar “Generate source code”.

![](https://raw.githubusercontent.com/ipselon/structor/master/images/structor-part2-generate-header-1.png)

Here is a wizard which will guide us through the generation process of the source code. First of all, we need to type the group of components where my new component will be. Let’s take that all our components will be in GitHubRepo group.

Then we need to type a name of the table header component. The name of component has to be unique through all components in this project. So, it will be GitHubRepoListHeader.

![](https://raw.githubusercontent.com/ipselon/structor/master/images/structor-part2-generate-header-2.png)

In the next step of the wizard we have to choose a generator for our component. There are only two in current project. It’s worth to say that generators are completely configurable and pluggable, and are included into the source code of a boilerplate in metadata folder. So, if you need some specific source code generator, you can create your own and include it in project boilerplate.

As far as we generate simple React component, choose the second generator: React component with all children.

![](https://raw.githubusercontent.com/ipselon/structor/master/images/structor-part2-generate-header-3.png)

The next step is very important. Here we have to enter metadata variables which will tell generator about what scaffold of the source code we want to have. Each generator has help right on the next tab and if you forget what metadata accepted by the current generator you always can read it here.
I will not explain in details what metadata is and how it is used by generator, but you can find explanation of metadata in Wiki pages of Structor repo on GitHub.

All we have to know here is that metadata has JSON format and consists of two sections: component and render. 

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
+                        "text": "$item.stargathers_count",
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
+                        "text": "$item.open_issues_count",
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


```json5
{
    "component": {
        "stateToProps": "",
        "handlers": {
            "componentWillReceiveProps": "(nextProps) => {}",
            "componentWillUpdate": "(nextProps, nextState) => {}",
            "componentDidMount": "() => {}"
        },
        "reducerRoot": "gitHubRepoList"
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

```javascript
export default {
    githubData: {
        list: null
    }
};
```
