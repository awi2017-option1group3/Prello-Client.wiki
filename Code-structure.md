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

This technology has been imposed by the requester. React handles the graphical part of the client. It provides a painless way to create a complex user interface with a declarative syntax, it encourages the structuring with multiple components and it is really fast thanks to its virtual DOM. See the [official website](https://reactjs.org/). 

The `index.js` file in `src/` is the root of the entire app. Even if it includes some JSX code, it can't use the extension `.jsx` to be compliant with the `react-scripts` package. This third-party package handles the scripts to start and build the Client.

All React based components are located under the `components/` folder. Basically, all of them are inside a specific folder using their name, which contains exactly one `.jsx` file and if needed a `style.css` specific to this component. Pay attention to use unique class names with CSS, because all of them will be minified in a single file during the production build.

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

A React based component (`.jsx` file) is made by 4 parts:
* The imports
* The render method
* The prop types
* The export

We use the example of the Board component to explain this parts. Please note that it's one of the first version of the component, thus the code doesn't match the actual.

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
const Board = props => (
  <div>
    <h1>Board</h1>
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
Board.propTypes = {
  lists: PropTypes.arrayOf(
    PropTypes.shape({
      id: PropTypes.string.isRequired,
      title: PropTypes.string.isRequired,
    }).isRequired,
  ).isRequired,
  addList: PropTypes.func.isRequired,
  isAddingList: PropTypes.bool.isRequired,
}
```

The prop types is used to check the props in input of the component (when it is used by another). The PropTypes import helping us to define the schema to respect, using `arrayOf` (for arrays), `shape` (for object in JSON style) and all primitive types (number, string, boolean) + functions. The function part (`addList` and `isAddingList`) will be explained in the Redux chapter. You can use `isRequired` to require the presence of the data.

### The export

```jsx
export default Board
```

The component needs to be exported, else it's useless.

### The complete file used as example

```jsx
import React from 'react'
import PropTypes from 'prop-types'
import { Button } from 'antd'
import List from '../list/List'
import './style.css'

const Board = props => (
  <div>
    <h1>Board</h1>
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

Board.propTypes = {
  lists: PropTypes.arrayOf(
    PropTypes.shape({
      id: PropTypes.string.isRequired,
      title: PropTypes.string.isRequired,
    }).isRequired,
  ).isRequired,
  addList: PropTypes.func.isRequired,
  isAddingList: PropTypes.bool.isRequired,
}

export default Board
```

---

# Redux