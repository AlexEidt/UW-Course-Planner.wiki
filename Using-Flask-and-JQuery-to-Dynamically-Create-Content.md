Making web pages interactive is an essential skill and fundamental to making any website. Flask allows us to create web applications based in Python, but figuring out how to get information from your website to your Python scripts and then sent back can be confusing. Here's how to do it:

### Get JQuery
JQuery a JavaScript library meant to simplify HTML. To download go to https://code.jquery.com/jquery/ and copy and paste the code fragment into your HTML document. It should look something like this:

```html
<!doctype html>
<html>
<head>
<!--JQuery Here-->
<script
  src="https://code.jquery.com/jquery-2.2.4.js"
  integrity="sha256-iT6Q9iMJYuQiMWNd9lDyBUStIq/8PuOW33aOqmvFpqI="
  crossorigin="anonymous">
</script>
</head>
<body>
</body>
</html>
```

### Passing Parameters to Python
Oftentimes, you'll want to do something with user input from your website. This could be in the form of a search box, drop down menu, etc. You may want to run a Python Script with this information. In the UW-Course-Tool for instance, this is used to pass in the course to create the Prerequisite Tree for, or to create the table of results for a given Keyword the user searches for in the Keyword Search.

#### HTML

```html
<!-- The input, in this case I'll use a text box -->
<input type="text" id="textInput" placeholder="Input">
<button id="btn">Click Me!</button>
```

