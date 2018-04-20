Sizing User Stories

This week, Laura and I each formed an estimated t-shirt size (XS, S, M, L, XL) guess for each user story, and then compared and discussed them. The sizes are noted on the user stories in the GitHub wiki, but I took some notes from the discussion as well. 

**Social Sharing: Medium**
* The minimum character limit varies between sites and would need custom JavaScript
* Login information/verification needs to be built it
* Check everything is working (especially true for external – extra layer of testing)

**Accessibility: Medium**
* Internal, no extra testing
* Has to be included from the beginning, architecturally
* Amount of work is large, but scope is known
* Someone should “own” this as part of the team
* Continuously busy

**Account Creation via Social or Email: Large**
* A lot of developer work
* Account verification for social
* Account within site
* Password verification and change
* Implementing captcha and email verification are quite complicated

**Actions on Poetry Pages: Small (maybe X-Small)**
* Overlaps a bit with Social Sharing user story
* Internal work is XS, login to external social sites bumps to a S

**Browse by Date of Publication: Small**
* Overlaps with browse by title and author
* Internal work
* There is an open ended testing question that could be more work
* Error returning issue

**Browse Poetry by Author or Title: Small**
* Similar to above

**Data binding: Large**
* Building an initial structure, calling appropriately
* Error messages
* User testing
* Could be unknown issues

**Navigation: Small **
* Responsive nav menu with bootstrap
* Up front planning integrated with several other user stories
* A known quantity

**Responsive: X-Small-Small**
* Mobile first design
* Some legwork around building
* Picture size is also in the data template requirement

**Search for poems: X-Large**
* User name and password to store favorites - overlaps with Account Creation, above
* Takes the site in a whole new direction
* Search function implementation 

**Standard Formatting: Medium**
* All of the documentation is a lot of work
* Majority of this work is planning 
* Implementation not huge

**Web Form Design: Medium**
* Spam control security
* Errors
