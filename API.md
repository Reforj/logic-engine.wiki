# API

### logic-engine

NodesRegister scoped nodes register to add custom nodes to builder.
```
NodesRegister
|--define(category: string, node: Node, component?: ReactNode) {}
```

`LogicEngine` main ui component to build logic.

`getState` function to read the logic engine state.

### runtime 

Runtime is a scoped runtime class to build and run logic.
```
Runtime
|--defineNodeHandler(nodeName: string, ({context, node}, ...inputs) => any)  
// where arguments handler is context and current node and node inputs.
``` 

### definitions

```javascript
Pin {
  side: 'In' | 'Out'
  name?: string
  dataType?: boolean | string | number | object
  defaultValue?: any
}

Node {
  name: string 
  title: string
  pins: Pin[]
  data?: any
  executable?: boolean
}
```



