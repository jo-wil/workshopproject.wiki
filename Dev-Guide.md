The libraries I used in development are:

web.py - this is the server library, www.webpy.org  
sqlite - the database library, www.sqlite.org  
purecss - this is the css library, www.purecss.io  
jquery - general javascript library, www.jquery.com   
mathjax - javascript library that creates the math display in the browser www.mathjax.org

I will now go through each file explaining what it does:  
(PLEASE LOOK AT THE SOURCE TO FIND OUT HOW THESE ARE DONE)

server.py - the main file for the server side of the program, uses a REST design provided by web.py

database.py - provides the interface to the sqlite database, simple implementation allowing for the abstraction of selecting and inserting

worksheet.py - generates the pdf for the user to view, calls pdflatex worksheet using the subprocess module

templates/index.html - basic html page for the site, since most of the content is created by js this file is small and uninteresting

templates/admin.html - runs the ability to insert problems in the database from the web

static/styles/style.css - a few css rules to help out 

static/scripts/script.js - this is the file that drives the entire front-end experience, it creates all the content an allows the user to interact with the page, its design is each column is an object and each of these has an interal listener object. If you want to make changes to the font-end experience, they will go in this file.

Descriptions of the inner workings of these files can be found in the comments.

