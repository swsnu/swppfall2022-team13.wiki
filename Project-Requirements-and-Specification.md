JungJung DangDang
===
Requirements and Specification Document<br />
10/15/2022, version 1.0

Document Revision History
---
<p><strong>Document Revision History</strong></p>
<pre><code>        Rev. 1.0 2022-10-15 - initial version
<br>        Rev. 2.1 2022-12.10 - specification edit
<br>        Rev. 2.2 2022-12.11 - requirement edit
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

## User Stories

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
    - Preconditions: None.
    - Trigger: Logged in user clicks the component which displays news on the main page.
    - Scenario:
        - The user is on the main page and wants to see the detail news.
        - The user clicks the news component in the carousel and can see the detail content of the news and other news written in different perspective about the same issue.
        - The user clicks the news logo in the main page and can see the llist of content of the news
    - Exception
        - No exceptions.
    - Acceptance test
        - After the user clicks the news component, the page should be redirected to the detail news page.
        - In the detail news page, the user should be able to see news recommendations which were fetched by recommendation logic
- **Get information of political parties or politicians**
    - Actor: user
    - Preconditions: None.
    - Trigger: When the user clicking “See more details” button, which is around political party or politician information tab.
    - Scenario
        - When the user want to get more information about political party or some politicians, they would go to the tab “Politician information”.
        - The user types the name of the politician or the area the user wants to look for.
        - Then, the user will get general information about politician they search.
        In this case, when the user want to get more detailed information, he or she can get it with clicking the button “See more details”.
    - Exceptions: No exceptions.
    - Acceptance Test
        - When the user search political area or politician they want to get information of with certain keywords, they can get proper list of political parties and politicians which has that kind of keywords.
        - If they select one politicians they want, they can go through organized general information.
        - And they can get more detailed information, when they click the button “See more details”.
- **Add a Petition**
    - Actor: User who wants to raise up an issue (petition)
    - Preconditions: Logged in user
    - Scenario:
        - The user wants to raise a petition for certain issue. Then, the user clicks the raise petitoin button in pettion list page.
        - The user should fill in the title/content/image url. if one or more is missing, warning pops up and the user cannot create. However, if image url is empty, default image will be used and the user will have no problem creating the petition.
        - The user should click add petition button to raise petition
    - Exception:
        - The user does not fill out all the required fields for the petition, or the user is not logged in
    - Acceptance Test
        - After the user clicks on “create an issue”, it will be added to the petition database.
        - Example of petition: { Id: 1, Author: 1, image_url: “hello”, Title: "서울대입구역 맥도날드를 돌려주세요", Contents:"Text for instructions." }
- **Delete a Petition**
    - Actor: User who wants to delete a petition.
    - Preconditions: Logged in, choose a petition made by the user
    - Scenario 2:
        - Author clicked the delete petiton button in detail page of the petition the user created.
        - Notification pops up asking if the user is sure or not.
            - If click yes, everything including petition and its records will be deleted.
            - If click no, petition will remain undeleted.
    - Exception:
        - Only the logged in creator of the petition can delete the petition
    - Acceptance Test:
        - clicking the delete petition button -> notification for confirmation
            - case1: click yes -> petition deleted and redirected to previous page
            - case2: click no -> return to detail page.
        - non-author or non-logged in user shouldn’t be able to delete any petition
- **Express “vote” for petition**
    - Actor: Users who want to express “vote” on petitions
    - Preconditions: logged in, looking at petition detail page
    - Scenario 1(expressing “공감:):
        - Click on the confirm button to express “vote”
        - total “vote” count increases
    - Scenario 2 (cancelling “vote”):
        - 2nd time for pressing the “vote” button
        - total “vote” count decreases
    - Acceptance Test:
        - Upon clicking on “vote” button,
            - case1: first time → count increases
            - case2: second time →count decreases
            - case3: not logged in → warning pops up → redirects to login page
- **Start an Online Quora**
    - Actor: Politician user who want to open up a debate
    - Preconditions: logged in and as a politician user
    - Scenario:
        - The politician user wants to open up a debate
        - Click “open quora” button and fill in the content, and add tags
    - Exception:
        - The user is not logged in
        - The user is not registered as politician user.
    - Acceptance Test:
        - Upon clicking on the open quora button, it should redirect to the open a quora page.
        - Example of quora: { Id: 1, Politician: 1, User: 1, Title: ”허경영의 quora”}
        - comment-like text area where users can ask questions appears in detail page
- **Comment on Quora**
    - Actor: user who want to ask questions to politican users
    - Preconditions: logged in and in certain quora detail page
    - Scenario:
        - The user wants to ask a question
        - fill in the content and press add remark button
    - Acceptance Test:
        - Upon clicking on the ask question button, a comment should be posted
        - Example of remark: { Id: 1, Author: 1, QuoraId: 1, content: "파리바게트가 너무 비쌉니다" }
- **Answer on Quora**
    - Actor: Politician user who wants to answer on question
    - Preconditions: logged in and as a politician user
    - Scenario:
        - The user wants to answer to the question
        - fill in the content and press post comment button
        - The remark is shown with the badge displaying Politician name
    - Exception:
        - the User is not registered as politician user.
    - Acceptance Test:
        - Upon clicking on the answer button, a comment should be posted
        - Example of remark: { Id: 2, Author: 2, QuoraId: 1, content: ""저도 그렇게 생각합니다" }
- **Close a quora**
    - Actor: Politician User who wants to close quora
    - Preconditions: logged in and as a politician user
    - Scenario 1:
        - The politician user wants to close a quora, and the user goes to quora detail page.
        - The user presses close quora button, accept warning pop-up and quora gets closed
    - Exception:
        - the User is not registered as politician user.
    - Acceptance Test:
        - clicking the close quora button -> notification for confirmation
            - case1: click yes -> quora deleted
            - case2: click no -> return to detail page.
User interface requirements
---
<img width="1357" alt="user interface requirements sketch" src="https://user-images.githubusercontent.com/97579023/195972556-057769ca-bbf0-4c08-8694-c8359e12e288.png">

