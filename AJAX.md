1. What is AJAX?
-- AJAX (Asynchronous JavaScript and XML) is a way to send or receive data from a server without refreshing the page.

Example: Submitting a form, loading student data, or updating a list without reloading the whole page.

2. HOW AJAX work?
step: 1: Create request
step: 2: Send it
step: 3: Receive response
step: 4: Show on page

3. why we use AJAX for Building websites and application? or Advantages of AJAX
-  No Full Page Reload
- Better User Experience
- Real-Time Updates
- Saves Internet Bandwidth & Time

4. What is XMLHttpRequest (XHR)?
- XMLHttpRequest (XHR) is a built-in JavaScript object provided by web browsers.
- It allows your JavaScript code to send requests to a server and receive responses in the background — without reloading the whole web page.
- It is the core of AJAX (Asynchronous JavaScript and XML).

5. Why we create XMLHttpRequest?
** Before XHR existed:
1. Every time you wanted new data from the server, you had to reload the page.
2. This was slow and not user-friendly.

** XHR was created so webpages could:

1. Update part of a page (like search results, chat messages, student marks, notifications)
2. Fetch data from APIs or files
3. Send form data to the server
(all without reloading the page.)

Note: It is an object in JavaScript that allows you to make HTTP requests (GET, POST, PUT, DELETE) to a server without reloading the page.


**************************** AJAX INTERVIEW QUESTIONS AND ANSWER ********************************

1. What is the difference between synchronous and asynchronous requests?

- Synchronous → Request blocks the page until response is received (user waits).
- Asynchronous (AJAX) → Request runs in background, page remains usable.

