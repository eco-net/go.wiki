# Creating content

When you have setup your Application Password, you need to know the different fields required to CRUD data from GO. 

_The listed fields af both WP-required and required by GO itself. _

## Create (POST wp-json/wp/v2/go)
* **status**: A named status for the object. One of: _publish, future, draft, pending, private_
* **title**: The title for the object.
* **content**: The content for the object.
* **author**: The ID for the author of the object.
* **excerpt**: The excerpt for the object.
* **featured_media**: The ID of the featured media for the object.
* **comment_status**: Whether or not comments are open on the object. One of: open, closed
* **meta**: Meta fields.
* **go-categories**: The terms assigned to the object in the category taxonomy.
* **go-tags**: The terms assigned to the object in the tag taxonomy.
* **go-locations**: The terms assigned to the object in the location taxonomy.

## Read (GET wp-json/wp/v2/posts/id)
* **id**: Unique identifier for the object.

## Update (POST wp-json/wp/v2/posts/id)
* **id**: Unique identifier for the object.
... and same fields from "Create"

## Delete 
* **id**: Unique identifier for the object.
* **force**: Whether to bypass trash and force deletion (passed as _"?force=true"_).
