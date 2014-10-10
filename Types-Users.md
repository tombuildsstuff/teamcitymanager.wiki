Users
==========

TeamCity Manager currently only supports creating standard (i.e. non-admin) users in the default role.

This is not necessary if you've configured TeamCity to use LDAP credentials.

## Properties

### Username
The users login name

Required: true

### Password
The password used to login to the users account (currently plain-text..)

Required: true

### Email
The users email address

Required: true

### FullName
The users full name

Required: true


## Sample File
File: '/users/testuser.json'

`
{
  "username": "testuser",
  "password": "testpassword",
  "email": "testuser@me.com",
  "fullName": "Test User"
}
`
