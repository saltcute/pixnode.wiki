## `pixNode.authenticate.login()`

### Description

Login to a Pixiv account.

The `res` argument in callback is an `pixNode.types.loginCredential` object, more details [here](types#pixnodetypeslogincredential).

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
