# Custom nodes

example
```javascript 
import {LogicEngine, NodesRegister} from '@reforj/logic-engine'

const nodesRegister = new NodesRegister()

nodesRegister.define('Category', {
  name: 'CustomNode',  // uniq node name
  title: 'Custom Node',  // node title
  pins: [{side: 'Out', name: 'output1'}] // pins of the node,
  data: {} // user data 
})

<LogicEngine userNodesRegister={nodesRegister} />
```

Runtime handler and ussage
```javascript
import {Runtime} from '@reforj/logic-engine/runtime'

const runtime = new Runtime()
//context related to user content passed in function node is current node options 
runtime.defineNodeHandler('CustomNode', ({context, node}, ...args) => { 
  return [context.id]
})

const fn = runtime.build(data) // data represents state returned from builder with getState()
fn({id: 1}) // first argument relate to user context 

```


## Custom Node Component Api

```javascript 
  node: StateNode 
  sockets: ReactNode
  inputPins: ExistsPin[]
  outputPins: ExistsPin[]
  renderInputPin(pin: ExistsPin): ReactNode
  renderOutputPin(pin: ExistsPin): ReactNode
  disconnectPin(pin: ExistsPin): void
  disconnectAllPins(): void
  changePin(pin: ExistsPin): void
  changePins(pins: ExistsPin[]): void
  createPin(pin: Pin): ExistsPin
  removePin(data: ExistsPin): void
  changeData(data: any): void
```
