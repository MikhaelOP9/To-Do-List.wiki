## Google Chrome - LightHouse score Comparison

### TodoListMe / Today's Tasks :
* Performance : 44/100
* Accessibility : 70/100
* Best Practice : 64/100
* SEO : 58/100

### To-Do-List / before modification :
* Performance : 99/100
* Accessibility : 65/100
* Best Practice : 93/100
* SEO : 64/100

### To-Do-List / after modification :
* Performance : 99/100
* Accessibility : 96/100
* Best Practice : 100/100
* SEO : 100/100

### LightHouse Tests Conclusion
All the results indicate that our site is more efficient and better optimized than its competitor. However, we must not forget that the competing site has a lot of functionality that we our project does not have. 

## Performance

### TodoListMe / Today's Tasks :

* First Contentful Paint 2.5 s
* Speed Index 5.1 s
* Largest Contentful Paint 9.8 s
* Time to Interactive 11.0 s
* Total Blocking Time 620 ms
* Cumulative Layout Shift 0.086

Following these results the first text or image is painted after 1.4s and the primary content of the page is visible after 2.5s, it's a good score.

However the CPU idle (which the page's main thread is quiet enough to handle input) is only possible after 6.3s and the max potential first input delay is at 11.0s which shows a rather slow result. The speed index has a result of 5.1s, which indicates that the user only sees the total content of the site after this relatively long time.

It is the same for the time of the interactivity of the site which is 9.1s a time really too long.

However, these results are mainly explained by the use of JQuery (which lengthens processing times) as well as the display of ads and additional functionalities. We can also see the application do not use browser caching, minified JavaScript, combined images using CSS sprites, and scaled images.

### To-Do-List / after modification :

* First Contentful Paint 1.7 s
* Speed Index 1.7 s
* Largest Contentful Paint 1.7 s
* Time to Interactive 1.7 s
* Total Blocking Time 0 ms
* Cumulative Layout Shift 0.124

Following these results we see that our page loads and is fully interactive from 1.7s after its launch.

This is a very good result which is mainly explained because our code is fully optimized vanilla JavaScript.

In addition, the application uses the best practices of CSS HTML as well as JavaScript, such as the use of browser caches, minify JavaScript, minimize request size, or the optimization of the order of styles and scripts.


### Conclusion of performance

To conclude we see that our site is more efficient because good practices are used. However, these results can also be explained because Today's Tasks use JQuery and have many additional features as well as advertising.

## Accessibility

### To-Do-List / after modification :

🚨 points not validated :

*     Form elements do not have associated labels.

✅ validated points :

*     The page contains a heading, skip link, or landmark region.
*     Background and foreground colors have a sufficient contrast ratio.
*     Document has a <title> element.
*     <html> element has a [lang] attribute.
*     <html> element has a valid value for its [lang] attribute.
*     [user-scalable="no"] is not used in the <meta name="viewport"> element and the [maximum-scale] attribute is not less than 5.

Our site returns a very good accessibility score. We can still improve it by adding labels to our inputs.


### TodoListMe / Today's Tasks :

🚨 points not validated :

*     Background and foreground colors do not have a sufficient contrast ratio.
*     [id] attributes on the page are not unique.
*     <frame> or <iframe> elements do not have a title.
*     Image elements do not have [alt] attributes.
*     Form elements do not have associated labels.
*     <html> element does not have a [lang] attribute.

✅ validated points :

*     The page contains a heading, skip link, or landmark region.
*     Document has a <title> element.
*     Links have a discernible name.
*     Lists contain only <li> elements and script supporting elements (<script> and ).
*     List items (<li>) are contained within <ul> or <ol> parent elements.
*     No element has a [tabindex] value greater than 0.

Today's Tasks have some problem with his accessibility. Mainly the problem of duplicate id but also the <html> without lang attribute. We further see the foreground colors without sufficient contrast, no alt attributes on image elements dans frame without title. We see again the form elements without labels as in on our site.

## Best practice
## SEO
