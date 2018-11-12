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
      parameters:
      - name: "ids"
        in: "query"
        description: "A list of requirement set ids"
        required: false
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
  /parameters:
    get:
      summary: "Get all active Attributes of type 'PARAMETER' filtered by requirementSets"
      parameters:
      - name: "requirementSet"
        in: "query"
        description: "The ID of the requirement set"
        required: true
        type: "integer"
      - name: "ids"
        in: "query"
        description: "A list of parameter IDs"
        required: false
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
              $ref: "#/definitions/CMParameterObject"
  /tags:
    get:
      summary: "Get all active Attributes of type 'FE_TAG' filtered by requirementSets"
      parameters:
      - name: "requirementSet"
        in: "query"
        description: "The ID of the requirement set"
        required: true
        type: "integer"
      - name: "ids"
        in: "query"
        description: "A list of tag IDs"
        required: false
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
              $ref: "#/definitions/CMParameterObject"
  /categories:
    get:
      summary: "Get all active Attributes of type 'CATEGORY' filtered by requirementSets"
      parameters:
      - name: "requirementSet"
        in: "query"
        description: "The ID of the requirement set"
        required: true
        type: "integer"
      - name: "ids"
        in: "query"
        description: "A list of cateogory IDs"
        required: false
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
              $ref: "#/definitions/CMParameterObject"
  /requirementStructure:
    get:
      summary: "Get structure of the requirement list overview"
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
            $ref: "#/definitions/RequirementStructure"
  /requirements:
    get:
      summary: "Returns a list of requirement skeleton"
      parameters:
      - name: "requirementSet"
        in: "query"
        required: true
        type: "integer"
      - name: "parameters"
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
  RequirementStructure:
    type: "object"
    properties:
      enhancements:
        type: "array"
        items:
          $ref: "#/definitions/CMEnhancementResponseObject"
      status:
        type: "array"
        items:
          $ref: "#/definitions/CMStatusResponseObject"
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
  CMParameterObject:
    type: "object"
    properties:
      keyId:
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
      parameters: 
        type: "array"
        items:
          $ref: "#/definitions/CMAttributeResponseObject"
  CMAttributeResponseObject:
    type: "object"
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
  ExtensionType:
    type: "string"
    enum:
    - "ENUM"
    - "FREETEXT"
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
            selectedValues:
              type: "array"
              description: "Status values ids of STATUS(extension) with id equals 'keyId'. This is an array in case a FREETEXT status has many content values"
              items:
                type: "integer"
```