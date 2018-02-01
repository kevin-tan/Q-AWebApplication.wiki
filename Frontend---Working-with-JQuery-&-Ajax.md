## A simple HTML5 form POST/PUT/DELETE request to backend with JQuery and AJAX
- The first thing to include when working with JQuery and AJAX is to import the dependencies in the html page with the following:
`<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>`
- Next is to write your JQuery and AJAX request to the backend, first create the JavaScript file and add it to your html page like so, 
`<script src="JQueryAjaxExample.js"></script>`
- Create a simple form in your html page like so,
```
<form id="form" name="form">
    Message: <input type="text" name="message" id="message"><br>
    Author: <input type="text" name="author" id="author"><br>
    <input type="submit" value="submit" id="submit">
</form>
```
- In your .js file, a simple JQuery & AJAX request in the backend to create and save this post is done as follows,
```
$(document).ready(function(){
    $("#form").submit(function(e){
        e.preventDefault();
        $.ajax({
            url: "http://localhost:8080/questions",
            type: "POST",
            dataType: "json",
            contentType: "application/json",
            data: JSON.stringify({'message': $("#message").val(), 'author': $("#author").val()})
        })
    });
});
```
- It is possible to extract the `{'message': $("#message").val(), 'author': $("#author").val()}` into a variable before giving it to the function `JSON.stringify()`.
- Inside the { }, it is a key-value pair for the json, the left being the property of the object and the right being the value from the text field in the form. In JQuery, the HTML fields are referenced by id, the following is the JQuery syntax `$(#fieldID)`. To retrieve the value we call the `val()` function on it, `$(#fieldName).val()`.
- This can serve as a template for doing DELETE, POST and PUT request to the backend, simply replace the type to `"POST"`, `"PUT"`, or `"DELETE"`

## A simple GET request with JQuery and AJAX
- The difference between a GET request from the rest is how we will want to handle the data, the following is template on doing a GET request with JQuery and AJAX,
```
$(document).ready(function(){
    var results = {};
    $.ajax({
       type: "GET",
       url: "http://localhost:8080/questions",
       dataType: "json",
       contentType: "application/json"
       success: function(data){
         //Success use data to retrieve all values from json
         results = data;
       },
       error: function(e){
         //Error display messgge
       }
     });
});
```
- The `sucess:` and `error:` parameters in the AJAX can be used also with `PUT`, `POST` and `DELETE` requests. All requests usually return a value so it is **preferable** to use the `success:` and `error:` parameters when requesting form the back-end.
- Most of the times we will be dealing with an array of objects in the json received, to loop through each item the following JQuery syntax can be used inside the `success:function(data){}`:
```
$.each(data, function(i, item) {
    //Do something with each data
    //use data.propertyName to retrieve specific properties of the object
});
```
- A typical json response from the backend is the following
```
[
    {
        "id": 0,
        "updatedTime": "Feb 1, 2018, 11:21:16 AM",
        "postedDate": "Feb 1, 2018, 11:21:16 AM",
        "message": "This question post",
        "author": "Kevin",
        "answerModel": [
            {
                "id": 1,
                "updatedTime": "Feb 1, 2018, 11:21:46 AM",
                "postedDate": "Feb 1, 2018, 11:21:46 AM",
                "message": "This answer post",
                "author": "Kevin",
                "votes": {
                    "id": 2,
                    "upVotes": 1,
                    "downVotes": 0,
                    "totalVotes": 1
                }
            }
        ],
        "votes": {
            "id": 1,
            "upVotes": 1,
            "downVotes": 0,
            "totalVotes": 1
        }
    },
    {
        "id": 2,
        "updatedTime": "Feb 1, 2018, 11:23:31 AM",
        "postedDate": "Feb 1, 2018, 11:23:31 AM",
        "message": "This question post 2",
        "author": "Kevin",
        "answerModel": [],
        "votes": {
            "id": 5,
            "upVotes": 1,
            "downVotes": 0,
            "totalVotes": 1
        }
    }
]
```