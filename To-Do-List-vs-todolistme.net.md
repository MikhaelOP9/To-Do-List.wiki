## Google Chrome - LightHouse score Comparison

### To-Do-List vs TodoListMe
|  | To-Do-List | TodoListMe |
| ------------- | ------------- | ------------- |
| Performance  | 99%  | 44%  |
| Accessibility  | 96%  | 70%  |
| Best Practice  | 100%  | 64%  |
| SEO  | 100%  | 58%  |

### To-Do-List before and after modificiation
| To-Do-List | Avant | Après |
| ------------- | ------------- | ------------- |
| Performance  | 99%  | 99% |
| Accessibility  | 65%  | 96%  |
| Best Practice  | 93%  | 100%  |
| SEO  | 64%  | 100%  |



### LightHouse Tests Conclusion
All the results indicate that our site is more efficient and better optimized than its competitor. However, we must not forget that the competing site has a lot of functionality that our project doesn't have. 

## Performance

### TodoListMe / Today's Tasks :
| TodoListMe | Duration |
| ------------- | ------------- | 
| First Contentful Paint | 2.5 s |
| Speed Index | 5.1 s |
| Largest Contentful Paint | 9.8 s |
| Time to Interactive | 11.0 s |
| Total Blocking Time | 620 ms |
| Cumulative Layout Shift | 0.086 |

Following these results the first text or image is painted after 1.4s and the primary content of the page is visible after 2.5s, it's a good score.

