```
entity RequirementSet {
    name String required
    description TextBlob
    showOrder Integer
}

entity RequirementCategory {
    name String required
    description TextBlob
    showOrder Integer
}

entity ParameterCategory {
    name String required
    description TextBlob
    showOrder Integer
}

entity Parameter {
    name String required
    description TextBlob
    showOrder Integer
}

entity RequirementSkeleton {
    name String required
    description TextBlob
    showOrder Integer	
}



entity RequirementExtension {
    text TextBlob required
}

entity RequirementStatusCategory {
    name String required
    freeText Boolean
    description TextBlob
    showOrder Integer
}

entity RequirementStatus {
    name String required
    description TextBlob
    showOrder Integer
}

entity TagCategory {
    name String required
    description TextBlob
    showOrder Integer
}

entity Tag {
    name String required
    description TextBlob
    showOrder Integer
}

entity RuleSet {
    name String required
    description TextBlob
    showOrder Integer
}

entity Rule {
}

entity RequirementExtensionCategory {
    name String required
    description TextBlob
    showOrder Integer
}

relationship OneToMany {
    RequirementSet{parameterCategory} to ParameterCategory{requirementSet(name)}
    ParameterCategory{parameter} to Parameter{parameterCategory(name)}
    RequirementSet{requirementCategory} to RequirementCategory{requirementSet(name)}
    RequirementCategory{requirementSkeleton} to RequirementSkeleton{requirementCategory(name)}
    RequirementSet{requirementExtensionCategory} to RequirementExtensionCategory{requirementSet(name)}
    Parameter{requirementExtension} to RequirementExtension{parameter(name)}
    RequirementSet{requirementStatusCategory} to RequirementStatusCategory{requirementSet(name)}
    RequirementStatusCategory{requirementStatus} to RequirementStatus{requirementStatusCategory(name)}
    RequirementStatus{requirementSkeleton} to RequirementSkeleton{requirementStatus(name)}
    RequirementSet{tagCategory} to TagCategory {requirementSet(name)}
    TagCategory{tag} to Tag{tagCategory(name)}
    RuleSet{rule} to Rule{ruleSet(name)}
    RequirementExtensionCategory{requirementExtension} to RequirementExtension{requirementExtensionCategory(name)}
    RequirementSkeleton{requirementExtension} to RequirementExtension{requirementSkeleton(name)}
	
}

relationship ManyToOne {
    Parameter{parent(name)} to Parameter
    Rule{requirementSkeleton(name)} to RequirementSkeleton{rule}
    Rule{requirementStatus(name)} to RequirementStatus{rule}
}

relationship ManyToMany {
    RequirementSkeleton{parameter(name)} to Parameter{requirementSkeleton}
    RequirementSkeleton{tag(name)} to Tag{requirementSkeleton}
    RuleSet{parameter(name)} to Parameter{ruleSet} 
}

filter RequirementSkeleton, RequirementExtension
paginate * with infinite-scroll
microservice * with securityrat-core
```