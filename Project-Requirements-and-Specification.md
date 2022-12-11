JungJung DangDang
===
Requirements and Specification Document<br />
10/15/2022, version 1.0

Document Revision History
---
<p><strong>Document Revision History</strong></p>
<pre><code>        Rev. 1.0 2022-10-15 - initial version
<br>        Rev. 2.1 2022-12.10 - API edit
</code></pre>


Project Abstract
---
JJDD is a service that provides high-quality political/social information to users. Now, people get information depending on one’s propensity, thus it’s hard to get unbiased information. Object to this state, we aim to share diverse perspectives on one issue by providing various news, both progressive and conservative political stances. Plus, JJDD offers a survey and comments function to share one’s assertions with many others, who have different views on the same issue liberally.

Customer
---

* People who want to discuss an issue of interest and hear an opinion from a different perspective
* People who want to read progressive/conservative news on individual political/social issues simultaneously
* People who want to see a summary of information about political parties and politicians.

Competitive Landscape
---
* 정치 In : It provides information about politicians and offers a function of constituency check, but does not have functions of providing progressive/conservative news at once and share about it.

* 옥소 폴리틱스 : It provides a votes/comments function that helps to debate about a social issue. But it does not offer a function that provides summary on politicians' information .

User Stories
---

- **Log-in**
  - Actor: User
  - Preconditions: The user is already signed up (already has an account).
  - The user wants to log in to JJDD
  - Login is necessary in order for user to access any service that JJDD provides
  - The user inputs its credentials (id, password). Upon clicking on login button, the user is logged in if the credentials are correct and registered in our database. Else, an alert mentioning that the id/password is wrong.
- **Log-Out**
  - Actor: Logged-In User
  - Preconditions: The user is already logged in.
  - Scenario:
    - The logged-in user wants to log out from JJDD
    - The user can click on the logout button on the top to be redirected to the log-in page. The logout button is visible on top from any part of JJDD service.
- **Sign-Up**
  - Actor: User
  - Preconditions: None.
  - Scenario:
    - The user wants to sign up for JJDD. On the log in page, user can click on Sign-Up button instead of logging in, in order to create accounts for JJDD.
    - The user inputs require Name, Id, Password and it’s verification, Email for verification, and a choice of Normal User or Politician User. By entering Email address and clicking on confirmation button, a verification email will be sent to the address. The Log-In feature is only available once the email has been confirmed.
- **User Detail**
  - Actor: User
  - Preconditions: None.
  - Scenario:
    - The user wants to see the whole list of petitions that he expressed “공감” at, or comments he posted
    - Pressing “see my activities” leads to the list
- **News curation**

  - Actor: User who wants to read news about specific issue from various perspectives.
  - Preconditions: The user is already logged in.
  - Trigger: Logged in user clicks the component which displays news on the main page.
  - Scenario:
    - The user is on the main page and wants to see the detail news.
    - The user clicks the news component in the carousel and can see the detail content of the news and other news written in different perspective about the same issue.
  - Exception
    - No exceptions.
  - Acceptance test
    - After the user clicks the news component, the page should be redirected to the detail news page.
    - In the detail news page, the user should be able to see five comments which got the most likes.

- **Vote on political issues (VS Votes)**
  - Actor: User
  - Preconditions: The user should be logged-in
  - Trigger: User clicks a particular issue in the carousel
  - Scenario:
    - The user wants to express himselves / herselves opinion by answering a survey about political issues.
    - The user wants to see others opinion about a particular political issue that he / she is interested in.
  - Postconditions
    - The user can see the result(others opinion) of the survey after he / she answered.
  - Exceptions
    - The user answers multiple times to one survey
  - Acceptance Test
    - Maintain a state which represents If the user answered to the survey properly.
    - If the state is true, show the result and make it impossible to answer to the survey.
- **Create Votes for political issues (VS Votes)**

  - Actor: User
  - Preconditions: The user should be logged-in
  - Trigger: User clicks a create vote button in the carousel
  - Scenario:
    - The user wants to express himselves / herselves opinion by creating a survey about political issues.
    - The user fills in the text area of the issue, add opinions for each side, and create a tag
    - The user wants to see others opinion about a particular political issue that he / she is interested in.
  - Postconditions
    - The user can see that the new voting page is created of the survey after the user created the survey
  - Exceptions
    - The necessary inputs are empty
  - Acceptance Test
    - After the user clicks on “create an survey(vote)”, it will be added to the VS Vote database.
    - Example of survey votes: { Title: "A일까요 B일까요", Votes: ["A", "B"], Tags: {”국제”, “사회”} }

