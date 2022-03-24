## `pixNode.authenticate.login()`

### Description

Login to a Pixiv account.

The `res` object in callback is an `pixNode.types.loginCredential` object which looked something like this:

```javascript
loginCredential {
    access_token: '_Wl0###################WbZy5LdUr-o8NZkzbi6o',
    refresh_token: 'P#########################################8',
                                    // Keep this secret! Refresh token doesn't appear to change when session is refreshed or created
    expire_time: 1648021956,        //UNIX timestamp indicating when the access token will expire
    user: userInfomation {
        uid: '26####96',            //User ID
        name: 'potatopotat0',       //Nickname
        account: 'potatopotat0',    //Acount name
        mail: '#########@##.com',   //Email address for the user
        is_premium: true,           // true for premium user
                                    // false for normal user
        x_restrict: 0,              // 0 for no adult content
                                    // 1 for R-18 allowed
                                    // 2 for R-18G allowed
        language: 'English'
    }
}
```

### Usage

```javascript
pixNode.authenticate.login((res, err) => {
    if(err) throw err;

    console.log(res);  //pixNode.types.loginCredential object
})
```

## `pixNode.authenticate.refresh()`

Use a refresh token to obtain a new login session.

The `res` object in callback is the same as that in the [`pixNode.authenticate.login()`](#pixnodeauthenticatelogin) method.

### Usage

```javascript
pixNode.authenticate.login((res) => {
    let your_refresh_token = res.refresh_token;
    pixNode.authenticate.refresh(your_refresh_token, (res) => {
        console.log(res); //pixNode.types.loginCredential object
    })
})
```
