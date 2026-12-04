# Access Public APIs and Analyze JSON Data

## Objective
To access public REST APIs using curl and Postman,
retrieve JSON data, and analyze it using jq.

## Tools Used
- Ubuntu Linux
- curl
- jq
- Postman
- JSONPlaceholder API
- Git and GitHub

## API Endpoints Tested

1. https://jsonplaceholder.typicode.com/posts/1
2. https://jsonplaceholder.typicode.com/posts
3. https://jsonplaceholder.typicode.com/users/1
4. https://jsonplaceholder.typicode.com/comments?postId=1
5. https://jsonplaceholder.typicode.com/users

## Observations

1. The first post contains the keys:
   id, title, body, userId.

2. Total number of posts: 100.

3. User information includes name and email.

4. Number of comments for post ID 1: 5.

5. Number of posts for userId 1: 10.

6. Number of users in Gwenborough: 1.

7. HTTP status code 200 OK indicates a successful request.

8. Content-Type application/json indicates JSON response data.

## Conclusion
Successfully accessed public REST APIs using curl and
Postman. Retrieved JSON responses, extracted specific
fields using jq, filtered data, and saved API output
in a JSON file.
