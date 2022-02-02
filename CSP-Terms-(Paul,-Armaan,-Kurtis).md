# CSP Terms
By: Paul DiPasquale, Kurtis Kwan, Armaan Shamsaasef
# Tabel Of Contents
- ## [Binary, Hexadecimal, Bit, Nibble, Byte](https://github.com/MadCacti/PARK-tech/wiki/CSP-Terms-(Paul,-Armaan,-Kurtis)#binary-hexadecimal-bit-nibble-byte-1)
- ## [Data Abstraction, Lossless/Lossy Compression, Metadata](https://github.com/MadCacti/PARK-tech/wiki/CSP-Terms-(Paul,-Armaan,-Kurtis)#data-abstraction-losslesslossy-compression-metadata-1)
- ## [Computer Network (Parallel & Distributed)](https://github.com/MadCacti/PARK-tech/wiki/CSP-Terms-(Paul,-Armaan,-Kurtis)#computer-network-parallel--distributed-1)
- ## [Protocol, TCP/IP, HTTP, GET, POST](https://github.com/MadCacti/PARK-tech/wiki/CSP-Terms-(Paul,-Armaan,-Kurtis)#protocol-tcpip-http-get-post-1)
- ## [Blueprints](https://github.com/MadCacti/PARK-tech/wiki/CSP-Terms-(Paul,-Armaan,-Kurtis)#blueprints-1)
- ## [MVC (Model View Controller)](https://github.com/MadCacti/PARK-tech/wiki/CSP-Terms-(Paul,-Armaan,-Kurtis)#mvc-model-view-controller-1)
- ## [Code Sequence, Procedures/Functions, Procedural Abstraction](https://github.com/MadCacti/PARK-tech/wiki/CSP-Terms-(Paul,-Armaan,-Kurtis)#code-sequence-proceduresfunctions-procedural-abstraction-1)
- ## [OOP, Class, Attribute, Method, Object](https://github.com/MadCacti/PARK-tech/wiki/CSP-Terms-(Paul,-Armaan,-Kurtis)#oop-class-attribute-method-object-1) 
- ## [Library, Dependencies, Import](https://github.com/MadCacti/PARK-tech/wiki/CSP-Terms-(Paul,-Armaan,-Kurtis)#library-dependencies-import-1)
- ## [Web API, REST, FETCH, Async, Request, Response](https://github.com/MadCacti/PARK-tech/wiki/CSP-Terms-(Paul,-Armaan,-Kurtis)#web-api-rest-fetch-async-request-response-1)
- ## [Sort](https://github.com/MadCacti/PARK-tech/wiki/CSP-Terms-(Paul,-Armaan,-Kurtis)#sort-1) 
- ## [Search-(Linear/Binary)](https://github.com/MadCacti/PARK-tech/wiki/CSP-Terms-(Paul,-Armaan,-Kurtis)#search-linearbinary-1)

# Binary, Hexadecimal, Bit, Nibble, Byte
- **Binary:** based around a 2 digit system of 0s and 1s that represent data (0,1) Ex: ```0100101```
- **Hexadecimal:** based around 0-9 and A-F characters representing data
- **Bit:** unit of data that is made up of binary. Each individual digit is a bit. (smallest unit of data)
- **Byte:** consists of 8 bits, like ```01110100```
- **Nibble:** Half of a byte (4 bits), for example above it would be ```1100``` and ```0010```
<img width="500" src="https://circuitglobe.com/wp-content/uploads/2016/09/block-diagram-of-number-system-1.jpg">
<img width="300" src="https://d1whtlypfis84e.cloudfront.net/guides/wp-content/uploads/2018/04/02101644/bits.png">

# Data Abstraction, Lossless/Lossy Compression, Metadata
- **Data Abstraction:** the reduction of a particular body of data to a simplified representation of the whole 
- Example Code of Data Abstraction: ```background: var(--clr-switch);```
- **Lossless Compression:** restored and rebuilt the data in its original form, after decompression
- **Lossy Compression:** does not restore the data in its original form, after decompression
<img width="300" src="https://gisgeography.com/wp-content/uploads/2015/09/Lossy-vs-Lossless-334x425.png">

- **Metadata:** data that provides information about other data, but not the content of the data, such as the text of a message or the image itself
```
def image_data(path=Path("static/assets/"), img_list=None):  # path of static images is defaulted
    if img_list is None:  # color_dict is defined with defaults
        img_list = [
            {'source': "google", 'label': "Pc Setup", 'file': "pcsetup.jpg"},
            {'source': "google", 'label': "Minecraft Icon", 'file': "minecrafticon.png"},
            {'source': "iconsdb.com", 'label': "White square", 'file': "white-square-16.png"},

        ]

    # gather analysis data and meta data for each image, adding attributes to each row in table
    for img_dict in img_list:
        file = path / img_dict['file']  # file with path for local access (backend)
```
# Computer Network (Parallel & Distributed)
- **Computer Network:** A set of computers sharing resources located on or provided by network nodes
- - Parallel: multiple processors perform multiple tasks assigned to them simultaneously. 
- - Distributed: multiple autonomous computers which seem to the user as a single system.
<img width="400" src="https://static.packt-cdn.com/products/9781787126992/graphics/Insert-Image_01_01.png">

