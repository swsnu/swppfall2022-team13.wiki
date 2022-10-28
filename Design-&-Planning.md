<h2>Design and Planning Document</h2>
<p>JungJung DangDang (JJDD)
Design and Planning Document
10/26/2022, version 1.0</p>
<p><strong>Document Revision History</strong></p>
<pre><code>        Rev. 1.0 2022-10-29 - initial version
</code></pre>
<h1><strong>System Architecture</strong></h1>
<h3><strong>FrontEnd and BackEnd</strong></h3>
<p><img src="https://s3-us-west-2.amazonaws.com/secure.notion-static.com/949e6694-841e-4865-883b-6a6f46b13821/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-10-27_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_11.59.27.png" alt="스크린샷 2022-10-27 오전 11.59.27.png"></p>
<ul>
<li>Frontend
<ul>
<li>React.ts: frontend library</li>
<li>Redux: state management</li>
</ul>
</li>
<li>Backend
<ul>
<li>Django</li>
<li>SQLite3</li>
</ul>
</li>
</ul>
<h3><strong>MVC Architecture Pattern</strong></h3>
<p>To be implemented</p>
<h1>FrontEnd Implementation</h1>
<h3>View</h3>
<p>Title Bar</p>
<ul>
<li>Always contains logo and information, click ‘logo’ → redirect to main page</li>
<li>Always visible except for Login Page</li>
</ul>
<p>Menu Bar</p>
<ul>
<li>User can navigate through buttons</li>
<li>Always visible except for Login Page</li>
<li>User can click ‘quora’ -&gt; redirect to the quora page</li>
<li>User can click ‘profile’ -&gt; redirect to their user detail page</li>
<li>User can click ‘petition’ -&gt; redirect to the petition list page</li>
<li>User can click ‘VS-Survey’ -&gt; redirect to the survey list page</li>
<li>User can click ‘news’ -&gt; redirect to the news list page</li>
</ul>
<p>Main Page Carousel</p>
<ul>
<li>like Bing Bing turning Carousel</li>
</ul>
<p>Login page (/login)</p>
<ul>
<li>Users can log in with a username and password</li>
<li>They will be redirected to ‘Main page’ after logging in</li>
<li>User can click ‘signup’ → redirect to signup page</li>
</ul>
<p>Sign up page (/signup)</p>
<ul>
<li>Form for users signing-up (name, password, politician)</li>
<li>They will be redirected to the login page after signing up</li>
</ul>
<p>Profile Page (/user/:id)</p>
<ul>
<li>User can see their profile detail page</li>
<li>User can change passwords / delete account</li>
</ul>
<p>Main page(/main)</p>
<ul>
<li>Show buttons and carousel</li>
<li>If the user clicks ‘User Page Button’, the page is redirected to the user page.</li>
<li>If the user clicks ‘Survey Button’, the page is redirected to the survey page.</li>
<li>If the user clicks ‘Politician Page Button’, the page is redirected to the politician page.</li>
<li>If the user clicks ‘News Page Button’, the page is redirected to the news page.</li>
<li>If the user clicks ‘News curation image component’ in the carousel, the page is redirected to the news detail page.</li>
<li>If the user clicks ‘Survey image component’ in the carousel, the page is redirected to the survey detail page.</li>
</ul>
<p>News List Page (/news)</p>
<ul>
<li>It can be accessed by pressing button at Navbar</li>
<li>User can see the list of crawled news</li>
<li>User can click each news → redirect to news detail page</li>
</ul>
<p>News Detail Page (/news/:id)</p>
<ul>
<li>User can see the detailed view of news title they clicked on</li>
<li>It can be accessed either from News List Page or from Main Page Carousel.</li>
</ul>
<p>Petition List Page (/petition)</p>
<ul>
<li>It can be accessed by pressing button at Navbar</li>
<li>User can see the list of petitions created</li>
<li>User can click each petition → redirect to petition detail page</li>
</ul>
<p>Petition Create Page (/petition/create)</p>
<ul>
<li>It can be accessed by pressing create button</li>
<li>User can create petition</li>
</ul>
<p>Petition Edit Page (/petition/edit)</p>
<ul>
<li>It can be accessed by the creator of petitoin by pressing edit button from Petition Detail Page</li>
<li>User can edit petition</li>
</ul>
<p>Petition Detail Page (/petition/:id)</p>
<ul>
<li>User can see the detailed view of petition title they clicked on</li>
<li>It can be accessed either from Petition List Page or from Main Page Carousel.</li>
<li>User can express their opinions by pressing ‘공감’ buttons → count increases</li>
</ul>
<p>Survey List Page (/survey)</p>
<ul>
<li>It can be accessed by pressing button at Navbar</li>
<li>User can see the list of Sruveys created</li>
<li>User can click each survey → redirect to survey detail page</li>
</ul>
<p>Survey Create Page (/survey/create)</p>
<ul>
<li>It can be accessed by pressing create button</li>
<li>User can create VS vote survey</li>
</ul>
<p>Survey Detail Page (/survey/:id)</p>
<ul>
<li>User can see the detailed view of surveys title they clicked on</li>
<li>It can be accessed either from Suvey List Page or from Main Page Carousel.</li>
<li>User can express their opinions by pressing buttons at each VS</li>
</ul>
<p>Quora List Page (/quora)</p>
<ul>
<li>It can be accessed by pressing button at Navbar</li>
<li>User can see the list of Quoras opened</li>
<li>User can click each quora → redirect to survey detail page</li>
<li>Politician user can click create quora → redirect to quora create page</li>
</ul>
<p>Quora Create Page (/quora/create)</p>
<ul>
<li>It can be accessed by Politician user pressing create button</li>
<li>Politician User can open his quora</li>
</ul>
<p>Quora Detail Page (/quora/:id)</p>
<ul>
<li>User can see the detailed view of quoras title they clicked on</li>
<li>It can be accessed either from Quora List Page or from Main Page Carousel.</li>
<li>Politician user can close quora through close button</li>
</ul>
<p>Politician List Page (/politician/)</p>
<ul>
<li>User can see the list of politicians</li>
<li>Click on politicians to navigate to detail</li>
</ul>
<p>Politician Detail Page (/politician/:id)</p>
<ul>
<li>User can see the detailed view of politicians they clicked on</li>
<li>It can be accessed either from Politician List Page or from Main Page.</li>
</ul>
<h1>BackEnd Implementation</h1>
<h3>API</h3>


