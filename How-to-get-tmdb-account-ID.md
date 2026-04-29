This might be simple but if you don't know how it might be a nightmare as the account id is nowhere listed inside your account..

So there are online a few (difficult) solutions but the simplest one is this:

- Go to this page: https://developer.themoviedb.org/reference/account-details
- At the top right click on log In.
- Give in your credentials and click on login.
- Go back to this page (again): https://developer.themoviedb.org/reference/account-details (DO NOT use the browser back button!).
- In the left top corner click on API reference, it will return to api reference page.
- In the top right corner there is a black rectangle box with a CURL request example. If you look closer you will see that there is an account id filled in (this is because you are logged in, it will be null if logged out)
- copy your account Id and use it where needed.

Example when logged out:
```
curl --request GET \
     --url https://api.themoviedb.org/3/account/null \
     --header 'accept: application/json'
```

When logged in:
```
curl --request GET \
     --url https://api.themoviedb.org/3/account/0000000 \
     --header 'accept: application/json'
```