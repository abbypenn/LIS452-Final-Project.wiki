Welcome to the LIS452-Final-Project wiki!

Abby Pennington
LIS452: Final Project

# **Midpoint Check In**
Deliverables:
The research and bibliography portion of the project will focus on the history, functionality, developer accessibility, and most suitable application of the two frameworks.

outline of the essay
at least three annotated bibliographic citations that will be cited in the essay
a detailed description of the web application.

_Great open source software almost always comes about because one or more clever developers had a problem to solve and no viable or cost effective solution available._
--Nigel George, Mastering Django: Core

# **DJANGO**
## **History of Django**

Django is a web development tool well-suited for creating “content” sites such as Amazon.com, but is equally suitable for creating any type of website (George xxxiv). Django was developed by Adrian Holovaty and Simon Willison in 2003, and released as open source software with the contributions of Jacob Kaplan-Moss in 2005(George xxxiv). It was created in response to increasingly complex website design at a time when each web page had to be written and revised manually (George xxxiii). 

The impetus for the development Django is multifold. As mentioned above, programmers needed a more efficient method of creating and revising websites. This issue was addressed by the work of NCSA (the National Center for Supercomputing) which created the first graphical browser that let the “Web Server spawn external programs that could dynamically generate HTML” (George xxxiii). This protocol is called the Common Gateway Interface (CGI). CGI enables web developers to design dynamic websites--complex functionality, more easily revised, more engaging for users, and more discoverable-- that work with web pages as “resource generated on demand” rather than page by page as was necessary before (“Static vs. Dynamic Websites”; George xxxiii). 
It is due to the complexities of CGI that PHP/FI (Personal Home Page/Forms Interpreter) emerged as a tool for simplifying the web development process (George xxxiii; Wikipedia). However, PHP is not without problems, not the least of which are that “its ease of use encourages sloppy, repetitive, ill-conceived code” and its security vulnerabilities (George xxxiv). 

These shortcomings were the impetus for the creation of Django. At the time of its development, Holovaty and Willison were working as part of the Web development team at the Lawrence Journal-World newspaper (George xxxiv).  The chaotic environment of news cycle demanded quick turnaround for website enhancements and revisions. In response, Holovaty and Willison developed Django (named after the jazz guitarist Django Reinhardt) (George xxxiii). The features that made Django so useful in the intense environment of the news world, make it well-suited to “content” sites such as cragslist.org that “offer dynamic, database-driven information” (George xxxiii). 

## **Django:Functionality/Feature Overview**

George notes that another important aspect of Django’s history is it’s origins in “real-world code, rather than being an academic exercise or commercial product” and narrow focus on real-world web development issues (xxxv). As a result, Django enables developers to create “deep, dynamic, interesting sites in an extremely short time,” and includes features such as:

