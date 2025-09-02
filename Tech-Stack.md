# Intro
The library system stack is based around Django, a well-established web framework. Django is the basis for our database connecting, our templating, and general code structure.
Philosophically, we try to keep our dependencies limited, to allow for a relatively simple stack.

# Frontend/UI
Our frontend is not separate, but rather based on templates that are rendered server side. Templates are based on a base-template (mostly base.html). 
We use django-components as a framework to structure our application into smaller components. This mostly allows for more dynamic and flexible templating. Fundamentally, it is still based on Django templating though.

## UX library
We use Tailwind, in combination with Daisy UI for the visual part of the frontend-code. They were chosen because they are modern, lightweight and don't really depend on scripting. 

## On Modals and Interactivity
Sometimes simple templating doesn't suffice. For most of these cases we employ HTMX to allow re-rendering of parts of the page (on the server) without having to write any javascript scripting. This means for instance that a small form can pop up on a page if an edit button is pressed, and when saving in the popup the page could automatically refresh.
We use this to get the system to feel more modern, while fundamentally being simple. 

# Postgresql
We use Postgresql as our database. We picked this one because its free, open-source and an industry standard. 
Generally, we have Django write our database queries, writing only simple python code. However, if requirements (performance or otherwise) require raw sql, we do not principally forbid the usage of this. As an example, our membership & lending statistics are raw sql queries, and the search feature also has parts that are raw sql. 

# Deployment
The site is primarily deployed onto a virtual machine. This VM runs the site, as well as a development copy.  It uses Caddy as its reverse proxy.