#Flask: a micro web development framework

The Flask micro-web framework for Python and Twitter’s Bootstrap is a really easy way to build an API on a web-server.  This DEV assumes you’ve already setup a web server on AWS - if not, refer to the [AWS setup DEV](https://github.com/InsightDataScience/data-engineering-devs/wiki/aws).  

We highly recommend you follow the section in the AWS DEV on creating your own free t2.micro instance(not on Insight's AWS account) so you can keep the website up after Insight officially ends (You should used a Ubuntu 14.04 server with EBS).  This will also give you a chance to get familiar with AWS in case you want to use it in the future.

![](https://github.com/InsightDataScience/data-engineering-devs/blob/master/img/flask/flask1.png)

Alternatively, you can run this on your local machine and use localhost instead of an IP.

##Preparing your instance

It's good to update any new instance by issuing the following:

    node:~$ sudo apt-get update
    node:~$ sudo apt-get upgrade

Then install Python’s library import tool pip and flask with:

    node:~$ sudo apt-get install python-pip python-dev build-essential

Now, install Flask

    node:~$ sudo pip install flask

Go to the directory where you want have your Flask app and then create the following directories

    node:~$ mkdir app
    node:~$ mkdir app/static
    node:~$ mkdir app/templates
    node:~$ mkdir tmp

The app folder will be where we will put our application package. The static sub-folder is where we will store static files like images, javascripts, and stylesheets. The templates sub-folder is where our templates (html) files will go.

Make a new file called `app/__init__.py` with the following content:

    node:~$ nano app/__init__.py

Add the following code to it

    from flask import Flask
    app = Flask(__name__)
    from app import views

The script above simply creates the application object (of class Flask) and then imports the views module, which we haven't written yet.

The views are the handlers that respond to requests from web browsers. In Flask, views are written as Python functions. Each view function is mapped to one or more request URLs.
Let's write our first view function in a new file called `app/views.py`:

    node:~$ nano app/views.py

Add the following code to it

    from app import app

    @app.route('/')
    @app.route('/index')
    def index():
      return "Hello, World!"

This view is actually pretty simple; it just returns a string, to be displayed on the client's web browser. The two route decorators above the function create the mappings from urls `/` and `/index` to this function.

The final step to have a fully working web app is to create a script that starts up the development web server with our application. Let's make a new file called `run.py` (in the folder a level above `app`):

    node:~$ nano run.py

Add the following code to it

    #!/usr/bin/env python

    from app import app
    app.run(host='0.0.0.0', debug = True)

The script simply imports the `app` variable from our `app` package and invokes its run method to start the server. Remember that the app variable holds the Flask instance, we created it above.

Your directory structure should be as follows:

    app\
      static\
      templates\
      __init__.py
      views.py
    tmp\
    run.py

To start the app you just make this script executable and then run it.

    node:~$ chmod +x run.py
    node:~$ ./run.py

After the server initializes it will listen on port 5000 waiting for connections. You can check your Flask on `http://node-public-dns:5000` or `http://node-public-dns:5000/index` if you have your Flask app on an EC2 node. If you are just testing Flask app on your laptop, you can check the results on `http://localhost:5000` or `http://localhost:5000/index`.

The first URL maps to `/`, while the second maps to `/index`. Both routes are associated to our view function, so they produce the same result. If you enter any other route you will get an error, since only these two have been mapped to a view function. When you are done playing with the server you can just hit Ctrl-C in the Terminal to stop the web server.

#Tornado Server

Tornado is a scalable, [non-blocking](https://en.wikipedia.org/wiki/Asynchronous_I/O) [web server](https://en.wikipedia.org/wiki/Web_server) and [web application framework](https://en.wikipedia.org/wiki/Web_framework) written in [Python](https://en.wikipedia.org/wiki/Python_(programming_language)). This would help your Flask apps to handle multiple users without crashing it. You can read more about it [here](http://www.tornadoweb.org/en/stable/). Below is how you can set it to work with your Flask app.

    node:~$ sudo pip install tornado
    node:~$ nano tornadoapp.py

    #! /usr/bin/env python

    from tornado.wsgi import WSGIContainer
    from tornado.ioloop import IOLoop
    from tornado.web import FallbackHandler, RequestHandler, Application
    from app import app

    class MainHandler(RequestHandler):
     def get(self):
       self.write("This message comes from Tornado ^_^")

    tr = WSGIContainer(app)

    application = Application([
    (r"/tornado", MainHandler),
    (r".*", FallbackHandler, dict(fallback=tr)),
    ])

    if __name__ == "__main__":
     application.listen(80)
     IOLoop.instance().start()

Now your directory structure would look like this:

    app\
      static\
      templates\
      __init__.py
      views.py
    tmp\
    run.py
    tornadoapp.py

You can now run your web app as follows:

    node:~$ sudo -E python tornadoapp.py

And your app will be running at the following url - `http://<instance-public-ip>` (you don’t need the port 5000 here and you need to use sudo otherwise it will throw permission error)

#Creating an API

##Query and display data from Cassandra

Install Python Cassandra driver
    node:~$ sudo pip install cassandra-driver

Let’s query the Cassandra table we created in the [Cassandra Dev](https://github.com/InsightDataScience/data-engineering-devs/wiki/cassandra).
Edit your `app/views.py` to be following:

<pre>

from flask import jsonify
#jsonify creates a json representation of the response

from app import app
from cassandra.cluster import Cluster
#importing Cassandra modules from the driver we just installed

# setting up connections to cassandra
cluster = Cluster(['<seed-node-public-dns>'])
#change the bolded text to your seed node public dns (no < or > symbols but keep quotations. Be careful to copy quotations as it might copy it as a special character and throw an error. Just delete the quotations and type them in and it should be fine.
session = cluster.connect('<keyspace>')
#change the bolded text to the keyspace which has the table you want to query. Same as above for < or > and quotations. In this case, it will be ‘playground’.


@app.route('/')
@app.route('/index')
def index():
  return "Hello, World!"

@app.route('/api/<email>/<date>')
def get_email(email, date):
       stmt = "SELECT * FROM email WHERE id=%s and date=%s"
       response = session.execute(stmt, parameters=[email, date])
       response_list = []
       for val in response:
            response_list.append(val)
       jsonresponse = [{"first name": x.fname, "last name": x.lname, "id": x.id, "message": x.message, "time": x.time} for x in response_list]
       return jsonify(emails=jsonresponse)

</pre>

Now, if you go to your browser on `http://node-public-dns/api/david@insightdataengineering.com/2015-09-01` and you will see the json response with emails from `david@insightdataengineering.com` on `2015-09-01`. Like this, you can basically create an api catering to your own application.

##Flask Templates
Let's write our first template in a new file `app/templates/index.html` :

    <html>
    <head>
       <title>{{title}} - microblog</title>
    </head>
    <body>
       <h1>Hello, {{user.nickname}}!</h1>
    </body>
    </html>

We just wrote a mostly standard HTML page, with the only difference that there are some placeholders for the dynamic content enclosed in {{ ... }} sections.

Now let's edit the index function in file `app/views.py` to the following:

    from flask import render_template
    # import render_template. Let other things be as they are and just edit the index function.

    def index():
      user = { 'nickname': 'Miguel' } # fake user
      return render_template("index.html", title = 'Home', user = user)

Try the application at this point to see how the template works.

    node:~$ sudo -E python tornadoapp.py

Go to `http://node-public-dns` and you will see -- `Hello Miguel!`

Once you have the rendered page in your browser you may want to view the source HTML and compare it against the original template.

To render the template we had to import a new function from the Flask framework called `render_template`. This function takes a template name and a variable list of template arguments and returns the rendered template, with all the arguments replaced.
Under the covers, the `render_template` function invokes the Jinja2 templating engine that is part of the Flask framework. Jinja2 substitutes {{...}} blocks with the corresponding values provided as template arguments.

##Control Statements in Templates

Sometimes, if no data is passed in `render_template` then you can have a default text to be displayed by using `if` statements in your HTML template:
Let’s edit our `index.html` to the following:

    <html>
    <head>
       <title>{{title}} - microblog</title>
    </head>
    <body>
       {% if user %}
       <h1>Hello, {{user.nickname}}!</h1>
       {% else %}
       <h1>Hello, Insight Fellow!</h1>
       {% endif %}
    </body>
    </html>


The if statements basically checks if the user variable has been passed or not. Now, let’s edit our index function in `app/views.py` to the following:

    def index():
      user = { 'nickname': 'Miguel' } # fake user
      return render_template("index.html", title = 'Home')


