The Client uses: 
* [**JavaScript**](#javascript) (ECMAScript 6), as main language (with ESLint checking)
* [**React**](#react), as graphical library + **Ant design**, a CSS framework
* [**Redux**](#redux), to manage the state of the entire app
* [**Axios**](#axios), to make requests to the API

---

# JavaScript

At the beginning, we have tried to use TypeScript as main language for the Client. But, during the first iteration of development, this language has appeared to be too constraining, especially with React and Redux. After a meeting with our tutor, we have decided to remove the TypeScript and use a more classical approach : JavaScript. However, we use the latest stable version of it, based on ECMAScript 6.

The developers need to respect the rules written in the `.eslintrc` file to keep a consistent style thought the code base.

---

# React 

## Prerequisites

You need to read the courses on the [official website](https://reactjs.org/).

## Usage

This technology has been imposed by the requester. React handles the graphical part of the client. It provides a painless way to create a complex user interface with a declarative syntax, it encourages the structuring with multiple components and it is really fast thanks to its virtual DOM.

The `index.js` file in `src/` is the root of the entire app. Even if it includes some JSX code, it can't use the extension `.jsx` to be compliant with the `react-scripts` package. This third-party package handles the scripts to start and build the Client.

All React based components are located under the `components/` folder. Basically, all of them are inside a specific folder using their name, which contains exactly one `.jsx` file and if needed a `style.css` specific to this component. Pay attention to use unique class names with CSS, because all of them will be minified in a single file during the production build.

```
| src
  | components
    | app
      |- App.jsx
      |- style.css
    | board
      |- Board.jsx
      |- style.css
    | list
      |- List.jsx
      |- style.css
    | lists
      |- Lists.jsx
      |- style.css
```

A React based component (`.jsx` file) is made by 4 parts:
* The imports
* The render method
* The prop types
* The export

We use the example of the Lists component to explain this parts. This is a wrapper for the set of lists and it's included into the Board component. Please note that it's one of the first version of the component, thus the code doesn't match the actual.

### The imports

```jsx
import React from 'react'
import PropTypes from 'prop-types'
import { Button } from 'antd'
import List from '../list/List'
import './style.css'
```

We always need to import **React** (for the render method) and **PropTypes** (for the prop types part). 

The style is handle by the **Antd** library (Ant Design) which provided a beautiful set of components directly usable in the render method. See [the official website](https://ant.design/docs/react/introduce) to see all components provided. Here, you have an example to import the **Button** component.

When you need to compose your component with another component, just import it as the **List** component in the example. You can use directly in your render method.

If you need a specific style for your component, create a `style.css` file in the same directory and import it.

### The render method

```jsx
const Lists = props => (
  <div>
    {props.lists.map(list => (
      <List key={list.id} {...list} />
    ))}
    <Button
      className="addListButton"
      onClick={props.addList}
      disabled={props.isAddingList}
      icon="plus"
      size="large"
    >New list</Button>
  </div>
)
```

For a stateless component (inside the `components/` folder), the render method is written using the shorthand syntax as the example. The body is written using the JSX syntax provided by React. You can see the usage of **Button** (from Antd) and **List** (from our code base) as components with some properties. All the properties will be passed to the called component as props. The shorthand `{...list}` passes independently all attributes of the object to the component as props.

### The prop types

```jsx
Lists.propTypes = {
  lists: PropTypes.array.isRequired,
  addList: PropTypes.func.isRequired,
  isAddingList: PropTypes.bool.isRequired,
}
```

The prop types is used to check the props in input of the component (when it is used by another). The PropTypes import helping us to define the schema to respect, using `array` (for arrays), `arrayOf` + `shape` (for object in JSON style) and all primitive types (number, string, boolean) + functions. The function part (`addList` and `isAddingList`) will be explained in the Redux chapter. You can use `isRequired` to require the presence of the data.

### The export

```jsx
export default Lists
```

The component needs to be exported, else it's useless.

### The complete file used as example

```jsx
import React from 'react'
import PropTypes from 'prop-types'
import { Button } from 'antd'
import List from '../list/List'
import './style.css'

const Lists = props => (
  <div>
    {props.lists.map(list => (
      <List key={list.id} {...list} />
    ))}
    <Button
      className="addListButton"
      onClick={props.addList}
      disabled={props.isAddingList}
      icon="plus"
      size="large"
    >New list</Button>
  </div>
)

Lists.propTypes = {
  lists: PropTypes.array.isRequired,
  addList: PropTypes.func.isRequired,
  isAddingList: PropTypes.bool.isRequired,
}

export default Lists
```

---

# Redux

## Prerequisites

You need to read the courses on the official [Redux website](http://redux.js.org/).

## Introduction

Redux is used to manage the state of the entire application. It provides an unidirectional flow based on messages emitting and reactions to them. It's useful to an application like Prello to handle multiple update on the complex interface.

## Containers

The previous part explains who to create stateless (dumb) components using React. With Redux, we extend them to provide some state and logic to the application. So, we are two types of components: 
* The **stateless** components, located under `components/`, just for UI usage
* The **statefull** components, located under `containers/`, for logic part and associated with a stateless component.

Be aware that a **statefull** component (called a **container**) can has a **stateless** component as companion, but it's not mandatory. We will see that the Redux container contains the React component. So, an example or the folders hierarchy, focused on the Lists component:

```
| src
  | components
    | lists
      |- Lists.jsx
      |- style.css
    | [...]
  | containers
    | lists
      |- actions.js
      |- ListsContainer.jsx
      |- constants.js
      |- reducer.js
```

In the Lists container, we see:
* `actions.js`, containing all actions that the Board can execute (it's him who handles the previous `addList` and  `isAddingList` seen in the React chapter).
* `ListsContainer.jsx`, the Redux container.
* `constants.js`, used to define the constants used in the `actions.js` and the `reducer.js`.
* `reducer.js`, the Lists reducer.

We will keep our example of Lists for the container explanation. The following chapters aren't in the folder order, but in a way to understand them efficiently.

### Constants

```javascript
export const ADD_LIST = 'board/ADD_LIST'
export const GET_ALL_LISTS = 'board/GET_ALL_LISTS'
```

We declare some constants to represent the action types and keep the actual values in one file to allow an easy refactoring. These constants will be used when the actions will be emitted and received. The syntax of each constant is: `containerName`/`VERB`_`RESSOURCE`.

In this example, we have just two constants to represent the creation of a new list (`ADD_LIST`) and to fetch all lists existing in the database (`GET_ALL_LISTS`).

### Actions

```javascript
import { ADD_LIST, GET_ALL_LISTS } from './constants'

export const addList = () => (dispatch) => {
  dispatch({
    type: ADD_LIST,
    payload: {
      request: {
        method: 'POST',
        url: '/lists',
        data: {
          title: 'New list',
        },
      },
    },
  })
}

export const getAllLists = () => (dispatch) => {
  dispatch({
    type: GET_ALL_LISTS,
    payload: {
      request: {
        method: 'GET',
        url: '/lists',
      },
    },
  })
}
```

Here, we define our two actions : `addList` and `getAllLists`. As expected, we include our previous constant to give a `type` to our messages.

The `dispatch` variable is a function to emit a message (who will be received by the main reducer, outside of the scope of this example).

Pay attention to the `payload` field. In fact, it's a field recognised automatically by the middleware **Axios**. When this field is present, Axios will do an asynchronous call to the API using the informations given. In the case of `addList`, it's a `POST` request on the ressource `cardLists` providing a `title`. You don't need to use a `data` field (in a `GET` request for example). 

A `payload` field is only used to make asynchronous action (such as API calls). If you want to make a synchronous action (like go to another page or validate data), don't include the `payload` field. However, you can add as many fields as you want.

As explained in the [Axios chapter](#axios), this middleware will create for each action 2 similar actions, to represent the waiting of response, the success and the error.

* **ACTION**: to wait a response
* **ACTION_SUCCESS**: for the success response
* **ACTION_FAIL**: for the failed response

### Reducer

```javascript
import { ADD_LIST, GET_ALL_LISTS } from './constants'

const initialState = {
  lists: [],
  isAddingList: false,
  isGettingAllLists: false,
}

export default (state = initialState, action) => {
  switch (action.type) {
    case `${ADD_LIST}`:
      return {
        ...state,
        isAddingList: true,
      }
    case `${ADD_LIST}_SUCCESS`:
      return {
        ...state,
        lists: state.lists.concat([action.payload.data]),
        isAddingList: false,
      }
    case `${ADD_LIST}_FAIL`:
      return {
        ...state,
        error: action.error.message,
        isAddingList: false,
      }
    case `${GET_ALL_LISTS}`:
      return {
        ...state,
        isGettingAllLists: true,
      }
    case `${GET_ALL_LISTS}_SUCCESS`:
      return {
        ...state,
        lists: action.payload.data,
        isGettingAllLists: false,
      }
    case `${GET_ALL_LISTS}_FAIL`:
      return {
        ...state,
        error: action.error.message,
        isGettingAllLists: false,
      }
    default:
      return state
  }
}
```

As you wan see, we include again the constants. We define also the `initialState` for this specific container (the other containers have other initial states with other fields).

The unique function is the reducer function. A reducer take in parameter the current state (by default the `initialState`) and an action transmitted by the `dispatch` function (see the previous chapter about [actions](#actions). The reducer file in each container is specific to this container and will be merged with all others containers' reducer into one big reducer at the building time. So the reducer of the app is cut in small parts to keep a kind of simplicity for the developer.

The body is basically a switch on the action type. As you can see, each case has a specific format. In fact, it's to handle the basic action + 2 others actions generated by **Axios** when we dispatch an asynchronous action. The 3 first cases is thus: 
* **ADD_LIST**, when the request is sent and we want a response. Pay attention that it's not blocking: the app continues to run, there is just a field of the state updated (here `isAddingList`, to show in the future a loading icon). The response will be handle as an action when it will be received.
* **ADD_LIST_SUCCESS**, when the response is a success. You can access to the data in the response using `actions.payload.data` and select the field(s) you want.
* **ADD_LIST_FAIL**, when the response is an error. You can get the error message with `action.error.message`.

By default, if we can't handle the action because we don't know the action type, we return the current state.

Use the ES6 spread operator (`...field`), it's awesome ! See the documentation [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_operator).

### The container

Now, we have constants, actions and reducers. We just need to call them when we want in the BoardContainer !

```jsx
import React, { Component } from 'react'
import PropTypes from 'prop-types'
import { bindActionCreators } from 'redux'
import { connect } from 'react-redux'
import { addList, getAllLists } from './actions'
import Lists from '../../components/lists/Lists'

class ListsContainer extends Component {
  componentDidMount() {
    this.props.getAllLists()
  }

  render() {
    return (
      <Lists {...this.props} />
    )
  }
}

ListsContainer.propTypes = {
  getAllLists: PropTypes.func.isRequired,
}

const mapStateToProps = state => ({
  lists: state.lists.data,
  isAddingList: state.lists.isAddingList,
  isGettingAllLists: state.lists.isGettingAllLists,
})

const mapDispatchToProps = dispatch => bindActionCreators({
  addList,
  getAllLists,
}, dispatch)

export default connect(
  mapStateToProps,
  mapDispatchToProps,
)(ListsContainer)
```

A container has 6 parts:
* **The imports** (such as stateless React components)
* **The class declaration** (instead of just a shorthand render function)
* **The prop types** (such as stateless React components)
* **The mapStateToProps function** (specific to containers)
* **The mapDispatchToProps function** (specific to containers)
* **The export** (similar but not the same that stateless React components)

#### The imports

```jsx
import React, { Component } from 'react'
import PropTypes from 'prop-types'
import { bindActionCreators } from 'redux'
import { connect } from 'react-redux'
import { addList, getAllLists } from './actions'
import Lists from '../../components/lists/Lists'
```

Basic imports as described in the [React chapter](#react). We use in addition `Component` (to write in a class style), `bindActionsCreators` and `connect`. They will be described in the following parts.

#### The class declaration

```jsx
class ListsContainer extends Component {
  componentDidMount() {
    this.props.getAllLists()
  }

  render() {
    return (
      <Lists {...this.props} />
    )
  }
}
```

Instead of use a function syntax as a stateless component, we need here a class syntax. Indeed, we need to implement other method than `render`.

You can see the `componentDidMount` method. This method permits to call an action thought the `props` when the rendered component will be added to the DOM (and see by the user). Here, we want to fetch all lists in the board, so we call `getAllLists()`. Pay attention to the fact that `getAllLists` is asynchronous, so the rendered component will be displayed and will be empty until the `GET_ALL_LISTS_SUCCESS` is received by the board reducer.

The `render` method rest the same as in a stateless component, but with little specificity. Indeed, a container contains a component. So the ListsContainer naturally use the Lists component inside his render method. This inclusion permits to keep the UI part inside a UI component (Lists) and add some logics in a Redux specific objet (ListsContainer). We pass all props of ListsContainer (data to use as `lists` and functions to call as `addList`) using the shorthand `{...this.props}`. You don't need other things in the `render` method.

#### The prop types

```jsx
ListsContainer.propTypes = {
  getAllLists: PropTypes.func.isRequired,
}
```

Same as described in the [React chapter](#react). But here we write just the field(s) used inside the container (not the component). We use just `getAllLists` inside the `componentDidMount`, so we write just this function in the propTypes. 

But in the component file (`Lists.jsx`), we list all other fields that we use: 

```jsx

Board.propTypes = {
  lists: PropTypes.array.isRequired,
  addList: PropTypes.func.isRequired,
  isAddingList: PropTypes.bool.isRequired,
}
```

#### The mapStateToProps function

```jsx
const mapStateToProps = state => ({
  lists: state.lists.data,
  isAddingList: state.lists.isAddingList,
  isGettingAllLists: state.lists.isGettingAllLists,
})
```

It's required. We need it to extract the board related data stored in the unique state of the application. It's as simple as the example.

#### The mapDispatchToProps function

```jsx
const mapDispatchToProps = dispatch => bindActionCreators({
  addList,
  getAllLists,
}, dispatch)
```

It's required. We need it to extract the board related actions stored in the dispatcher. `addList` is a shorthand replacing `addList: addList`.

#### The export

```jsx
export default connect(
  mapStateToProps,
  mapDispatchToProps,
)(ListsContainer)
```

We need to connect the `mapStateToProps` and the `mapDispatchToProps` to the `BoardContainer`, than export the result.

## Main files of Redux

Outside the containers, Redux require some important files:

```
| src
  | components [...]
  | containers [...]
    |- index.js
    |- reducers.js
    |- store.js
```

The `index.js` is the entry point of the app and it's launched by the `react-scripts` package. In it, we wrap the App component and decorate him with the store, a router, etc... You don't need to edit it often.

The `store.js` defines the main store of the app, with middlewares (such as **Axios**) and an initial state. In this file you can define hardly the API URL (but currently the Client use the config variable API_URL). You don't need to edit it often.

The really important file is the main reducer (`reducers.js`) who contains all reducers from all containers.

### The main reducer

```jsx
import { combineReducers } from 'redux'
import { routerReducer } from 'react-router-redux'
import listsReducer from './containers/lists/reducer'

export default combineReducers({
  router: routerReducer,
  lists: listsReducer,
})
```

To add a sub-reducer coming from a container, just add a new field as `lists: listsReducer,` in the example. Don't forget to import it. Even if you define a specific reducer inside a container, at the end, all reducers will be merged in one using the `combineReducers`.

## Hierarchy of components and containers

We assume that each entity has a specific **component** (like `List`, `Card`, etc...). They don't need a container, because they are purely graphical.

In addition, we have wrapper entities as components, which are basically the plural form of existing entities (like `Lists`, `Cards`, ...). Each of them need some logics to manage the collections, so we have **containers** for them (like `ListsContainer`, `CardsContainer`, ...).

In fact, each entity which can be wrapped in a collections (like `card`) require the following hierarchy of inclusion:

```
EntitiesContainer
  ↳ Entities
    ↳ Entity (many)
``` 

For example, the structure from Board to Card:

```
Board
  ↳ ListsContainer
    ↳ Lists
      ↳ List (many)
        ↳ CardsContainer
          ↳ Cards
            ↳ Card (many)
``` 

## Who is responsible of what ?

In the context of the **List** entity:
* **ListsContainer**
  * Retrieve the state and actions related to lists
  * Fetch the lists to load them in the state of application
  * Give to **Lists** component the state and actions for lists
* **Lists**
  * Display all lists inside a wrapper
  * Call the `addList` action provided
  * Forward the `deleteList` action and list data to **List** component
* **List**
  * Display the list according to the data received
  * Call the `deleteList` action provided
  * Pass its `id` as `listId` to the **CardsContainer**

The **CardsContainer** receives a `listId` prop to filter and retrieve the `cards` stored in the common `state` according to the `listId`. It's the way to display many lists in a board, and each of them having it's proper cards.

---

# Axios

It's an HTTP Client permitting to call endpoints on external websites. See the GitHub repository [here](https://github.com/axios/axios). It provides also a middleware to call automatically an API for asynchronous actions.

The usage in Prello is described inside the [Redux chapter](#redux). But to complete this description, Axios will reuse the action and generate 2 actions to represent: 
* A response awaiting when a request is emitted (with just the name of the action)
* A success response, appending `_SUCCESS` to the action name
* An error response, appending `_FAIL` to the action name

Keep in your mind even if that 2 last actions are automatically generated by Axios, you need to handle them inside the container reducer (as explained in the [Redux chapter](#redux)).