- **Get information of political parties or politicians**

  - Actor: Logged in user
  - Preconditions: The user should be logged in.
  - Trigger: When the user clicking “See more details” button, which is around political party or politician information tab.
  - Scenario
    - When the user want to get more information about political party or some politicians, they would go to the tab “Political party or Politician information”.
    - Then, the user will get general information about the political party or politician they search.
      In this case, when the user want to get more detailed information, he or she can get it with clicking the button “See more details”.
  - Exceptions: No exceptions.
  - Acceptance Test
    - When the user search political party or politician they want to get information of with certain keywords, they can get proper list of political parties and politicians which has that kind of keywords.
    - If they select one of political parties or politicians they want, they can go through organized general information.
    - And they can get more detailed information, when they click the button “See more details”.

- **Add a Petition**
  - Actor: User who wants to raise up an issue (petition)
  - Preconditions: Logged in
  - Scenario:
    - I want to raise a petition for certain issue.
    - I clicked the create petition button in petition list page
    - fill in the title/content
    - create tags for a petition
    - click add petition button
  - Exception:
    - The user does not fill out all the required fields, or does not select required categories for the petition.
  - Acceptance Test
    - After the user clicks on “create an issue”, it will be added to the petition database.
    - Example of petition: { Title: "서울대입구역 맥도날드를 돌려주세요", Contents: ["File image", "Text for instructions."], Tags: {”주민”, “편의”} }
- **Edit / Delete a Petition**
  - Actor: User who wants to edit/delete a petition.
  - Preconditions: Logged in, shown a petition made by the user
  - Scenario 1:
    - I clicked the edit petition button in petition detail page.
    - Go to petition edit page.
    - Revise title/content/tags
    - Click confirm button.
    - Petition updated.
  - Scenario 2:
    - I clicked the delete petiton button in detail page.
    - Notification: Are you sure?
      - If I click yes, everything including petition and its records will be deleted.
      - If I click no, petition will remain undeleted.
  - Scenario 3:
    - I clicked the delete/edit petition button in petition detail page of a petition that got more than 100 “공감”.
    - Notification: The petition cannot be edited or deleted.
  - Exception:
    - Once the petition receives more than 100 “공감”, the petition cannot be deleted or edited.
  - Acceptance Test:
    - Upon clicking on the edit petition button, it should redirect to the petition edit page.
    - changing content or title or category in editing page and clicking the confirm button, it should go to the petition detail page and the content should be updated.
    - clicking the delete petition button -> notification for confirmation
      - case1: click yes -> petition deleted and redirected to previous page
      - case2: click no -> return to detail page.
    - clicking delete or edit button for petitons that got more than 100 “공감” → notification for unauthorized access
- **Express “공감” for petition**
  - Actor: Users who want to express “공감” on petitions
  - Preconditions: logged in, looking at petition detail page
  - Scenario 1(expressing “공감:):
    - Click on the confirm button to express “공감”
    - total “공감” count increases
  - Scenario 2 (cancelling “공감”):
    - 2nd time for pressing the “공감” button
    - total “공감” count decreases
  - Acceptance Test:
    - Upon clicking on “공감” button,
      - case1: first time → count increases
      - case2: second time →count decreases
- **Start an Online Quora**
  - Actor: Politician user who want to open up a debate
  - Preconditions: logged in and as a politician user
  - Scenario:
    - The politician user wants to open up a debate
    - Click “open quora” button and fill in the content, and add tags
  - Exception:
    - The politician user does not fill out all the required fields.
    - the User is not registered as politician user.
  - Acceptance Test:
    - Upon clicking on the open quora button, it should redirect to the open a quora page.
    - Example of quora: { Politician: "에마뉘엘 마카롱", Tags: {”프랑스”, “유럽”}
    - comment-like text area where users can ask questions appears
- **Comment on Quora**
  - Actor: user who want to ask questions to politican users
  - Preconditions: logged in and in certain quora
  - Scenario:
    - The user wants to ask a question
    - fill in the content and press post comment button
  - Acceptance Test:
    - Upon clicking on the ask question button, a comment should be posted
    - Example of quora: { content: "파리바게트가 너무 비쌉니다" }
- **Answer on Quora**
  - Actor: Politician user who wants to answer on question
  - Preconditions: logged in and as a politician user
  - Scenario:
    - The user wants to answer to the question
    - fill in the content and press post comment button
  - Exception:
    - the User is not registered as politician user.
  - Acceptance Test:
    - Upon clicking on the answer button, a comment should be posted
    - Example of quora: { content: "저도 그렇게 생각합니다" }
- **Close a quora**
  - Actor: Politician User who wants to close quora
  - Preconditions: logged in and as a politician user
  - Scenario 1:
    - I want to close a quora
    - Go to quora detail page.
    - Click close button.
    - Quora closed
  - Exception:
    - the User is not registered as politician user.
  - Acceptance Test:
    - clicking the close quora button -> notification for confirmation
      - case1: click yes -> quora deleted
      - case2: click no -> return to detail page.

User interface requirements
---
<img width="1357" alt="user interface requirements sketch" src="https://user-images.githubusercontent.com/97579023/195972556-057769ca-bbf0-4c08-8694-c8359e12e288.png">

