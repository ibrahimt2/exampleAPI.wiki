How to reuse OpenAPI across files 

### components/schemas/Todo.yaml
`Todo:`
  `type: object`
  `properties:`
    `id:`
      `type: integer`
    `title:`
      `type: string`
    `completed:`
      `type: boolean`
  `required:`
    `- id`
    `- title`

### components/schemas/NewTodo.yaml
NewTodo:
  type: object
  properties:
    title:
      type: string
    completed:
      type: boolean
  required:
    - title

### openapi.yaml (Main entry point)
openapi: 3.0.3
info:
  title: Todo API
  version: 1.0.0
paths:
  /todos:
    get:
      summary: List all todos
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: './components/schemas/Todo.yaml#/Todo'
    post:
      summary: Create a new todo
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: './components/schemas/NewTodo.yaml#/NewTodo'
      responses:
        '201':
          description: Created
          content:
            application/json:
              schema:
                $ref: './components/schemas/Todo.yaml#/Todo'