# Creation of a category

## Description of the route

__Verb :__ POST  
__Path :__ `/categories`

### Mandatory parameters

#### Slug

__Name :__ `slug`  
__Type :__ String  
__Constraints :__
* This field MUST only only contain alphabetical letters, and underscores (_).
* This field MUST be longer than four characters.
* This slug MUST NOT already exist in the database.

## Nominal case

__Status :__ 201  
__Body :__ `{"message": "created"}`

## Errors

### Bad Request (400) errors

#### Missing slug error

__Status :__ 400  
__Body :__ `{"message": "missing.slug"}`
__Meaning :__ You didn't provide a slug in the `slug` field of the parameters.
__Solution :__ Provide a slug in the corresponding field.

### Unprocessable entity (422) errors

#### Slug already used

__Status :__ 422  
__Body :__ `{"message": "category.slug.uniq"}`  
__Meaning :__ You have provided a value in the `slug` field that is already used for another category.  
__Solution :__ Provide another value that is not already used as a category slug in the `slug` field

#### Slug too short

__Status :__ 422  
__Body :__ `{"message": "category.slug.too_short"}`  
__Meaning :__ You have provided a value with less than four characters in the `slug` field.  
__Solution :__ Provide a longer value as slugs must be at least four characters long.

#### Slug with a wrong format

__Status :__ 422  
__Body :__ `{"message": "category.slug.format"}`  
__Meaning :__ You have provided a slug in the `slug` field that does not respect the required format (only letters and underscores).  
__Solution :__ Check the spelling of the slug you're trying to insert, or provide another value for the slug.