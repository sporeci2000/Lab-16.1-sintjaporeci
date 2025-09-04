In your own words, explain what a CORS error is and why it occurs in a typical MERN stack application with separate client and server repositories. Describe two different strategies a developer could use to resolve CORS issues during local development.

CORS (Cross-Origin Resource Sharing) errors happen when your React app and your Express server run on different addresses. For example, if React is running on http://localhost:3000 and your server is running on http://localhost:5000, the browser thinks they are two different places. Because of security rules, the browser blocks the request unless the server says, “Yes, I allow this.”
We see this a lot when testing APIs. Imagine you built a “to-do app” and React tries to send a new task to your server, but the browser blocks it with a CORS error. There are two common fixes:
Backend fix: Install the cors package in Express and allow requests from your React app’s address. This is like telling the server, “It’s safe to accept requests from my React project.”
Frontend fix (proxy): Add a proxy in React so that requests are sent to React first, and then React forwards them to the backend. To React, it looks like everything is coming from the same place, so no error appears.


Why is it considered a bad practice to hardcode API URLs directly into client-side React code? Explain how environment variables (.env files) help solve this on both the client (REACT_APP_...) and server (dotenv package).

Hardcoding API URLs in React code is risky. For example, if you write fetch("http://localhost:5000/api/todos") directly in your component, it will only work on your laptop. But when you move the project to a production server, you’d need to change every single URL. Even worse, if you post your code online (like on GitHub), people can see your API address or keys.   
Instead, we use environment variables. For React, we put them in a .env file with names like REACT_APP_API_URL=http://localhost:5000. In the code, we just call process.env.REACT_APP_API_URL. On the backend, we use the dotenv package to load things like database passwords or secret keys from a .env file. This way, we can easily switch between development, testing, and production without rewriting our code.   
Think of it like keeping your house keys in a safe instead of leaving them on the front porch. The keys are still available when you need them, but not for everyone to see.


The lessons covered both the native fetch API and the axios library for making API requests. Based on the resources and your own understanding, describe one key advantage of using axios over fetch for a complex application.

Both fetch and axios can be used to get or send data, but axios has some advantages for bigger projects. One key benefit is interceptors. For example, imagine every time you call your server, you need to include a login token (like a student ID card). With axios, you can set up an interceptor once, and it will automatically attach the token to every request.
With fetch, you’d have to write that code again and again in every request.   
Axios also gives better error messages and makes handling JSON easier.
 For small projects, fetch is fine, but for bigger apps like a task manager or e-commerce site, axios saves a lot of time.
