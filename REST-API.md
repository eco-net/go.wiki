### CRUD

When you have setup your API key, you need to know the different fields required to CRUD data to and from GO. 

_The listed fields af both WP-required and required by GO itself. Unless they are "required", all fields ar optional._

## Create (POST wp-json/wp/v2/go)
* **status** _(text string)_: A named status for the object. One of: _"publish", "future", "draft", "pending", "private"_ **(Default is "publish")**
* **title** _(text string)_: The title for the object **(required)**.
* **content** _(textarea string)_: The content for the object **(required)**.
* **author** _(integer number)_: The ID for the author of the object **(if no ID i given, auth is used instead)**.
* **excerpt** _(textare string)_: The excerpt for the object.
* **featured_media** _(integer number)_: The ID of the featured media for the object.
* **comment_status** _(text string)_: Whether or not comments are open on the object. One of: _"open", "closed"_
* **go-categories** _(array integer number)_: The term ID's array assigned to the object in the category taxonomy, [see taxonomies](https://github.com/eco-net/go/wiki/REST-API#taxonomies-categories-tags-etc). **(required)**
* **go-tags** _(array integer number)_: The term ID's array assigned to the object in the tag taxonomy, [see taxonomies](https://github.com/eco-net/go/wiki/REST-API#taxonomies-categories-tags-etc).
* **go-locations** _(array integer number)_: The term ID's array assigned to the object in the location taxonomy, [see taxonomies](https://github.com/eco-net/go/wiki/REST-API#taxonomies-categories-tags-etc).

### Meta fields:
* **_listings_level** _(integer number)_: ID of GO section, [see taxonomies](https://github.com/eco-net/go/wiki/REST-API#taxonomies-categories-tags-etc).
* **_contact_email** _(text string)_: Default contact email (optional)
* **_location_id** _(integer number)_: The term ID assigned to the object in the location taxonomy, [see taxonomies](https://github.com/eco-net/go/wiki/REST-API#taxonomies-categories-tags-etc).
* **_address_line_1** _(text string)_: Contact address 1
* **_address_line_2** _(text string)_: Contact address 2 
* **_zip_or_postal_index** _(text string)_: Contact zipcode
* **_content_field_10** _(text string)_: Contact name
* **_content_field_8** _(email)_: Contact email
* **_content_field_6** _(text string)_: Contact telephone
* **_content_field_11** _(text string)_: Contact mobil telephone
* **_content_field_9** _(text string)_: Contact fax
* **_content_field_7** _(website url)_: Contact website (**serialized data**: 'url' => 'http://example.org', 'text' => 'My website')
* **_content_field_35** _(website url)_: Other contact website (**serialized data**: 'url' => 'http://example.org', 'text' => 'My website')

**Event meta:**
* **_content_field_13** _(Date-Time)_: Start date
* **_content_field_24** _(Date-Time)_: End date
* **_content_field_33** _(text string)_: Time
* **_content_field_22** _(textarea string)_: Organizers
* **_content_field_36**  _(text string)_: Pricce

**Publication meta:**
* **_content_field_14** _(text string)_: ISBN/ISSN nr.
* **_content_field_16** _(text string)_: Author of publication
* **_content_field_15** _(text string)_: Language
* **_content_field_17** _(text string)_: Publisher
* **_content_field_18** _(text string)_: Publish year


**Social meta**
* **_content_field_25** _(array website url)_: Contact Facebook (**serialized data**: 'url' => 'http://example.org', 'text' => 'My Facebook')
* **_content_field_28** _(array website url)_: Contact Google+ (**serialized data**: 'url' => 'http://example.org', 'text' => 'My Google+')
* **_content_field_26** _(array website url)_: Contact Twitter (**serialized data**: 'url' => 'http://example.org', 'text' => 'My Twitter')
* **_content_field_27** _(array website url)_: Contact LinkedIn (**serialized data**: 'url' => 'http://example.org', 'text' => 'My LinkedIn')
* **_content_field_29** _(array website url)_: Contact Instagram (**serialized data**: 'url' => 'http://example.org', 'text' => 'My Instagram')
* **_content_field_30** _(array website url)_: Contact Skype (**serialized data**: 'url' => 'http://example.org', 'text' => 'My Skype')
* **_content_field_31** _(array website url)_: Contact YouTube (**serialized data**: 'url' => 'http://example.org', 'text' => 'My YouTube')
* **_content_field_32** _(array website url)_: Contact Vimeo (**serialized data**: 'url' => 'http://example.org', 'text' => 'My Vimeo')
* **_content_field_34** _(array website url)_: Contact custom video link (**serialized data**: 'url' => 'http://example.org', 'text' => 'My Video')

**Media meta:**
* **_attached_image** _(integer number)_: ID of image uploaded to GO (optional)
* **_attached_image_as_logo** _(integer number)_: ID of image uploaded to GO as logo (optional)
* **_thumbnail_id** _(integer number)_: ID of image uploaded to GO as logo (optional)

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

### Sections  (also called levels, 1-6)
* **1:** The Green Pages (DGS)
* **2:** The Green Library (DGB)
* **3:** Eco-calender (OK)
* **4:** The Green Archive (DGA)
* **6:** The Green Bulletin board (DGO)

### Categories (GET wp-json/wp/v2/go-categories)

[https://grontoverblik.dk/wp-json/wp/v2/go-categories](https://grontoverblik.dk/wp-json/wp/v2/go-categories)

**Main categories ID's:**
* **454:** The Green Pages
* **455:** The Green Library
* **456:** Eco-calender
* **610:** The Green Bulletin board

### Tags  (GET wp-json/wp/v2/go-tags)

[https://grontoverblik.dk/wp-json/wp/v2/go-tags](https://grontoverblik.dk/wp-json/wp/v2/go-tags)

### Locations  (GET wp-json/wp/v2/go-locations)
[https://grontoverblik.dk/wp-json/wp/v2/go-locations](https://grontoverblik.dk/wp-json/wp/v2/go-locations)

**Main location ID's:**
* **234:** The capital (Hovedstaden)
* **268:** Zealand (Sjælland)
* **266:** Midtjylland
* **267:** Nordjylland
* **265:** South Denmark (Syddanmark)