![HTML Page](https://github.com/AlexEidt/UW-Course-Tool/blob/master/static/Images/SearchBoxExample.PNG)

#### JavaScript

To get the value the user typed in once the 'Click Me!' button is pressed, use the following JavaScript code:
```javascript
$(document).ready(function() {
    $('button#btn').on('click', function() {
        var text = $('#textInput').val(); // 1
        $.ajax({
            data: {
                userInput: text, // 2
            },
            url: "/your_method_here/",  // 3
            type: "POST",
            beforeSend: function() { // 4
                $('#btn').attr('disabled', true);
            },
        }).done(function(response) {
            $('#btn').attr('disabled', false);
        });
    });
});
```

##### Explanations for Numbered Parts

1. This gets the text the user typed in into the textbox. Notice the `#` before the `textInput`. Notice how the ID of the input form in the HTML section was `textInput`. Also notice how in the second line of the code, there is `    $('button#btn').on('click', function() {` and how `btn` is the ID of the button we created in the HTML above.
The `#` in JQuery references an ID of an element in your HTML document. The `.val()` gets the text from the input form. 

2. This is where you pass your parameters. The `data: {` must be named `data`. Inside the curly braces, you can see
```javascript
userInput: text
```
and notice how 
```javascript
var text = $('#textInput').val(); 
```
So essentially, you are passing in a value called `userInput` and giving it the value of the text the user typed into the form. You can have as many values as you want here. 

3. The `url` will be defined in your flask application. That will be discussed below.
4. The `beforeSend` part of the `ajax` call can be used for a variety of things, in this case we'll only use it to disable the button while the request is being processed. It's also possible to add a spinner to your button while the request is being process by adding `<span>` tags to the HTML:

```html
<input type="text" id="textInput" placeholder="Input">
<button id="btn"><span></span>Click Me!</button>
```

Creating the spinner also requires Bootstrap, an HTML, CSS and JavaScript library. 
Adding Bootstrap is simple, simply add the following code to the `<head>` of your HTML document:

```html
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css">
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.7/umd/popper.min.js"></script>
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.3.1/js/bootstrap.min.js"></script>
```

In the JavaScript, add the following line of code in the `beforeSend:`
```javascript
$('span').addClass('spinner-border spinner-border-sm');
```

and the following line of code in the ` }).done(function(response) {`

```javascript
$('span').removeClass('spinner-border spinner-border-sm');
```
This adds the spinner before the `ajax` request is made and removes it once the request has been completed. 
Again, the spinner and the button enabling are optional, but are features worth having if your scripts take a bit to run.

### Connecting with Flask
Your flask application may look something like this:
```python
from flask import Flask, render_template

app = Flask(__name__)

# Home Page
@app.route('/')
def index():
    # Show the user 'index.html' when they access the home page of your website
    return render_template('index.html')

if __name__ == '__main__':
    app.run(debug=False)
```

Right now, this web app has one page `index.html` which is rendered when the user accesses the domain name. 
To connect the HTML and JavaScript above to Flask, you'll need to change the import statement:

```python
from flask import Flask, render_template, jsonify, request
```

Remember these things from the JavaScript above?

```javascript
userInput: text
```
```
url: "/your_method_here/",  
```
The first code fragment is the text that the user typed into the input form on your website. The second is the url for the method that you'll be accessing. 

```python
from flask import Flask, render_template, jsonify, request

app = Flask(__name__)

# Home Page
@app.route('/')
def index():
    # Show the user 'index.html' when they access the home page of your website
    return render_template('index.html')

# The url in the JavaScript above needs to be linked to a method here
@app.route('/your_method_here/')
def process_information():
    # Get information from the HTML document. Notice how 'userInput' is the name used in the ajax call.
    html_data = request.form['userInput']
    # Now you can run any python script you need to to process the user input

if __name__ == '__main__':
    app.run(debug=False)
```

Now you successfully got user input from your website into Python! You can do a lot of things now. In the UW-Course-Tool, a prerequisite tree is created for the course from the user input. This is only useful if there is also a way to return data as well. This can be done using `jsonify`.

```python
from flask import Flask, render_template, jsonify, request

app = Flask(__name__)

# Home Page
@app.route('/')
def index():
    # Show the user 'index.html' when they access the home page of your website
    return render_template('index.html')

@app.route('/your_method_here/')
def process_information():
    html_data = request.form['userInput']
    html_data = html_data.upper()
    # 'returned' will be the key you use to access the processed data later on. You can have as much data
    # as you need in the dictionary you return.
    return jsonify({'returned': html_data})

if __name__ == '__main__':
    app.run(debug=False)
```

#### Back to JavaScript
Now that you've done your processing and returned a result, you need some way of accessing it and displaying it on your website. 

```javascript
$(document).ready(function() {
    $('button#btn').on('click', function() {
        var text = $('#textInput').val(); 
        $.ajax({
            data: {
                userInput: text, 
            },
            url: "/your_method_here/", 
            type: "POST",
            beforeSend: function() { 
                $('#btn').attr('disabled', true);
                $('span').removeClass('spinner-border spinner-border-sm');
            },
        }).done(function(response) {
            $('#btn').attr('disabled', false);
            $('span').removeClass('spinner-border spinner-border-sm');
        });
    });
});
```

Notice how `}).done(function(response) {` has a parameter `response`. This is how you'll access the data you sent back using `jsonify` in Python. The key we used in Python for the `jsonfiy` method was `returned`. To access this value is as simple as
 
```javascript
var returned_value = response.returned;
```

You can then set up a `<div>` in your HTML document and display the data there. 

```html
<!-- The input, in this case I'll use a text box -->
<input type="text" id="textInput" placeholder="Input">
<button id="btn">Click Me!</button>
<div id="returned_val"></div>
```

and then put the returned data in that `<div>` using JavaScript

```javascript
$(document).ready(function() {
    $('button#btn').on('click', function() {
        var text = $('#textInput').val(); 
        $.ajax({
            data: {
                userInput: text, 
            },
            url: "/your_method_here/", 
            type: "POST",
            beforeSend: function() { 
                $('#btn').attr('disabled', true);
                $('span').removeClass('spinner-border spinner-border-sm');
            },
        }).done(function(response) {
            $('#btn').attr('disabled', false);
            $('span').removeClass('spinner-border spinner-border-sm');
            // Display the returned value
            var returned_value = response.returned;
            document.getElementById('returned_val').innerHTML = returned_value;
        });
    });
});
```

Congratulations! If everything went well, you have made a web app that capitalizes any input the user enters into the search box and displays it to them.