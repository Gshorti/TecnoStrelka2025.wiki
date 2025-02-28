# Wiki page of HTTP request in TechnoStrelka2025

TechnoStrelka2025 using HTTP request and this js files makes easier to create HTTP requests on backend.

Files: 
    frontend/sevices/HTTP_request.js
    frontend/sevices/httpClient.js

In HTTP_request it is Class with 3 request: **Get, Post and Put**. They look like just `async functions` with `await fetches`
In httpClient it is Class with main links and some count of `async functions`, `pipe function` and `headers setter function` they create request with arguments, headers and e.t.c for links (created in constructor) they using an instance of the class of http class in HTTP_request.

After in another files using `import { httpClient } from 'httpClient.js'` it create an instance of the class httpClient and using it methods to create HTTP request on backend.   