**Sizing User Stories**

Notes from my conversations with Rosa and sizing of stories outside of those conversations

My Own Poetry: M 
* Overlaps with login authentication
* Needs login error – you must be logged in to access this feature
* What does login success webpage look like?  Different from home page (this could bump it up to an L)?
* Security layers needed to protect poetry from being edited by random people?

Search by Author: M
* Overlaps with Browse by Author Title (used the same sizing criteria)
* Filters need to be built
* Also errors for when nothing is found
* Need to return Unknown for anonymous poetry/images

Sharing: M
* Overlaps with Social Sharing, which we sized at an M
* New layer of email could potentially bump this up to an L, depending on existing layers of email verification to send from the website (if not already built in)

Unlimited Access: XS
* Functionality should already be built in to website based on already established criteria 
* Text of poetry should be accessible to screen readers (see Accessibility)
* Limitation only occurs within the user’s ISP 

Social Sharing: M
* Custom JS might be needed to differentiate between strings with <= 240 characters (Twitter post) and strings with more (truncated).
* Login information/verification needed (with errors).
* Testing needed.

Accessibility: M
* Internal, no extra testing.
* Information Architecture needs to be Accessibility focused from the beginning of development.
* Large amount of work but well known and documented (easy to find solutions).
* Someone should “own” this as part of the team?  

Account Creation via Social or Email: L
* Many layers of verification/errors going on here…
* Account verification for social media sharing. 
* Account verification within poetry website.
* Implementing captcha and email verification could be complicated.

Actions on Poetry Pages: S 
* Overlaps a bit with Social Sharing user story.
* Internal work is XS, login to external social sites bumps to a S.

Browse by Date of Publication: S
* Overlaps with browse by title and author.
* Setup template needed (to input information about poetry/images into database).
* Custom errors.

Browse by Author Title: M
* A lot of work up front with inputting things correctly into the database.
* Comparable to the Accessibility User Story.
* Will have to set up search box and query parameters – what is allowed and what isn’t?  Are we doing a general search bar or dividing the query fields by date, author, title, etc.?

Data Binding: L
* Not only involves building and storing the JSON file but also involves building the app template… also testing.
* Error messages add another layer of stuff to do.
* Somewhat exploratory feature.

Navigation Menu: S
* Build a basic navigation structure that is responsive (using Bootstrap) and test it for the four clicks requirement.

Responsive Design: S
* Standard web best practices should be followed for mobile-first design, some legwork around building the col’s and @media for each size, but nothing too cerebral or unknown.

Search for Poems: L
* Some overlap with other search story, but this one comes with more features.
* What displays when search found – how many searches found display.
* Or does box flex with how many searches returned?
* How to add to favorites?
* Need to throw error if user not logged in.
* How are search parameters built?  Can user just enter word into search bar and then any instance of word or number in title, author, poem content, etc. pulls up?  Does user need to select to search by author in order to search by author at all?
* Are promises needed?  Based on how we host JSON file (does it come with app or do we use GET/POST)?
* Also how does sort of results work?  JS needs to be built into different buttons? (Sort by date (earliest) or (latest)).
* This could turn into a central feature of the website/app.

Standard Formatting Template: M
* Setting standard to follow is easy but documentation creation bumps it to an M.

Web Form Design: L if development considered (went with this option) – M if not
* Does post go into database automatically or does post need to be approved by admin?  If approval needed, how does the information get from web form to admin (email formatting needed)?
* Custom errors may be needed along with specific instructions for each field.
* Security layers to prevent spamming.
* Lots of testing!
* Information retention feature – how does this work??
