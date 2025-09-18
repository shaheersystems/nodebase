# Complete Guide: Creating Custom Node Types in NodeBase

This comprehensive guide will walk you through creating custom node types in NodeBase, using an **API Execution Node** as a practical example. By the end of this guide, you'll understand the complete architecture and be able to create any type of node you need.

## Table of Contents

1. [Understanding the Node Architecture](#understanding-the-node-architecture)
2. [Step-by-Step Implementation](#step-by-step-implementation)
3. [API Node Example](#api-node-example)
4. [Advanced Patterns](#advanced-patterns)
5. [Integration & Registration](#integration--registration)
6. [Best Practices](#best-practices)
7. [Troubleshooting](#troubleshooting)

---

## Understanding the Node Architecture

### Core Components

Every custom node in NodeBase consists of **5 essential components**:

1. **Type Definition** - TypeScript interface defining the node's data structure
2. **Node Definition Class** - Core logic extending `NodeDefinition<T>`
3. **React Component** - UI representation of the node
4. **Icon Component** - SVG icon for toolbar display
5. **Registration** - Adding the node to the system registry

### Node Lifecycle

```
Creation → Port Configuration → Execution → Output → State Updates
```

1. **Creation**: Node instantiated with default values
2. **Port Configuration**: Input/output ports calculated based on node state
3. **Execution**: Async execution method processes inputs
4. **Output**: Results propagated to connected nodes
5. **State Updates**: Node state updated with execution results

---

## Step-by-Step Implementation

### Step 1: Create the Type Definition

Create your node's TypeScript interface using tldraw's validation system:

```typescript
// src/nodes/types/ApiNode.tsx
import { T } from 'tldraw'

export type ApiNode = T.TypeOf<typeof ApiNode>
export const ApiNode = T.object({
  type: T.literal('api'),
  url: T.string,
  method: T.union('method', {
    GET: T.literal('GET'),
    POST: T.literal('POST'),
    PUT: T.literal('PUT'),
    DELETE: T.literal('DELETE'),
  }),
  headers: T.dict(T.string, T.string),
  body: T.string.nullable(),
  timeout: T.number,
  lastResponse: T.nullable(T.object({
    status: T.number,
    data: T.any,
    timestamp: T.string,
  })),
  lastError: T.string.nullable(),
})
```

**Key Points:**
- Use `T.literal('api')` for the type field (must be unique)
- Include all configurable properties
- Add state properties for storing results (`lastResponse`, `lastError`)
- Use nullable types for optional data

### Step 2: Create the Node Definition Class

Extend the `NodeDefinition` abstract class:

```typescript
export class ApiNodeDefinition extends NodeDefinition<ApiNode> {
  static type = 'api'
  static validator = ApiNode
  title = 'API Request'
  heading = 'HTTP API'
  icon = (<ApiIcon />)

  getDefault(): ApiNode {
    return {
      type: 'api',
      url: 'https://api.example.com/data',
      method: 'GET',
      headers: {},
      body: null,
      timeout: 5000,
      lastResponse: null,
      lastError: null,
    }
  }

  getBodyHeightPx(_shape: NodeShape, node: ApiNode): number {
    // Calculate height based on content
    let rows = 4 // URL, method, timeout, result
    if (node.method === 'POST' || node.method === 'PUT') {
      rows += 1 // Add body field
    }
    if (Object.keys(node.headers).length > 0) {
      rows += Object.keys(node.headers).length
    }
    return NODE_ROW_HEIGHT_PX * rows
  }

  getPorts(_shape: NodeShape, node: ApiNode): Record<string, ShapePort> {
    const ports: Record<string, ShapePort> = {
      // Output port for response data
      output: {
        id: 'output',
        x: NODE_WIDTH_PX,
        y: NODE_HEADER_HEIGHT_PX / 2,
        terminal: 'start',
      },
    }

    // Add input ports for dynamic values
    let portIndex = 0
    
    // URL input port
    ports.url = {
      id: 'url',
      x: 0,
      y: NODE_HEADER_HEIGHT_PX + NODE_ROW_HEADER_GAP_PX + (NODE_ROW_HEIGHT_PX * portIndex) + NODE_ROW_HEIGHT_PX / 2,
      terminal: 'end',
    }
    portIndex++

    // Timeout input port
    ports.timeout = {
      id: 'timeout',
      x: 0,
      y: NODE_HEADER_HEIGHT_PX + NODE_ROW_HEADER_GAP_PX + (NODE_ROW_HEIGHT_PX * portIndex) + NODE_ROW_HEIGHT_PX / 2,
      terminal: 'end',
    }
    portIndex++

    // Body input port for POST/PUT
    if (node.method === 'POST' || node.method === 'PUT') {
      ports.body = {
        id: 'body',
        x: 0,
        y: NODE_HEADER_HEIGHT_PX + NODE_ROW_HEADER_GAP_PX + (NODE_ROW_HEIGHT_PX * portIndex) + NODE_ROW_HEIGHT_PX / 2,
        terminal: 'end',
      }
    }

    return ports
  }

  async execute(shape: NodeShape, node: ApiNode, inputs: InputValues): Promise<ExecutionResult> {
    try {
      // Get input values (use connected values or fallback to node properties)
      const url = inputs.url?.toString() || node.url
      const timeout = inputs.timeout || node.timeout
      const body = inputs.body?.toString() || node.body

      // Create AbortController for timeout
      const controller = new AbortController()
      const timeoutId = setTimeout(() => controller.abort(), timeout)

      // Prepare request options
      const options: RequestInit = {
        method: node.method,
        headers: {
          'Content-Type': 'application/json',
          ...node.headers,
        },
        signal: controller.signal,
      }

      // Add body for POST/PUT requests
      if ((node.method === 'POST' || node.method === 'PUT') && body) {
        options.body = body
      }

      // Make the API request
      const response = await fetch(url, options)
      clearTimeout(timeoutId)

      // Parse response
      let responseData
      try {
        responseData = await response.json()
      } catch {
        responseData = await response.text()
      }

      const result = {
        status: response.status,
        data: responseData,
        timestamp: new Date().toISOString(),
      }

      // Update node state with successful response
      updateNode<ApiNode>(this.editor, shape, (node) => ({
        ...node,
        lastResponse: result,
        lastError: null,
      }))

      // Return the response data as output
      return {
        output: typeof responseData === 'object' ? JSON.stringify(responseData) : responseData,
      }

    } catch (error) {
      const errorMessage = error instanceof Error ? error.message : 'Unknown error'
      
      // Update node state with error
      updateNode<ApiNode>(this.editor, shape, (node) => ({
        ...node,
        lastResponse: null,
        lastError: errorMessage,
      }))

      // Return STOP_EXECUTION to halt workflow
      return { output: STOP_EXECUTION }
    }
  }

  getOutputInfo(shape: NodeShape, node: ApiNode, inputs: InfoValues): InfoValues {
    return {
      output: {
        value: node.lastResponse?.data || node.lastError || STOP_EXECUTION,
        isOutOfDate: areAnyInputsOutOfDate(inputs) || shape.props.isOutOfDate,
      },
    }
  }

  Component = ApiNodeComponent
}
```

**Key Methods Explained:**

- **`getDefault()`**: Returns initial node state
- **`getBodyHeightPx()`**: Calculates node height based on content
- **`getPorts()`**: Defines input/output connection points
- **`execute()`**: Core async logic (API call)
- **`getOutputInfo()`**: Real-time output value for connected nodes

### Step 3: Create the React Component

Build the UI representation:

```typescript
export function ApiNodeComponent({ shape, node }: NodeComponentProps<ApiNode>) {
  const editor = useEditor()
  const isLoading = shape.props.isOutOfDate

  return (
    <div className="ApiNode">
      {/* URL Input Row */}
      <NodeRow>
        <Port shapeId={shape.id} portId="url" />
        <input
          type="url"
          value={node.url}
          placeholder="https://api.example.com/data"
          onChange={(e) => {
            updateNode<ApiNode>(editor, shape, (node) => ({
              ...node,
              url: e.target.value,
            }))
          }}
          onPointerDown={(e) => e.stopPropagation()}
        />
      </NodeRow>

      {/* Method Selector Row */}
      <NodeRow>
        <select
          value={node.method}
          onChange={(e) => {
            updateNode<ApiNode>(editor, shape, (node) => ({
              ...node,
              method: e.target.value as ApiNode['method'],
            }))
          }}
          onPointerDown={(e) => e.stopPropagation()}
        >
          <option value="GET">GET</option>
          <option value="POST">POST</option>
          <option value="PUT">PUT</option>
          <option value="DELETE">DELETE</option>
        </select>
      </NodeRow>

      {/* Timeout Input Row */}
      <NodeRow>
        <Port shapeId={shape.id} portId="timeout" />
        <input
          type="number"
          value={node.timeout}
          min="1000"
          max="30000"
          step="1000"
          onChange={(e) => {
            updateNode<ApiNode>(editor, shape, (node) => ({
              ...node,
              timeout: parseInt(e.target.value),
            }))
          }}
          onPointerDown={(e) => e.stopPropagation()}
        />
        <span>ms</span>
      </NodeRow>

      {/* Body Input Row (for POST/PUT) */}
      {(node.method === 'POST' || node.method === 'PUT') && (
        <NodeRow>
          <Port shapeId={shape.id} portId="body" />
          <textarea
            value={node.body || ''}
            placeholder="Request body (JSON)"
            rows={3}
            onChange={(e) => {
              updateNode<ApiNode>(editor, shape, (node) => ({
                ...node,
                body: e.target.value,
              }))
            }}
            onPointerDown={(e) => e.stopPropagation()}
          />
        </NodeRow>
      )}

      {/* Response Display */}
      <NodeRow>
        {isLoading ? (
          <div className="ApiNode-loading">Making request...</div>
        ) : node.lastError ? (
          <div className="ApiNode-error">Error: {node.lastError}</div>
        ) : node.lastResponse ? (
          <div className="ApiNode-success">
            Status: {node.lastResponse.status} | 
            Size: {JSON.stringify(node.lastResponse.data).length} chars
          </div>
        ) : (
          <div className="ApiNode-idle">Ready to execute</div>
        )}
      </NodeRow>
    </div>
  )
}
```

**Component Best Practices:**
- Use `onPointerDown={(e) => e.stopPropagation()}` to prevent canvas interactions
- Always update node state through `updateNode()` function
- Show different states: loading, error, success, idle
- Include `Port` components for connection points

### Step 4: Create the Icon Component

Design a simple SVG icon:

```typescript
// src/components/icons/ApiIcon.tsx
export function ApiIcon() {
  return (
    <svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path
        d="M2 4.5C2 3.67157 2.67157 3 3.5 3H12.5C13.3284 3 14 3.67157 14 4.5V11.5C14 12.3284 13.3284 13 12.5 13H3.5C2.67157 13 2 12.3284 2 11.5V4.5Z"
        stroke="currentColor"
        strokeWidth="1.2"
        fill="none"
      />
      <path
        d="M5 6.5H11M5 8.5H9"
        stroke="currentColor"
        strokeWidth="1.2"
        strokeLinecap="round"
      />
      <circle cx="11.5" cy="8.5" r="0.5" fill="currentColor" />
    </svg>
  )
}
```

**Icon Guidelines:**
- Use 16x16 viewBox
- Use `currentColor` for theming
- Keep design simple and recognizable
- Match the visual style of existing icons

---

## API Node Example

Here's the complete implementation structure for our API node:

### File Structure
```
src/
├── components/icons/
│   └── ApiIcon.tsx                 # Icon component
├── nodes/types/
│   └── ApiNode.tsx                 # Complete node implementation
└── nodes/
    └── nodeTypes.tsx               # Registration (updated)
```

### Complete ApiNode.tsx Implementation

```typescript
import { sleep, T, useEditor } from 'tldraw'
import { ApiIcon } from '../../components/icons/ApiIcon'
import { NODE_HEADER_HEIGHT_PX, NODE_ROW_HEIGHT_PX, NODE_WIDTH_PX } from '../../constants'
import { ShapePort } from '../../ports/Port'
import { Port } from '../../ports/Port'
import { NodeShape } from '../NodeShapeUtil'
import {
  areAnyInputsOutOfDate,
  ExecutionResult,
  InfoValues,
  InputValues,
  NodeComponentProps,
  NodeDefinition,
  NodeRow,
  STOP_EXECUTION,
  updateNode,
} from './shared'

// Type Definition
export type ApiNode = T.TypeOf<typeof ApiNode>
export const ApiNode = T.object({
  type: T.literal('api'),
  url: T.string,
  method: T.union('method', {
    GET: T.literal('GET'),
    POST: T.literal('POST'),
    PUT: T.literal('PUT'),
    DELETE: T.literal('DELETE'),
  }),
  headers: T.dict(T.string, T.string),
  body: T.string.nullable(),
  timeout: T.number,
  lastResponse: T.nullable(T.object({
    status: T.number,
    data: T.any,
    timestamp: T.string,
  })),
  lastError: T.string.nullable(),
})

// Node Definition Class
export class ApiNodeDefinition extends NodeDefinition<ApiNode> {
  static type = 'api'
  static validator = ApiNode
  title = 'API Request'
  heading = 'HTTP API'
  icon = (<ApiIcon />)

  getDefault(): ApiNode {
    return {
      type: 'api',
      url: 'https://jsonplaceholder.typicode.com/posts/1',
      method: 'GET',
      headers: {},
      body: null,
      timeout: 5000,
      lastResponse: null,
      lastError: null,
    }
  }

  getBodyHeightPx(_shape: NodeShape, node: ApiNode): number {
    let rows = 4 // URL, method, timeout, result
    if (node.method === 'POST' || node.method === 'PUT') {
      rows += 1 // Add body field
    }
    return NODE_ROW_HEIGHT_PX * rows
  }

  getPorts(_shape: NodeShape, node: ApiNode): Record<string, ShapePort> {
    const ports: Record<string, ShapePort> = {
      output: {
        id: 'output',
        x: NODE_WIDTH_PX,
        y: NODE_HEADER_HEIGHT_PX / 2,
        terminal: 'start',
      },
    }

    let portIndex = 0
    
    ports.url = {
      id: 'url',
      x: 0,
      y: NODE_HEADER_HEIGHT_PX + NODE_ROW_HEADER_GAP_PX + (NODE_ROW_HEIGHT_PX * portIndex) + NODE_ROW_HEIGHT_PX / 2,
      terminal: 'end',
    }
    portIndex++

    ports.timeout = {
      id: 'timeout',
      x: 0,
      y: NODE_HEADER_HEIGHT_PX + NODE_ROW_HEADER_GAP_PX + (NODE_ROW_HEIGHT_PX * portIndex) + NODE_ROW_HEIGHT_PX / 2,
      terminal: 'end',
    }

    return ports
  }

  async execute(shape: NodeShape, node: ApiNode, inputs: InputValues): Promise<ExecutionResult> {
    try {
      // Simulate some processing time
      await sleep(500)

      const url = inputs.url?.toString() || node.url
      const timeout = inputs.timeout || node.timeout

      const controller = new AbortController()
      const timeoutId = setTimeout(() => controller.abort(), timeout)

      const options: RequestInit = {
        method: node.method,
        headers: {
          'Content-Type': 'application/json',
          ...node.headers,
        },
        signal: controller.signal,
      }

      if ((node.method === 'POST' || node.method === 'PUT') && node.body) {
        options.body = node.body
      }

      const response = await fetch(url, options)
      clearTimeout(timeoutId)

      let responseData
      try {
        responseData = await response.json()
      } catch {
        responseData = await response.text()
      }

      const result = {
        status: response.status,
        data: responseData,
        timestamp: new Date().toISOString(),
      }

      updateNode<ApiNode>(this.editor, shape, (node) => ({
        ...node,
        lastResponse: result,
        lastError: null,
      }))

      // Return a meaningful output value
      return {
        output: response.status,
      }

    } catch (error) {
      const errorMessage = error instanceof Error ? error.message : 'Unknown error'
      
      updateNode<ApiNode>(this.editor, shape, (node) => ({
        ...node,
        lastResponse: null,
        lastError: errorMessage,
      }))

      return { output: STOP_EXECUTION }
    }
  }

  getOutputInfo(shape: NodeShape, node: ApiNode, inputs: InfoValues): InfoValues {
    return {
      output: {
        value: node.lastResponse?.status || STOP_EXECUTION,
        isOutOfDate: areAnyInputsOutOfDate(inputs) || shape.props.isOutOfDate,
      },
    }
  }

  Component = ApiNodeComponent
}

// React Component
export function ApiNodeComponent({ shape, node }: NodeComponentProps<ApiNode>) {
  const editor = useEditor()
  const isLoading = shape.props.isOutOfDate

  return (
    <div className="ApiNode">
      <NodeRow>
        <Port shapeId={shape.id} portId="url" />
        <input
          type="url"
          value={node.url}
          placeholder="https://api.example.com"
          style={{ flex: 1, minWidth: 0 }}
          onChange={(e) => {
            updateNode<ApiNode>(editor, shape, (node) => ({
              ...node,
              url: e.target.value,
            }))
          }}
          onPointerDown={(e) => e.stopPropagation()}
        />
      </NodeRow>

      <NodeRow>
        <select
          value={node.method}
          onChange={(e) => {
            updateNode<ApiNode>(editor, shape, (node) => ({
              ...node,
              method: e.target.value as ApiNode['method'],
            }))
          }}
          onPointerDown={(e) => e.stopPropagation()}
        >
          <option value="GET">GET</option>
          <option value="POST">POST</option>
          <option value="PUT">PUT</option>
          <option value="DELETE">DELETE</option>
        </select>
      </NodeRow>

      <NodeRow>
        <Port shapeId={shape.id} portId="timeout" />
        <input
          type="number"
          value={node.timeout}
          min="1000"
          max="30000"
          step="1000"
          style={{ width: '80px' }}
          onChange={(e) => {
            updateNode<ApiNode>(editor, shape, (node) => ({
              ...node,
              timeout: parseInt(e.target.value),
            }))
          }}
          onPointerDown={(e) => e.stopPropagation()}
        />
        <span style={{ marginLeft: '4px', fontSize: '12px' }}>ms</span>
      </NodeRow>

      <NodeRow>
        {isLoading ? (
          <div style={{ color: '#666', fontSize: '12px' }}>Making request...</div>
        ) : node.lastError ? (
          <div style={{ color: '#d73a49', fontSize: '12px' }}>
            Error: {node.lastError}
          </div>
        ) : node.lastResponse ? (
          <div style={{ color: '#28a745', fontSize: '12px' }}>
            Status: {node.lastResponse.status} | 
            {new Date(node.lastResponse.timestamp).toLocaleTimeString()}
          </div>
        ) : (
          <div style={{ color: '#666', fontSize: '12px' }}>Ready to execute</div>
        )}
      </NodeRow>
    </div>
  )
}
```

---

## Advanced Patterns

### 1. Dynamic Port Configuration

For nodes with variable numbers of inputs/outputs:

```typescript
getPorts(_shape: NodeShape, node: MyNode): Record<string, ShapePort> {
  const ports: Record<string, ShapePort> = {
    output: { /* output port */ }
  }

  // Add dynamic input ports
  node.dynamicInputs.forEach((input, index) => {
    ports[`input_${input.id}`] = {
      id: `input_${input.id}`,
      x: 0,
      y: NODE_HEADER_HEIGHT_PX + NODE_ROW_HEADER_GAP_PX + (NODE_ROW_HEIGHT_PX * index) + NODE_ROW_HEIGHT_PX / 2,
      terminal: 'end',
    }
  })

  return ports
}
```

### 2. Complex State Management

For nodes that need to maintain complex state:

```typescript
export const ComplexNode = T.object({
  type: T.literal('complex'),
  config: T.object({
    setting1: T.string,
    setting2: T.number,
    nested: T.object({
      value: T.boolean,
    }),
  }),
  runtime: T.object({
    isProcessing: T.boolean,
    lastExecution: T.string.nullable(),
    cache: T.dict(T.string, T.any),
  }),
})
```

### 3. Error Handling Patterns

```typescript
async execute(shape: NodeShape, node: MyNode, inputs: InputValues): Promise<ExecutionResult> {
  try {
    // Main execution logic
    const result = await performOperation(inputs)
    
    // Update success state
    updateNode<MyNode>(this.editor, shape, (node) => ({
      ...node,
      lastError: null,
      lastSuccess: new Date().toISOString(),
    }))
    
    return { output: result }
    
  } catch (error) {
    // Handle different error types
    if (error instanceof ValidationError) {
      updateNode<MyNode>(this.editor, shape, (node) => ({
        ...node,
        lastError: `Validation: ${error.message}`,
      }))
    } else if (error instanceof NetworkError) {
      updateNode<MyNode>(this.editor, shape, (node) => ({
        ...node,
        lastError: `Network: ${error.message}`,
      }))
    } else {
      updateNode<MyNode>(this.editor, shape, (node) => ({
        ...node,
        lastError: `Unknown: ${error.message}`,
      }))
    }
    
    return { output: STOP_EXECUTION }
  }
}
```

### 4. Port Connection Lifecycle

```typescript
onPortConnect(shape: NodeShape, node: MyNode, portId: string): void {
  if (portId.startsWith('dynamic_')) {
    // Add new dynamic port when one is connected
    updateNode<MyNode>(this.editor, shape, (node) => ({
      ...node,
      dynamicPorts: [...node.dynamicPorts, createNewPort()],
    }))
  }
}

onPortDisconnect(shape: NodeShape, node: MyNode, portId: string): void {
  if (portId.startsWith('dynamic_')) {
    // Clean up unused dynamic ports
    const connections = getNodePortConnections(this.editor, shape.id)
    const connectedPorts = new Set(connections.map(c => c.ownPortId))
    
    updateNode<MyNode>(this.editor, shape, (node) => ({
      ...node,
      dynamicPorts: node.dynamicPorts.filter(port => 
        connectedPorts.has(`dynamic_${port.id}`)
      ),
    }))
  }
}
```

---

## Integration & Registration

### Step 1: Register the Node Type

Add your node to the registry in `src/nodes/nodeTypes.tsx`:

```typescript
import { ApiNodeDefinition } from './types/ApiNode'

export const NodeDefinitions = {
  add: AddNodeDefinition,
  subtract: SubtractNodeDefinition,
  multiply: MultiplyNodeDefinition,
  divide: DivideNodeDefinition,
  conditional: ConditionalNodeDefinition,
  slider: SliderNodeDefinition,
  earthquake: EarthquakeNodeDefinition,
  api: ApiNodeDefinition, // Add your node here
} satisfies Record<string, NodeDefinitionConstructor<any>>
```

### Step 2: Add to Toolbar

Update the toolbar in `src/components/WorkflowToolbar.tsx`:

```typescript
export function WorkflowToolbar() {
  return (
    <DefaultToolbar orientation="vertical" maxItems={8}>
      <TldrawUiMenuGroup id="selection">
        <SelectToolbarItem />
        <HandToolbarItem />
        <DrawToolbarItem />
        <NoteToolbarItem />
      </TldrawUiMenuGroup>

      <TldrawUiMenuGroup id="nodes">
        <MathematicalToolbarItem />
        <ToolbarItem tool="node-slider" />
        <ToolbarItem tool="node-conditional" />
        <ToolbarItem tool="node-earthquake" />
        <ToolbarItem tool="node-api" /> {/* Add your node tool */}
      </TldrawUiMenuGroup>

      {/* ... rest of toolbar */}
    </DefaultToolbar>
  )
}
```

### Step 3: Optional - Create Custom Toolbar Group

For specialized node categories, create a custom toolbar item:

```typescript
// src/components/NetworkToolbarItem.tsx
export function NetworkToolbarItem() {
  return (
    <TldrawUiPopover id="network-menu">
      <TldrawUiPopoverTrigger>
        <TldrawUiToolbarButton title="Network">
          <NetworkIcon />
        </TldrawUiToolbarButton>
      </TldrawUiPopoverTrigger>
      <TldrawUiPopoverContent side="right" align="center">
        <TldrawUiToolbar label="Network" id="network_tools">
          <ToolbarItem tool="node-api" />
          <ToolbarItem tool="node-webhook" />
          <ToolbarItem tool="node-database" />
        </TldrawUiToolbar>
      </TldrawUiPopoverContent>
    </TldrawUiPopover>
  )
}
```

---

## Best Practices

### 1. Type Safety

- Always use TypeScript validators from tldraw's `T` namespace
- Define strict interfaces for all node data
- Use union types for enums and options
- Leverage nullable types for optional data

### 2. Performance

- Keep `getBodyHeightPx()` calculations simple
- Cache expensive computations in node state
- Use `sleep()` to simulate realistic async operations
- Avoid heavy computations in `getOutputInfo()`

### 3. User Experience

- Provide clear visual feedback for different states (loading, error, success)
- Use appropriate input controls (text, number, select, etc.)
- Include helpful placeholder text
- Show meaningful error messages

### 4. State Management

- Always use `updateNode()` to modify node state
- Store execution results in node state for persistence
- Use `isOutOfDate` flag to show stale data
- Clean up state when appropriate

### 5. Port Design

- Use consistent port positioning calculations
- Consider dynamic port scenarios
- Implement proper port lifecycle management
- Test connection and disconnection behaviors

### 6. Error Handling

- Always wrap async operations in try-catch
- Return `STOP_EXECUTION` for fatal errors
- Store error messages in node state
- Provide recovery mechanisms when possible

---

## Troubleshooting

### Common Issues

#### 1. **Node not appearing in toolbar**
- Check registration in `nodeTypes.tsx`
- Verify toolbar configuration in `WorkflowToolbar.tsx`
- Ensure icon component is properly exported

#### 2. **Ports not connecting**
- Verify port IDs are unique within the node
- Check port positioning calculations
- Ensure terminal types are correct ('start' for output, 'end' for input)

#### 3. **Execution not working**
- Check async/await usage in `execute()` method
- Verify input parameter handling
- Ensure proper error handling and return values

#### 4. **Visual issues**
- Check `getBodyHeightPx()` calculations
- Verify CSS classes and styling
- Test with different node configurations

#### 5. **State not persisting**
- Always use `updateNode()` for state changes
- Check TypeScript validator definitions
- Verify state structure matches type definition

### Debug Tips

1. **Console Logging**: Add console.log statements in key methods
2. **Editor Access**: Use `(window as any).editor` to inspect state
3. **React DevTools**: Examine component state and props
4. **Network Tab**: Monitor API calls and responses
5. **tldraw Inspector**: Use tldraw's built-in shape inspector

### Testing Your Node

1. **Creation**: Can you create the node from toolbar?
2. **Configuration**: Can you modify all properties?
3. **Connection**: Can you connect to other nodes?
4. **Execution**: Does async execution work correctly?
5. **Error Handling**: Does it handle errors gracefully?
6. **Persistence**: Does state persist across sessions?

---

## Conclusion

Creating custom nodes in NodeBase follows a predictable pattern:

1. **Define** the TypeScript interface with validation
2. **Implement** the NodeDefinition class with core logic
3. **Build** the React component for user interaction
4. **Create** an appropriate icon
5. **Register** the node in the system
6. **Test** all functionality thoroughly

The architecture is designed to be extensible and type-safe, allowing you to create sophisticated workflow nodes that integrate seamlessly with the existing system. Whether you're building API connectors, data processors, or custom business logic nodes, this pattern will serve as your foundation.

Remember to follow the established conventions, handle errors gracefully, and provide a great user experience through clear visual feedback and intuitive controls.

Happy node building! 🚀
