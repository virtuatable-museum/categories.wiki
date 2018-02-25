# Getting the list of categories

## Description of the route

__Verb :__ GET  
__Path :__ `/categories`

## Nominal case

__Status :__ 200  
__Body :__
```
{
  "count": <count>,
  "items": [
    {
      "id": <id>,
      "slug" <slug>,
      "count": <rights_count>,
      "rights": [
        "id": <right_id>,
        "slug": <right_slug>,
        "groups": <groups_count>
      ]
    }*
  ]
```

* `<id>` is the unique identifier of a right's category.
* `<slug>` is the slug of a category.
* `<rights_count>` is the number of rights attached to a category.
* `<right_id>` is the unique identifier of a right.
* `<right_slug>` is the slug of a right.
* `<groups>` the number of groups for a right.