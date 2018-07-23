### CRUD

When you have setup your API key, you need to know the different fields required to CRUD data to and from GO. 

_The listed fields af both WP-required and required by GO itself._

## Create (POST wp-json/wp/v2/go)
* **status**: A named status for the object **(required)**. One of: _publish, future, draft, pending, private_
* **title**: The title for the object **(required)**.
* **content**: The content for the object **(required)**.
* **author**: The ID for the author of the object **(if no ID i given, auth is used instead)**.
* **excerpt**: The excerpt for the object.
* **featured_media**: The ID of the featured media for the object.
* **comment_status**: Whether or not comments are open on the object. One of: open, closed
* **go-categories**: The term ID's array assigned to the object in the category taxonomy, [see taxonomies](https://github.com/eco-net/go/wiki/REST-API#taxonomies-categories-tags-etc). **(REQUIRED)**
* **go-tags**: The term ID's array assigned to the object in the tag taxonomy, [see taxonomies](https://github.com/eco-net/go/wiki/REST-API#taxonomies-categories-tags-etc).
* **go-locations**: The term ID's array assigned to the object in the location taxonomy, [see taxonomies](https://github.com/eco-net/go/wiki/REST-API#taxonomies-categories-tags-etc).

**Meta fields:**
* **_listings_level**: ID of GO section, [see taxonomies](https://github.com/eco-net/go/wiki/REST-API#taxonomies-categories-tags-etc).
* **_contact_email**: Default contact email (optional)
* **_location_id**: The term ID assigned to the object in the location taxonomy, [see taxonomies](https://github.com/eco-net/go/wiki/REST-API#taxonomies-categories-tags-etc).
* **_address_line_1**: Contact address 1
* **_address_line_2**: Contact address 2 
* **_zip_or_postal_index**: Contact zipcode
* **_content_field_10**: Contact name
* **_content_field_8**: Contact email
* **_content_field_6**: Contact telephone
* **_content_field_11**: Contact mobil telephone
* **_content_field_9**: Contact fax
* **_content_field_7**: Contact website (**serialized data**: 'url' => 'http://example.org', 'text' => 'My website')
* **_content_field_35**: Other contact website (**serialized data**: 'url' => 'http://example.org', 'text' => 'My website')
* **_content_field_25**: Contact Facebook (**serialized data**: 'url' => 'http://example.org', 'text' => 'My Facebook')
* **_content_field_28**: Contact Google+ (**serialized data**: 'url' => 'http://example.org', 'text' => 'My Google+')
* **_content_field_26**: Contact Twitter (**serialized data**: 'url' => 'http://example.org', 'text' => 'My Twitter')
* **_content_field_27**: Contact LinkedIn (**serialized data**: 'url' => 'http://example.org', 'text' => 'My LinkedIn')
* **_content_field_28**: Contact Google+ (**serialized data**: 'url' => 'http://example.org', 'text' => 'My Google+')
* **_content_field_29**: Contact Instagram (**serialized data**: 'url' => 'http://example.org', 'text' => 'My Instagram')
* **_content_field_29**: Contact Instagram (**serialized data**: 'url' => 'http://example.org', 'text' => 'My Instagram')
* **_content_field_30**: Contact Skype (**serialized data**: 'url' => 'http://example.org', 'text' => 'My Skype')
* **_content_field_31**: Contact YouTube (**serialized data**: 'url' => 'http://example.org', 'text' => 'My YouTube')
* **_content_field_32**: Contact Vimeo (**serialized data**: 'url' => 'http://example.org', 'text' => 'My Vimeo')
* **_content_field_34**: Contact custom video link (**serialized data**: 'url' => 'http://example.org', 'text' => 'My Video')

**Media meta fields:**
* **_attached_image**: ID's of image uploaded to GO (optional)
* **_attached_image_as_logo**: ID of image uploaded to GO as logo (optional)
* **_thumbnail_id**: ID of image uploaded to GO as logo (optional)

## Read (GET wp-json/wp/v2/go/id)
* **id**: Unique identifier for the object.

## Update (POST wp-json/wp/v2/go/id)
* **id**: Unique identifier for the object.

... and same fields from "Create"

## Delete (DELETE wp-json/wp/v2/go/id)
* **id**: Unique identifier for the object.
* **force**: Whether to bypass trash and force deletion (passed as _"?force=true"_).

## Taxonomies (categories, tags etc.)

Use the following taxonomies when creating new content on GO. The ID is required to link content to a taxonomy.

**NB: To show more results, use the parameter "?per_page=1" etc.**

### Levels  (section 1-6)
* 1: The Green Pages (DGS)
* 2: The Green Library (DGB)
* 3: Eco-calender (ok)
* 4: The Green Archive (dga)
* 6: The Green Poster (dgo)
### Categories (GET wp-json/wp/v2/go-categories)
[https://grontoverblik.dk/wp-json/wp/v2/go-categories](https://grontoverblik.dk/wp-json/wp/v2/go-categories)
### Tags  (GET wp-json/wp/v2/go-tags)
[https://grontoverblik.dk/wp-json/wp/v2/go-tags](https://grontoverblik.dk/wp-json/wp/v2/go-tags)
### Locations  (GET wp-json/wp/v2/go-locations)
[https://grontoverblik.dk/wp-json/wp/v2/go-locations](https://grontoverblik.dk/wp-json/wp/v2/go-locations)