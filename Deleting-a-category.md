# Deleting a category

## Description of the route

__Verb :__ DELETE  
__Path :__ `/categories/<id>` Where `<id>` is the unique identifier of a category.

## Nominal case

__Status :__ 200  
__Body :__ `{"message": "deleted"}`

## Errors

### Not Found (404) errors

#### category not found error

__Status :__ 404  
__Body :__ `{"message": "category_not_found"}`  
__Meaning :__ You provided a unique identifier not leading to any category in the database.  
__Solution :__ Provide another unique identifier in the URL parameters.