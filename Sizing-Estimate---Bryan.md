Sizing User Stories

Though I was part of the collaborative effort to discuss sizing via a videoconference with Rosa and Laura (where we also assigned tasks), I was late to creating a page in the wiki with my thoughts. 

**Social Sharing: Medium**
* Login information/verification needs to be built in
* Using Auth0, or many of the APIs built-into products like Facebook, this shouldn't be terribly difficult.

**Accessibility: Medium**
* If included from beginning, not a terribly difficult or "extra" task.
* Could be assigned to a team specialist.
* Special attention needs to be paid when designing forms, inputs, etc.

**Account Creation via Social or Email: Medium**
* Would probably want to use Auth0
* Requires setting up Auth0 account, would need team member to learn how to implement.
* Once we had it working in our back-end, it would be done and possible to re-use component.
* Using 3rd party solution like Auth0 should make things easy for our dev team.

**Actions on Poetry Pages: Small (maybe X-Small)**
* Overlaps a bit with Social Sharing user story
* Depends upon how many actions we decide to offer in end...
* Once social login is built, sharing shouldn't be difficult.
* Will probably need ability to keep track of users favorites, submissions, etc, in database.

**Browse by Date of Publication: Small**
* Overlaps with browse by title and author
* Should be able to sort via JSON properties...
* If poems are stored as an array of objects, should be possible to use built-in sort.
* Once solution is found regarding data structure, next issue will be solved too...

**Browse Poetry by Author or Title: Small**
* Basically the same issue as above... figure out how best to store data for each poem.
* Using a JSON format, we should be able to store dates/authors/etc as different key/value pairs.

**Data binding: Large**
* Necessary to plan properly and structure the data appropriately (JSON? Array of objects?)
* Using a framework like Vue, binding our data to our view/template layer should be fairly straightforward.
* Additionally, binding elements of the UI to methods like getters/setters/mutators, etc, should be easy.
* Depending upon need for scaling, the solutions available could be simple or involve a more complex back-end.

**Navigation: Small**
* Responsive nav menu with bootstrap
* Up front planning integrated with several other user stories
* Quick implementation.

**Responsive: X-Small-Small**
* Mobile first design... if using bootstrap for nav, might as well extend to rest of UI.
* Will need to find way to screen for appropriate picture upload size, and optimize uploaded photos.
* Will require testing across multiple devices.

**Search for poems: Large**
* Again, depending on how we structure data, this could be somewhat easy...
* For instance, in ES6, you could use something like an Array.filter() method to return the 'filtered' results.
* Will depend upon the complexity of the back-end, but I'd probably take this down from XL to L.

**Standard Formatting: Medium**
* Documenting a style-guide, need consensus and to work with design team.
* Majority of this work is planning 

**Web Form Design: Medium**
* Spam control security
* Error catching / making sure valid password.
* Again, a framework like Vue and 3rd party solutions could help here.