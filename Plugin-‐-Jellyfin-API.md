The `jellyfin_api` plugin allows for collections to be automatically created based on queryies to the [jellyfin API](https://api.jellyfin.org/).

This allows for collections such as "Mystery movies before 1960" etc. The [Jellyfin API documentation](https://api.jellyfin.org/#tag/Items/operation/GetItems) lists all the possible parameters you can use.

Use `list_name` and `list_desc` to set the collection name and description to something more human readable.

## Examples
A Movies of the Day" collection, which showcases three different, highly-rated movies each time the script runs. 

```yaml
plugins:
  ...
  jellyfin_api:
    enabled: true
    clear_collection: true
    list_ids:
      - minCriticRating: ["9"]
        limit: ["3"]
        sortBy: ["Random"]
        includeItemTypes: ["Movie"]
        list_name: "Movies of the day"
        list_desc: "3 highly-rated movies"
```

Film-noir, mystery movies:


```yaml
plugins:
  ...
  jellyfin_api:
    enabled: true
    list_ids:
      - tags: ["film noir"]
        genres: ["Mystery"]
```

Wes Anderson movies:

```yaml
plugins:
  ...
  jellyfin_api:
    enabled: true
    list_ids:
      - person: ["Wes Anderson"] 
        includeItemTypes: ["Movie"]        
        list_name: "Wes Anderson Collection"
        list_desc: "Movies where Wes Anderson features."
```