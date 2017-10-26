# Welcome to the CCReact wiki!

The CC React project is a single page example of a listing layout. The purpose of this page is to answer the following questions:

1. - How performant is my solution? Can performance be improved?
2. - How can the front-end be tested?
3. - How can we make sure the page is accessible?
4. - How will this page look on different devices?
5. - How will the page handle large numbers of opportunities?
6. - How will the page handle a small/zero number of opportunities?
7. - How can we build the page so it can be adaptable to change/new features.
8. - How could the project be approached when working as a team?
9. - What are the major risks or challenges associated with the project?
10. - How could the page be more dynamic / engaging?

## 1. - How performant is my solution? Can performance be improved?
The application uses the production build of React, which is minified for performance. At it stands at the moment the data (opportunities) are stored in an Object but the final solution would use an AJAX request to fetch data from an API.

## 2. - How can the front-end be tested?
The front-end should include unit tests for each component, in this case, React favours Jest as testing tool, tests will be part of the application and ideally be implemented before development, following a TDD methodology. End to end test could also be implemented and some visual and manual test should be carried out. Front end test includes testing in different devices and browsers, screen resolutions and systems (PC, Mac...).

## 3. - How can we make sure the page is accessible?
HTML properties for accessibility should be implemented such as alt tags and titles, scalable units would be preferred such as em and rem although there are different trends in this sense. The W3C has an accessibility guideline widely approved that can serve as a checklist to implement all those practises.

## 4. - How will this page look on different devices?
The application uses media queries and can use viewport properties to display slightly different features/functionality, the navigation bar would be an example of it.

## 5. - How will the page handle large numbers of opportunities?
The "infinate scrolling" implementation in the live site is a good solution, and it will be delivering better performance and page load time. Another possible solution would be including pagination.

## 6. - How will the page handle a small/zero number of opportunities?
The application should handle a small number of opportunities and an information message for the "zero opportunities" case. This case would be most likely related to selected filters or searching, therefore, a messages suggesting alternative terms to the search or clearing filters would be required.

## 7. - How can we build the page so it can be adaptable to change/new features.
The application is built by components. Common components are the most reusable pieces in the page, Examples of common components would be a header or footer, search box and filters, warnings, etc. The pages components are of a large nature and are the holders for a full page which includes the common components as well as the functionality of the page itself.

## 8. - How could the project be approached when working as a team?
The nature of components allow different developers to work in different components at the same time, also layout and functionality can be split, some members of the team could focus in the markup and styles while others work in functionality.

## 9. - What are the major risks or challenges associated with the project?
The major challenge is possibly developing an effective search and filtering feature that delivers meaningful results. In the live site the search is looking at text inside each opportunity but there are no related terms or intuitive search applied, for example if I search for _restaurants_, I would expect some intuitive search that returns takeaways, cafes, etc, even if the term _restaurant_ is not in their description.

## 10. - How could the page be more dynamic / engaging?
With infinate scrolling, a sense of monotony and repetition comes into place, the list could have other visual aids to break that monotony. Also featured opportunities, or latest opportunities could have a prominent place or a different design.