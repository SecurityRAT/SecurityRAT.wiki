```
name: $project.Name
ticket: $project.ticketUrl (optional and only used if export to jira, not used if export to yaml file)
projectType:
   - projectTypeId: $projectType.id
     projectTypeName: $projectType.name
collections:
   - categoryName: $collectionCategory.name
     values:
       - collectionInstanceId: $collectionInstance.id
         type: $collectionInstance.name
generatedOn: $date
lastChanged: $date
requirementCategories:
   - categoryId: $categoryId 
     category: $category.name
     categoryOrder: $category.categoryOrder
     requirements:
      - id: $requirement.Id
        shortName: $requirement.shortName
        showOrder: $requirement.showOrder
        universalId: $requirement.universalId
        description: $requirement.description
        ticket: $requirement.ticketUrl
        tagInstances: 
         - $tagInstanceID
        optColumns:
          - showOrder: $optionColumn.id
            name: $optionColumn.name
            optionColumnContent: 
              - id: $optionColumn.content.id
                content: $optionColumn.content.content
                setId: $optionColumn.content.setId (optional and corresponds to the id of the selected alternative set if one was selected before export)
        statusColumns:
          - id: $statusColumn.id
            value: $statusColumn.value
            valueId: $statusColumn.valueId (optional only if isEnum = true)
            isEnum: $statusColumn.isEnum
```