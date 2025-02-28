## HTTP_request - Class with methods to create HTTP request.
Requests: 
* Get
* Post
* Put

every method - `async function` so it became `Promise` in other files and it return `await fetch request` with arguments gaved it.

Get:
> URL

> Headers
<br>
Post:

> URL

> Body

> Headers
<br>
Put: 

> URL

> Body

> Headers

<br>

Every request use `try catch` construction so errors will be handled anyway. Also, if getted value from fetch request is not OK it `rejects Promise` and at end function returns data converted to json.

# CODE OF HTTP REQUEST

<hr>

```
export class HTTP_request {
    async get(url, headers) {
        try {
            const response = await fetch(url, {
                method: 'GET',
                headers: headers,
            })

            if (!response.ok) {
                return Promise.reject(response)
            }

            const data = await response.json()
            return data
        } catch (error) {
            return Promise.reject(new Error(error.message))
        }
    }

    async post(url, body, headers) {
        try {
            const response = await fetch(url, {
                method: "POST",
                headers: headers,
                body: body,
            })
    
            if (!response.ok) {
                return Promise.reject(response)
            }
    
            const data = await response.json()
            return data
        } catch (error) {
            return Promise.reject(new Error(error.message))
        }
    }
    async put(url, body, headers) {
        try {
            const response = await fetch(url, {
                method: "PUT",
                headers: headers,
                body: body,
            })
    
            if (!response.ok) {
                return Promise.reject(response)
            }
    
            const data = await response.json()
            return data
        } catch (error) {
            return Promise.reject(new Error(error.message))
        }
    }    
}
```