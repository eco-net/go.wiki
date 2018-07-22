## Code examples using GO API

The following examples use different methods using th GO API. JavaScript/jQuery is by far the easiet way of manipulating data with the API.

### JavaScript + jQuery
<pre>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>
<script>
$(document).ready(function(){

    var api_url = "https://grontoverblik.dk/wp-json/wp/v2/go/";

    var auth = {
        user: "valid user/email",
        pass: "valid API"
    }

    var website = {
    	url: "http://example.com",
    	text: "My website"
    }

    var new_data = {
    	"status": "publish",
        "title": "Test",
        "content": "This is conent",
        "go-categories": [111],
        "meta": { 
        	"_listings_level": 1,
        	"_location_id": 282,
        	"_address_line_1": "Road 123",
        	"_zip_or_postal_index": 5000,
        	"_content_field_10": "John Doe",
        	"_content_field_11": "21 23 12 12",
        	"_content_field_8": "mail@mail.com",
        	"_content_field_7": website,
        }
    }

   console.log(new_data);


      $.ajax
      ({
        type: "POST",
        url: api_url,
        dataType: "json",
        async: true,
        headers: {
          "Authorization": "Basic " + btoa(auth.user + ":" + auth.pass)
        },
        data: new_data,
        success: function (data,status){
           console.log(data);
        },
        error: function(data) {
           console.log(data);
        }
      });

});

</script>

</pre>