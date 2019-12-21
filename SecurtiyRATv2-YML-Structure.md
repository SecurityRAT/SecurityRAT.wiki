```yml
securityRATVersion: # Version number of the tool
artifactInfo:
  name: $artifact.name
  persistenceInfo: # (optional and only use when file has been persisted to a remote service)
    url: $service.url # url where the yaml file is saved
    alias: # display name for the url
  settings:
    requirementSet: $requirementSet.id # selected requirementSet id
    parameters:
      - $attribute.id of $attributeKey.type=PARAMETER
dates:
  generatedOn: $date
  lastUpdatedOn: $date
  lastSavedOn: $date
requirements:
  - id: $requirement.Id
    name: $requirement.name
    showOrder: $requirement.showOrder
    description: $requirement.description
    categoryId: $attribute.id of $attributeKey.type=CATEGORY # requirement category
    tickets: # (optional and only used if a ticket is linked to the requirement)
      - url: # requirement ticket URL,
        alias: # display name for the url
    parameters:
      - $attribute.id of $attributeKey.type=PARAMETER # attribute parameter for the requirement
    feTags:
      - $attribute.id of $attributeKey.type=FE_TAG # requirement tags
    enhancements:
      - keyId: $extensionKey.id of $extensionKey.section=Enhancement
        contents:
          - id: $extension.id
            content: $extension.content
            showOrder: $extension.showOrder
    status:
      - keyId: $extensionKey.id of $extensionKey.section=Status
        values:
          - $extension.id for $extensionKey.type=ENUM
        content: content value for $extensionKey.type=FREETEXT

```