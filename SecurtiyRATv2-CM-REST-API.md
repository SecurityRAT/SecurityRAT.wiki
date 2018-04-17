Copy to the [swagger editor](http://editor.swagger.io/) to view/edit the APIs.
```yml
swagger: "2.0"
info:
  description: "This represent a list of possible API for SecurityRAT version 2 between the components gateway and case management"
  version: "2.0.0"
  title: "SecurityRAT"
  license:
    name: "Apache 2.0"
    url: "http://www.apache.org/licenses/LICENSE-2.0.html"
host: "securityrat.org"
basePath: "/casemgmt"
schemes: 
  - "http"
paths:
  /requirementSets:
    get:
      summary: "Get active requirement sets."
      description: ""
      operationId: "casemgmt-requirementSets"
      produces:
      - "application/json"
      responses:
        200:
          description: "successful operation"
          schema:
            type: "array"
            items: 
              $ref: "#/definitions/RequirementSet"
  /requirementSet:
    get:
      summary: "Get requirement sets with corresponding ids"
      description: "Returns {RequirementSets} with the in the id array"
      parameters:
      - name: "id"
        in: "query"
        description: "The IDs of the attribute keys"
        required: true
        type: "array"
        items:
          type: "integer"
      produces:
      - "application/json"
      responses:
        200:
          description: "successful operation"
          schema:
            type: "array"
            items: 
              $ref: "#/definitions/RequirementSet"
  /attributeKeys:
    get:
      summary: "Get active attributes keys filtered by requirement set and attribute type"
      parameters:
      - name: "requirementSet"
        in: "query"
        description: "The ID of the requirement set"
        required: true
        type: "integer"
      - name: "type"
        in: "query"
        description: "A list of attribute types"
        required: false
        type: "string" 
        enum:
        - "FE_TAG"
        - "PARAMETER"
        - "CATEGORY"
      produces:
      - "application/json"
      responses:
        200:
          description: "successful operation"
          schema:
            type: "array"
            items:
              $ref: "#/definitions/CMAttributeKeyObject"
  /attributeKey:
    get:
      summary: "Get attribute keys with corresponding ids"
      description: "Returns {AttributeKeys} with the in the id array"
      parameters:
      - name: "id"
        in: "query"
        description: "The IDs of the attribute keys"
        required: true
        type: "array"
        items:
          type: "integer"
      produces:
      - "application/json"
      responses:
        200:
          description: "successful operation"
          schema:
            type: "array"
            items:
              $ref: "#/definitions/CMAttributeKeyObject"
  /attributes:
    get:
      summary: "Get attributes filtered by requirement set and attribute type"
      description: "Returns filtered active {Attribute} in active {AttributeKey}"
      parameters:
      - name: "requirementSet"
        in: "query"
        description: "The ID of the requirement set"
        required: true
        type: "integer"
      - name: "type"
        in: "query"
        description: "A list of attribute types"
        required: false
        type: "string" 
        enum:
          - "FE_TAG"
          - "PARAMETER"
          - "CATEGORY"
      produces:
      - "application/json"
      responses:
        200:
          description: "successful operation"
          schema:
            type: "array"
            items: 
              $ref: "#/definitions/CMAttributeResponseObject"
  /attribute:
    get:
      summary: "Get attributes with corresponding ids"
      description: "Returns {Attributes} with the in the id array"
      parameters:
      - name: "id"
        in: "query"
        description: "The ID of the requirement set"
        required: true
        type: "array"
        items:
          type: "integer"
      produces:
      - "application/json"
      responses:
        200:
          description: "successful operation"
          schema:
            type: "array"
            items: 
              $ref: "#/definitions/CMAttributeResponseObject"
  /enhancements:
    get:
      summary: "Get a list of extension 'enhancement'."
      parameters:
        - name: "requirementSet"
          in: "query"
          description: "The ID of the requirement set"
          required: true
          type: "integer"
      produces:
      - "application/json"
      responses:
        200:
          description: "successful operation"
          schema:
            type: "array"
            items: 
              $ref: "#/definitions/CMEnhancementResponseObject"
  /status:
    get:
      summary: "Get a list of extensions 'status' with values."
      parameters:
        - name: "requirementSet"
          in: "query"
          description: "The ID of the requirement set"
          required: true
          type: "integer"
      produces:
      - "application/json"
      responses:
        200:
          description: "successful operation"
          schema:
            type: "array"
            items: 
              $ref: "#/definitions/CMStatusResponseObject"
  /requirements:
    get:
      summary: "Returns a list of requirement skeleton"
      parameters:
      - name: "requirementSet"
        in: "query"
        required: true
        type: "integer"
      - name: "attributeIds"
        in: "query"
        required: true
        type: "array"
        items:
          type: "integer"
      produces:
      - "application/json"
      responses:
        200:
          description: "successful operation"
          schema:
            type: "array"
            items: 
              $ref: "#/definitions/CMRequirementResponseObject"
definitions:
  RequirementSet:
    type: "object"
    properties:
      id:
        type: "string"
      name:
        type: "string"
      description:
        type: "string"
      showOrder:
        type: "integer"
  Skeleton:
    type: "object"
    properties:
      id:
        type: "integer"
      name:
        type: "string"
      description:
        type: "string"
      showOrder:
        type: "integer"
        format: "int32"
      active:
        type: "boolean"
        default: true
  AttributeType:
    type: "string"
    enum:
    - "FE_TAG"
    - "PARAMETER"
    - "CATEGORY"
  ExtensionSection:
    type: "string"
    enum:
    - "STATUS"
    - "ENHANCEMENT"
  ExtensionType:
    type: "string"
    enum:
    - "ENUM"
    - "FREETEXT"
  ExtentionKey:
    type: "object"
    properties:
      id:
        type: "integer"
      name:
        type: "string"
      description:
        type: "string"
      section:
        $ref: "#/definitions/ExtensionSection"
      type:
        $ref: "#/definitions/ExtensionType"
      showOrder:
        type: "integer"
        format: "int32"
  Extension:
    type: "object"
    properties:
      id:
        type: "string"
      content:
        type: "string"
      description:
        type: "string"
      showOrder:
        type: "integer"
  ExtensionWithoutDesc:
    type: "object"
    properties:
      id:
        type: "integer"
      content:
        type: "string"
      showOrder:
        type: "integer"
  Attribute:
    type: "object"
    properties:
      id:
        type: "string"
      name:
        type: "string"
      description:
        type: "string"
      showOrder:
        type: "integer"
  AttributeKey:
    type: "object"
    properties:
      id:
        type: "integer"
      name:
        type: "string"
      description:
        type: "string"
      type:
        $ref: "#/definitions/AttributeType"
      showOrder:
        type: "integer"
  CMAttributeKeyObject:
    type: "object"
    properties:
      id:
        type: "integer"
        description: "Attribute key id"
      name:
        type: "string"
        description: "Attribute key name"
      description:
        type: "string"
        description: "Attribute key description"
      showOrder:
        type: "integer"
  CMAttributeResponseObject:
    type: "object"
    required:
    - name
    - id
    - showOrder
    - keyId
    properties:
      id:
        type: "integer"
        description: "A"
      name:
        type: "string"
      description:
        type: "string"
      showOrder:
        type: "integer"
      keyId:
        type: "integer"
        description: "Attribute key id"
      children:
        type: "array"
        items:
          $ref: "#/definitions/CMAttributeResponseObject"
  CMStatusResponseObject:
    type: "object"
    properties:
      id:
        description: "extenstion key id"
        type: "integer"
      name:
        description: "extension key name"
        type: "string"
      description:
        type: "string"
      showOrder:
        type: "integer"
      type:
        $ref: "#/definitions/ExtensionType"
      values:
        type: "array"
        items:
          $ref: "#/definitions/Extension"
  CMEnhancementResponseObject:
    type: "object"
    properties:
      id:
        description: "extenstion key id"
        type: "integer"
      name:
        description: "extension key name"
        type: "string"
      description:
        type: "string"
      showOrder:
        type: "integer"
  CMRequirementResponseObject:
    type: "object"
    properties:
      id:
        description: "requirement id"
        type: "integer"
      name:
        type: "string"
      description:
        type: "string"
      showOrder:
        description: "requirement showOrder"
        type: "integer"
      feTags:
        type: "array"
        description: "List of attribute id of type FE_TAG linked to a requirement"
        items:
          type: "integer"
      parameters:
        type: "array"
        description: "List of selected attributes ids of type PARAMETER (That is received included in the query param attributeIds) linked to this requirement"
        items:
          type: "integer"```yml
swagger: "2.0"
info:swagger: "2.0"
info:
  description: "This represent a list of possible API for SecurityRAT version 2 between the components gateway and case management"
  version: "2.0.0"
  title: "SecurityRAT"
  license:
    name: "Apache 2.0"
    url: "http://www.apache.org/licenses/LICENSE-2.0.html"
host: "securityrat.org"
basePath: "/casemgmt"
schemes: 
  - "http"
paths:
  /requirementSets:
    get:
      summary: "Get active requirement sets."
      description: ""
      operationId: "casemgmt-requirementSets"
      produces:
      - "application/json"
      responses:
        200:
          description: "successful operation"
          schema:
            type: "array"
            items: 
              $ref: "#/definitions/RequirementSet"
  /requirementSet:
    get:
      summary: "Get requirement sets with corresponding ids"
      description: "Returns {RequirementSets} with the in the id array"
      parameters:
      - name: "ids"
        in: "query"
        description: "A list of requirement set ids"
        required: true
        type: "array"
        items:
          type: "integer"
      produces:
      - "application/json"
      responses:
        200:
          description: "successful operation"
          schema:
            type: "array"
            items: 
              $ref: "#/definitions/RequirementSet"
  /attributeKeys:
    get:
      summary: "Get active attributes keys filtered by requirement set and attribute type"
      parameters:
      - name: "requirementSet"
        in: "query"
        description: "The ID of the requirement set"
        required: true
        type: "integer"
      - name: "type"
        in: "query"
        description: "A list of attribute types"
        required: false
        type: "string" 
        enum:
        - "FE_TAG"
        - "PARAMETER"
        - "CATEGORY"
      produces:
      - "application/json"
      responses:
        200:
          description: "successful operation"
          schema:
            type: "array"
            items:
              $ref: "#/definitions/CMAttributeKeyObject"
  /attributeKey:
    get:
      summary: "Get attribute keys with corresponding ids"
      description: "Returns {AttributeKeys} with the in the id array"
      parameters:
      - name: "ids"
        in: "query"
        description: "A list of attributeKey IDs"
        required: true
        type: "array"
        items:
          type: "integer"
      produces:
      - "application/json"
      responses:
        200:
          description: "successful operation"
          schema:
            type: "array"
            items:
              $ref: "#/definitions/CMAttributeKeyObject"
  /attributes:
    get:
      summary: "Get attributes filtered by requirement set and attribute type"
      description: "Returns filtered active {Attribute} in active {AttributeKey}"
      parameters:
      - name: "requirementSet"
        in: "query"
        description: "The ID of the requirement set"
        required: true
        type: "integer"
      - name: "type"
        in: "query"
        description: "A list of attribute types"
        required: false
        type: "string" 
        enum:
          - "FE_TAG"
          - "PARAMETER"
          - "CATEGORY"
      produces:
      - "application/json"
      responses:
        200:
          description: "successful operation"
          schema:
            type: "array"
            items: 
              $ref: "#/definitions/CMAttributeResponseObject"
  /attribute:
    get:
      summary: "Get attributes with corresponding ids"
      description: "Returns {Attributes} with the id in the query paramete id array"
      parameters:
      - name: "ids"
        in: "query"
        description: "A list of attribute IDs"
        required: true
        type: "array"
        items:
          type: "integer"
      produces:
      - "application/json"
      responses:
        200:
          description: "successful operation"
          schema:
            type: "array"
            items: 
              $ref: "#/definitions/CMAttributeResponseObject"
  /enhancements:
    get:
      summary: "Get a list of extension 'enhancement'."
      parameters:
        - name: "requirementSet"
          in: "query"
          description: "The ID of the requirement set"
          required: true
          type: "integer"
      produces:
      - "application/json"
      responses:
        200:
          description: "successful operation"
          schema:
            type: "array"
            items: 
              $ref: "#/definitions/CMEnhancementResponseObject"
  /status:
    get:
      summary: "Get a list of extensions 'status' with values."
      parameters:
        - name: "requirementSet"
          in: "query"
          description: "The ID of the requirement set"
          required: true
          type: "integer"
      produces:
      - "application/json"
      responses:
        200:
          description: "successful operation"
          schema:
            type: "array"
            items: 
              $ref: "#/definitions/CMStatusResponseObject"
  /requirements:
    get:
      summary: "Returns a list of requirement skeleton"
      parameters:
      - name: "requirementSet"
        in: "query"
        required: true
        type: "integer"
      - name: "attributeIds"
        in: "query"
        required: true
        type: "array"
        items:
          type: "integer"
      produces:
      - "application/json"
      responses:
        200:
          description: "successful operation"
          schema:
            type: "array"
            items: 
              $ref: "#/definitions/CMRequirementResponseObject"
definitions:
  RequirementSet:
    type: "object"
    properties:
      id:
        type: "string"
      name:
        type: "string"
      description:
        type: "string"
      showOrder:
        type: "integer"
  Skeleton:
    type: "object"
    properties:
      id:
        type: "integer"
      name:
        type: "string"
      description:
        type: "string"
      showOrder:
        type: "integer"
        format: "int32"
      active:
        type: "boolean"
        default: true
  AttributeType:
    type: "string"
    enum:
    - "FE_TAG"
    - "PARAMETER"
    - "CATEGORY"
  ExtensionSection:
    type: "string"
    enum:
    - "STATUS"
    - "ENHANCEMENT"
  ExtensionType:
    type: "string"
    enum:
    - "ENUM"
    - "FREETEXT"
  ExtentionKey:
    type: "object"
    properties:
      id:
        type: "integer"
      name:
        type: "string"
      description:
        type: "string"
      section:
        $ref: "#/definitions/ExtensionSection"
      type:
        $ref: "#/definitions/ExtensionType"
      showOrder:
        type: "integer"
        format: "int32"
  Extension:
    type: "object"
    properties:
      id:
        type: "string"
      content:
        type: "string"
      description:
        type: "string"
      showOrder:
        type: "integer"
  ExtensionWithoutDesc:
    type: "object"
    properties:
      id:
        type: "integer"
      content:
        type: "string"
      showOrder:
        type: "integer"
  Attribute:
    type: "object"
    properties:
      id:
        type: "string"
      name:
        type: "string"
      description:
        type: "string"
      showOrder:
        type: "integer"
  AttributeKey:
    type: "object"
    properties:
      id:
        type: "integer"
      name:
        type: "string"
      description:
        type: "string"
      type:
        $ref: "#/definitions/AttributeType"
      showOrder:
        type: "integer"
  CMAttributeKeyObject:
    type: "object"
    properties:
      id:
        type: "integer"
        description: "Attribute key id"
      name:
        type: "string"
        description: "Attribute key name"
      description:
        type: "string"
        description: "Attribute key description"
      showOrder:
        type: "integer"
  CMAttributeResponseObject:
    type: "object"
    required:
    - name
    - id
    - showOrder
    - keyId
    properties:
      id:
        type: "integer"
        description: "A"
      name:
        type: "string"
      description:
        type: "string"
      showOrder:
        type: "integer"
      keyId:
        type: "integer"
        description: "Attribute key id"
      children:
        type: "array"
        items:
          $ref: "#/definitions/CMAttributeResponseObject"
  CMStatusResponseObject:
    type: "object"
    properties:
      id:
        description: "extenstion key id"
        type: "integer"
      name:
        description: "extension key name"
        type: "string"
      description:
        type: "string"
      showOrder:
        type: "integer"
      type:
        $ref: "#/definitions/ExtensionType"
      values:
        type: "array"
        items:
          $ref: "#/definitions/Extension"
  CMEnhancementResponseObject:
    type: "object"
    properties:
      id:
        description: "extenstion key id"
        type: "integer"
      name:
        description: "extension key name"
        type: "string"
      description:
        type: "string"
      showOrder:
        type: "integer"
  CMRequirementResponseObject:
    type: "object"
    properties:
      id:
        description: "requirement id"
        type: "integer"
      name:
        type: "string"
      description:
        type: "string"
      showOrder:
        description: "requirement showOrder"
        type: "integer"
      feTags:
        type: "array"
        description: "List of attribute id of type FE_TAG linked to a requirement"
        items:
          type: "integer"
      parameters:
        type: "array"
        description: "List of selected attributes ids of type PARAMETER (That is received included in the query param attributeIds) linked to this requirement"
        items:
          type: "integer"
      categoryId:
        description: "Attribute id of type CATEGORY"
        type: "integer"
      enhancements:
        type: "array"
        items:
          type: "object"
          properties:
            keyId:
              description: "ExtensionKey ID"
              type: "integer"
            contents:
              type: "array"
              description: "active extensions"
              items:
                $ref: "#/definitions/ExtensionWithoutDesc"
      status:
        type: "array"
        items:
          type: "object"
          properties:
            keyId: 
              type: "integer"
            values:
              type: "array"
              description: "Ids of the extension of the keyId. This is an array in case a FREETEXT status has many content values"
              items:
                type: "integer"
```