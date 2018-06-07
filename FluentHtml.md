# FluentHtml

Find an introduction to using FluentHtml in these blog posts:

* [MvcFluentHtml – Fluent HTML Interface For MS MVC](http://lunaverse.wordpress.com/2008/11/24/mvcfluenthtml-fluent-html-interface-for-ms-mvc)
* [Editing a Variable Length List Of Items With MvcContrib.FluentHtml – Take 2](http://lunaverse.wordpress.com/2009/01/13/editing-a-variable-length-list-of-items-with-mvccontribfluenthtml-take-2)
* [Eliminate Magic Strings In Javascript With MvcContrib.FluentHtml](http://lunaverse.wordpress.com/2009/02/05/eliminate-magic-strings-in-javascript-with-mvccontribfluenthtml)

Also, MvcContrib.Samples.UI illustrates the basic usage of FluentHtml,

TIP: Be sure to include MvcContrib.FluentHtml.xml in the same folder with the DLL.  FluentHtml is pretty well covered with XML comments, which show up in Intellisense.

TIP: Make sure to add the following key to your Web.config file.  Otherwise you must add an import directive to every view in which you use FluentHtml.

```xml
    <system.web>
        <pages>
	    <namespaces>
	        <add namespace="MvcContrib.FluentHtml"/>
```

_More complete documentation is coming never_