
# Pjono docs v0.0.3

## PjonoApp`(server=("127.0.0.1", 5500))`
Object for creating your web app
### **Attributes:**
- host: `str`
- pages: `dict`
- server: `socket`.`socket`
### **Functions:**
- register`(location: str, *variables)`

    a decorator function, will return 1 argument.
    
    `0.0.3: Server will create a new thread to handle every client to avoid blocking other function`
    ```py
    @PjonoApp.register("/") # register the root location
    def index(request):
        return Http_Response(headers={
            "CONTENT": "<h1>Hello World!</h1>"
        }) # return Http_Response object
    ```
    - `ROOT`: `/`
    - `Server Error`: `ERROR`
    - `Page not found`: `404`

    the `request` argument contain:
    - Method: `str`
        
        The primary or most-commonly-used HTTP verbs (or methods, as they are properly called) are POST, GET, PUT, PATCH, and DELETE. These correspond to create, read, update, and delete (or CRUD) operations, respectively ([Source](https://www.restapitutorial.com/lessons/httpmethods.html))
    
    - Page: `str`

        The page client visit. Example: `/profile/me`
    
    - Http: `str`

        The http version. Example: `HTTP/1.1`

    - Form: `dict`

        If there's no form, it will return **Empty Dict**. If
        there's any form, it will return the form information. Example:
        ```py
        {
            "Username": "John",
            "Password": "Th3_R4c1st_K1ll3r"
        }
        ```
        And the form is:
        ```html
        <form method="POST" action="/login">
            <label for="Username">Username:</label>
            <input name="Username" type="text">
            <label for="Password">Password:</label>
            <input name="Password" type="password">
        </form>
        ```

    - Param: `dict`

        This will be empty if the client doesn't enter to dynamic url.
        dynamic url is an url with parameters. Example:
        `/search?q=Python`

        - `/search` is the url origin
        - `?` tell that if the url is dynamic url
        - `q=Python` is `q` variable with value of `Python`

        The Param will be:
        ```py
        {
            "q": "Python"
        }
        ```
    
    the `variables` argument is for variable url.
    ```py
    @PjonoApp.register("/user", id)
    def user(request):
        if request["Variables"]["id"] in users:
            usr = users[request["Variables"]["id"]]
        else:
            usr = "Not found"
        return f"<h1>{usr}</h1>"
    ```
    You can access the variable inside `request["Variables"]`

- add_file`(location: str, file: Http_File)`

    This function used for adding specific file. You can add `css`, `js` and any other file types. For adding all files in specific directory, use `add_folder`
    ```py
    PjonoApp.add_file("/css/style.css", Http_File("css/style.css", "text/css")) # adding style.css at location /css/style.css
    ```
    it will return the file path

- add_folder`(directory: str, only_type: str=None)`

    This function used for adding specific folder, use `add_file` to add specific file instead. `directory` is the path to the directory. `only_type` can be use to filter file format.
    ```py
    PjonoApp.add_folder("script/javascript", only_type="js") # adding files with format .js in script/javascript directory
    ```
    It will return tuple which contain all the file paths

- remove_files`(paths: str | tuple)`

    For multiple path, use `tuple` which contain all the paths

- reload_files`(paths: str | tuple)`

    For multiple path, use `tuple` which contain all the paths.
    **reload_files is only necessarry when you want to change the file content while the server run**

- launch`(debug: bool=False, end_hotkey=["ctrl", "alt", "c"], sleep: float=0.2)`

    This function is for starting the server. If `debug` true, it will show full traceback error at the page when the server having an error. `end_hotkey` is for which hotkey to end server. `sleep` is for how long the server should sleep after created a thread to handle client, recommend to set it default.
    ```py
    PjonoApp.launch(debug=True)
    ```

## Http_Response`(headers: dict={"Connection":"Closed","Content-Type":"text/html"}, content=None, HTTP: str = "HTTP/1.1", status_code=(200, "OK"))`
This object will build the http response.
### **Attributes:**
-  respond: `str`

    contain raw http response

## HTML`(html_file: str, _pro: dict=None)`
For opening html file. `_pro` is used for replacing specific text  with another text. Example:
```html
<h1>My name is {{-NAME-}}</h1>
```
```py
HTML("index.html", {
    "{{-NAME-}}": "Joe"
})
```
It also support html tags
### **Attributes:**
- content: `str`

    contain raw html text

## Http_File`(path: str, content_type: str, attachment: bool=False, filename: str=None)`
This class is for creating http response with file content. This can handle binary file too.
```py
Http_File("shf-212.exe", "application/vnd.microsoft.portable-executable", attachment=True, filename="The_ball_kick_simulation")
```
**Attributes:**
- content: str | bytes
        
    contain raw opened file content

## Http_Redirect`(Location: str, status_code=(302, "Found"), **params)`
Class for redirecting client to specific location. Example: `/login`, `https://python.org`. The `params` argument is for url parameters. Example: `token=aio_102Opoo93_`: `/login?token=aio_102Opoo93_`. If `status_code` is higher or lower than 300, it will return `StatusCodeError` error
```py
Http_Redirect("/search", query="Python")
```
**Attributes:**
- location

    The location

## Pjono.PARSE.parse_request`(http_request: str)`
Function for parsing the http request, will return a dict. Example:

_request.txt:_
```
GET /index.html?v=0.1 HTTP/1.1
User-Agent: Mozilla/4.0 (compatible; MSIE5.01; Windows NT)
Host: www.example.com
Accept-Language: en-us
Accept-Encoding: gzip, deflate
Connection: Keep-Alive

id=9920122
```
```py
>>> from Pjono.PARSE import parse_request
>>> parse_request(open("request.txt", "r").read())
{
    "Method": "Get",
    "Page": "/index.html",
    "Http": "HTTP/1.1",
    "Form": {
        "id": "9920122"
    },
    "Param": {
        "v": "0.1"
    }
}
```

## Pjono.PARSE.parse_br`(text: str)`
This is for replacing `\n` to `<br>`. Html doesn't support `\n`, it will think that `\n` is a text. That's why we need `<br>` tag.
```py
from Pjono.PARSE import parse_br

txt = """\
There's
a
line
here"""

print(parse_br(txt)) # There's<br>a<br>line<br>here<br>
```

## Pjono.PARSE.parse_dynamic_url`(url: str)`
Parse the dynamic url. Dynamic url is an url with parameters, read more [here](https://whatis.techtarget.com/definition/dynamic-URL). Example:
```
/search?q=Python
```
```py
from Pjono.PARSE import parse_dynamic_url

result = parse_dynamic_url("/search?q=Python")
```
`result`:
```py
{
    "Origin": "/search",
    "Param": {
        "q": "Python"
    }
}
```

## Pjono.PARSE.parse_http_encoding`(text: str)`
Parse http encoding. Example:
```py
from Pjono.PARSE import parse_http_encoding

print(parse_http_encoding("Hello World!")) # Hello+World%21
```

## Pjono.PARSE.escape_tag`(string: str)`
Escape `<` and `>`

## Pjono.Component`(tag_name: str, datas=None, End_tag:bool=True, **attr)`
Component class

### **Attributes:**
- tag: `str`
    
    Component name

- datas: `list | None`

    Component content

- attr: `dict`

    Component attributes

- end: `bool`

    if Component have end tag

### **Functions:**
- `@classmethod` DictToComponent`(tag_dict: dict)`

    Convert dict to Component. Dict must contain:
    - Name: `str`
    - Data: `list | str | None`
    - EndTag: `bool`
    - Attrs: `dict`

- `@classmethod` StrToComponent`(tag: str)`

    Convert string to Component. Example string:
    
    `"<h1 class='center'>Hello, World!</h1>"`

## Pjono.HtComponents`(html: str)`
HtComponents class

Used for building user interface.
```py
@app.register("/")
def index(request):
    hc = HtComponents("""
    <div>
        <form action="/" method="GET">
            <input name="username" type="text">
        </form>
    </div
    """)
    if "username" in request["Param"]["username"]:
        hc.append(lambda c: c.tag == "div", Component("h1", request["Param"]["username"]))
    return hc.render(HTML("index.html"), id="root")
```

### **Attributes:**
- components: `Component`

    Contain nested Component

### **Functions:**
- render`(HTML_obj: HTML, id: str)`

    Render Components into tag with passed `id` inside `HTML` content

- replace_value`(_func: Callable, value)`

    Replace Component value. `_func` is for filtering Component: 
    
    `lambda c: c.tag == "h1"`

- append`(_func: Callable, _object)`

    Append object. `_func` is for filtering Component: `lambda c: c.tag == "h1"`