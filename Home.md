# High level system design: CC URL Shortener
## Goal / Objectives
The intention is to complete the challenge described on https://codingchallenges.fyi/challenges/challenge-url-shortener/

The goal is to create a service that allows a client to submit a long URL to be shortened for ease of use. 

For example:
https://codingchallenges.fyi/challenges/challenge-url-shortener/

Could be shortened to: 
https://ccurlshortener.com/bdds8utd


The shortening service will keep the short code, i.e. bdds8utd mapped to a long URL. Then a client requests the shortened URL and the service will return an HTTP redirect code, sending them to the long URL.

## Limitations
The project is designed to be implemented in a home environment, the stack costs are not considered in the design process, since it is designed for a controlled environment.

## Assumptions
- The short url can be a combination of numbers (0-9) and characters (a-z, A-Z) a total of 62 characters.
- Write operations: 10 million URL generated per day
- Read operations ratio: 10:1
- Read operations: 10 million * 10 = 100 million 
- 5 year holding of URL conversions at one time, since it is the usuarl holding time for existing services
- Entries in the 5 years: 10 million * 365 * 5 = 18.250 Billion records.
- URL length: log(62) 18.250B = 5.7249

## Supported use-cases

- User register and login 
- CRUD for the short urls
- When the URL already exists, the app will return the existing shortened version of the URL.
- Ensure duplicated keys generated from different long URLs and re-hash.
- Bad request (400 HTTP Status) error and user friendly logs when errors on creating the short URL
- Redirect a client request for the shortened URL with (302 Found)
- Not found status (404 HTTP Status) when accessing a short URL or deleting a record
- Ok status (200 HTTP Status) for success record delete
  
## Out of scope
- Any form of user data collection: no data will be collected 
- Application errors, events and performance monitoring

## Proposal
### Architecture

The system will implement an infrastructure under docker compose, the backend relies on Golang, the frontend on VueJS, the database in MongoDB and the cache on Redis. The reverse proxy works with Traefik

### Data structures

```
{
    "key":"wsf5f",
    "long_url":"https://www.google.com",
    "short_url":"http://localhost/wsf5f"
}
```

