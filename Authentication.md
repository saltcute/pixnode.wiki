## `pixNode.authenticate.login()`

### Description

Login to a Pixiv account.

#### Returns

`Promise<pixnode.types.loginCredential>`

### Usage

```javascript
pixnode.authenticate.login()
.then((res) => {
    console.log(res);
})
.catch((err) => {
    console.error(err);
});
```

## `pixNode.authenticate.refresh(refresh_token: string)`

Use a refresh token to obtain a new access token.

#### Returns

`Promise<pixnode.types.loginCredential>`

### Usage

```javascript
pixNode.authenticate.refresh(your_refresh_token)
.then((res) => {
    console.log(res);
})
.catch((err) => {
    console.error(err);
});
```
