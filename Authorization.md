## User authorization

### Sign up

`POST /auth`

    {
      "email": "someone@email.com",
      "password": "super-secret-pass",
      "password_confirmation": "super-secret-pass",
      "confirm_success_url": "redirect-user-here-after-confirming-account"
    }

On successful sign up a confirmation mail will be sent to the user email.

### Sign in

`POST /auth/sign_in`

    {
      "email": "someone@email.com",
      "password": "super-secret-pass"
    }

On successful sign in the response header will return an **access-token**, **client**, **uid** and **expiry**. These need to be set in the request header for any request that requires authorization.

### Reset password

`POST /auth/password`

    {
      "email": "someone@email.com",
      "redirect_url": "redirect-user-here-after-resetting-account"
    }

A password reset mail will be sent to the user email.

*Note: Clicking the link in the mail will invalidate any previous access-tokens*

*Note: The following requests will assume that __access-token__, __client__, __uid__ and __expiry__ is set in the request header unless stated otherwise.*

### Validate access-token

`GET /auth/validate_token`

### Sign out

`DELETE /auth/sign_out`

Invalidates the access-token

### Update password

`PUT /auth/password`

    {
      "password": "new-password",
      "password_confirmation": "new-password"
    }

*Note: This will invalidate any previous access-tokens*


***


For more info, see [lynndylanhurley/devise_token_auth](https://github.com/lynndylanhurley/devise_token_auth)
