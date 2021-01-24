## Comparaison des scores Google Chrome - LightHouse

### To-Do-List vs TodoListMe
|  | To-Do-List | TodoListMe |
| ------------- | ------------- | ------------- |
| Performance  | 99%  | 44%  |
| Accessibility  | 100%  | 70%  |
| Best Practice  | 100%  | 64%  |
| SEO  | 100%  | 58%  |

### To-Do-List avant et après modificiation
| To-Do-List | Avant | Après |
| ------------- | ------------- | ------------- |
| Performance  | 99%  | 99% |
| Accessibility  | 65%  | 100%  |
| Best Practice  | 93%  | 100%  |
| SEO  | 64%  | 100%  |



### Conclusion des tests LightHouse
Tous les résultats indiquent que notre site est plus efficace et mieux optimisé que son concurrent. Cependant, il ne faut pas oublier que le site concurrent a beaucoup de fonctionnalités que notre projet n'a pas.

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

Suite à ces résultats, on peut se rendre compte que le contenu principal de la page est visible après 2,5s, c'est un bon score.

Cependant, le délai potentiel maximal de la première entrée est à 11s, ce qui montre un résultat plutôt lent. 
L'indice de vitesse a un résultat de 5,1 s, ce qui indique que l'utilisateur ne voit le contenu total du site qu'après un temps relativement long.

Il en est de même pour le temps d'interactivité du site qui est de 11s, ce qui est vraiment trop long.

Cependant, ces résultats s'expliquent principalement par l'utilisation de JQuery (qui allonge les temps de traitement) ainsi que par l'affichage d'annonces et de fonctionnalités supplémentaires. Nous pouvons également voir que l'application n'utilise pas la mise en cache du navigateur, le JavaScript minifié, les images combinées à l'aide de sprites CSS et les images mises à l'échelle.

### To-Do-List / après modification :

| To-Do-List | Duration |
| ------------- | ------------- | 
| First Contentful Paint | 1.7 s |
| Speed Index | 1.7 s |
| Largest Contentful Paint | 1.7 s |
| Time to Interactive | 1.7 s |
| Total Blocking Time | 0 ms |
| Cumulative Layout Shift | 0.124 |

Suite à ces résultats, nous voyons que notre page se charge et est entièrement interactive 1.7s après son lancement.

C'est un très bon résultat qui s'explique principalement parce que notre code est entièrement optimisé en JavaScript vanilla.

De plus, l'application utilise les meilleures pratiques de CSS HTML ainsi que de JavaScript, telles que l'utilisation de caches de navigateur, le JavaScript minifié,la taille de requête minimisée ou l'optimisation de l'ordre des styles et des scripts.


### Conclusion sur les performances

Pour conclure, nous voyons que notre site est plus efficace car de bonnes pratiques sont utilisées. Cependant, ces résultats peuvent également s'expliquer car Today's Tasks utilise JQuery et dispose de nombreuses fonctionnalités supplémentaires ainsi que de la publicité.

## Accessibilité

### To-Do-List / après modification :

**🚨 points non validé :**

* Background and foreground colors do not have a sufficient contrast ratio.

**✅ points validé :**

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

Notre site renvoie un très bon score d'accessibilité. Nous pouvons encore l'améliorer en ajoutant des étiquettes à nos entrées.


### TodoListMe / Today's Tasks :

**🚨 points non validé :**

* Background and foreground colors do not have a sufficient contrast ratio.
* [id] attributes on the page are not unique.
* <frame> or <iframe> elements do not have a title.
* Image elements do not have [alt] attributes.
* Form elements do not have associated labels.
* <html> element does not have a [lang] attribute.

**✅ points validé :**

* The page contains a heading, skip link, or landmark region.
* Document has a <title> element.
* Links have a discernible name.
* Lists contain only li elements and script supporting elements (script and ).
* List items (li) are contained within ul or ol parent elements.
* No element has a [tabindex] value greater than 0.

Today's Tasks a quelques problèmes d'accessibilité. Principalement le problème de duplicate id mais aussi le <html> manquement d'attribut lang. Nous voyons en outre un problème de contraste insuffisant pour les couleurs de premier plan. Il manque l'attribut alt sur les éléments d'image et frame sans titre. 

## Best practice


### To-Do-List / après modification :

**✅ points validé :**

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

Nos bonnes pratiques sont largement appliquées. Cependant, nous voyons qu'un point peut encore être amélioré. L'utilisation de HTTP/2 pour toutes les ressources. Cela ne vient pas du code mais du serveur configuré.

### TodoListMe / Today's Tasks :

**🚨 points non validé :**

* Does not use HTTPS.
* Does not use HTTP/2 for all of its resources.
* Includes front-end JavaScript libraries with known security vulnerabilities
* Browser errors were logged to the console.

**✅ points validé :**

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

Tout comme notre site, Today's Tasks a globalement de bonnes pratiques. Cependant, il y a aussi quelques problèmes:

* Using HTTPS/HTTP/2 for all resources this does not come from the code but from the server configured.
* The front-end JavaScript libraries vulnerabilities it's because JQuery is not up to date.
* They have a lot of console errors due for the most part to external API's.

Conclusion des bonnes pratiques

Globalement sur le point des bonnes pratiques nos deux sites sont quasiment au même niveau. 
Il serait nécessaire de revoir les erreurs que nous avons rencontré afin de les corriger.

## SEO

### To-Do-List / après modification :

**✅ points validé :**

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

Dans son intégralité, notre application respecte presque toutes les bonnes pratiques SEO. Les 2 seuls problèmes sont les fichiers robots.txt non valides et la taille de la police qui est considérée comme illisible sur les versions mobiles.

### TodoListMe / Today's Tasks :

**🚨 points non validé :**

* Does not have a <meta name="viewport"> tag with width or initial-scale.
* Document doesn't use legible font sizes.
* Tap targets are not sized appropriately.
* Image elements do not have [alt] attributes.

**✅ points validé :**

* Document has a <title> element.
* Document has a meta description.
* Page has successful HTTP status code.
* Links have descriptive text.
* Page isn’t blocked from indexing.
* Document has a valid hreflang.
* Document avoids plugins.

Today's Tasks a quelques problèmes de référencement. Tout d'abord, la fenêtre d'affichage des balises meta n'est pas remplie, puis elle rencontre le même problème de police que notre site. Enfin, la taille des cibles tactiles et le texte alternatif absent des images rendent le site plus difficile à référencer pour les robots.
**Conclusion du référencement**
Comme on peut le voir une fois de plus, notre site est plus complet en termes de référencement et nous n'avons qu'un léger problème à résoudre contrairement à notre concurrent.


## Fonctionnalités

### To-Do-List / après modification :

* Add tasks.
* Remove tasks.
* Sort by active / completed tasks.
* Clear completed tasks.

Nous avons une gamme assez limitée de fonctionnalités qui permettent une utilisation simple et fluide de notre application.

### TodoListMe / Today's Tasks :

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

Today's Tasks a de nombreuses fonctionnalités, ce qui peut rendre son utilisation plus complexe. 
Cependant, cela permet également plus de possibilités pour l'utilisateur.

**Conclusion des fonctionnalités**

Notre application est simple et facile à utiliser, cependant il serait possible d'ajouter quelques fonctionnalités intéressantes qu'offre Today's Tasks.