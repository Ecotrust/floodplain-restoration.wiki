# Updating the BBN settings via the Admin

This process is still in the early stages of development.
The first step is gathering node data in a custom view to pass to a custom template in the admin, but keeping as much 'admin' functionality as possible.

This resulted in the 'bif' branch. To better understand what I did to plug into the admin workflow, see this article:
[Customising the Django Admin](http://lonelycode.com/2009/05/28/customising-the-django-admin/) 

Other potentially, though ultimately less helpful sites:
* [Creating Custom Admin Views](http://books.gigatux.nl/mirror/django/final/ch18lev1sec2.html)
* [How to extend the Django admin site with custom views](https://www.stavros.io/posts/how-to-extend-the-django-admin-site-with-custom/)

Note: This will only work if I'm able to stuff the data I need into the 'extra context', pass it through the Django-admin pipe, and populate the custom template with that context. If it gets lost in the plumbing, I'm hosed.