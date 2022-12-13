<h2>Design and Planning Document</h2>
<p>JungJung DangDang (JJDD): Team 13
Design and Planning Document</p>
<p><strong>Document Revision History</strong></p>
<pre><code>        Rev. 1.0 2022-10-29 - initial version
<br>        Rev. 1.1 2022-11-03 - API edit
<br>        Rev. 2.1 2022-12-09 - API Revision
<br>        Rev. 2.2 2022-12-10 - API Revision
<br>        Rev. 2.2 2022-12-11 - Backend Upadates
<br>        Rev. 2.3 2022-12-12 - Image updates
<br>        Rev. 2.4 2022-12-13 - Backend API url fixes
<br>        Rev. 3.1 2022-12-13 - Implementation Plan update
</code></pre>
<h1><strong>System Architecture</strong></h1>
<h3><strong>FrontEnd and BackEnd</strong></h3>
<img width="669" alt="스크린샷 2022-10-27 오전 11 59 27" src="https://user-images.githubusercontent.com/47096273/198694730-916144c5-e747-4f78-b4c0-8cce0d6282ab.png">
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
<li>User can click ‘news’ -&gt; redirect to the news list page</li>
</ul>
<p>Main Page Carousel</p>
<ul>
<li>Implement carousel with crawled news articles, petition, quora, and other selected information</li>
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
<li>If the user clicks ‘User Page Button’, the page is redirected to the user page or login page</li>
<li>If the user clicks ‘Politician Page Button’, the page is redirected to the politician list page.</li>
<li>If the user clicks ‘News Page Button’, the page is redirected to the news list page.</li>
<li>If the user clicks ‘News curation image component’ in the carousel, the page is redirected to the news detail page.</li>
<li>If the user clicks ‘Petition image component’ in the carousel, the page is redirected to the petition detail page.</li>
<li>If the user clicks ‘Politician image component’ in the carousel, the page is redirected to the politician detail page.</li>
<li>If the user clicks ‘Quora image component’ in the carousel, the page is redirected to the quora detail page.</li>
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
<p>Petition Detail Page (/petition/:id)</p>
<ul>
<li>User can see the detailed view of petition title they clicked on</li>
<li>It can be accessed either from Petition List Page or from Main Page Carousel.</li>
<li>User can express their opinions by pressing ‘공감’ buttons → count increases</li>
</ul>
<p>Quora List Page (/quora)</p>
<ul>
<li>It can be accessed by pressing button at Navbar</li>
<li>User can see the list of Quoras opened</li>
<li>User can click each quora → redirect to survey detail page</li>
<li>Politician user can click open quora → check if politician ID → quora opened</li>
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
Sign up | /api/user/signup/ |   | O |   |  
Sign in | /api/user/signin/ |   | O |   |  
Sign out | /api/user/signout/ | O |   |   |  
User token | /api/user/token/ | O |   |   |  
Login confirmation | /api/user/isLogin/ | O |   |   |  
Get news list | /api/article/ | O | O |   |  
Get detail news | /api/article/int:id/ | O |   |   | O
Get related news | /api/article/related/int:id/ | O | O |   |  
Get quora list | /api/quora/ | O | O |   |  
Get detail quora | /api/quora/int:id/ | O |   |   | O
Get petition list | /api/petition/ | O | O |   |  
Get detail petition | /api/petition/int:id/ | O |   |   | O
Vote/Unvote | /api/petition/int:id/ |   |   | O |  
Get politician list | /api/politician/ | O | O |   |  
Get politician detail | /api/politician/int:id/ | O |   |   | O
Politician confirmation | /api/politician/isPlolitician |   | O |   |  
Get remark | /api/comment/ | O | O |   |  
Geet remark detail | /api/comment/int:id/ | O |   |   | O

### Crawler

- Crawl news from naver politics section
- Build custom crawler from the scrat using Python
    - BeautifulSoup
    - request
- Crawl interval set to 10 minutes in order to crawl various articles and keep news up-to-date

### Recommendation

- 1st Priority: Same topic, opposite opinion
    - Our recommendation logic will utilize topic clustering
    - Naver-provided Topic clustering feature will be used
    - Topic clustering will be used to recommend articles with the same topic but has opposite politicial opions or sides
- 2nd Priority: Item-based recommendation
    - Content of each article is planned to be embedded in latent space using pre-trained KoBERT
    - Article recommendation will be based on highest consine similarity in the embedding space.

