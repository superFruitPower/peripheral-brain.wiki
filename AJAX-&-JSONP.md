[<< back to table of contents](https://github.com/superFruitPower/peripheral-brain/wiki)

## AJAX
  * Short for Asynchronous JavaScript + XML
  * Allows websites to send requests to servers asynchronously
  * Integrates and depends on 
    *HTML and CSS for presentation
    *XMLHTTPRequest for async communication
    *XML or JSON for data transfer
    *JS
  * Uses callbacks to handle async functionality

## JSONP
  * JSON (with padding)
  * Avoids same-origin policy when sharing data
  * Being replaced by CORS
  * requires script tag for each JSONP
    * the script tag allows JS to wrap the JSON object allowing the browser to interpret it
    * script element injection (typically facilitated by helpers included in libraries like jQuery) allows for new script tags to be added to teh DOM with the src attribute set to the url of the JSONP object.