# Protocol, TCP/IP, HTTP, GET, POST
- **Protocol:** a set of rules or procedures for transmitting data between electronic devices, such as computers
- **TCP/IP:** the set of communications protocols used in the Internet and similar computer networks. The current foundational protocols in the suite are the Transmission Control Protocol and the Internet Protocol
<img width="400" src="http://asfas-e-portfolio.weebly.com/uploads/4/5/0/1/45011991/5149521_orig.jpg">

- **HTTP(Hypertext Transfer Protocol):** is an application-layer protocol for transmitting hypermedia documents, such as HTML. It was designed for communication between web browsers and web servers, but it can also be used for other purposes. If an "s" is added this, that means it is secure.
https://parktech.tk
- **GET:** is used to retrieve and request data from a specified resource in a server.
- **POST:** requests that a web server accept the data enclosed in the body of the request message, most likely for storing it.
```
@app.route('/paul', methods=['GET', 'POST'])
```
# Blueprints
- A blueprint defines a collection of views, templates and static assets. It also rewrites the overall application or website. It is a way for you to organize your flask application into smaller and re-usable application.  Similar to extending base.layouts.
```
from flask import Blueprint, render_template

app_y2022 = Blueprint('y2022', __name__,
                      url_prefix='/y2022',
                      template_folder='templates',
                      static_folder='static', static_url_path='/static/assets')
```
# MVC (Model View Controller)
- used for developing user interfaces that divide the related program logic into three interconnected elements. The model is the backend part of the system where the algorithms and procedure are located that take in inputs and produce outputs. The View is the frontend which contains the html file and allows the user to access the controller to put in input and receive outputs.
<img width="400" src="https://cdn.educba.com/academy/wp-content/uploads/2019/04/what-is-mvc-design-pattern.jpg">

