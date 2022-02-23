`NoMethodError: undefined method 'name' for nil:NilClass`

This happens when the user's authorization is not found by the credentials they provide. An authorization is found using the profile name and email address of the google account. If either the email or profile name of the person changes from when they created the account, they will get this error. Names can be changed from a simple query in the database in the Profile table. You can find the details for connecting to the postgres database in the Heroku app. To browse and query the database, use [pgweb](https://github.com/sosedoff/pgweb).

`Error 400: redirect_uri_mismatch`

This happens when a user accesses the timesheet from an alternative link. By this I mean they go to https://binghamtonsatimesheet.herokuapp.com/ or https://www.time.binghamtonsa.org/. The link given and used should always be https://time.binghamtonsa.org/. If that link is not used, the Google OAuth will not recognize the link the request is coming from. We _could_ add the herokuapp URI to Google Oauth but we want people using the official link.