# Acceptance Tests

## Post with Text

* Only the authorized user can post on his account
* Post text 
  * must not be malicious
  * must not contain only whitespace characters
  * must not exceed 280 characters
  * must be greater than 0 characters
* List of posts must be paginated
* Unauthenticated users can only view the first 10 posts

## Search

* Only authorized users can search
* Search text 
  * must not be malicious
    * Free from SQL injection
    * Free from XSS
  * Must not be empty
  * Must not exceed 50
* Search result must be paginated

## Send Messages

* Only an authorized user can send messages
* Message text
  * must not be malicious
    * Free from SQL injection
    * Free from XSS
  * Must not be empty
  * must not exceed 1000 characters
* Recipient
  * Needs to be a valid id
  * Needs to exist
* Only authorized user can create a chat
* Chat must be created using the username
* Username must exist
* Username must be valid

## Read Messages

* List of messages in a chat
  * Must be paginated
  * Must be listed from latest to oldest
* Messages can only be read by the participants and when they are authorized
* List of chats
  * Must be paginated
* Chat must exist to be read

## Get users using username

* Username must be valid
* Results must be paginated
* Returned users must not contain user id
* Requires authentication

## Valid username

* must be greater than 4 characters
* Can only contain letters, numbers and underscores
* must not be greater than 15 characters

## Pagination constraints

* Limit
  * Must not be less than 1
  * Must not be greater than 20
* Offset
  * Must not be less than 0