# Code Sequence, Procedures/Functions, Procedural Abstraction
```
def create(self):
        try:
            # creates a person object from Users(db.Model) class, passes initializers
            db.session.add(self)  # add prepares to persist person object to Users table
            db.session.commit()  # SqlAlchemy "unit of work pattern" requires a manual commit
            return self
        except IntegrityError:
            db.session.remove()
            return None

    # CRUD read converts self to dictionary
    # returns dictionary
    def read(self):
        return {
            "userID": self.userID,
            "name": self.name,
            "email": self.email,
            "password": self.password,
            "phone": self.phone,
            "query": "by_alc"  # This is for fun, a little watermark
        }
```
- **Code sequence:** a set of instructions (Example: [1](https://github.com/MadCacti/PARK-tech/blob/main/main.py))
```
sum = 0
x = 2
y = 4
sum = x + y
display(sum)
```
- **Procedures/Functions:** a small portion of the code that does a specific task (Example: [crud.py](https://github.com/MadCacti/PARK-tech/blob/main/templates/crud/app_crud.py))
- **Procedural Abstraction:** knowing what a procedure does, but not how it accomplishes its task (Example: pushing code up to the github)
<img width="800" src="http://www.mhhe.com/engcs/compsci/pressman/graphics/Pressman5sepa/ch13/slideshows/img008.gif"> [Video](https://www.youtube.com/watch?v=zAu6xe8Ttn4&ab_channel=AdvancedPlacement)

# OOP, Class, Attribute, Method, Object 
- **OOP:** object oriented programming, Programming that involves classes, which is a blueprint that contains more specific things, like functions. OOP splits the program into many smaller functions
- **Class:** a blueprint that contains smaller things, like functions 
- - Ex. 1 ```<div class="maincontainer">```
- - Ex. 2 
```
class Users(db.Model):
    # define the Users schema
    userID = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(255), unique=False, nullable=False)
    email = db.Column(db.String(255), unique=True, nullable=False)
    password = db.Column(db.String(255), unique=False, nullable=False)
    phone = db.Column(db.String(255), unique=False, nullable=False)
```
- **Attribute:** the characteristic of a file (example: a file can be read only{you cannot edit it, but you can view} or read and write {you can edit and read it})
- **Method:** a part of a class, a function inside of a class
- **Object:** the variable inside of a class
<img width="800" src="https://miro.medium.com/max/1400/1*6CY-uc5qaR9bLPRu104luQ.png">


# Library, Dependencies, Import
- **Library:** A library lets coders use already existing code in collections to make coding easier and more efficient. Coders can also code with confidence. Ex: Flask, Flask_restful and requests are all considered libraries here.
```
from flask import Blueprint, render_template, request, url_for, redirect, jsonify, make_response
from flask_restful import Api, Resource
import requests
```
- **Dependencies:** A specific function or library required for a part of the code to run properly i.e. getting an error such as "module not found" would be a result in you not having a specific library installed or imported correctly.
- - Important for structuring your code effectively
- - Using imports properly will make you more productive, allowing you to reuse code while keeping your projects maintainable.
```
import json
import app as app
import requests
from flask import Flask, render_template, request
from __init__ import app
from newsapi.newsapi_client import NewsApiClient
from templates.crud.app_crud import app_crud
```

# Web API, REST, FETCH, Async, Request, Response
<img width="800" src="https://miro.medium.com/max/1189/1*2ButIBBk8OBypIt8eLyyvw.png">

- Web API: An application programming interface for either a web server or a web browser. It is a web development concept, usually limited to a web application's client-side (including any web frameworks being used)
```
    url = "https://trivia-by-api-ninjas.p.rapidapi.com/v1/trivia"
    querystring = {"category":"sciencenature","limit":"1"}
    headers = {
        'x-rapidapi-host': "trivia-by-api-ninjas.p.rapidapi.com",
        'x-rapidapi-key': "6279ac9b7amsh7dc015c7d7746fbp1f4d65jsn125b0c500438"
    }
    response = requests.request("GET", url, headers=headers, params=querystring)
    output = json.loads(response.text)
    print(output)
    return render_template("profiles/kurtis.html", question=output)
```
- **REST:** an API that follows the REST principles. REST principles are that the API requests should look the same, the client and the server are independent, it should not require server-side sessions, resources can be stored in the client or the server, and that there are many layers(client and server do not connect directly)
- **FETCH:** an API that is easy to fetch resources, such as web requests.
- **Asynch:**  not at the same time, such as when an API sends a request, the data returned can be sent at a later time. 
- **Request:** sending an order for information
- **Response:** the information sent back to a request
- **CRUD: (Create, Read, Update, Delete)** - a basic form of persistent data storage([HTML](https://github.com/MadCacti/PARK-tech/blob/main/templates/crud/templates/crud/crud.html)) 
```
def model_tester():
    print("--------------------------")
    print("Seed Data for Table: users")
    print("--------------------------")
    db.create_all()
    """Tester data for table"""
    u1 = Users(name='Thomas Edison', email='tedison@example.com', password='123toby', phone="1111111111")
    u2 = Users(name='Nicholas Tesla', email='ntesla@example.com', password='123niko', phone="1111112222")
    u3 = Users(name='Alexander Graham Bell', email='agbell@example.com', password='123lex', phone="1111113333")
    u4 = Users(name='Eli Whitney', email='eliw@example.com', password='123whit', phone="1111114444")
    u5 = Users(name='John Mortensen', email='jmort1021@gmail.com', password='123qwerty', phone="8587754956")
    u6 = Users(name='John Mortensen', email='jmort1021@yahoo.com', password='123qwerty', phone="8587754956")
    # U7 intended to fail as duplicate key
    u7 = Users(name='John Mortensen', email='jmort1021@yahoo.com', password='123qwerty', phone="8586791294")
    table = [u1, u2, u3, u4, u5, u6, u7]
```

# Sort
- is to arrange data in an orderly sequence. 
<img width="800" src="https://camo.githubusercontent.com/b9056daff2d0af435afd9c7ecefa56b99946297cbc6f7ae94385c0d4f9b69779/68747470733a2f2f7777772e6d7963706c75732e636f6d2f6d7963706c75732f77702d636f6e74656e742f75706c6f6164732f323030382f30392f736f7274696e672d616c676f726974686d732e6a7067">

 
# Search-(Linear/Binary)
- **Search:** is to look for specific data.
- **Linear Search:** is when you go one by one in a line until the item is found. This is effective in small lists.
<img width="800" src="https://media.geeksforgeeks.org/wp-content/cdn-uploads/Linear-Search.png">

```
def is_palindrome(self):
        c = self._az09
        # Run loop from 0 to len/2 of string (middle is exit point)
        tests = int(len(c) / 2)
        for i in range(0, tests):
            front = c[i];
            back = c[len(c) - i - 1]
            if front.lower() == back.lower():
                self.logger(front, back, True)
                self._tests += 1
            else:
                self.logger(front, back, False)
                return
        self._is_a_palindrom
```
- **Binary Search:** is first sorting the list, then splitting it in half, and then choosing one half. If the value is too low or too high for that half, move onto the other half, and split that one up. As you keep dividing the list, eventually you will find your target.
<img width="800" src="https://www.geeksforgeeks.org/wp-content/uploads/Binary-Search.png">
