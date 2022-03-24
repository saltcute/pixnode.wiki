## `pixNode.types.loginCredential`

Contains essential information to pass Pixiv identity validation and user information.

### Definition

```typescript
class loginCredential {
    access_token: string;
    refresh_token: string;
    expire_time: number;
    user: accountInformation;
}
```

### Example

```javascript
{
    access_token: '_Wl0###################WbZy5LdUr-o8NZkzbi6o',
    refresh_token: 'P#########################################8',
                                    // Keep this secret! Refresh token doesn't appear to change when session is refreshed or created
    expire_time: 1648021956,        //UNIX timestamp indicating when the access token will expire
    user: new pixNode.types.userInformation()
}
```

## `pixNode.types.accoutInformation`

Subclass of [`pixNode.types.userInformation`](#pixnodetypesuserinformation), contains detail information of current logged in user.

### Definition

```typescript
class accountInformation extends userInformation {
    mail: string;
    is_premium: boolean;
    x_restrict: number;
    language: string;
}
```

### Example

```javascript
{
    uid: '26####96',            //User ID
    name: 'potatopotat0',       //Nickname
    account: 'potatopotat0',    //Account name
    mail: '#########@##.com',   //Email address for the user
    is_premium: true,           // true for premium user
                                // false for normal user
    x_restrict: 0,              // 0 for no adult content
                                // 1 for R-18 allowed
                                // 2 for R-18G allowed
    language: 'English'
}
```

## `pixNode.types.userInformation`

Contains basic user information like user id or account name.

### Definition

```typescript
class userInfomation {
    uid: number,
    name: string,
    account: string
}
```

### Example

```javascript
{
    uid: '26####96',            //User ID
    name: 'potatopotat0',       //Nickname
    account: 'potatopotat0',    //Account name
}
```

## `pixNode.types.tag`

```typescript
```