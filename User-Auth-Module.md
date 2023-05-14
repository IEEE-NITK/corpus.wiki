## Purpose

To give a base user model that other user types can reference. This abstracts the authentication functionality from the rest of the application.

## Features

- All users of Corpus will be assigned the User status here. All other user types will reference this model.
- Auth functions (login, logout, register, forget password) will be defined here.
- SSO integrations (GitHub, LinkedIn, etc.) will be defined here.
- User Profile page with basic user details and function to add SSO connections.

## Pages

- Login
- Register
- Forgot Password
- User Profile

## Models

- CorpusUser extends AbstractUser
  - phone: PhoneNumberField

- ExecutiveMember:
  - corpus_user: OneToOne with CorpusUser
  - interests: TODO
  - other fields (TODO)

- StudentMember:
  - corpus_user: OneToOne with CorpusUser
  - other fields (TODO)


## Who can access?

- Anyone can access this module

## References

- [django-phonenumber-field](https://django-phonenumber-field.readthedocs.io/en/latest/index.html)