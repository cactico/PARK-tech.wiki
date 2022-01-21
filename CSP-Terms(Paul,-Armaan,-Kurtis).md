# Terms with Examples
- **Binary/Hexadecimal, Bit, Nibble, Byte: Values for each number system: Binary:** 0,1 Hexadecimal: 0-9 & A-F; Bit: smallest unit of data; Nibble: 1/2 a byte; Byte: 8 Bits Data,
<img width="200" src="https://circuitglobe.com/wp-content/uploads/2016/09/block-diagram-of-number-system-1.jpg">
<img width="100" src="https://d1whtlypfis84e.cloudfront.net/guides/wp-content/uploads/2018/04/02101644/bits.png">

- **Data Abstraction:** the reduction of a particular body of data to a simplified representation of the whole 
- **Lossless:** restored and rebuilt the data in its original form, after decompression
- **Lossy Compression:** does not restore the data in its original form, after decompression
- **Metadata:** data that provides information about other data, but not the content of the data, such as the text of a message or the image itself
<img width="500" src="https://124135-361502-raikfcquaxqncofqfm.stackpathdns.com/asset/img/banners/kb/data-glossary/metadata_v2.png">

- **Computer Network:** A set of computers sharing resources located on or provided by network nodes
- - Parallel: multiple processors perform multiple tasks assigned to them simultaneously. 
- - Distributed: we have multiple autonomous computers which seem to the user as a single system.
<img width="200" src="https://static.packt-cdn.com/products/9781787126992/graphics/Insert-Image_01_01.png">

- **MVC (Model View Controller):** used for developing user interfaces that divide the related program logic into three interconnected elements
<img width="200" src="https://cdn.educba.com/academy/wp-content/uploads/2019/04/what-is-mvc-design-pattern.jpg">

- **Code Sequence, Procedures/Functions, Procedural Abstraction**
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
- - Code sequence - a set of instructions (Example: [main.py](https://github.com/MadCacti/PARK-tech/blob/main/main.py))
- - Procedures/Functions - a small portion of the code that does a specific task (Example: [crud.py](https://github.com/MadCacti/PARK-tech/blob/main/templates/crud/app_crud.py))
- - Procedural Abstraction - knowing what a procedure does, but not how it accomplishes its task (Example: pushing code up to the github)
<img width="200" src="http://www.mhhe.com/engcs/compsci/pressman/graphics/Pressman5sepa/ch13/slideshows/img008.gif">

- **OOP, Class, Attribute, Method, Object:**
- - OOP - object oriented programming, Programming that involves classes, which is a blueprint that contains more specific things, like functions. OOP splits the program into many smaller functions
- - Class - a blueprint that contains smaller things, like functions
```
class Users(db.Model):
    # define the Users schema
    userID = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(255), unique=False, nullable=False)
    email = db.Column(db.String(255), unique=True, nullable=False)
    password = db.Column(db.String(255), unique=False, nullable=False)
    phone = db.Column(db.String(255), unique=False, nullable=False)
```
- - Attribute - the characteristic of a file (example: a file can be read only{you cannot edit it, but you can view} or read and write {you can edit and read it})
- - Method - a part of a class, a function inside of a class
- - Object - the variable inside of a class
<img width="200" src="https://miro.medium.com/max/1400/1*6CY-uc5qaR9bLPRu104luQ.png">


- Import Examples 
```
import json
import app as app
import requests
from flask import Flask, render_template, request
from __init__ import app
from newsapi.newsapi_client import NewsApiClient
from templates.crud.app_crud import app_crud
```

- Web API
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

- CRUD ([Python](https://github.com/MadCacti/PARK-tech/blob/main/templates/crud/templates/crud/crud.html))

- CRUD ([HTML](https://github.com/MadCacti/PARK-tech/blob/main/templates/crud/templates/crud/crud.html))


- **Sort:** is to arrange data in an orderly sequence. 
 
- **Search-Linear/Binary:**
- - Search is to look for something. 
- - Linear Search is when you go one by one in a line until the item is found. This is effective in small lists.
<img width="500" src="https://media.geeksforgeeks.org/wp-content/cdn-uploads/Linear-Search.png">

- - Binary Search is first sorting the list, then splitting it in half, and then choosing one half. If the value is too low or too high for that half, move onto the other half, and split that one up. As you keep dividing the list, eventually you will find your target.
<img width="500" src="https://www.geeksforgeeks.org/wp-content/uploads/Binary-Search.png">