### Logic Implementation Blueprints
<img width="934" alt="스크린샷 2022-12-13 오후 1 33 53" src="https://user-images.githubusercontent.com/47096273/207227450-61f2b84e-698b-4718-9da1-8a0543a1ec5f.png">

<h1><strong>Implementation Plan</strong></h1>
<h3><strong>Sprint Plan</strong></h3>


FrontEnd | BackEnd | Feature | Difficulties(1-5) | Expected Time(mins) | Sprints | Person
-- | -- | -- | -- | -- | -- | --
App |   | Router and Pages | 1 | 60 | 2 | 현우
MainPage |   | Carousel | 2 | 60 | 2 | 민호
NewsCrawler | NewsCrawler | News Crawler for 조선, 한겨레 | 4 | 120 | 2 | 동섭, 경모
News List Page |   | Implement working list page | 2 | 180 | 3 | 현우
News Detail Page |   | Implement working detail page | 2 | 180 | 3 | 현우
Politician List Page |   | Implement working list page | 2 | 180 | 3 | 민호
Politician Detail Page |   | Implement working detail page | 2 | 180 | 3 | 민호
News | Backend Implementation GET |   | 3 | 240 | 3 | 경모
Users and Logins |   | Implement user backend, userpage frontend with CSRF tokens | 3 | 300 | 4 | 경모
Quora List Page |   | Implement working list page | 2 | 120 | 4 | 현우
Quora Detail Page |   | Implement working detail page | 2 | 120 | 4 | 현우
NewsCrawler: Right side | Crawler | Create working crawler | 5 | 300 | 3 | 현우
NewsCralwer: Left side | Crawler |   | 5 | 300 | 3 | 민호
News Cralwer Cron | Cralwer |   | 5 | 300 | 5 | 경모
News Crawler DB | Crawler |   | 5 | 300 | 4 | 현우
News Recommendation | Recommendation | Recommendation Logic | 5 | 300 | 5 | 민호
Recommendation DB | Recommendation |   |   | 300 | 5 | 경모
Backend API revision |   | optimize backend APIs | 5 | 240 | 4 | 현우, 경모, 민호
Implementation Test | Test |   | 5 | 300 | 4 | 현우, 경모, 민호
Designs for all Pages |   | CSS designs | 5 | 400 | 5 | 경모, 민호
Optimization |   | optimize all featurs | 5 | 400 | 5 | 경모

<h1><strong>Implementation Plan</strong></h1>
<h3><strong>Sprint Plan</strong></h3>


FrontEnd | BackEnd | Feature | Difficulties(1-5) | Expected Time(mins) | Sprints | Person
-- | -- | -- | -- | -- | -- | --
App |   | Router and Pages | 1 | 60 | 2 | 현우
MainPage |   | Carousel | 2 | 60 | 2 | 민호
NewsCrawler | NewsCrawler | News Crawler for 조선, 한겨레 | 4 | 120 | 2 | 동섭, 경모
News List Page |   | Implement working list page | 2 | 180 | 3 | 현우
News Detail Page |   | Implement working detail page | 2 | 180 | 3 | 현우
Politician List Page |   | Implement working list page | 2 | 180 | 3 | 민호
Politician Detail Page |   | Implement working detail page | 2 | 180 | 3 | 민호
News | Backend Implementation GET |   | 3 | 240 | 3 | 경모
Users and Logins |   | Implement user backend, userpage frontend with CSRF tokens | 3 | 300 | 4 | 경모
Quora List Page |   | Implement working list page | 2 | 120 | 4 | 현우
Quora Detail Page |   | Implement working detail page | 2 | 120 | 4 | 현우
NewsCrawler: Right side | Crawler | Create working crawler | 5 | 300 | 3 | 현우
NewsCralwer: Left side | Crawler |   | 5 | 300 | 3 | 민호
News Cralwer Cron | Cralwer |   | 5 | 300 | 5 | 경모
News Crawler DB | Crawler |   | 5 | 300 | 4 | 현우
News Recommendation | Recommendation | Recommendation Logic | 5 | 300 | 5 | 민호
Recommendation DB | Recommendation |   |   | 300 | 5 | 경모
Backend API revision |   | optimize backend APIs | 5 | 240 | 4 | 현우, 경모, 민호
Implementation Test | Test |   | 5 | 300 | 4 | 현우, 경모, 민호
Designs for all Pages |   | CSS designs | 5 | 400 | 5 | 경모, 민호
Optimization |   | optimize all featurs | 5 | 400 | 5 | 경모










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