Description | API endpoint | GET | POST | PUT | DELETE
-- | -- | -- | -- | -- | --
Sign up | /api/signup/ |   | O |   |  
Sign in | /api/signin/ |   | O |   |  
Sign out | /api/signout/ | O |   |   |  
User Profile | /api/user/int:id/ | O |   | O | O
Get news list | /api/news/ | O |   |   |  
Get detail news | /api/news/int:id/ | O |   |   | O
Get quora list | /api/quora/ | O |   |   |  
Get detail quora | /api/quora/int:id/ | O |   |   | O
Get petition list | /api/petition/ | O |   |   |  
Get detail petition | /api/petition/int:id/ | O |   | O | O
Carousel content | /api/recommend/ | O |   |   |  
Get politician list | /api/politician/ | O |   |   |  
Get politician detail | /api/politician/int:id/ | O |   |   | O


<h1><strong>Testing Plan</strong></h1>
<h3><strong>Unit Testing</strong></h3>
<p>From sprint 3, all implementations or improvements will be tested with test components and modules with coverage over 80%. All Units will be tested completely with the following frameworks.</p>
<ul>
<li>React: Jest, Enzyme</li>
<li>Django: Python unit test</li>
</ul>
<h3><strong>Functionality Testing</strong></h3>
<p>Functionality Testing is planned for Sprint 4</p>
<ul>
<li>React: Cypress</li>
<li>Django: Python test</li>
</ul>
<h3>I<strong>ntegrity testing</strong></h3>
<ul>
<li>Travis CI</li>
</ul>
