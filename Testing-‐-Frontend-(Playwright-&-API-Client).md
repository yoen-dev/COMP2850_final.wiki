<html><head></head><body><h1>Testing Strategy</h1>
<p>This page explains the testing strategy used for the NourishWell project. The purpose of testing was to check that the system worked correctly from the user's point of view, rather than only checking whether the pages looked complete.</p>
<hr>
<h2>1. Testing Focus</h2>
<p>The main testing focus was on front-end functional behaviour and the connection between the front-end and the API client layer. The most important user-facing areas were the landing page, authentication flow, and the shared API client, because these are the foundation that all other pages depend on.</p>
<p>The testing work focused on files such as:</p>
<ul>
<li><code>index.html</code> — landing page and authentication forms</li>
<li><code>api.js</code> — shared API client layer used by all pages</li>
<li><code>patch_index.js</code> — password validation and registration logic</li>
</ul>
<hr>
<h2>2. Front-End Functional Tests</h2>
<p>The front-end tests were designed to simulate normal user actions using Playwright. Instead of only checking whether the page loaded, the tests checked how the page responded when a user clicked buttons, filled in forms, selected roles or submitted invalid information.</p>
<p>The tests covered:</p>
<ul>
<li>Whether the landing page displayed the correct title, introduction and call-to-action buttons</li>
<li>Whether clicking <code>Log in</code> opened the login form</li>
<li>Whether clicking <code>Get started</code> opened the registration form</li>
<li>Whether empty login and registration forms showed validation errors</li>
<li>Whether invalid email input was rejected</li>
<li>Whether the password visibility button changed the password field type</li>
<li>Whether selecting the professional role displayed the professional licence field</li>
<li>Whether a professional account could not be submitted without a licence number</li>
<li>Whether password requirements updated when the user typed a password</li>
<li>Whether successful login or registration displayed the correct success message</li>
</ul>
<p>These tests helped check that the page behaved correctly during real user interaction.</p>
<hr>
<h2>3. Authentication and API Client Testing</h2>
<p>The shared <code>api.js</code> file was tested separately because it connects all front-end pages to the back-end API. This file contains the <code>window.NW</code> object which exposes all API methods to every page.</p>
<h3>3.1 Test file</h3>
<p>The API client tests are in:</p>
<pre><code>backend/goodfood/tests/e2e/api.spec.js
</code></pre>
<p>These tests use Playwright to load <code>index.html</code> in a real browser, then call <code>window.NW</code> methods inside <code>page.evaluate()</code> to verify behaviour. API requests are intercepted using <code>page.route()</code> and <code>window.fetch</code> mocking so that the tests do not depend on real back-end data.</p>
<h3>3.2 Auth module tests</h3>
<p>The following tests cover the <code>NW.auth</code> module:</p>

Test | What it checks
-- | --
NW object should exist on window | Confirms that api.js has loaded and window.NW is available
auth save should store user data in sessionStorage | After calling NW.auth.save(), checks that token, userId, role and name are stored correctly
auth clear should remove user data | After calling NW.auth.clear(), checks that all session keys are removed
isLoggedIn should return true when token exists | Confirms NW.auth.isLoggedIn() returns true when a token is present
isLoggedIn should return false when no token | Confirms NW.auth.isLoggedIn() returns false when sessionStorage is empty
isPro should return true for professional role | Confirms NW.auth.isPro() returns true when role is professional
isPro should return false for subscriber role | Confirms NW.auth.isPro() returns false when role is subscriber


<hr>
<h2>4. Password Validation Testing</h2>
<p>Password validation was an important part of the registration flow. The <code>patch_index.js</code> file added a password requirement checklist and replaced the original registration logic with API-based submission.</p>
<p>The tests checked whether the password needed to include:</p>
<ul>
<li>At least 8 characters</li>
<li>One uppercase letter</li>
<li>One lowercase letter</li>
<li>One number</li>
<li>One special character</li>
</ul>
<p>This helped make sure that weak passwords were rejected before the registration request was sent to the back-end. It also improved the user experience because users could see which password requirements were still missing.</p>
<hr>
<h2>5. Test Command</h2>
<p>The front-end Playwright tests can be run with:</p>
<pre><code class="language-bash">cd backend/goodfood
npm install
npx playwright install chromium
npx playwright install-deps chromium
npx playwright test tests/e2e/api.spec.js
</code></pre>
<p>The back-end must be running on port 8080 before the tests are started, because the tests load <code>index.html</code> from the Spring Boot server.</p>
<p>Final result: <strong>20 passed</strong> across all API client tests.</p>
<hr>
<h2>6. Why These Tests Were Useful</h2>
<p>These tests were useful because they checked small but important details. For example, if an error message does not appear, or if the professional licence field does not show after selecting the professional role, users may not understand what they need to do next.</p>
<p>Testing the API client layer separately was also important. The page could look correct visually, but the system would still fail if the API request was missing an <code>Authorization</code> header, or if user data was not stored correctly after login.</p>
<p>The edge case tests, such as empty input, 401/409/500 error responses, and zero ratings, helped confirm that the front-end handled unexpected situations gracefully rather than crashing silently.</p>
<hr>
<h2>7. Limitations</h2>
<p>One limitation is that most of the testing focused on the landing page, authentication flow and API client layer. More tests could be added for other pages, such as the diary, recipes, favourites, meal planner, professional dashboard and client management features.</p>
<p>Another limitation is that <code>window.fetch</code> mocking was needed for some tests because Playwright's <code>page.route()</code> did not intercept relative URLs correctly when the back-end was running. This is a known Playwright behaviour with relative paths, and future tests could use <code>baseURL</code> configuration to avoid this.</p>
<p>Some tests also rely on the back-end being available on port 8080. A future improvement would be to use Playwright's <code>webServer</code> configuration to start the server automatically before running the tests.</p>
<hr>
<h2>8. Future Improvements</h2>
<p>Future improvements to the testing strategy could include:</p>
<ul>
<li>Adding more tests for diary and recipe page behaviour</li>
<li>Adding more tests for professional dashboard and client management features</li>
<li>Testing full end-to-end user journeys from login to using the main system</li>
<li>Adding accessibility testing for forms, navigation and colour contrast</li>
<li>Linking each test case to a specific user story or acceptance criterion</li>
<li>Using Playwright <code>webServer</code> to start the server automatically</li>
<li>Running tests more regularly during development using GitHub Actions</li>
</ul>
<p>Overall, the testing process helped improve the reliability of the system and confirmed that the shared API client layer was working correctly before it was used by all other pages.</p></body></html>