* High-level abstractions of common web development patterns
* Shortcuts for frequent programming tasks, and 
* Clear conventions on how to solve problems 
(George (xxxv). 

According to the Django website, the benefits of using the Web application include short “concept to launch” time, low hassle Web development, in a free, open source development environment. Django provides the core tools for Web development, including:
* User authentication
* Content administration
* Site maps
* Rss feeds
* Object-relational mapper (for database layout description)
* Data-model syntax (for representing models)
* Scalable 

## **Django: Suitable Applications **

Web applications for everything from content heavy websites to simple web pages.
Will provide types of websites and functionality that Flask is best suited for. 

## **Django: Accessibility to New Users**

“With Django, you can take Web applications from concept to launch in a matter of hours. Django takes care of much of the hassle of Web development, so you can focus on writing your app without needing to reinvent the wheel. It’s free and open source.” 
So far, I haven’t been able to get a website up and running with Django. Part of the problem is that the two books and the two websites that I’ve been relying on for tutorials are out of date and don’t reflect the latest versions of Python or Django. 

# **FLASK**
## **History of Flask**

Flask is a Web development tool that is referred to as a “micro framework” because it does not rely on “particular tools and libraries (Wikipedia) and is accessible to the learning user (Grinberg). It was developed by Armin Ronacher in 2004 of Pocoo, an international group of Python programmers. Pocoo built the foundation upon which Flask is based, Werkzeug Web Server Gateway Interface (WSGI) (an “interface between web servers and web applications or frameworks for the Python programming language”)  and the Jinja2 template engine (“provides Python-like expressions while ensuring that the templates are evaluated in a sandbox”) (Wikipedia). 

## **Flask: Functionality Overview**

As mentioned, Flask is a mirco or small framework. Part of it’s power is derived from its extensibility atop a strong foundation of tools (Grinberg). For instance, services such as native support for accessing databases, “validating web forms, authenticating users, or other high-level tasks” (Grinberg) are met by “hooks to customize its behavior” (Ronacher). Users can add the most suitable extensions, thereby creating for a given project, a “lean stack that has no bloat and does exactly what you need” (Grinberg). 
 	
Due to the simplicity of developing Flask code, it is a suitable tool for startups which need to move from concept to product in a short time (Copperwaite, Leifer). Further, Flask has a robust set of libraries for facilitating the design of the most common development task, including:
* URL routing that makes it easy to map URLs to your code
* Template rendering with Jinja2, one of the most powerful Python template engines
* Session management and securing cookies
* HTTP request parsing and flexible response handling
* Interactive web-based debugger
* Easy-to-use, flexible application configuration management
(Copperwaite, Leifer)

## **Flask: Suitable Applications **

Will provide types of websites and functionality that Flask is best suited for. 
Flask: Accessibility to New Users
DuPlain explains that Flask provides “clear, simple interfaces packed with useful documentation.” While maintaining that Flask is fun to develop code with, it call also be challenging when working on large applications (DuPlain). 
So far, Flask is easier to install and use than Django. 

# **WEBSITE DESCRIPTION**

	The website that I will develop using either Django or Flask will be a reference site for Regex learners. It’s unlikely that I’ll be able to put together a complete set of contents, but I’ll work toward creating the basic functionality. The site will have explanations of each Regex command, examples showing how commands and their parameters are used, sample code with text showing what characters are selected for a given query, and explanations of common error messages. 


# **Annotated Bibliography**

_Please note that Wikipedia was used as a source for some minor details for this early version of the paper and in most cases these works not be counted as one of the 12 articles required for the bibliography._

“Django at a Glance.” Django. docs.djangoproject.com/en/1.11/intro/overview/. Accessed 25 Apr. 2017.
DuPlain, Ron. Instant Flask Web Development. Packt Publishing. 26 Aug. 2013. proquest.safaribooksonline.com.proxy2.library.illinois.edu/book/web-design-and-development/9781783983360. Accessed 15 Apr. 2017.

A comprehensive guide with instructions on how to install Flask, create a simple website, route URLs, work with databases and records, design and work with templates, and work with user input. The table of contents contains notes about which chapters are appropriate for “simple,” “intermediate”, and “advanced” users. 

“Flask” Wikipedia. 20 Jan. 2017.  en.wikipedia.org/wiki/Flask_(web_framework). Accessed 27 Apr. 2017.
George, Nigel. Mastering Django: Core. GNW Independent Publishing. 2016.

A comprehensive guide to Django with installation instructions, basic instructions on how to create a simple website, develop templates, perform database queries, work with URLs, and create more complex websites. Appropriate for the experienced programmer. 

Grinberg, Miguel. Flask Web Development. O’Reilly. 2014.

A guide with installation instructions, basic instructions on how to create a simple website, an overview of application structures, example Web applications, and instructions for how to deploy websites. Appropriate for users with some Python experience. 

“Jinja (Template Engine)” Wikipedia. 21 Apr. 2017.  en.wikipedia.org/wiki/Jinja_(template_engine). Accessed 27 Apr. 2017.

Matt Copperwaite. Charles Leifer. Learning Flask Framework. Packt Publishing. 26 Nov. 2015. proquest.safaribooksonline.com.proxy2.library.illinois.edu/book/web-design-and-development/9781783983360. Accessed 10 Apr. 2017.

“PHP.” Wikipedia. 27 Apr. 2017. en.wikipedia.org/wiki/PHP#History. Accessed 27 Apr. 2017.
“Static Vs Dynamic websites – what’s the difference?.” 22 Feb. 2016. EDInteractive. edinteractive.co.uk/static-vs-dynamic-websites-difference/. Accessed 24 Apr. 2017.

“Web Server Gateway Interface.” Wikipedia. 6 Apr. 2017.  en.wikipedia.org/wiki/Web_Server_Gateway_Interface. Accessed 27 Apr. 2017.



 