However the CPU idle (which the page's main thread is quiet enough to handle input) is only possible after 6.3s and the max potential first input delay is at 11.0s which shows a rather slow result. The speed index has a result of 5.1s, which indicates that the user only sees the total content of the site after this relatively long time.

It is the same for the time of the interactivity of the site which is 9.1s a time really too long.

However, these results are mainly explained by the use of JQuery (which lengthens processing times) as well as the display of ads and additional functionalities. We can also see the application do not use browser caching, minified JavaScript, combined images using CSS sprites, and scaled images.

### To-Do-List / after modification :

| To-Do-List | Duration |
| ------------- | ------------- | 
| First Contentful Paint | 1.7 s |
| Speed Index | 1.7 s |
| Largest Contentful Paint | 1.7 s |
| Time to Interactive | 1.7 s |
| Total Blocking Time | 0 ms |
| Cumulative Layout Shift | 0.124 |

Following these results we see that our page loads and is fully interactive from 1.7s after its launch.

This is a very good result which is mainly explained because our code is fully optimized vanilla JavaScript.

In addition, the application uses the best practices of CSS HTML as well as JavaScript, such as the use of browser caches, minify JavaScript, minimize request size, or the optimization of the order of styles and scripts.


### Conclusion of performance

To conclude we see that our site is more efficient because good practices are used. However, these results can also be explained because Today's Tasks use JQuery and have many additional features as well as advertising.

## Accessibility

### To-Do-List / after modification :

**🚨 points not validated :**

* Background and foreground colors do not have a sufficient contrast ratio.

**✅ validated points :**

* The page contains a heading, skip link, or landmark region
* Document has a <title> element
* ARIA IDs are unique
* Heading elements appear in a sequentially-descending order
* <html> element has a [lang] attribute
* <html> element has a valid value for its [lang] attribute
* Form elements have associated labels
* Links have a discernible name
* Lists contain only <li> elements and script supporting elements (<script> and <template>).
* List items (li) are contained within ul or ol parent elements
* [user-scalable="no"] is not used in the <meta name="viewport"> element and the [maximum-scale] attribute is not less than 5.

Our site returns a very good accessibility score. We can still improve it by adding labels to our inputs.


### TodoListMe / Today's Tasks :

**🚨 points not validated :**

* Background and foreground colors do not have a sufficient contrast ratio.
* [id] attributes on the page are not unique.
* <frame> or <iframe> elements do not have a title.
* Image elements do not have [alt] attributes.
* Form elements do not have associated labels.
* <html> element does not have a [lang] attribute.

**✅ validated points :**

* The page contains a heading, skip link, or landmark region.
* Document has a <title> element.
* Links have a discernible name.
* Lists contain only li elements and script supporting elements (script and ).
* List items (li) are contained within ul or ol parent elements.
* No element has a [tabindex] value greater than 0.

Today's Tasks have some problem with his accessibility. Mainly the problem of duplicate id but also the <html> without lang attribute. We further see the foreground colors without sufficient contrast, no alt attributes on image elements dans frame without title. We see again the form elements without labels as in on our site.

## Best practice


### To-Do-List / after modification :

**🚨 points not validated :**

* Does not use HTTP/2 for all of its resources.

**✅ validated points :**

* Uses HTTPS
* Links to cross-origin destinations are safe
* Avoids requesting the geolocation permission on page load
* Avoids requesting the notification permission on page load
* Avoids front-end JavaScript libraries with known security vulnerabilities
* Allows users to paste into password fields
* Displays images with correct aspect ratio
* Serves images with appropriate resolution
* Page has the HTML doctype
* Properly defines charset
* Avoids unload event listeners
* Avoids Application Cache
* Detected JavaScript libraries
* Avoids deprecated APIs
* No browser errors logged to the console
* Page has valid source maps

Our good practices are widely applied. However, we see only one point can still be improved. Using HTTP/2 for all resources this does not come from the code but from the server configured.
Today's Tasks

**🚨 points not validated :**

* Does not use HTTPS.
* Does not use HTTP/2 for all of its resources.
* Includes front-end JavaScript libraries with known security vulnerabilities
* Browser errors were logged to the console.

**✅ validated points :**

* Avoids Application Cache.
* Uses passive listeners to improve scrolling performance.
* Avoids document.write().
* Links to cross-origin destinations are safe.
* Avoids requesting the geolocation permission on page load.
* Page has the HTML doctype.
* Detected JavaScript libraries.
* Avoids requesting the notification permission on page load.
* Avoids deprecated APIs.
* Allows users to paste into password fields.
* Displays images with correct aspect ratio.

Like our site, Today's Tasks has good practices overall. However, there are also some problems:

* Using HTTPS/HTTP/2 for all resources this does not come from the code but from the server configured.
* The front-end JavaScript libraries vulnerabilities it's because JQuery is not up to date.
* They have a lot of console errors due for the most part to external API's.

Conclusion of best practices

Overall on the point of good practices our two sites are almost at the same level. It would still be necessary to review the error we encounter in order to correct them.

## SEO

### To-Do-List / after modification :

**🚨 points not validated :**

**✅ validated points :**

* Has a <meta name="viewport"> tag with width or initial-scale
* Document has a <title> element
* Document has a meta description
* Page has successful HTTP status code
* Links have descriptive text
* Links are crawlable
* Page isn’t blocked from indexing
* Document has a valid hreflang
* Document uses legible font sizes 100% legible text
* Document avoids plugins
* Tap targets are sized appropriately 

In its entirety our application respects almost all good SEO practices. The only 2 problems are the not valid robots.txt files and the font size which is considered unreadable on mobile versions mainly.
Today's Tasks

**🚨 points not validated :**

* Does not have a <meta name="viewport"> tag with width or initial-scale.
* Document doesn't use legible font sizes.
* Tap targets are not sized appropriately.
* Image elements do not have [alt] attributes.

**✅ validated points :**

* Document has a <title> element.
* Document has a meta description.
* Page has successful HTTP status code.
* Links have descriptive text.
* Page isn’t blocked from indexing.
* Document has a valid hreflang.
* Document avoids plugins.

Today's Tasks has some SEO problems. First the meta tag viewport is not filled in, then it encounters the same police problem as our site. Finally, the size of their tap targets and the alternative text missing from their images makes the site more difficult for robots to reference.
Conclusion of SEO

As we can see once again, our site is more complete in terms of SEO and we have only a slight problem to resolve unlike our competitor.


## Features

### To-Do-List / after modification :

* Add tasks.
* Remove tasks.
* Sort by active / completed tasks.
* Clear completed tasks.

We have a fairly limited range of features which allow a simple and fluid use of our application.
Today's Tasks

* Add tasks.
* Remove tasks.
* Sort by active / completed tasks.
* Clear completed tasks.
* Printing option.
* Account registration for save list on server.
* Possibility of multiple lists.
* Categorize the lists.
* Multiple sort options.
* Possibility to schedule a task over time.
* Rollback.

Today's Tasks has many features, which can make it more complex to use a simple to do tasks application. However, this also allows more possibilities for the user.
Conclusion of features

Our application is simple and easy to use, however it would be possible to add some interesting features that offers Today's Tasks. The possible functions are simple to add for our application are defined and detailed in the wiki page Possible Features