# Webui specification

The exporter needs a better UI. Mainly because there are
so many options that I can offer and make the tool
extremely useful for everyone. If I put all the features
in the terminal version it becomes hard to use for two reasons. 

1. It is difficult to discover features in a command line
program. 
2. During export, which is not a frequently used task, 
the user really is not interested in learning
new stuff -- he just wants to get what he wants, real quick.

Hence, to increase discoverability and decrease the learning curve,
I will design the webui. (I had planned to make a GUI app, but then
changed my mind because XCode download was taking too
long.)

Of course, if the user wants just a super quick complete 
export, he can still run:

    $ python ibook_highlights_exporter.py

... and then collect his quotes from `output.html.`

But if his requirements are more refined than that,
then he can use the webui.

## Rules

1. The webui can be started with `python index.py`
2. The webui shows how many books have quotes
3. The webui shows which books have quotes
4. The webui shows covers of books
5. The webui shows number of quotes in each book
6. The webui shows number of quotes in all books
7. The webui offers custom stylesheets
8. The webui offers exports in TEXT, HTML and PDF
9. The webui allows direct emailing of highlights (for all, or for some books)
10. The webui allows direct uploading to pastebin 

## Architecture

coming soon.
