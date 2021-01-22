With modern browsers, third-party access to cookies and other storage mechanisms are blocked. This means Laravel attempting to set a user cookie get blocked.

The package contains a middleware which attempts to help this. It's flow is this:

1. Check for an ITP cookie
2. If ITP cookie does not exist, do a full-page redirect to a controller to set the cookie, redirect back to app
3. Re-check for an ITP cookie
4. If re-check fails, we show a view informing the user to click a button to request access to browser storage
5. If successful, browser allows access, we set a cookie and redirect back to the app
6. If unsuccessful, we show a new screen informing the user they must unblock third-party cookies manually.

**Ask Screen**

![](https://i.imgur.com/plNVMsm.png)

**Enable Screen**
![](https://i.imgur.com/s794gL0.png)